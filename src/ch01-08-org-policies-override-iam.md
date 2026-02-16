# Organization Policies That Silently Override Your IAM

## The Symptom

You're trying to create a Cloud Storage bucket with uniform bucket-level access disabled (you need fine-grained ACLs for a legacy integration). Your service account has `roles/storage.admin`. You run:

```bash
gcloud storage buckets create gs://my-legacy-bucket \
  --project=my-project \
  --location=us-central1 \
  --uniform-bucket-level-access
```

Wait, no — you want fine-grained access, so you omit the flag. The bucket gets created, and then you try to set an ACL:

```bash
gcloud storage objects update gs://my-legacy-bucket/file.txt \
  --add-acl-grant=entity=user-partner@example.com,role=READER
```

```
ERROR: (gcloud.storage.objects.update) HTTPError 412:
orgpolicy/constraints/storage.uniformBucketLevelAccess violated.
Bucket 'my-legacy-bucket' must have uniform bucket-level access enabled.
```

A 412? You didn't set this constraint. You have `roles/storage.admin`. You might even have `roles/owner`. Doesn't matter. Something above your project is saying no, and it's not IAM.

Or maybe you're trying to create a VM with an external IP:

```bash
gcloud compute instances create my-vm \
  --project=my-project \
  --zone=us-central1-a \
  --machine-type=e2-micro
```

```
ERROR: (gcloud.compute.instances.create) Could not fetch resource:
 - Constraint constraints/compute.vmExternalIpAccess violated for project my-project.
   External IP addresses are not allowed on VMs in this project.
```

Your IAM is fine. The API is enabled. The quota is available. But an **Organization Policy** constraint — set at the organization, folder, or project level by someone with org-level admin — is blocking the operation entirely.

## What You Probably Tried

You checked IAM. Everything looks good. You tried with a more privileged account. Same error. You tried with `roles/owner`. Same error. You started to wonder if the API is broken.

The key detail you missed: the error message mentions "constraint" or "orgpolicy." This isn't an IAM error. It's an Organization Policy violation. IAM determines *who can do what*. Organization Policies determine *what can be done at all*, regardless of who's asking.

## What's Actually Happening

### Organization Policies vs IAM: Two Orthogonal Systems

IAM answers: "Does this identity have permission to perform this action on this resource?"

Organization Policies answer: "Is this action allowed in this part of the resource hierarchy, period?"

They're independent axes. An action needs to pass **both** checks:

```
Request arrives
      │
      ▼
Is this action allowed by Organization Policy?
      │
  No ─┤── Error: Constraint violated (regardless of IAM)
      │
  Yes ▼
Does IAM grant this identity the permission?
      │
  No ─┤── Error: Permission denied
      │
  Yes ▼
Request proceeds
```

Organization Policies are a hard override. If a constraint says "no external IPs on VMs," then no amount of IAM will grant you external IPs. Not `roles/owner`. Not `roles/compute.admin`. Not even the super admin of the organization. The constraint must be changed or an exception must be created.

### How Organization Policies Work

Organization Policies are set on **nodes in the resource hierarchy**: organization, folders, or projects. They inherit downward by default.

```
Organization (org-level policies)
  └── Folder: Engineering (folder-level policies)
      └── Folder: Team-A
          └── Project: my-project (project-level policies)
```

A policy set at the organization level applies to every folder and project underneath it. A folder-level policy applies to all projects in that folder and its sub-folders. Policies can be overridden at lower levels, but only if the higher-level policy allows it (the `inheritFromParent` and `reset` mechanisms).

### Common Constraints That Block Your Day

Here are the Organization Policy constraints you're most likely to hit:

**Compute:**

| Constraint | What It Does | Error Clue |
|-----------|--------------|------------|
| `constraints/compute.vmExternalIpAccess` | Restricts which VMs can have external IPs | "External IP addresses are not allowed" |
| `constraints/compute.requireShieldedVm` | Requires Shielded VM features | "Shielded VM configuration required" |
| `constraints/compute.trustedImageProjects` | Limits which projects you can use for boot images | "Image from untrusted project" |
| `constraints/compute.restrictVpcPeering` | Limits which networks can peer | "VPC peering not allowed" |
| `constraints/compute.vmCanIpForward` | Restricts IP forwarding on VMs | "IP forwarding not allowed" |

