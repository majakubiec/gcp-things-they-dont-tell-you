# The 5 TB Object Limit and the Compose Workaround Nobody Tells You About

## The Symptom

You're building a data pipeline that aggregates log files into large archives. Or you're running a database backup that produces a single large dump file. The output grows past 5 TB, and the upload fails:

```
ResumableUploadAbortException: 400 Upload is too large.
The maximum object size is 5497558138880 bytes (5 TiB).
```

Or you're using multipart uploads and hit:

```
400 The maximum number of components for a compose operation is 32.
```

Wait — compose is limited to 32 components? And objects max out at 5 TB? How does anyone store more than 5 TB in Cloud Storage?

## What You Probably Tried

You split the file manually before uploading:

```bash
split -b 4T huge-backup.tar.gz chunk_
gsutil -m cp chunk_* gs://my-bucket/backups/
```

This works but forces you to manage chunks manually on both upload and download. You now have `chunk_aa`, `chunk_ab`, etc., and you need to reassemble them on download with `cat`. It's brittle, ugly, and error-prone.

## What's Actually Happening

### The 5 TB Limit

Cloud Storage has a hard limit of **5 TiB (5,497,558,138,880 bytes)** per object. This is an immutable property of the storage system. No matter how you upload — resumable, multipart, streaming — the final object cannot exceed 5 TiB.

For context, this limit exists because of the underlying storage system's block allocation and metadata structures. AWS S3 has the same 5 TB limit. Azure Blob Storage has a 190 TiB limit for block blobs but 4.75 TiB for a single put.

### Upload Methods and Their Limits

| Method | Max Object Size | Max Single Request | Best For |
|--------|----------------|-------------------|----------|
| Simple upload (single request) | 5 TiB | 5 GiB | Files < 5 GiB |
| Multipart upload (single request) | 5 TiB | 5 GiB | Files < 5 GiB with metadata |
| Resumable upload | 5 TiB | 5 TiB | Files > 5 GiB; can resume on failure |
| Parallel composite upload | 5 TiB | 5 TiB (composed from parts) | Large files for faster upload |
| Streaming upload | 5 TiB | 5 TiB | Data from stdin/pipes |

The resumable upload is the standard method for large files. `gsutil` and `gcloud storage` use it automatically for files over 8 MB. It uploads in chunks and can resume from where it left off if the connection drops.

### The Compose API

Cloud Storage has a **Compose** operation that creates a new object by concatenating existing objects:

```bash
gcloud storage objects compose gs://my-bucket/part1 gs://my-bucket/part2 gs://my-bucket/part3 \
  --destination=gs://my-bucket/combined
```

Or with `gsutil`:

```bash
gsutil compose gs://my-bucket/part1 gs://my-bucket/part2 gs://my-bucket/part3 \
  gs://my-bucket/combined
```

Compose is a **metadata operation** — no data is copied. The resulting object is a reference to the component objects' data. It's almost instant regardless of size.

**The 32-component limit:** a single compose operation can combine at most 32 source objects. This seems restrictive, but the resulting composed object can itself be composed with other objects. You can chain compose operations:

```
Step 1: Compose parts 1-32 → chunk_A (up to 32 × 5 TiB = 160 TiB of source data, but result is max 5 TiB)
Step 2: Compose parts 33-64 → chunk_B
Step 3: Compose chunk_A + chunk_B → final (still max 5 TiB)
```

Wait — the final object is still limited to 5 TiB. Compose doesn't bypass the object size limit. It's useful for *assembling* a large object from smaller parts (like parallel composite uploads), but the result is still bounded by 5 TiB.

### The Real Workaround for >5 TB

If your data exceeds 5 TB, you have two options:

**Option 1: Split into multiple objects**

Design your application to work with multiple objects as a single logical dataset:

```
gs://my-bucket/backups/2024-01-15/part-000.tar.gz
gs://my-bucket/backups/2024-01-15/part-001.tar.gz
gs://my-bucket/backups/2024-01-15/part-002.tar.gz
...
```

Upload with `split` and a naming convention:

```bash
# Split into 4 TB chunks and upload
tar czf - /data/database/ | split -b 4T - - | \
  gsutil -m cp - gs://my-bucket/backups/$(date +%Y-%m-%d)/part-

# Download and reassemble
gsutil -m cp gs://my-bucket/backups/2024-01-15/part-* - | tar xzf -
```

Actually, that pipe doesn't work cleanly because `gsutil` doesn't guarantee ordering. Better:

```bash
# Upload
split -b 4T -d huge-backup.tar.gz part-
gsutil -m cp part-* gs://my-bucket/backups/2024-01-15/

# Download (ordered by name)
for part in $(gsutil ls gs://my-bucket/backups/2024-01-15/part-* | sort); do
  gsutil cp "$part" - 
done | cat > huge-backup.tar.gz
```

**Option 2: Use a different storage strategy**

For datasets that naturally partition (logs by date, data by shard), store them as separate objects from the start. Don't concatenate into a single giant object and then split — keep them partitioned.

```
gs://my-bucket/logs/2024/01/15/00.jsonl.gz
gs://my-bucket/logs/2024/01/15/01.jsonl.gz
...
```

BigQuery, Dataflow, and other GCP data services work natively with partitioned data in GCS. They don't need a single file.

### When Compose Is Actually Useful

Compose is most useful for:

**1. Parallel composite uploads** (the gsutil feature described in Chapter ch04-04)

