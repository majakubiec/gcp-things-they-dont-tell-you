# Custom Roles and the Permissions That Silently Disappear

## The Symptom

You created a custom IAM role six months ago with carefully selected permissions — just enough for your application's service account to do its job, no more. Least privilege, textbook security.

Then one day, the application starts failing:

```
google.api_core.exceptions.Forbidden: 403 Permission 'storage.managedFolders.list'
denied on resource (or it may not exist).
```

You check the custom role:

```bash
gcloud iam roles describe my_custom_role --project=my-project
```

The permission `storage.managedFolders.list` isn't in the role. But you never removed it — it was never there. It's a **new permission** that didn't exist when you created the role. Google added it to the `roles/storage.objectViewer` predefined role, and your client library started requiring it. Your custom role doesn't have it because custom roles are frozen snapshots — they don't track predefined role updates.

Or the inverse: you check the role and see a warning:

```
includedPermissions:
- compute.instances.get
- compute.instances.list
- compute.instances.start    ← DEPRECATED
- compute.disks.get
```

A permission was deprecated or renamed. Your custom role still references the old name. It might still work (GCP sometimes aliases old permissions), or it might silently stop granting the intended access.

## What You Probably Tried

You compared your custom role against the predefined role it was based on and noticed they've diverged. You considered switching back to the predefined role, but that grants 15 permissions you don't want. So you need to update the custom role manually — and now you're maintaining a role definition that drifts from Google's updates.

## What's Actually Happening

### Predefined Roles Evolve, Custom Roles Don't

GCP has thousands of predefined roles (like `roles/storage.objectViewer`, `roles/compute.instanceAdmin`). Google updates these regularly:

- **New permissions added**: when a service launches a new feature, the relevant permissions are added to predefined roles. `roles/storage.objectViewer` might gain `storage.managedFolders.list` when managed folders launch.
- **Permissions deprecated**: old permissions are replaced by new ones. The old names may become aliases or stop working entirely.
- **Permissions renamed**: the permission string changes (rare but happens).

Custom roles are **static**. They contain exactly the permissions you specified when you created (or last updated) them. They don't track changes to predefined roles. If you based your custom role on `roles/storage.objectViewer` in January 2023, it has the permissions that role had at that time — not the permissions it has today.

### The Drift Over Time

```
January 2023: roles/storage.objectViewer has 5 permissions
  → You create custom_viewer with those 5 permissions

June 2023: Google adds storage.managedFolders.list to roles/storage.objectViewer
  → roles/storage.objectViewer now has 6 permissions
  → Your custom_viewer still has 5 permissions

October 2023: Your app starts using managed folders, client library requires the new permission
  → App fails with 403 on storage.managedFolders.list
  → You didn't change anything. Google added a permission and your role didn't follow.
```

### Permission Lifecycle States

Permissions in GCP have lifecycle stages:

| Stage | Meaning | In Custom Roles |
|-------|---------|----------------|
| **SUPPORTED** | Active, GA permission | Works normally |
| **TESTING** | Beta/alpha, may change | Can be added but may not work consistently |
| **DEPRECATED** | Being phased out | May still work but could stop |
| **DISABLED** | No longer functional | Silently does nothing in your role |

Check a permission's stage:

```bash
gcloud iam permissions query-testable-permissions \
  --full-resource-name="//cloudresourcemanager.googleapis.com/projects/my-project" \
  --filter="name=storage.managedFolders.list"
```

### Custom Roles at Organization vs Project Level

Custom roles can be created at two levels:

```bash
# Project-level custom role
gcloud iam roles create my_role --project=my-project \
  --permissions=storage.objects.get,storage.objects.list

# Organization-level custom role
gcloud iam roles create my_role --organization=ORG_ID \
  --permissions=storage.objects.get,storage.objects.list
```

Organization-level roles can be used in any project in the organization. Project-level roles can only be used in that project. Organization-level roles are better for standardization but require org-level IAM admin access to manage.

### The 3,000 Custom Role Limit

Each project can have at most **300 custom roles**. Each organization can have at most **300 custom roles**. These limits include disabled (soft-deleted) roles, which aren't permanently deleted for 7 days.

If you're dynamically creating custom roles (e.g., one per team or per service), you can hit this limit. Check usage:

```bash
gcloud iam roles list --project=my-project --format="value(name)" | wc -l
```

### The Permissions Discovery Problem

When creating a custom role, you need to know exactly which permissions your application needs. This is harder than it sounds:

1. **Documentation gaps**: not every permission is documented for every API method
2. **Transitive permissions**: some operations require multiple permissions (e.g., creating a VM requires `compute.instances.create` AND `compute.disks.create` AND `compute.subnetworks.use`)
3. **Implicit permissions**: some permissions are checked internally by the service but not documented as requirements
4. **Library updates**: when you update a client library, it might call new API methods that require new permissions

### Finding the Required Permissions

**Method 1: Audit Logs**

Enable Data Access audit logs, perform the operation with a broad role, and check which permissions were used:

```bash
gcloud logging read \
  'protoPayload.authorizationInfo.permission!="" AND
   protoPayload.authenticationInfo.principalEmail="my-sa@my-project.iam.gserviceaccount.com"' \
  --project=my-project \
  --format="value(protoPayload.authorizationInfo.permission)" \
  --freshness=1h | sort -u
```

**Method 2: IAM Policy Simulator**

