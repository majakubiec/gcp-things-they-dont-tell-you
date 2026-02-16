# Why Removing a Binding Isn't Instant (IAM Propagation Delays)

## The Symptom

An employee leaves the company. You revoke their access immediately:

```bash
gcloud projects remove-iam-policy-binding my-project \
  --member="user:former-employee@example.com" \
  --role="roles/editor"
```

The command succeeds. You verify the binding is gone:

```bash
gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members:former-employee@example.com"
```

No results. The binding is removed. But 3 minutes later, you check the audit logs and see that the former employee just made an API call — *after* you revoked their access:

```
protoPayload.authenticationInfo.principalEmail: "former-employee@example.com"
protoPayload.methodName: "v1.compute.instances.list"
timestamp: "2024-01-15T14:33:00Z"  ← 3 minutes after revocation
protoPayload.authorizationInfo.granted: true
```

The revocation was accepted by the IAM control plane. But the data plane — the system that actually checks permissions on API calls — hadn't received the update yet.

## What You Probably Tried

You assumed IAM changes are instant. After all, the `gcloud` command returned successfully. The policy query confirms the binding is gone. In a reasonable world, the access should be revoked.

## What's Actually Happening

### IAM Is Eventually Consistent

GCP's IAM system is distributed across Google's global infrastructure. When you update an IAM policy (add or remove a binding), the change is:

1. **Written to the IAM control plane** — this is synchronous and immediate. The `gcloud` command returns after this step.
2. **Propagated to all data plane enforcement points** — this is asynchronous. Every GCP service that checks permissions has a local cache of IAM policies. These caches must be updated.

The propagation delay between step 1 (control plane updated) and step 2 (all enforcement points updated) is:

| Change Type | Typical Propagation | Maximum Propagation |
|-------------|-------------------|-------------------|
| **Granting access (new allow)** | Under 2 minutes | Up to 7 minutes |
| **Revoking access (removing allow)** | Under 2 minutes | Up to 7 minutes |
| **Deny policy changes** | Under 2 minutes | Up to 7 minutes |
| **New project creation** | Usually instant for the creator | May take minutes for other members |

The important asymmetry: **granting access and revoking access have the same propagation delay.** There's no fast-path for revocation. If you need to revoke access urgently, you have to accept that there's a window where the old permissions are still effective.

### Why the Delay Exists

IAM policies are evaluated on every API call across every GCP service globally. If every service checked the central IAM store on every request, the IAM service would be a bottleneck for all of GCP. Instead, services cache IAM policies locally and refresh them periodically.

The caching architecture:

```
IAM Control Plane (central)
        │
        │ (asynchronous replication)
        ▼
Regional IAM cache (per service, per region)
        │
        │ (local lookup)
        ▼
Service handles API request
```

Each service region has its own IAM cache. Cache refresh intervals vary by service but are typically in the 30-second to 2-minute range. The "up to 7 minutes" maximum is the worst case when multiple layers of caching stack.

### The Token Cache Multiplier

On top of IAM propagation, there's client-side token caching (Chapter ch01-02). A user's access token is valid for up to 1 hour. The token itself doesn't encode permissions — permissions are checked on the server side. So token caching doesn't directly affect IAM propagation. However:

If you revoke IAM access AND rotate/invalidate the user's session, the propagation delays stack differently for different services. Some services check the token validity (is this session still active?) separately from IAM (does this identity have this permission?).

For urgent revocation, you should do both:
1. Remove the IAM binding
2. Revoke the user's sessions in Google Workspace / Cloud Identity

```bash
# Revoke IAM
gcloud projects remove-iam-policy-binding my-project \
  --member="user:former-employee@example.com" \
  --role="roles/editor"

# Revoke all sessions (requires Workspace admin)
# Done through the Admin Console or Workspace Admin SDK
```

### Conditional Bindings and Propagation

IAM bindings with conditions (Chapter ch05-01) add complexity. If a condition is based on `request.time`, the condition is evaluated at request time with the cached policy. The clock comparison is done on the enforcement point, not the control plane.

This means a time-based condition like "access expires at 2024-01-15T15:00:00Z" takes effect based on the enforcement point's clock, plus the propagation delay of the policy itself.

### Measuring Propagation in Practice

You can measure propagation by:

1. Make an IAM change
2. Immediately start polling the affected API
3. Record when the behavior changes

```bash
# Remove a binding
gcloud projects remove-iam-policy-binding my-project \
  --member="serviceAccount:test-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# Poll until access is actually revoked
START=$(date +%s)
while gsutil -i test-sa@my-project.iam.gserviceaccount.com ls gs://my-bucket/ 2>/dev/null; do
  ELAPSED=$(($(date +%s) - $START))
  echo "Still has access after ${ELAPSED}s"
  sleep 5
done
ELAPSED=$(($(date +%s) - $START))
echo "Access revoked after ${ELAPSED}s"
```