**Storage:**

| Constraint | What It Does | Error Clue |
|-----------|--------------|------------|
| `constraints/storage.uniformBucketLevelAccess` | Forces uniform bucket-level access | "uniformBucketLevelAccess violated" |
| `constraints/storage.publicAccessPrevention` | Prevents buckets from being made public | "Public access prevention enforced" |
| `constraints/gcp.resourceLocations` | Restricts where resources can be created | "Location not allowed" |

**IAM:**

| Constraint | What It Does | Error Clue |
|-----------|--------------|------------|
| `constraints/iam.disableServiceAccountKeyCreation` | Prevents creating SA keys | "Service account key creation is disabled" |
| `constraints/iam.disableServiceAccountCreation` | Prevents creating new SAs | "Service account creation is disabled" |
| `constraints/iam.allowedPolicyMemberDomains` | Restricts which domains can be in IAM bindings | "Domain restricted sharing" |

**General:**

| Constraint | What It Does | Error Clue |
|-----------|--------------|------------|
| `constraints/gcp.resourceLocations` | Limits resource creation to certain regions | "Location constraint violated" |
| `constraints/serviceuser.services` | Restricts which APIs can be enabled | "Service not allowed" |

### How to See What's Blocking You

**Check the effective policy for a specific constraint:**

```bash
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --project=my-project \
  --effective
```

This shows the merged result of all inherited policies — the actual policy in effect at your project level, after inheritance from folders and the organization.

**List all organization policies on a project:**

```bash
gcloud org-policies list --project=my-project
```

**Check at the folder level:**

```bash
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --folder=FOLDER_ID \
  --effective
```

**Check at the organization level:**

```bash
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --organization=ORG_ID
```

Note: you need `roles/orgpolicy.policyViewer` (or broader roles like `roles/resourcemanager.organizationViewer`) to read org policies. If you can't even see the policy, ask your org admin.

### The Inheritance Chain

Organization Policies inherit from parent to child. The effective policy at your project level is the merged result of:

1. Organization-level policy
2. Folder-level policies (in order from top to bottom)
3. Project-level policy

Each level can:
- **Inherit** from the parent (default behavior)
- **Override** the parent's policy (replace it entirely)
- **Merge** with the parent's policy (for list constraints — add or remove allowed/denied values)
- **Reset** to the Google-managed default (effectively removing the constraint at this level)

For boolean constraints (like `constraints/compute.requireShieldedVm`), the child can only set `true` or `false`, and the most restrictive value in the chain wins unless a reset is applied.

For list constraints (like `constraints/compute.vmExternalIpAccess`), the effective policy is the union of allowed/denied values up the chain, unless the child sets `inherit_from_parent: false`.

### The Gotcha: You Can't See Who Set It

Organization Policy changes are logged in Cloud Audit Logs at the level where the policy is set. If someone at the org level changes a constraint, the audit log entry is in the org's Admin Activity log — not your project's log. You might not have access to read it.

This creates a frustrating pattern:
1. Something breaks in your project
2. You verify IAM is correct
3. You discover an org policy constraint is blocking you
4. You can't see when it was set, who set it, or why
5. You have to track down the org admin and ask

### Conditional Organization Policies (Tags)

As of late 2023, GCP supports conditional org policies using tags. A constraint can be applied only to resources with a specific tag:

```yaml
# Only enforce no-external-IP on resources tagged "production"
constraint: constraints/compute.vmExternalIpAccess
condition:
  expression: "resource.matchTag('env', 'production')"
rules:
  - deny_all: true
```

This is powerful but adds another layer of "why is this blocked?" If a constraint is conditional on tags, you need to check both the policy and the tags on your resource to understand the effective behavior.

