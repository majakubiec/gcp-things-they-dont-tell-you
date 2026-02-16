# Resource Hierarchy: How a Deny Policy Three Folders Up Ruins Your Day

## The Symptom

You're trying to grant a contractor access to a specific Cloud Storage bucket. You add an IAM binding:

```bash
gcloud storage buckets add-iam-policy-binding gs://my-bucket \
  --member="user:contractor@external.com" \
  --role="roles/storage.objectViewer"
```

The command succeeds. The contractor tries to access the bucket:

```
AccessDeniedException: 403 contractor@external.com does not have
storage.objects.list access to the Google Cloud Storage bucket.
```

You verify the binding is there:

```bash
gcloud storage buckets get-iam-policy gs://my-bucket \
  --flatten="bindings[].members" \
  --filter="bindings.members:contractor@external.com"
```

It's there. `roles/storage.objectViewer`. On the bucket. The contractor still can't access it. You try granting `roles/storage.admin`. Still denied. You try `roles/owner` at the project level. Still denied.

Something above your project is overriding every permission you grant.

## What You Probably Tried

You escalated permissions progressively — from bucket-level viewer to project-level owner — hoping that more privilege would overcome whatever is blocking access. It didn't, because the block isn't about insufficient privilege. It's about an explicit **deny** that overrides all allow policies.

## What's Actually Happening

### The Resource Hierarchy

GCP organizes resources in a hierarchy:

```
Organization (example.com)
  └── Folder: Production
      └── Folder: Team-Alpha
          └── Project: my-project
              └── Bucket: my-bucket
```

IAM policies can be attached at every level of this hierarchy. Policies **inherit downward** — a role granted at the organization level applies to every folder, project, and resource underneath it.

The effective permissions on `my-bucket` are the union of:
1. IAM policies on `my-bucket` itself
2. IAM policies on `my-project`
3. IAM policies on the `Team-Alpha` folder
4. IAM policies on the `Production` folder
5. IAM policies on the organization

This inheritance is additive for **allow** policies. If you have `roles/storage.objectViewer` at the organization level, you can view objects in every bucket in every project. You can't remove an inherited allow by setting a policy at a lower level — you can only add more permissions.

### IAM Deny Policies: The Override

In 2022, Google introduced **IAM Deny Policies**. These are explicit deny rules that override allow policies at any level. Deny is evaluated before allow:

```
Request arrives
      │
      ▼
Check Deny Policies (at all levels of hierarchy)
      │
  Match found → DENIED (regardless of any allow policy)
      │
  No match ↓
      │
Check Allow Policies (at all levels of hierarchy)
      │
  Permission found → ALLOWED
      │
  No permission → DENIED (implicit deny)
```

Deny policies are powerful and dangerous. A deny policy at the organization level can block a permission for every project in the organization, and no amount of allow policies below it can override the deny.

In your scenario, someone at the organization or folder level created a deny policy like:

```yaml
# Deny external users from accessing storage
denyRule:
  deniedPrincipals:
    - principalSet://goog/public:all
  deniedPermissions:
    - storage.googleapis.com/objects.list
    - storage.googleapis.com/objects.get
  condition:
    expression: "!resource.matchTag('access', 'external-allowed')"
```

Or a simpler domain restriction:

```yaml
# Deny all users outside the organization
denyRule:
  deniedPrincipals:
    - principal://goog/subject/contractor@external.com
  deniedPermissions:
    - "*"
```

### Organization Policy vs Deny Policy

Don't confuse these two systems:

| Feature | Organization Policy | IAM Deny Policy |
|---------|-------------------|----------------|
| What it controls | What actions are possible (configuration constraints) | Who can perform actions (permission denial) |
| Example | "No external IPs on VMs" | "User X cannot delete storage objects" |
| Overrides allow? | Yes (blocks the action entirely) | Yes (overrides specific permission grants) |
| Granularity | Constraint-based (boolean or list) | Permission-based (specific IAM permissions) |
| Condition support | Tag-based (limited) | CEL expressions (rich) |
| Where set | Org, folder, project | Org, folder, project, resource (attachment point) |