In practice, you'll see propagation times of 30 seconds to 3 minutes, occasionally up to 7 minutes.

### Propagation for Different Resources

Propagation times can vary by resource type and where the resource is hosted:

- **Project-level bindings** (e.g., `roles/editor` on a project): affects all resources in the project. Propagation may be longer because more enforcement points need updating.
- **Resource-level bindings** (e.g., `roles/storage.objectViewer` on a specific bucket): may propagate faster because fewer enforcement points are involved.
- **Organization-level bindings**: may propagate slowest because the change cascades to all projects.

These differences are empirical, not guaranteed. Google doesn't publish per-resource propagation SLAs.

## The Fix

### For Urgent Revocations: Belt and Suspenders

1. **Remove IAM bindings** (starts propagation)
2. **Revoke user sessions** (via Google Workspace / Cloud Identity admin)
3. **Disable the user account** (if appropriate)
4. **Rotate any service account keys** the user had access to
5. **Delete any active access tokens** the user might have cached:
   - If the user is a service account: delete its keys
   - If the user is a human: session revocation handles this

```bash
# Remove all IAM bindings for the user across all roles
ROLES=$(gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members:former-employee@example.com" \
  --format="value(bindings.role)")

for ROLE in $ROLES; do
  gcloud projects remove-iam-policy-binding my-project \
    --member="user:former-employee@example.com" \
    --role="$ROLE"
done

# Also check folder and org-level bindings
# Also check resource-level bindings (buckets, instances, etc.)
```

### For Automation: Wait After IAM Changes

If your automation grants permissions and then immediately uses them:

```bash
# Grant access
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:my-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# Wait for propagation
echo "Waiting for IAM propagation..."
sleep 120  # 2 minutes covers most cases

# Now use the access
gsutil -i my-sa@my-project.iam.gserviceaccount.com ls gs://my-bucket/
```

Or better — retry with backoff:

```bash
grant_iam_binding
for i in $(seq 1 30); do
  if test_access 2>/dev/null; then
    echo "Access propagated after $((i * 10))s"
    break
  fi
  sleep 10
done
```

### For CI/CD: Pre-provision Permissions

Instead of granting permissions as part of the pipeline and then using them in the same run, pre-provision all necessary IAM bindings during infrastructure setup. By the time the pipeline runs, the permissions have been propagated for hours.

### For Security: Use IAM Deny for Immediate Blocking

If you need to block access faster than IAM propagation allows, create a deny policy:

```bash
gcloud iam policies create immediate-block \
  --attachment-point="cloudresourcemanager.googleapis.com/projects/my-project" \
  --kind=denypolicies \
  --policy-file=deny-policy.json
```

Where `deny-policy.json`:

```json
{
  "displayName": "Block former employee",
  "rules": [
    {
      "denyRule": {
        "deniedPrincipals": [
          "principal://goog/subject/former-employee@example.com"
        ],
        "deniedPermissions": [
          "*"
        ]
      }
    }
  ]
}
```

Deny policies have their own propagation delay, but using both deny and allow removal gives you two independent paths to revocation. The effective revocation happens when the *faster* of the two propagates.

## The Deeper Lesson

IAM propagation delay is a fundamental property of distributed systems. Any permission system that operates at global scale with local enforcement must cache, and caching means stale data.

The principle: **treat IAM changes as eventually consistent, and design your security response accordingly.** A revocation that's accepted by the control plane but not yet enforced at all data plane points is not a complete revocation. Plan for the propagation window:

- For security incidents: use multiple revocation mechanisms (IAM removal + session revocation + deny policy)
- For automation: wait for propagation or retry with backoff
- For compliance: document the propagation window in your security documentation

This same eventual consistency applies to all GCP changes — metadata updates (Chapter ch03-04), DNS changes (Chapter ch07-02), and firewall rules (usually faster, but still not zero). The unifying principle: **control plane confirmation does not equal data plane enforcement.**

## Quick Reference

| Task | Command |
|------|---------|
| Remove IAM binding | `gcloud projects remove-iam-policy-binding PROJECT --member=MEMBER --role=ROLE` |
| Verify binding removed | `gcloud projects get-iam-policy PROJECT --flatten="bindings[].members" --filter="bindings.members:EMAIL"` |
| Typical propagation time | Under 2 minutes |
| Maximum propagation time | Up to 7 minutes |
| Create deny policy (immediate block) | `gcloud iam policies create NAME --attachment-point=RESOURCE --kind=denypolicies --policy-file=FILE` |
| Check if access is actually revoked | Test the specific API call the user/SA should no longer be able to make |
| Revoke user sessions | Google Workspace Admin Console or Admin SDK |
| Find all bindings for a user | `gcloud asset search-all-iam-policies --query="policy:EMAIL"` |
| Propagation for allow (grant) | Same as revoke: up to 7 minutes |
| Propagation for deny policies | Similar: up to 7 minutes |
| CI/CD best practice | Pre-provision permissions during infrastructure setup, not at runtime |