## The Fix

### Step 1: Identify the Constraint

Read the error message carefully. It usually names the constraint:

```
Constraint constraints/compute.vmExternalIpAccess violated
```

### Step 2: Check the Effective Policy

```bash
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --project=my-project \
  --effective
```

### Step 3: Determine Where It's Set

Check each level of the hierarchy:

```bash
# Project level
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --project=my-project

# Folder level (get folder ID from project metadata)
gcloud projects describe my-project --format="value(parent.id)"
# Then:
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --folder=FOLDER_ID

# Organization level
gcloud organizations list
gcloud org-policies describe constraints/compute.vmExternalIpAccess \
  --organization=ORG_ID
```

### Step 4: Request an Exception

If you have a legitimate need to deviate from the org policy, you typically need to:

1. **Request a project-level override** from your org admin
2. **Move your project** to a folder with a less restrictive policy
3. **Use a tag-based exception** if the org uses conditional policies

For example, to allow external IPs on a specific VM, the org admin can set an allow-list at the project level:

```bash
# Org admin runs this:
gcloud org-policies set-policy policy.yaml --project=my-project
```

Where `policy.yaml` contains:

```yaml
constraint: constraints/compute.vmExternalIpAccess
listPolicy:
  allowedValues:
    - projects/my-project/zones/us-central1-a/instances/my-vm
```

### Step 5: Work Within the Constraint

Often, the right answer isn't to bypass the constraint but to work within it:

- **No external IPs?** Use Cloud NAT for egress and IAP tunnels for SSH (Chapter ch02-01).
- **Uniform bucket-level access required?** Migrate from ACLs to IAM conditions.
- **Restricted image projects?** Copy the image you need to an approved project.
- **No SA key creation?** Use impersonation or Workload Identity Federation (Chapter ch01-04).

Organization Policies usually exist for good security reasons, even when they're inconvenient.

## The Deeper Lesson

GCP has multiple layers that can say "no" to an API request: scopes (Chapter ch01-01), IAM, VPC Service Controls, Organization Policies, API enablement, and quota. Each is independent. Each produces a different error. And each is administered by different people with different visibility.

Organization Policies are particularly tricky because they're often set by a central platform team or security team, sometimes without communicating to all project teams. The constraint is invisible until you hit it, and the error message may be unfamiliar because it's not an IAM pattern you're used to.

The debugging principle: **when IAM is correct and the operation still fails, widen your search to the other "no" layers.** Check Organization Policies. Check VPC Service Controls. Check API enablement. Check quota. One of them is blocking you.

The organizational principle: **if you're the one setting org policies, communicate them proactively.** A well-documented org policy that's announced to all teams saves hundreds of engineering hours compared to one that's discovered through trial and error. Consider maintaining an internal wiki page listing all active constraints, which projects or folders they apply to, and the rationale behind them.

## Quick Reference

| Task | Command |
|------|---------|
| List org policies on a project | `gcloud org-policies list --project=PROJECT` |
| Check effective policy for a constraint | `gcloud org-policies describe CONSTRAINT --project=PROJECT --effective` |
| Check policy at folder level | `gcloud org-policies describe CONSTRAINT --folder=FOLDER_ID` |
| Check policy at org level | `gcloud org-policies describe CONSTRAINT --organization=ORG_ID` |
| Get project's parent folder | `gcloud projects describe PROJECT --format="value(parent.id)"` |
| List organizations | `gcloud organizations list` |
| Required role to view org policies | `roles/orgpolicy.policyViewer` |
| Required role to set org policies | `roles/orgpolicy.policyAdmin` |
| Common compute constraint | `constraints/compute.vmExternalIpAccess` |
| Common storage constraint | `constraints/storage.uniformBucketLevelAccess` |
| Common IAM constraint | `constraints/iam.disableServiceAccountKeyCreation` |
| Common location constraint | `constraints/gcp.resourceLocations` |
| Check audit logs for policy changes | Admin Activity logs at the level where the policy is set |
