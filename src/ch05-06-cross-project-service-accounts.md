# Cross-Project Service Account Usage and the iam.serviceAccountTokenCreator Maze

## The Symptom

You have a service account in `project-a` that needs to access a Cloud Storage bucket in `project-b`. You grant the service account `roles/storage.objectViewer` on `project-b`:

```bash
gcloud projects add-iam-policy-binding project-b \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

From a VM in `project-a` running as `my-sa`, you try:

```bash
gsutil ls gs://project-b-bucket/
```

It works. Simple enough. But now you need something more complex: a Cloud Function in `project-a` needs to impersonate a service account in `project-b` to access resources with `project-b`'s identity:

```python
from google.auth import impersonated_credentials
import google.auth

source_credentials, _ = google.auth.default()

target_credentials = impersonated_credentials.Credentials(
    source_credentials=source_credentials,
    target_principal="target-sa@project-b.iam.gserviceaccount.com",
    target_scopes=["https://www.googleapis.com/auth/cloud-platform"],
)
```

And you get:

```
google.auth.exceptions.RefreshError: Unable to acquire impersonated credentials:
('Request failed with status code', 403, 'Expected one of', <HTTPStatus.OK: 200>,
'Unable to generate access token; IAM returned 403 Forbidden:
Permission iam.serviceAccounts.getAccessToken denied on resource
(or it may not exist).')
```

You have `roles/storage.objectViewer` on `project-b`. But that's not what impersonation needs. Impersonation requires a different permission, on a different resource, using a role you've never heard of.

## What You Probably Tried

You tried granting more Storage roles. That doesn't help — the error isn't about Storage, it's about impersonation. You tried granting `roles/iam.serviceAccountUser` on `project-b`:

```bash
gcloud projects add-iam-policy-binding project-b \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"
```

The impersonation error persists. `roles/iam.serviceAccountUser` includes `iam.serviceAccounts.actAs` (deploy resources as the SA) but NOT `iam.serviceAccounts.getAccessToken` (get a token for the SA). These are different operations that require different permissions.

## What's Actually Happening

### Cross-Project Access Models

There are three fundamentally different cross-project service account patterns:

**Pattern 1: Direct Resource Access**

Service account in project-a accesses a resource in project-b using its own identity.

```
my-sa@project-a → gs://project-b-bucket (reads as my-sa)
```

Required: `my-sa@project-a` needs the appropriate role (e.g., `roles/storage.objectViewer`) on the resource or project-b.

This is straightforward. The service account authenticates as itself and accesses the cross-project resource. No impersonation involved.

**Pattern 2: Impersonation**

Service account in project-a obtains a short-lived token for a service account in project-b, then acts as that identity.

```
my-sa@project-a → impersonates → target-sa@project-b → accesses resources as target-sa
```

Required:
1. `my-sa@project-a` needs `roles/iam.serviceAccountTokenCreator` on `target-sa@project-b`
2. `target-sa@project-b` needs the appropriate role on the target resource

**Pattern 3: Deploy-as (actAs)**

A service in project-a deploys a resource (VM, Cloud Function, Cloud Run) that runs as a service account in project-b.

```
my-sa@project-a → creates Cloud Run service → runs as target-sa@project-b
```

Required:
1. `my-sa@project-a` needs `roles/iam.serviceAccountUser` on `target-sa@project-b` (for `actAs` permission)
2. `my-sa@project-a` needs the deployment permission (e.g., `roles/run.admin`)
3. `target-sa@project-b` needs whatever permissions the deployed service needs

### The Permission Matrix

| Permission | Role | What It Grants |
|-----------|------|---------------|
| `iam.serviceAccounts.actAs` | `roles/iam.serviceAccountUser` | Deploy resources that run as this SA |
| `iam.serviceAccounts.getAccessToken` | `roles/iam.serviceAccountTokenCreator` | Get an access token for this SA (impersonation) |
| `iam.serviceAccounts.getOpenIdToken` | `roles/iam.serviceAccountTokenCreator` | Get an OIDC identity token for this SA |
| `iam.serviceAccounts.signBlob` | `roles/iam.serviceAccountTokenCreator` | Sign data as this SA (for signed URLs) |
| `iam.serviceAccounts.signJwt` | `roles/iam.serviceAccountTokenCreator` | Sign JWTs as this SA |
| `iam.serviceAccounts.implicitDelegation` | `roles/iam.serviceAccountTokenCreator` | Act as an intermediate in a delegation chain |

The critical distinction: `serviceAccountUser` (actAs) and `serviceAccountTokenCreator` (impersonation) are different roles with different permissions. Granting one does not grant the other.

### Where to Grant the Permission

Service account permissions can be granted at three scopes:

**1. On the specific service account:**

```bash
gcloud iam service-accounts add-iam-policy-binding \
  target-sa@project-b.iam.gserviceaccount.com \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

This grants impersonation on `target-sa` only. Most specific, least privilege.

**2. On the project containing the service account:**

```bash
gcloud projects add-iam-policy-binding project-b \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

This grants impersonation on ALL service accounts in project-b. Overly broad — avoid this.

**3. On a folder or organization:**

Grants impersonation on all service accounts in all projects under that folder/org. Almost never appropriate.

Always use option 1 (on the specific SA) unless you have a documented reason for broader scope.

### Chained Impersonation (Delegation)

Impersonation can be chained: identity A impersonates SA-B, which impersonates SA-C. This is useful for crossing project boundaries with separation of concerns.

```
my-sa@project-a → impersonates → bridge-sa@project-b → impersonates → target-sa@project-c
```

Requirements:
1. `my-sa@project-a` needs `roles/iam.serviceAccountTokenCreator` on `bridge-sa@project-b`
2. `bridge-sa@project-b` needs `roles/iam.serviceAccountTokenCreator` on `target-sa@project-c`

In `gcloud`:

```bash
gcloud storage ls gs://project-c-bucket/ \
  --impersonate-service-account=bridge-sa@project-b.iam.gserviceaccount.com,target-sa@project-c.iam.gserviceaccount.com
```

The comma-separated list is evaluated left-to-right as a delegation chain. The maximum chain length is 4 (your identity + 3 delegates).

In code:

```python
from google.auth import impersonated_credentials
import google.auth

# Start with my-sa credentials (from metadata server or ADC)
source_credentials, _ = google.auth.default()

# First hop: impersonate bridge-sa
bridge_credentials = impersonated_credentials.Credentials(
    source_credentials=source_credentials,
    target_principal="bridge-sa@project-b.iam.gserviceaccount.com",
    target_scopes=["https://www.googleapis.com/auth/cloud-platform"],
)

# Second hop: impersonate target-sa via bridge-sa
target_credentials = impersonated_credentials.Credentials(
    source_credentials=bridge_credentials,
    target_principal="target-sa@project-c.iam.gserviceaccount.com",
    target_scopes=["https://www.googleapis.com/auth/cloud-platform"],
    delegates=[
        "bridge-sa@project-b.iam.gserviceaccount.com",
    ],
)
```

### The Cross-Project API Enablement Requirement

For impersonation to work, the **IAM Service Account Credentials API** (`iamcredentials.googleapis.com`) must be enabled in the project where the target service account lives:

```bash
gcloud services enable iamcredentials.googleapis.com --project=project-b
```

This API is enabled by default in most projects, but if it was disabled, impersonation silently fails with a generic 403.

### Audit Trail for Cross-Project Access

When `my-sa@project-a` accesses resources in `project-b`:

- **Direct access**: the audit log in `project-b` shows `my-sa@project-a` as the caller
- **Impersonation**: the audit log in `project-b` shows `target-sa@project-b` as the caller, with `my-sa@project-a` in the `serviceAccountDelegationInfo` field

For security auditing, impersonation provides a clearer trail — you can see both who initiated the action and which identity was used.

## The Fix

### For Direct Cross-Project Access (No Impersonation)

```bash
# Grant the SA in project-a access to resources in project-b
gcloud projects add-iam-policy-binding project-b \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

### For Impersonation

```bash
# Grant impersonation on the specific target SA
gcloud iam service-accounts add-iam-policy-binding \
  target-sa@project-b.iam.gserviceaccount.com \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountTokenCreator"

# Ensure the IAM Credentials API is enabled
gcloud services enable iamcredentials.googleapis.com --project=project-b

# Grant the target SA the actual resource permissions
gcloud projects add-iam-policy-binding project-b \
  --member="serviceAccount:target-sa@project-b.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

### For Deploy-As (actAs)

```bash
# Grant actAs on the target SA
gcloud iam service-accounts add-iam-policy-binding \
  target-sa@project-b.iam.gserviceaccount.com \
  --member="serviceAccount:my-sa@project-a.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"
```

### Debugging Cross-Project Permission Failures

```bash
# 1. Identify the exact error
gcloud storage ls gs://project-b-bucket/ --verbosity=debug

# 2. Check what permissions the SA has on the target
gcloud policy-troubleshoot iam \
  //storage.googleapis.com/projects/_/buckets/project-b-bucket \
  --permission=storage.objects.list \
  --principal-email=my-sa@project-a.iam.gserviceaccount.com

# 3. For impersonation errors, check TokenCreator role
gcloud iam service-accounts get-iam-policy \
  target-sa@project-b.iam.gserviceaccount.com \
  --format=json

# 4. Check API enablement
gcloud services list --enabled --project=project-b | grep iamcredentials
```

## The Deeper Lesson

Cross-project service account usage involves two independent permission questions:

1. **Can identity A act as identity B?** (actAs or impersonation — permissions on the service account resource)
2. **Can identity B access resource C?** (resource permissions — permissions on the target resource)

Both must be satisfied. And they're granted on different resources using different roles. The common mistake is conflating them — granting resource access when impersonation is needed, or granting impersonation when resource access is needed.

The principle: **think of cross-project access as a two-link chain.** Link 1 connects the caller to the identity. Link 2 connects the identity to the resource. Each link requires its own permission.

For architectures with many cross-project dependencies, consider Shared VPC (for networking — Chapter ch02-03) and centralized service accounts (managed in a dedicated project, used across projects via impersonation). This reduces the number of cross-project IAM bindings and makes the permission model easier to audit.

## Quick Reference

| Task | Command |
|------|---------|
| Grant cross-project resource access | `gcloud projects add-iam-policy-binding TARGET_PROJECT --member="serviceAccount:SA@SOURCE_PROJECT.iam.gserviceaccount.com" --role=ROLE` |
| Grant impersonation | `gcloud iam service-accounts add-iam-policy-binding TARGET_SA --member="serviceAccount:SOURCE_SA" --role="roles/iam.serviceAccountTokenCreator"` |
| Grant actAs | `gcloud iam service-accounts add-iam-policy-binding TARGET_SA --member="serviceAccount:SOURCE_SA" --role="roles/iam.serviceAccountUser"` |
| Impersonate via gcloud | `gcloud COMMAND --impersonate-service-account=TARGET_SA` |
| Chained impersonation | `--impersonate-service-account=SA_B,SA_C` (comma-separated, left-to-right) |
| Max delegation chain | 4 (your identity + 3 delegates) |
| Required API | `iamcredentials.googleapis.com` (in target project) |
| Check SA IAM policy | `gcloud iam service-accounts get-iam-policy SA_EMAIL` |
| actAs permission | `iam.serviceAccounts.actAs` (in `roles/iam.serviceAccountUser`) |
| Impersonation permission | `iam.serviceAccounts.getAccessToken` (in `roles/iam.serviceAccountTokenCreator`) |
| Sign permission (signed URLs) | `iam.serviceAccounts.signBlob` (in `roles/iam.serviceAccountTokenCreator`) |
