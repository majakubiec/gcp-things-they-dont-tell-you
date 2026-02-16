# Scopes vs IAM: Two Permission Systems That Both Say "Permission Denied"

## The Symptom

You've just created a Compute Engine VM with a service account that has `roles/storage.admin` on your project. You SSH in, run `gsutil ls gs://my-bucket`, and get this:

```
AccessDeniedException: 403 Insufficient Permission
```

You check the IAM console. The service account is right there, bound to `roles/storage.admin`. You re-run the command. Same error. You start questioning your sanity, your understanding of IAM, and possibly your career choices.

Or maybe you hit the API variant. You write a Python script on the VM using the default credentials, call the Cloud Storage API, and get back:

```json
{
  "error": {
    "code": 403,
    "message": "Request had insufficient authentication scopes.",
    "status": "PERMISSION_DENIED",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "ACCESS_TOKEN_SCOPE_INSUFFICIENT",
        "domain": "googleapis.com",
        "metadata": {
          "service": "storage.googleapis.com",
          "method": "google.storage.v1.Storage.ListObjects"
        }
      }
    ]
  }
}
```

That `ACCESS_TOKEN_SCOPE_INSUFFICIENT` is the clue. But if you're seeing it for the first time, it looks like a permissions error — and you just verified the permissions are correct. Welcome to the dual authorization system that nobody explains clearly the first time around.

## What You Probably Tried

Your first instinct was to check IAM. You ran:

```bash
gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members:my-sa@my-project.iam.gserviceaccount.com" \
  --format="table(bindings.role)"
```

And there it is: `roles/storage.admin`. The binding exists. The service account is attached to the VM. The IAM policy is correct. So you start adding more roles — `roles/storage.objectAdmin`, `roles/editor`, even `roles/owner` — and nothing changes. The error persists. You've now over-permissioned your service account for no reason and the problem isn't solved.

Some engineers at this point restart the VM, thinking something is cached. That sometimes accidentally fixes it (more on why in a moment), but not for the reason they think.

## What's Actually Happening

GCP has two independent authorization layers that both have to say "yes" for an API call to succeed. Understanding this layered model is the single most important conceptual shift for anyone working with GCP.

### Layer 1: OAuth 2.0 Scopes (the Ceiling)

When a VM starts, the Compute Engine agent requests an OAuth 2.0 access token from Google's token service on behalf of the attached service account. That token request includes a set of **scopes** — URLs that define the maximum categories of API access the token can be used for.

Scopes are a ceiling. They determine what the access token is *allowed to request*. They don't grant any actual permissions. Think of them as the categories of doors you're allowed to approach. Whether those doors are locked or unlocked is a separate question entirely.

The scope for Cloud Storage is `https://www.googleapis.com/auth/devstorage.full_control` (or the broader `https://www.googleapis.com/auth/cloud-platform`). If your VM was created with only `https://www.googleapis.com/auth/compute`, that access token literally cannot be used against the Storage API, regardless of what IAM says.

### Layer 2: IAM (the Actual Policy)

IAM is the real permission system. It evaluates the identity (your service account), the resource (the bucket), and the requested action (list objects) against the policy bindings. If the service account has the right role, IAM says yes.

But IAM only gets consulted *after* the scope check passes. If the token doesn't have the right scope, the request is rejected before IAM is even evaluated.

### The Authorization Flow

Here's the actual decision path for an API call from a VM:

```
Request arrives at GCP API
        │
        ▼
Does the access token include a scope
that covers this API?
        │
    No ─┤── 403: ACCESS_TOKEN_SCOPE_INSUFFICIENT
        │
    Yes ▼
Does IAM grant this identity the
required permission on this resource?
        │
    No ─┤── 403: PERMISSION_DENIED (reason: IAM_PERMISSION_DENIED)
        │
    Yes ▼
Request proceeds
```

Two different 403 errors. Two different `reason` fields. Same HTTP status code. If you're only looking at the status code, you can't tell them apart.

### Why Scopes Exist at All

Scopes are a legacy of Google's OAuth 2.0 implementation, originally designed for user-facing applications where you wanted to limit what a third-party app could do with a user's credentials. "This app can read your email but not send email on your behalf" — that kind of thing.

When GCP adopted OAuth tokens for service-to-service authentication, scopes came along for the ride. For VMs, they were the original way to limit what a service account could do. IAM didn't exist yet. Scopes were all there was.

Then IAM arrived and became the proper, fine-grained authorization system. But scopes couldn't be removed without breaking backward compatibility. So now you have both, and they both have to agree.

Google's own recommendation since roughly 2018 is: **set the `cloud-platform` scope on all VMs and control everything through IAM.** The `cloud-platform` scope (`https://www.googleapis.com/auth/cloud-platform`) is the "allow all categories" scope — it removes the ceiling entirely and lets IAM be the sole decision-maker. This is the right approach for virtually all workloads.

### How to Check What Scopes Your VM Has

From inside the VM, query the metadata server:

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes" \
  -H "Metadata-Flavor: Google"
```

You'll get back something like:

```
https://www.googleapis.com/auth/devstorage.read_only
https://www.googleapis.com/auth/logging.write
https://www.googleapis.com/auth/monitoring.write
https://www.googleapis.com/auth/servicecontrol
https://www.googleapis.com/auth/service.management.readonly
https://www.googleapis.com/auth/trace.append
```

That's the default scope set for Compute Engine VMs. Notice what's *not* there: `devstorage.full_control` or `cloud-platform`. With this scope set, your `roles/storage.admin` IAM binding is irrelevant for write operations. The token can only do `devstorage.read_only`.

From outside the VM:

```bash
gcloud compute instances describe my-instance \
  --zone=us-central1-a \
  --format="yaml(serviceAccounts[].scopes)"
