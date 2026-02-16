# The Difference Between roles/owner and Actually Having All Permissions

## The Symptom

You have `roles/owner` on a project. You are, in theory, the most privileged identity possible at the project level. Then you try to do something and get denied:

```bash
gcloud org-policies set-policy policy.yaml --project=my-project
```

```
ERROR: (gcloud.org-policies.set-policy) PERMISSION_DENIED: The caller does not have permission
```

Or:

```bash
gcloud iam service-accounts keys create key.json \
  --iam-account=protected-sa@my-project.iam.gserviceaccount.com
```

```
ERROR: (gcloud.iam.service-accounts.keys.create) PERMISSION_DENIED: Permission
iam.serviceAccountKeys.create denied on resource (or it may not exist).
```

You have `roles/owner`. You should be able to do everything. But you can't.

## What You Probably Tried

You double-checked your role:

```bash
gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members:you@example.com AND bindings.role:roles/owner"
```

It's there. `roles/owner`. The most powerful predefined role. Yet certain operations are denied.

## What's Actually Happening

### roles/owner Is Not God Mode

`roles/owner` is the broadest **predefined** project-level role, but it doesn't include every permission in GCP. Several categories of permissions are excluded:

### 1. Organization-Level Permissions

`roles/owner` at the project level doesn't grant organization-level permissions:

| Action | Required Role | roles/owner Includes? |
|--------|--------------|----------------------|
| Set organization policies | `roles/orgpolicy.policyAdmin` | No |
| Manage folders | `roles/resourcemanager.folderAdmin` | No |
| Manage organization IAM | `roles/resourcemanager.organizationAdmin` | No |
| View organization audit logs | `roles/logging.viewer` at org level | No |
| Manage billing accounts | `roles/billing.admin` | No |
| Create projects in the org | `roles/resourcemanager.projectCreator` at org/folder | No |

`roles/owner` is scoped to the project. It says nothing about the organization, folders, or billing accounts that contain the project.

### 2. IAM Deny Policies Override Owner

As covered in Chapter ch05-01, IAM deny policies override all allow policies, including `roles/owner`. If a deny policy at the organization level denies a permission, `roles/owner` doesn't help:

```
Deny policy: deny iam.serviceAccountKeys.create for all principals
roles/owner: includes iam.serviceAccountKeys.create

Result: DENIED (deny overrides allow)
```

This is by design. Deny policies exist specifically to enforce guardrails that even project owners can't bypass.

### 3. Organization Policies Override Owner

Organization Policy constraints (Chapter ch01-08) restrict what's possible regardless of IAM:

```bash
# Org policy says: no external IPs
gcloud compute instances create my-vm --zone=us-central1-a
# ERROR: constraint violated — even though you're owner
```

`roles/owner` grants you the *permission* to create VMs. The organization policy says creating VMs with external IPs is *not allowed*. Different systems, different decisions.

### 4. Permissions Not in Any Predefined Role

Some permissions are not included in any predefined role and must be granted explicitly or through custom roles. These are rare but they exist, particularly for new or beta features.

### 5. The Service Account Permission Model

`roles/owner` includes `iam.serviceAccounts.actAs`, which lets you deploy resources as any service account in the project. But it does NOT include:

- `iam.serviceAccounts.getAccessToken` on service accounts you don't own
- `iam.serviceAccounts.signBlob` on service accounts (needed for signed URLs without a key — Chapter ch04-03)
- `iam.serviceAccounts.implicitDelegation`

These permissions are on the **service account resource**, not the project. Having `roles/owner` on the project doesn't automatically grant you every permission on every service account in the project. Service accounts have their own IAM policy, and `roles/owner` at the project level doesn't cascade to resource-level policies in the same way for all permission checks.

Actually, let me be more precise: `roles/owner` at the project level **does** include `iam.serviceAccounts.getAccessToken`, `iam.serviceAccounts.signBlob`, and other service account permissions — as project-level bindings. These are inherited by all service accounts in the project. So in most cases, `roles/owner` does give you full control over service accounts. The exception is when a **deny policy** or a **VPC Service Controls perimeter** blocks the specific permission.

The case where this breaks down is cross-project service accounts. If you have `roles/owner` on `project-a` and want to impersonate a service account in `project-b`, your `roles/owner` on `project-a` is irrelevant. You need `roles/iam.serviceAccountTokenCreator` on the service account in `project-b`.

### 6. Cross-Project Permissions

`roles/owner` on one project grants zero permissions on other projects. This is obvious but worth stating because many GCP operations are cross-project:

- Accessing a Cloud Storage bucket in another project
- Querying a BigQuery dataset in another project
- Using a Shared VPC from a host project
- Pulling container images from another project's registry

Each cross-project operation requires permissions on the target project, regardless of your role on the source project.

