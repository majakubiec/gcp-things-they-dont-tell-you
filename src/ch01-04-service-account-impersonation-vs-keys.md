# Service Account Impersonation vs Service Account Keys (and Why Keys Are Almost Always Wrong)

## The Symptom

Your CI/CD pipeline needs to deploy to GCP. Your colleague says "just create a service account key" and emails you a JSON file. You put it in a GitHub secret, set `GOOGLE_APPLICATION_CREDENTIALS`, and the pipeline works. Deployment solved.

Six months later, your security team runs an audit and finds:

```bash
gcloud iam service-accounts keys list --iam-account=deploy-sa@my-project.iam.gserviceaccount.com
```

```
KEY_ID                                    CREATED_AT            EXPIRES_AT
a]8b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b  2024-01-15T10:30:00Z  2025-01-14T10:30:00Z
b]1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c  2023-08-20T14:15:00Z  2024-08-19T14:15:00Z  (EXPIRED)
c]2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d  2023-03-01T09:00:00Z  2024-02-29T09:00:00Z  (EXPIRED)
```

Three keys. Two expired. Nobody knows where the active one is stored (it's in four places: the GitHub secret, a Jenkins credential, someone's laptop, and a Slack message from January). Nobody knows who created the expired ones or whether they were ever revoked. The key file contains a private key that grants permanent access to your project without any MFA, session limits, or audit trail of who actually used it.

This is the service account key lifecycle in most organizations. And there's a better way that most teams don't adopt because the docs bury it under the simpler "just download a key" flow.

## What You Probably Tried

The default path in nearly every tutorial:

1. Create a service account in the Console
2. Click "Keys" → "Add Key" → "Create new key" → JSON
3. Download the JSON file
4. Set `GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json`
5. Code works. Ship it.

This workflow is frictionless by design. Google makes it easy to create keys because the alternative requires understanding impersonation, token exchange, and workload identity federation — concepts that take longer to explain than "download this JSON file."

The problem isn't that keys don't work. They work fine. The problem is what they are: **a static, long-lived credential that grants the full power of the service account to anyone who possesses the file, with no expiration enforcement, no MFA, and no session limits.**

## What's Actually Happening

### What a Service Account Key Actually Is

When you download a service account key JSON file, you get something like this:

```json
{
  "type": "service_account",
  "project_id": "my-project",
  "private_key_id": "a8b3c4d5e6f...",
  "private_key": "-----BEGIN RSA PRIVATE KEY-----\nMIIEpAIBAAKCAQEA...\n-----END RSA PRIVATE KEY-----\n",
  "client_email": "deploy-sa@my-project.iam.gserviceaccount.com",
  "client_id": "123456789",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/deploy-sa%40my-project.iam.gserviceaccount.com"
}
```

That `private_key` field is an RSA private key. Anyone who has it can:

1. Sign a JWT asserting the identity of `deploy-sa@my-project.iam.gserviceaccount.com`
2. Exchange that JWT for an access token at `https://oauth2.googleapis.com/token`
3. Use that access token to call any GCP API that the service account has IAM permissions for