```

### The Token Caching Wrinkle

Here's where it gets worse. Even after you fix the scopes, `gcloud` on the VM may continue using a cached access token with the old scopes. Access tokens have a default lifetime of 3,600 seconds (1 hour). The `gcloud` CLI caches them at `~/.config/gcloud/access_tokens.db`.

If you fix the scopes and immediately retry, you might still get `ACCESS_TOKEN_SCOPE_INSUFFICIENT` because `gcloud` is reusing the old token. This is covered in detail in Chapter ch01-02, but the quick fix is:

```bash
# Force gcloud to fetch a fresh token
rm ~/.config/gcloud/access_tokens.db
```

Or wait up to an hour for the cached token to expire.

This is why restarting the VM "fixes" the problem — it's not the restart that helps, it's that the token cache gets cleared when the instance comes back up (and also because changing scopes requires a stop/start cycle anyway).

## The Fix

### Step 1: Stop the VM

You cannot change scopes on a running VM. This is a hard requirement.

```bash
gcloud compute instances stop my-instance --zone=us-central1-a
```

### Step 2: Set the cloud-platform scope

```bash
gcloud compute instances set-service-account my-instance \
  --zone=us-central1-a \
  --scopes=cloud-platform
```

Or if you want to also change the service account:

```bash
gcloud compute instances set-service-account my-instance \
  --zone=us-central1-a \
  --service-account=my-sa@my-project.iam.gserviceaccount.com \
  --scopes=cloud-platform
```

### Step 3: Start the VM

```bash
gcloud compute instances start my-instance --zone=us-central1-a
```

### Step 4: Verify

SSH back in and confirm the scopes:

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes" \
  -H "Metadata-Flavor: Google"
```

You should see:

```
https://www.googleapis.com/auth/cloud-platform
```

Now retry your Storage command:

```bash
gsutil ls gs://my-bucket
```

If it still fails, the problem is actually IAM (or a deny policy — see Chapter ch05-01). But at least you've eliminated the scope ceiling.

### For New VMs: Set It Right from the Start

```bash
gcloud compute instances create my-instance \
  --zone=us-central1-a \
  --service-account=my-sa@my-project.iam.gserviceaccount.com \
  --scopes=cloud-platform
```

If you're using Terraform:

```hcl
resource "google_compute_instance" "default" {
  # ...

  service_account {
    email  = google_service_account.my_sa.email
    scopes = ["cloud-platform"]
  }
}
```

### Distinguishing the Two 403 Errors Programmatically

When debugging, look at the error details, not just the status code:

| Signal | Scope Problem | IAM Problem |
|--------|--------------|-------------|
| `reason` field | `ACCESS_TOKEN_SCOPE_INSUFFICIENT` | `IAM_PERMISSION_DENIED` |
| `message` | "Request had insufficient authentication scopes." | "Permission 'X' denied on resource 'Y'." |
| Fix | Change scopes (requires VM stop/start) | Update IAM bindings (no restart needed) |
| Propagation | Immediate after new token | Up to 60 seconds for allow, up to 7 minutes for deny changes |

If you're calling APIs from code, the `ErrorInfo` details block contains the `reason` field. Parse it. Don't just catch "403" and assume it's IAM.

## The Deeper Lesson

GCP's authorization model is layered: scopes set a ceiling, IAM sets the actual policy, and token caching adds a time dimension. When you get a permission denied error, you need to ask three questions in order:

1. **Does the token have the right scope?** (Check the metadata server.)
2. **Does IAM grant the permission?** (Check the policy bindings.)
3. **Am I looking at a cached token?** (Check when the token was issued.)

This layered model repeats across GCP. You'll see the same pattern with GKE node pool scopes (Chapter ch08-01), where the scopes set on a node pool become the ceiling for every pod running on those nodes — including pods with Kubernetes service accounts mapped to GCP service accounts via Workload Identity. The scope ceiling applies at the node level, not the pod level.

The broader principle: **in GCP, multiple systems can say "no," and you need all of them to say "yes."** Scopes, IAM, Organization Policies (Chapter ch01-08), VPC Service Controls, API enablement — each is an independent gate. A "permission denied" error tells you one of them said no. Your job is figuring out which one.

Google's guidance to use `cloud-platform` scope everywhere and manage access purely through IAM is correct. If you're creating new infrastructure, do this from day one. If you're inheriting existing infrastructure, checking scopes should be the first thing you do when you hit an unexplained 403.

## Quick Reference

| Task | Command |
|------|---------|
| Check scopes from inside VM | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes" -H "Metadata-Flavor: Google"` |
| Check scopes from outside VM | `gcloud compute instances describe INSTANCE --zone=ZONE --format="yaml(serviceAccounts[].scopes)"` |
| Set cloud-platform scope | `gcloud compute instances set-service-account INSTANCE --zone=ZONE --scopes=cloud-platform` (requires VM to be stopped) |
| Clear gcloud token cache | `rm ~/.config/gcloud/access_tokens.db` |
| Check current token info | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" -H "Metadata-Flavor: Google" \| python3 -m json.tool` |
| Check IAM bindings for a service account | `gcloud projects get-iam-policy PROJECT --flatten="bindings[].members" --filter="bindings.members:SA_EMAIL" --format="table(bindings.role)"` |
| Recommended scope for all new VMs | `cloud-platform` |
