# Object Versioning vs Object Holds vs Retention Policies (A Taxonomy of Confusion)

## The Symptom

You need to protect data in Cloud Storage from accidental deletion. You Google "prevent deleting objects GCS" and find three different features:

1. **Object Versioning** — keeps old versions of objects when they're overwritten or deleted
2. **Object Holds** — prevents an object from being deleted or overwritten
3. **Retention Policies** — prevents objects from being deleted until a certain age

You enable one, thinking it's the right choice. Then:

**Versioning scenario:** You enable versioning, delete some objects to clean up, and discover your storage bill *increased* because the "deleted" objects are still there as noncurrent versions. You're now paying for data you thought you removed.

**Hold scenario:** You set a hold on sensitive objects for compliance. Months later, you need to delete them — and can't. The delete command fails with:

```
403 Object 'gs://my-bucket/data.csv' is under active hold and cannot be deleted.
```

You have to manually release the hold on each object before deleting. With 50,000 objects under hold, this is a significant operation.

**Retention scenario:** You set a retention policy on a bucket, and now you can't delete *any* recently uploaded object, even test files you uploaded by mistake:

```
403 Retention policy of 365 days prevents deletion of object 'test.txt' which is only 2 days old.
```

And if you locked the retention policy, you can't remove it. Ever. Not even Google support can unlock it.

## What You Probably Tried

You tried to use one feature to solve a problem that requires a different feature, because the three mechanisms overlap conceptually ("protect data from deletion") but work completely differently.

## What's Actually Happening

### The Three Mechanisms Compared

| Feature | Prevents Deletion? | Prevents Overwrite? | Automatic? | Reversible? | Scope |
|---------|-------------------|--------------------|-----------|-----------| ------|
| **Object Versioning** | No — deletion creates a noncurrent version | No — overwrite creates a noncurrent version | Yes (once enabled) | Yes (can disable, then delete noncurrent versions) | Bucket-level toggle |
| **Event-based Hold** | Yes — object can't be deleted while held | Yes — object can't be overwritten while held | Per-object (set automatically via metadata or lifecycle) | Yes — release the hold, then delete | Per-object flag |
| **Temporary Hold** | Yes — same as event-based | Yes — same | Per-object (manually set) | Yes — release, then delete | Per-object flag |
| **Retention Policy** | Yes — object can't be deleted until retention period passes | No — overwrite is allowed (new version gets its own retention clock) | Yes (applies to all objects in bucket) | **Only if not locked.** Locked policies are permanent. | Bucket-level policy |
| **Bucket Lock (locked retention)** | Permanently enforces retention policy | N/A (enforces the retention policy) | Yes | **No. Irreversible. Forever.** | Bucket-level |

### Object Versioning: A Safety Net, Not a Lock

Versioning doesn't prevent deletion — it changes what deletion means. When you "delete" a versioned object, the current version becomes a **noncurrent version**. The object appears deleted (no longer returned by default listings), but the data is still there.

```bash
# Enable versioning
gcloud storage buckets update gs://my-bucket --versioning

# Upload a file
gsutil cp report.csv gs://my-bucket/report.csv

# "Delete" it
gsutil rm gs://my-bucket/report.csv

# It's "gone" from normal listing
gsutil ls gs://my-bucket/
# (empty)

# But the noncurrent version still exists
gsutil ls -a gs://my-bucket/
# gs://my-bucket/report.csv#1705312200123456
```

The noncurrent version is still in storage and still billed. To actually remove it:

```bash
# Delete a specific version
gsutil rm gs://my-bucket/report.csv#1705312200123456
```

**The billing trap:** with versioning enabled and no lifecycle policy to clean up old versions, your storage costs grow monotonically. Every overwrite creates a new version. Every delete creates a noncurrent version. Nothing is ever actually removed.

Always pair versioning with a lifecycle rule to delete old versions:

```bash
# Delete noncurrent versions older than 30 days
cat > lifecycle.json << 'EOF'
{
  "rule": [
    {
      "action": {"type": "Delete"},
      "condition": {
        "isLive": false,
        "daysSinceNoncurrentTime": 30
      }
    }
  ]
}
EOF

gcloud storage buckets update gs://my-bucket --lifecycle-file=lifecycle.json
```

### Object Holds: A Per-Object Lock

Holds are binary flags on individual objects. When a hold is active, the object cannot be deleted or overwritten (returns 403). There are two types:

**Temporary Hold:** manually set and released. Used for ad-hoc protection.

```bash
# Set a temporary hold
gsutil retain temp set gs://my-bucket/important.csv

# Try to delete — fails
gsutil rm gs://my-bucket/important.csv
# 403: Object is under active hold

# Release the hold
gsutil retain temp release gs://my-bucket/important.csv

# Now delete works
gsutil rm gs://my-bucket/important.csv
```

**Event-based Hold:** set automatically when an object is created in a bucket with the `defaultEventBasedHold` property enabled. Typically used for compliance workflows where objects must be held until a processing event completes.

```bash
# Enable default event-based hold on the bucket
gcloud storage buckets update gs://my-bucket --default-event-based-hold

# Upload — hold is automatically set
gsutil cp data.csv gs://my-bucket/

# Object is held
gsutil stat gs://my-bucket/data.csv | grep -i hold
# Event-Based Hold: True

# After processing, release the hold
gsutil retain event release gs://my-bucket/data.csv
```

Holds are per-object. If you need to hold 50,000 objects, you need to set (and eventually release) a hold on each one individually. There's no bulk hold operation in `gsutil`, though you can script it:

```bash
gsutil ls gs://my-bucket/ | xargs -P 10 -I {} gsutil retain temp set {}
```

### Retention Policies: A Time-Based Lock