Upload 50 MB parts in parallel, then compose them into the final object. The upload is faster, and the compose is instant.

**2. Appending to an object**

Cloud Storage objects are immutable — you can't append to them. But you can upload the new data as a separate object and compose:

```bash
# "Append" new data to an existing log file
gsutil cp new_data.log gs://my-bucket/append_chunk

gsutil compose gs://my-bucket/current.log gs://my-bucket/append_chunk \
  gs://my-bucket/current.log

gsutil rm gs://my-bucket/append_chunk
```

This is a common pattern for log aggregation. But beware: the compose creates a new object version. With versioning enabled, every "append" creates a noncurrent version of the full object.

**3. Reassembling multi-part uploads from external systems**

Some systems upload data in parts (e.g., multipart uploads from S3-compatible clients). Compose lets you assemble the parts server-side without downloading them.

### Compose Limitations

| Limitation | Value |
|-----------|-------|
| Max components per compose | 32 |
| Max result size | 5 TiB |
| Source and destination must be same bucket | Yes |
| Works across storage classes? | Yes (destination gets the bucket's default class) |
| CRC32C of composed object | Different from CRC32C of concatenated source data |
| Works with CMEK? | Yes |
| Works with customer-supplied keys? | All components must use the same key |

The CRC32C issue is worth repeating: a composed object's CRC32C checksum is **not** the same as the CRC32C of the concatenated source files. This is because GCS computes the CRC32C over the stored object's byte representation, and the composition metadata affects this. If you need to verify integrity, use MD5 (which is consistent across composition) or compute your own checksums.

Actually, that's not quite right either. Composed objects don't have MD5 hashes — the `md5Hash` field is empty for composed objects. Only CRC32C is available, and it's the CRC32C of the composed data (which matches what you'd get from CRC32C of the concatenated content). The confusion arises from parallel composite uploads where component boundaries affect the process.

## The Fix

### For Files Under 5 TB: Just Upload

```bash
# Resumable upload handles files up to 5 TiB
gcloud storage cp huge-file.tar.gz gs://my-bucket/
```

### For Files Over 5 TB: Split Before Upload

```bash
# Split into parts
split -b 4T -d --additional-suffix=.part huge-backup.tar.gz backup-

# Upload in parallel
gsutil -m cp backup-*.part gs://my-bucket/backups/2024-01-15/

# Create a manifest
gsutil ls gs://my-bucket/backups/2024-01-15/*.part | sort > manifest.txt
gsutil cp manifest.txt gs://my-bucket/backups/2024-01-15/
```

### For Faster Uploads of Large Files: Parallel Composite Upload

```bash
gsutil -o "GSUtil:parallel_composite_upload_threshold=150M" \
  cp huge-file.tar.gz gs://my-bucket/
```

This splits the file into components, uploads them in parallel, and composes them server-side. Much faster than a single stream.

### For Appending Data: Compose Pattern

```python
from google.cloud import storage

client = storage.Client()
bucket = client.bucket("my-bucket")

# Upload new chunk
new_chunk = bucket.blob("temp/new_data.log")
new_chunk.upload_from_filename("new_data.log")

# Compose with existing data
existing = bucket.blob("logs/current.log")
composed = bucket.blob("logs/current.log")

composed.compose([existing, new_chunk])

# Clean up temp
new_chunk.delete()
```

### For Large Datasets: Design for Partitioning

Don't create 5 TB objects in the first place. Partition your data:

```python
# Instead of one giant file
upload("gs://my-bucket/all-logs.jsonl.gz")  # Will hit 5 TB limit

# Partition by time
for date in dates:
    upload(f"gs://my-bucket/logs/{date}/data.jsonl.gz")  # Each file is manageable
```

## The Deeper Lesson

The 5 TB object limit forces a design choice: either keep objects under 5 TB (which is good practice anyway) or manage multi-object datasets explicitly. In practice, 5 TB objects are rare. If you're hitting this limit, it's usually a sign that your data should be partitioned — by date, by shard, by tenant, by whatever dimension makes sense for your access patterns.

The Compose API is an underused feature that enables two valuable patterns: fast parallel uploads (split, upload in parallel, compose) and pseudo-append operations (upload chunk, compose with existing). Both avoid re-uploading data, which saves time and bandwidth.

The principle: **Cloud Storage objects are immutable and bounded. Design your data model around this, rather than fighting it.** Partitioned datasets are easier to manage, cheaper to access partially, and don't hit size limits.

## Quick Reference

| Task | Command |
|------|---------|
| Max object size | 5 TiB (5,497,558,138,880 bytes) |
| Compose objects | `gsutil compose gs://BUCKET/A gs://BUCKET/B gs://BUCKET/DEST` or `gcloud storage objects compose gs://BUCKET/A gs://BUCKET/B --destination=gs://BUCKET/DEST` |
| Max components per compose | 32 |
| Compose across buckets? | No — same bucket only |
| Split a file | `split -b SIZE -d FILE PREFIX` |
| Parallel composite upload | `gsutil -o "GSUtil:parallel_composite_upload_threshold=150M" cp FILE gs://BUCKET/` |
| Check object size | `gsutil stat gs://BUCKET/OBJECT` or `gcloud storage objects describe gs://BUCKET/OBJECT` |
| MD5 hash of composed objects | Not available (empty) |
| CRC32C of composed objects | Available (matches concatenated content) |