```bash
gcloud iam simulator replay-recent-access \
  --project=my-project \
  --policy-file=proposed-policy.json
```

This replays recent access patterns against a proposed policy and shows what would be allowed or denied.

**Method 3: Permission Reference Docs**

Each service's API reference lists required permissions per method. For example, the [Cloud Storage JSON API reference](https://cloud.google.com/storage/docs/json_api/v1/) lists permissions for each endpoint.

**Method 4: Trial and Error**

Grant a predefined role, use the application, then create a custom role with only the permissions that were actually used (from audit logs). This is the most reliable but most time-consuming approach.

## The Fix

### Option 1: Use Predefined Roles and Accept the Extra Permissions

For most workloads, predefined roles are the right choice. They're maintained by Google, track new permissions, and are well-tested. The "extra" permissions in a predefined role are usually related to the role's purpose and pose minimal risk.

The security benefit of custom roles (fewer permissions) must be weighed against the operational cost (maintenance burden, drift from predefined roles, debugging mysterious 403s when new permissions are needed).

### Option 2: Maintain Custom Roles with Automated Drift Detection

If you need custom roles, automate the maintenance:

```bash
#!/bin/bash
# Compare custom role against the predefined role it's based on

CUSTOM_ROLE="projects/my-project/roles/custom_viewer"
PREDEFINED_ROLE="roles/storage.objectViewer"

# Get permissions from both
CUSTOM_PERMS=$(gcloud iam roles describe $CUSTOM_ROLE --format="value(includedPermissions)" | tr ';' '\n' | sort)
PREDEFINED_PERMS=$(gcloud iam roles describe $PREDEFINED_ROLE --format="value(includedPermissions)" | tr ';' '\n' | sort)

# Find permissions in predefined but not in custom (potential drift)
echo "=== Permissions in predefined but not in custom ==="
comm -23 <(echo "$PREDEFINED_PERMS") <(echo "$CUSTOM_PERMS")

echo "=== Permissions in custom but not in predefined ==="
comm -13 <(echo "$PREDEFINED_PERMS") <(echo "$CUSTOM_PERMS")
```

Run this periodically (weekly, or as part of CI) and alert on drift.

### Option 3: Use IAM Recommender

GCP's IAM Recommender analyzes actual permission usage and suggests tighter roles:

```bash
gcloud recommender recommendations list \
  --project=my-project \
  --location=global \
  --recommender=google.iam.policy.Recommender \
  --format="table(content.operationGroups[0].operations[0].pathFilters)"
```

The recommender suggests replacing overly broad roles with tighter ones (including custom roles) based on actual usage over the last 90 days.

### Updating a Custom Role

```bash
# Add a missing permission
gcloud iam roles update my_custom_role --project=my-project \
  --add-permissions=storage.managedFolders.list

# Replace all permissions
gcloud iam roles update my_custom_role --project=my-project \
  --permissions=storage.objects.get,storage.objects.list,storage.managedFolders.list
```

### In Terraform

```hcl
resource "google_project_iam_custom_role" "custom_viewer" {
  role_id     = "customViewer"
  title       = "Custom Storage Viewer"
  description = "Based on roles/storage.objectViewer as of 2024-01"
  permissions = [
    "storage.objects.get",
    "storage.objects.list",
    "storage.managedFolders.get",
    "storage.managedFolders.list",
  ]
}
```

When permissions need updating, modify the list and apply. Terraform tracks the change in version control.

## The Deeper Lesson

Custom roles trade automatic maintenance for precise control. This trade-off is rarely worth it for most organizations. The scenarios where custom roles provide meaningful security benefit are narrow:

1. **Extremely sensitive environments** where every unnecessary permission represents risk (financial services, healthcare)
2. **Multi-tenant platforms** where different tenants need different permission sets
3. **Compliance requirements** that mandate documented, minimal permissions

For everyone else, predefined roles with IAM Recommender suggestions provide a better balance of security and maintainability.

The principle: **IAM is not a "set and forget" system.** Permissions, roles, and service requirements change over time. Any IAM strategy — custom roles or predefined — needs periodic review. Custom roles just make this review mandatory and failure-prone, while predefined roles handle it automatically at the cost of slightly broader access.

## Quick Reference

| Task | Command |
|------|---------|
| Create custom role (project) | `gcloud iam roles create ROLE --project=PROJECT --permissions=PERM1,PERM2` |
| Create custom role (org) | `gcloud iam roles create ROLE --organization=ORG_ID --permissions=PERM1,PERM2` |
| Update custom role | `gcloud iam roles update ROLE --project=PROJECT --add-permissions=PERM` |
| Describe custom role | `gcloud iam roles describe ROLE --project=PROJECT` |
| Describe predefined role | `gcloud iam roles describe roles/PREDEFINED_ROLE` |
| List custom roles | `gcloud iam roles list --project=PROJECT` |
| Delete (disable) custom role | `gcloud iam roles delete ROLE --project=PROJECT` |
| Undelete custom role (within 7 days) | `gcloud iam roles undelete ROLE --project=PROJECT` |
| Check permission stage | `gcloud iam permissions query-testable-permissions --full-resource-name=RESOURCE` |
| IAM Recommender | `gcloud recommender recommendations list --project=PROJECT --location=global --recommender=google.iam.policy.Recommender` |
| Max custom roles per project | 300 |
| Max custom roles per org | 300 |
| Role undelete window | 7 days |