### 7. Billing Permissions

`roles/owner` on a project doesn't include billing permissions. To manage the billing account linked to the project:

```bash
gcloud billing accounts list  # Might return empty if you don't have billing access
```

You need `roles/billing.admin` or `roles/billing.projectManager` at the billing account level. Project ownership and billing management are separate permission domains.

### What roles/owner Actually Includes

`roles/owner` includes approximately 5,000+ permissions across all GCP services. It covers:

- All `*.get`, `*.list`, `*.create`, `*.update`, `*.delete` permissions for most services
- `resourcemanager.projects.setIamPolicy` (can grant others access)
- `resourcemanager.projects.delete` (can delete the project)
- `iam.serviceAccounts.*` (full control of service accounts in the project)
- `iam.roles.*` (create/manage custom roles)

It's intentionally very broad. But "very broad" is not "everything."

### The Practical Impact

Most engineers encounter the `roles/owner` limitation in these scenarios:

1. **Trying to override an org policy** — you need org-level admin, not project-level owner
2. **Trying to manage billing** — you need billing-level roles
3. **Trying to access cross-project resources** — you need permissions on the other project
4. **Being blocked by a deny policy** — no project-level role can override a deny
5. **Trying to manage folders or the org** — you need org/folder-level roles

## The Fix

### Know Your Actual Permissions

```bash
# List what you CAN do (effective permissions on a resource)
gcloud asset analyze-iam-policy \
  --project=my-project \
  --identity="user:you@example.com" \
  --full-resource-name="//cloudresourcemanager.googleapis.com/projects/my-project" \
  --format=json
```

### Use Policy Troubleshooter for Specific Denials

```bash
gcloud policy-troubleshoot iam \
  //cloudresourcemanager.googleapis.com/projects/my-project \
  --permission=orgpolicy.policies.update \
  --principal-email=you@example.com
```

This tells you exactly why a specific permission is denied — missing allow, explicit deny, org policy, etc.

### Request the Right Roles for the Right Scope

| Need | Role | Scope |
|------|------|-------|
| Manage org policies | `roles/orgpolicy.policyAdmin` | Organization or folder |
| Manage billing | `roles/billing.admin` | Billing account |
| Access cross-project resources | Appropriate role | Target project |
| Override deny policies | Remove the deny policy | Organization or folder |
| Manage folders | `roles/resourcemanager.folderAdmin` | Folder or organization |

### For Security Teams: Document What Owner Can't Do

Maintain an internal document listing the controls that override `roles/owner`:

1. Organization Policies (which constraints are enforced)
2. IAM Deny Policies (which permissions are denied for whom)
3. VPC Service Controls (which projects are in perimeters)
4. Billing account access (separate from project access)
5. Cross-project dependencies (which other projects are involved)

This prevents the "but I'm the owner!" conversation and sets expectations correctly.

## The Deeper Lesson

`roles/owner` creates a false sense of omnipotence. In a well-governed GCP organization, project owners operate within guardrails set by organization admins, security teams, and billing administrators. These guardrails are enforced through mechanisms that explicitly override project-level permissions.

This is intentional. Google designed GCP's hierarchy so that higher-level administrators can enforce controls that lower-level administrators (including project owners) cannot bypass. The alternatives — having project owners who can override org-wide security policies, or having a single global admin who manages everything — are both worse from a governance perspective.

The principle: **roles/owner means you own the project's resources, not the project's constraints.** You can create, modify, and delete anything within the project. But you can't change the rules that the organization imposes on the project. That's a different scope of authority.

This maps to the broader GCP philosophy: **permissions are always scoped, and higher scopes constrain lower scopes.** Organization constrains folders, folders constrain projects, projects constrain resources. Each level can add restrictions but can't remove restrictions imposed by its parent.

## Quick Reference

| Task | Command |
|------|---------|
| Check your roles on a project | `gcloud projects get-iam-policy PROJECT --flatten="bindings[].members" --filter="bindings.members:YOUR_EMAIL"` |
| Troubleshoot specific permission | `gcloud policy-troubleshoot iam RESOURCE --permission=PERM --principal-email=EMAIL` |
| List permissions in roles/owner | `gcloud iam roles describe roles/owner --format="value(includedPermissions)"` |
| Check org policies on project | `gcloud org-policies list --project=PROJECT` |
| Check deny policies on project | `gcloud iam policies list --attachment-point="cloudresourcemanager.googleapis.com/projects/PROJECT" --kind=denypolicies` |
| Check billing access | `gcloud billing accounts list` |
| roles/owner includes org permissions? | No |
| roles/owner overrides deny policies? | No |
| roles/owner overrides org policies? | No |
| roles/owner grants billing access? | No |
| roles/owner grants cross-project access? | No |