A retention policy sets a minimum age for objects. Any object in the bucket must exist for at least the retention period before it can be deleted.

```bash
# Set a 365-day retention policy
gcloud storage buckets update gs://my-bucket --retention-period=365d
```

After setting this:
- Objects uploaded today can't be deleted for 365 days
- Objects already in the bucket have their retention clock start from their creation time (or custom time, if set)
- Overwriting an object resets the retention clock on the new version

**The nuclear option — locking the retention policy:**

```bash
gcloud storage buckets update gs://my-bucket --lock-retention-policy
```

**This is irreversible.** Once locked:
- The retention policy cannot be reduced or removed
- It can only be increased
- The bucket cannot be deleted until all objects have met the retention period
- Even `roles/owner` and Google support cannot unlock it

This exists for regulatory compliance (SEC Rule 17a-4, HIPAA, etc.) where immutable data retention is legally required. Do **not** lock a retention policy unless you have a legal requirement and understand the consequences.

### How They Interact

You can combine all three mechanisms on the same bucket:

```
Versioning + Retention Policy:
- Overwriting an object creates a noncurrent version
- The noncurrent version has its own retention clock
- Neither current nor noncurrent versions can be deleted until retention expires

Versioning + Holds:
- A held object can't be deleted (even as a versioned delete)
- The hold must be released before any version manipulation

Retention + Holds:
- Both must be satisfied: the hold must be released AND the retention period must have passed
- The stricter constraint wins
```

### Common Use Cases Mapped to Features

| Use Case | Feature |
|----------|---------|
| Protect against accidental deletion (recover if needed) | Object Versioning + lifecycle rule |
| Prevent deletion for compliance (time-based) | Retention Policy |
| Prevent deletion for compliance (immutable, auditable) | Retention Policy + Bucket Lock |
| Prevent deletion until a workflow completes | Event-based Hold |
| Temporarily protect a specific object | Temporary Hold |
| Ransomware protection (can't encrypt/overwrite originals) | Object Versioning (old versions survive overwrite) |

## The Fix

### For Accidental Deletion Protection

Enable versioning and set a lifecycle rule:

```bash
# Enable versioning
gcloud storage buckets update gs://my-bucket --versioning

# Auto-delete noncurrent versions after 30 days
cat > lifecycle.json << 'EOF'
{
  "rule": [
    {
      "action": {"type": "Delete"},
      "condition": {
        "isLive": false,
        "daysSinceNoncurrentTime": 30
      }
    }
  ]
}
EOF

gcloud storage buckets update gs://my-bucket --lifecycle-file=lifecycle.json
```

This gives you a 30-day recovery window for any deleted or overwritten object, without unbounded storage growth.

### For Compliance Retention

```bash
# Set retention period (e.g., 7 years for financial records)
gcloud storage buckets update gs://my-bucket --retention-period=2555d

# ONLY if legally required and you're absolutely sure:
gcloud storage buckets update gs://my-bucket --lock-retention-policy
```

### For Workflow-Based Holds

```bash
# Enable default event-based hold
gcloud storage buckets update gs://my-bucket --default-event-based-hold

# In your processing pipeline, release holds after processing:
gsutil retain event release gs://my-bucket/processed-file.csv
```

### Recovering a Deleted Versioned Object

```bash
# List all versions (including noncurrent)
gsutil ls -a gs://my-bucket/

# Copy the noncurrent version back to the current version
gsutil cp gs://my-bucket/report.csv#1705312200123456 gs://my-bucket/report.csv
```

### Checking Bucket Configuration

```bash
# Full bucket metadata including versioning, retention, holds
gcloud storage buckets describe gs://my-bucket --format=json
```

Look for:
- `versioning.enabled`: true/false
- `retentionPolicy.retentionPeriod`: seconds
- `retentionPolicy.isLocked`: true/false
- `defaultEventBasedHold`: true/false

## The Deeper Lesson

Cloud Storage's data protection features are designed for different threat models:

- **Versioning**: protects against human error (accidental delete/overwrite). Recoverable. Low operational overhead.
- **Holds**: protect against premature deletion during workflows. Operational overhead to manage per-object holds.
- **Retention + Lock**: protect against intentional deletion for legal compliance. Irreversible. Designed to resist even administrators.

The spectrum from "undo button" (versioning) to "permanent lockdown" (locked retention) is intentional. The mistake is choosing a point on the spectrum without understanding the trade-offs — particularly the irreversibility of bucket lock and the billing implications of versioning without lifecycle management.

The cost principle: **every data protection feature increases storage costs.** Versioning keeps old versions. Retention prevents you from deleting data you no longer need. Holds prevent cleanup. Budget for the retention costs, not just the active data costs.

## Quick Reference

| Task | Command |
|------|---------|
| Enable versioning | `gcloud storage buckets update gs://BUCKET --versioning` |
| Disable versioning | `gcloud storage buckets update gs://BUCKET --no-versioning` |
| List noncurrent versions | `gsutil ls -a gs://BUCKET/` |
| Set retention policy | `gcloud storage buckets update gs://BUCKET --retention-period=DURATION` |
| Lock retention (IRREVERSIBLE) | `gcloud storage buckets update gs://BUCKET --lock-retention-policy` |
| Set temporary hold | `gsutil retain temp set gs://BUCKET/OBJECT` |
| Release temporary hold | `gsutil retain temp release gs://BUCKET/OBJECT` |
| Enable default event-based hold | `gcloud storage buckets update gs://BUCKET --default-event-based-hold` |
| Release event-based hold | `gsutil retain event release gs://BUCKET/OBJECT` |
| Check bucket protection config | `gcloud storage buckets describe gs://BUCKET --format=json` |
| Set lifecycle for noncurrent cleanup | Use `--lifecycle-file` with `isLive: false` condition |