No password. No MFA. No IP restriction (unless you've set up VPC Service Controls or Organization Policy constraints). The key is the credential. If it leaks, you have a breach.

### The Security Properties of Keys

| Property | Service Account Key | Human User (gcloud auth login) |
|----------|--------------------|---------------------------------|
| Credential lifetime | Until manually deleted or key expires (default: no expiration, max configurable: 365 days) | Refresh token with session controls |
| MFA | None | Supported via Cloud Identity |
| Session limits | None | Configurable session duration |
| Audit trail | Logs show the service account, not the human who used the key | Logs show the human identity |
| Revocation | Must delete the key; existing tokens live for up to 1 hour after | Revoke session; faster propagation |
| Rotation | Manual; must update every system using the key | Automatic (refresh tokens) |
| Leakage blast radius | Full SA permissions until key is deleted | Session only; MFA limits replay |

The key point: **when a service account key is used, the audit log shows the service account, not the human.** If three engineers share a key file, you can't tell which one made a particular API call. This makes incident response significantly harder.

### The Alternative: Service Account Impersonation

Impersonation lets an identity (your user account, another service account, or an external identity) temporarily act as a service account **without possessing a key**. The mechanism is:

1. Your identity authenticates normally (via `gcloud auth login`, metadata server, Workload Identity Federation, etc.)
2. You request a short-lived token *for* the target service account
3. Google's IAM checks whether your identity has the `iam.serviceAccounts.getAccessToken` permission on the target service account (typically granted via `roles/iam.serviceAccountTokenCreator`)
4. If authorized, Google issues a short-lived access token (1 hour max) for the target service account
5. You use that token to make API calls as the service account

No key file. No long-lived credential. The access token expires automatically. The audit log records both your original identity and the impersonated service account.

### Impersonation in Practice

#### From gcloud

```bash
# One-off command
gcloud storage ls gs://my-bucket \
  --impersonate-service-account=deploy-sa@my-project.iam.gserviceaccount.com

# Set globally for all gcloud commands
gcloud config set auth/impersonate_service_account deploy-sa@my-project.iam.gserviceaccount.com

# Unset when done
gcloud config unset auth/impersonate_service_account
```

#### From Code (Python)

```python
from google.auth import impersonated_credentials
import google.auth

# Get your own credentials (user account, VM service account, etc.)
source_credentials, project = google.auth.default()

# Create impersonated credentials
target_credentials = impersonated_credentials.Credentials(
    source_credentials=source_credentials,
    target_principal="deploy-sa@my-project.iam.gserviceaccount.com",
    target_scopes=["https://www.googleapis.com/auth/cloud-platform"],
    lifetime=3600,  # seconds, max 3600
)

# Use them with any client library
from google.cloud import storage
client = storage.Client(credentials=target_credentials)
```

#### The IAM Setup

The calling identity needs `roles/iam.serviceAccountTokenCreator` on the target service account:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  deploy-sa@my-project.iam.gserviceaccount.com \
  --member="user:you@example.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

Or for a service account impersonating another service account (chained impersonation):

```bash
gcloud iam service-accounts add-iam-policy-binding \
  deploy-sa@my-project.iam.gserviceaccount.com \
  --member="serviceAccount:ci-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountTokenCreator"
```

### Chained Impersonation

Impersonation can be chained: identity A impersonates service account B, which impersonates service account C. This is useful for crossing project boundaries with least-privilege:

```bash
gcloud storage ls gs://other-project-bucket \
  --impersonate-service-account=sa-b@project-1.iam.gserviceaccount.com,sa-c@project-2.iam.gserviceaccount.com
```

The chain is evaluated left to right: your identity → sa-b → sa-c. Each link requires `roles/iam.serviceAccountTokenCreator`. The `--impersonate-service-account` flag accepts a comma-separated list for this purpose.

Be aware: chained impersonation is limited to a **maximum chain length of 4** (your identity plus 3 delegates). Also, each hop adds latency for the token exchange.

### Workload Identity Federation: The External Equivalent

For workloads running outside GCP (GitHub Actions, GitLab CI, AWS, Azure), **Workload Identity Federation** eliminates keys entirely by letting external identity providers (OIDC or SAML) exchange their tokens for short-lived GCP credentials:

```bash
# GitHub Actions example (in workflow YAML)
- uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: 'projects/123/locations/global/workloadIdentityPools/my-pool/providers/my-provider'
    service_account: 'deploy-sa@my-project.iam.gserviceaccount.com'
```

No key file in your CI secrets. GitHub's OIDC token is exchanged for a short-lived GCP access token. The setup is more complex than downloading a key, but you do it once and never manage key rotation again.

### When Keys Are Actually Justified

Keys aren't always wrong. There are narrow scenarios where they're the pragmatic choice:

1. **On-premises servers with no identity provider** that supports Workload Identity Federation. If you have a bare metal server with no OIDC or SAML provider, a key may be your only option.
2. **Third-party SaaS integrations** that require a key file and don't support any other authentication method.
3. **Legacy systems** where refactoring to impersonation or WIF would cost more than the security risk justifies. (Be honest about this calculus — it's a business decision, not a technical one.)

If you must use a key:
- Set a short expiration with the `--key-expiry` flag or organization policy `constraints/iam.serviceAccountKeyExpiryHours`
- Rotate regularly
- Store in a secrets manager (Secret Manager, Vault), never in source control
- Monitor with `serviceAccountKeyCreated` audit log events
- Consider the org policy `constraints/iam.disableServiceAccountKeyCreation` to prevent new keys while migrating to impersonation

## The Fix

### Migrating a CI/CD Pipeline from Keys to Impersonation

**Step 1: Set up Workload Identity Federation** (for external CI) or ensure the CI runner has its own identity (for GCP-hosted CI like Cloud Build):

For GitHub Actions with Workload Identity Federation:

```bash
# Create a workload identity pool
gcloud iam workload-identity-pools create github-pool \
  --location=global \
  --display-name="GitHub Actions Pool"

# Create an OIDC provider
gcloud iam workload-identity-pools providers create-oidc github-provider \
  --location=global \
  --workload-identity-pool=github-pool \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository"

# Allow the GitHub repo to impersonate the service account
gcloud iam service-accounts add-iam-policy-binding \
  deploy-sa@my-project.iam.gserviceaccount.com \
  --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github-pool/attribute.repository/MY_ORG/MY_REPO" \
  --role="roles/iam.workloadIdentityUser"
```

**Step 2: Update the CI workflow** to use federation instead of the key:

```yaml
# Before (key-based)
- uses: google-github-actions/auth@v2
  with:
    credentials_json: ${{ secrets.GCP_SA_KEY }}

# After (federation-based)
- uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: 'projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/github-pool/providers/github-provider'
    service_account: 'deploy-sa@my-project.iam.gserviceaccount.com'
```

**Step 3: Delete the old key** once the pipeline is verified:

```bash
gcloud iam service-accounts keys delete KEY_ID \
  --iam-account=deploy-sa@my-project.iam.gserviceaccount.com
```

**Step 4: Remove the key from all secret stores** (GitHub secrets, Vault, wherever it was stored).

### For Local Development

Stop downloading keys for local development. Use impersonation instead:

```bash
# Authenticate as yourself
gcloud auth login
gcloud auth application-default login

# Then impersonate when needed
gcloud config set auth/impersonate_service_account deploy-sa@my-project.iam.gserviceaccount.com
```

Your `gcloud` commands and ADC-based applications will impersonate the service account using your user identity. The audit log shows your name, not just the service account.

## The Deeper Lesson

Service account keys are the password anti-pattern applied to cloud infrastructure. They're static, shared, hard to rotate, and provide no accountability. Every key in your project is a potential credential leak waiting to happen, and the blast radius is the full set of IAM permissions granted to that service account.

Impersonation and Workload Identity Federation represent a fundamental shift: **credentials should be ephemeral, automatically rotated, and traceable to a real identity.** The token you get from impersonation lives for at most one hour. The Workload Identity Federation token is tied to a specific CI run. Neither requires you to manage a secret.

The barrier to adoption isn't technical complexity — it's inertia. Keys work, they're easy, and every tutorial starts with them. But the operational cost of key management (rotation, secure storage, audit, revocation, incident response) always exceeds the one-time setup cost of impersonation or federation. Always.

This same principle applies to GKE Workload Identity (Chapter ch08-02), where the question is whether pods should inherit the node's service account (the equivalent of sharing a key) or have their own identity via Workload Identity (the equivalent of impersonation). The answer is the same: prefer ephemeral, scoped credentials over shared, long-lived ones.

## Quick Reference

| Task | Command |
|------|---------|
| Impersonate via gcloud (one-off) | `gcloud COMMAND --impersonate-service-account=SA_EMAIL` |
| Set impersonation globally | `gcloud config set auth/impersonate_service_account SA_EMAIL` |
| Unset impersonation | `gcloud config unset auth/impersonate_service_account` |
| Grant impersonation permission | `gcloud iam service-accounts add-iam-policy-binding SA_EMAIL --member="MEMBER" --role="roles/iam.serviceAccountTokenCreator"` |
| List existing keys | `gcloud iam service-accounts keys list --iam-account=SA_EMAIL` |
| Delete a key | `gcloud iam service-accounts keys delete KEY_ID --iam-account=SA_EMAIL` |
| Org policy: disable key creation | `constraints/iam.disableServiceAccountKeyCreation` |
| Org policy: key expiry | `constraints/iam.serviceAccountKeyExpiryHours` |
| Create WIF pool | `gcloud iam workload-identity-pools create POOL --location=global` |
| Generate short-lived token | `gcloud auth print-access-token --impersonate-service-account=SA_EMAIL` |