Organization Policies (Chapter ch01-08) say "this action is forbidden here." IAM Deny Policies say "this identity is denied this permission here." Both override allow policies, but they're separate systems.

### How to Find Deny Policies

**List deny policies at a project:**

```bash
gcloud iam policies list \
  --attachment-point="cloudresourcemanager.googleapis.com/projects/my-project" \
  --kind=denypolicies \
  --format=json
```

**List deny policies at a folder:**

```bash
gcloud iam policies list \
  --attachment-point="cloudresourcemanager.googleapis.com/folders/FOLDER_ID" \
  --kind=denypolicies \
  --format=json
```

**List deny policies at the organization:**

```bash
gcloud iam policies list \
  --attachment-point="cloudresourcemanager.googleapis.com/organizations/ORG_ID" \
  --kind=denypolicies \
  --format=json
```

**Describe a specific deny policy:**

```bash
gcloud iam policies get POLICY_ID \
  --attachment-point="cloudresourcemanager.googleapis.com/projects/my-project" \
  --kind=denypolicies \
  --format=yaml
```

You need `roles/iam.denyReviewer` or `roles/iam.denyAdmin` to view deny policies. If you can't see them, ask your org admin.

### The Domain-Restricted Sharing Organization Policy

The most common invisible blocker for external access isn't a deny policy — it's the Organization Policy constraint `constraints/iam.allowedPolicyMemberDomains`. This restricts which domains can appear in IAM bindings:

```bash
gcloud org-policies describe constraints/iam.allowedPolicyMemberDomains \
  --project=my-project \
  --effective
```

If this returns a list like `["C0xxxxxxx"]` (a Cloud Identity customer ID), only users from that organization can be granted IAM roles. Your `contractor@external.com` binding was accepted by the API but is not effective because the org policy blocks it.

Wait — the binding was accepted? Yes. The IAM API doesn't validate against org policy constraints when setting bindings (in most cases). The binding is stored, but when the permission is evaluated at request time, the org policy blocks the access. This is one of the more confusing behaviors in GCP: **you can successfully create an IAM binding that has no effect.**

### Walking the Hierarchy for Debugging

To understand the effective permissions on a resource, you need to check every level:

```bash
# 1. Check resource-level policy
gcloud storage buckets get-iam-policy gs://my-bucket

# 2. Check project-level policy
gcloud projects get-iam-policy my-project

# 3. Get the project's parent
gcloud projects describe my-project --format="value(parent.type,parent.id)"
# folder 123456789

# 4. Check folder-level policy
gcloud resource-manager folders get-iam-policy 123456789

# 5. Walk up the folder tree
gcloud resource-manager folders describe 123456789 --format="value(parent)"
# folders/987654321 or organizations/111111111

# 6. Check org-level policy
gcloud organizations get-iam-policy 111111111

# 7. Check deny policies at each level (see commands above)

# 8. Check org policy constraints
gcloud org-policies describe constraints/iam.allowedPolicyMemberDomains \
  --project=my-project --effective
```

This is tedious. The **Policy Troubleshooter** automates most of it:

```bash
gcloud policy-troubleshoot iam \
  gs://my-bucket \
  --permission=storage.objects.list \
  --principal-email=contractor@external.com
```

This tool evaluates the permission through the full hierarchy — allow policies, deny policies, and org policies — and tells you exactly why access is granted or denied.

### Conditional IAM Bindings

IAM bindings can have conditions (CEL expressions):

```bash
gcloud storage buckets add-iam-policy-binding gs://my-bucket \
  --member="user:contractor@external.com" \
  --role="roles/storage.objectViewer" \
  --condition="expression=request.time < timestamp('2024-06-01T00:00:00Z'),title=temp-access,description=Temporary access until June 2024"
```

If the condition evaluates to false, the binding has no effect. This can look like a permissions problem when the binding exists but the condition isn't met (e.g., the access window has expired).

Check for conditions:

```bash
gcloud storage buckets get-iam-policy gs://my-bucket --format=json | \
  python3 -c "import sys,json; [print(b) for b in json.load(sys.stdin).get('bindings',[]) if b.get('condition')]"
```

## The Fix

### Diagnose with Policy Troubleshooter

```bash
gcloud policy-troubleshoot iam \
  RESOURCE_URI \
  --permission=PERMISSION \
  --principal-email=USER_EMAIL
```

This is the single most useful debugging command for IAM issues. It checks:
- Allow policies at all levels
- Deny policies at all levels
- Organization policy constraints
- Conditional bindings

### Check for Domain-Restricted Sharing

```bash
gcloud org-policies describe constraints/iam.allowedPolicyMemberDomains \
  --project=my-project --effective
```

If restricted, external users need to be granted access through:
- A Google Group that includes external members (if group-based access is allowed)
- A workforce identity pool (for external identity federation)
- Requesting an exception from the org admin

### Check for Deny Policies

```bash
# At each level of the hierarchy
for LEVEL in \
  "cloudresourcemanager.googleapis.com/projects/my-project" \
  "cloudresourcemanager.googleapis.com/folders/FOLDER_ID" \
  "cloudresourcemanager.googleapis.com/organizations/ORG_ID"; do
  
  echo "=== $LEVEL ==="
  gcloud iam policies list --attachment-point="$LEVEL" --kind=denypolicies 2>/dev/null
done
```

### Use Policy Analyzer for Bulk Analysis

For understanding who has access to what across an entire organization:

```bash
gcloud asset analyze-iam-policy \
  --organization=ORG_ID \
  --identity="user:contractor@external.com" \
  --full-resource-name="//storage.googleapis.com/projects/_/buckets/my-bucket"
```

## The Deeper Lesson

GCP's permission model is the intersection of three systems:

1. **Allow policies** (additive, inherited downward): grant permissions
2. **Deny policies** (override allows, inherited downward): explicitly revoke permissions
3. **Organization Policies** (constraint-based, inherited downward): restrict what's possible regardless of permissions

A "permission denied" error can originate from any of these three systems. The error message usually doesn't tell you which one. The debugging process is:

1. **Check allow policies** — does the identity have the permission? (Usually the first thing people check)
2. **Check deny policies** — is there an explicit deny? (Rarely checked because deny policies are new and less visible)
3. **Check org policies** — is the action restricted? (Chapter ch01-08)
4. **Check conditions** — is there a time or resource condition that's not met?
5. **Check domain restrictions** — is the identity's domain allowed?

The Policy Troubleshooter (`gcloud policy-troubleshoot iam`) checks all of these in one command. Make it your first step, not your last.

The organizational principle: **permission systems should be transparent.** If you're an org admin setting deny policies or domain restrictions, document them and provide a way for project-level admins to discover why access is being denied. A deny policy that's invisible to the people it affects is a support ticket generator.

## Quick Reference

| Task | Command |
|------|---------|
| Troubleshoot IAM permission | `gcloud policy-troubleshoot iam RESOURCE --permission=PERM --principal-email=EMAIL` |
| List deny policies on a project | `gcloud iam policies list --attachment-point="cloudresourcemanager.googleapis.com/projects/PROJECT" --kind=denypolicies` |
| List deny policies on an org | `gcloud iam policies list --attachment-point="cloudresourcemanager.googleapis.com/organizations/ORG_ID" --kind=denypolicies` |
| Check domain restriction | `gcloud org-policies describe constraints/iam.allowedPolicyMemberDomains --project=PROJECT --effective` |
| Get project's parent | `gcloud projects describe PROJECT --format="value(parent.type,parent.id)"` |
| Get folder's parent | `gcloud resource-manager folders describe FOLDER_ID --format="value(parent)"` |
| Analyze IAM across org | `gcloud asset analyze-iam-policy --organization=ORG_ID --identity=IDENTITY` |
| Required role to view deny policies | `roles/iam.denyReviewer` |
| Deny evaluation order | Deny is checked BEFORE allow |
| Conditional binding check | Look for `condition` in IAM policy bindings |
