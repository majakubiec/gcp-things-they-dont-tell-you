# Eventual Consistency: The Operations That Can Return Stale Data

## The Symptom

You upload an object to Cloud Storage and immediately try to list the bucket contents:

```bash
gsutil cp report.csv gs://my-bucket/reports/
gsutil ls gs://my-bucket/reports/
```

The file isn't in the listing. You run `ls` again a second later, and it's there.

Or you delete an object and immediately list:

```bash
gsutil rm gs://my-bucket/reports/old-report.csv
gsutil ls gs://my-bucket/reports/
```

The deleted file is still in the listing. A second later, it's gone.

Or the scariest version: you overwrite an object and immediately read it back:

```bash
echo "version 2" | gsutil cp - gs://my-bucket/config.json
gsutil cat gs://my-bucket/config.json
```

And you get back "version 1" — the old content.

Your automation pipeline creates a file and then tries to process it in the next step. The processing step fails because the file "doesn't exist" yet. You add a `sleep 2` and it works, but you feel dirty about it.

## What You Probably Tried

You added retries or sleeps. They work most of the time, but they're a band-aid. You tried checking if the object exists with a HEAD request before reading it — that sometimes returns 404 even after a successful upload confirmed with a 200 response.

## What's Actually Happening

### Cloud Storage's Consistency Model (Post-2021)

Here's the good news first: **as of February 2021, Cloud Storage provides strong consistency for all operations.** This is a major change from the historical behavior, and many engineers (and many blog posts, Stack Overflow answers, and even older versions of this book's source material) still reference the old eventual consistency model.

The current guarantees:

| Operation | Consistency |
|-----------|------------|
| Object create (new object) | **Strongly consistent** — immediately visible |
| Object overwrite (same name) | **Strongly consistent** — reads return new version immediately |
| Object delete | **Strongly consistent** — immediately returns 404 |
| Bucket listing after create/delete | **Strongly consistent** — object appears/disappears immediately |
| Metadata update | **Strongly consistent** |
| ACL/IAM changes on objects | **Strongly consistent** |

If you're seeing inconsistent behavior today, the problem is almost certainly **not** Cloud Storage's consistency model. It's something else.

### So Why Are You Seeing Stale Data?

If Cloud Storage is strongly consistent, why do stale reads still happen in practice? Several common causes:

**1. Client-side caching**

`gsutil` and other tools can cache directory listings and object metadata. The `gsutil ls` command, in particular, uses the JSON API's list objects endpoint, which may be cached by HTTP intermediaries or the client itself.

```bash
# Force a fresh listing (bypass cache)
gsutil -h "Cache-Control: no-cache" ls gs://my-bucket/reports/
```

Or with the newer `gcloud storage` command (which replaced `gsutil`):

```bash
gcloud storage ls gs://my-bucket/reports/
```

**2. CDN or load balancer caching**

If you're accessing Cloud Storage through Cloud CDN, a CDN-enabled load balancer, or a caching proxy, the cache may serve stale content. Cloud Storage is consistent at the origin; the CDN layer adds its own caching semantics.

Check if your bucket is behind a CDN:

```bash
gcloud compute backend-buckets list
```

If your bucket is a backend for a load balancer with CDN enabled, reads may return cached content. Invalidate the cache:

```bash
gcloud compute url-maps invalidate-cdn-cache my-url-map --path="/reports/*"
```

**3. Application-level caching**

Your application may cache the result of a Storage read or listing. If you read a config file on startup and cache it in memory, updating the file in Storage doesn't update your application's copy.

**4. Parallel uploads and conditional operations**

If two processes upload to the same object simultaneously, both get a 200 response, but only one version "wins." The losing upload's data is overwritten. This isn't inconsistency — it's a race condition. Use **preconditions** to detect this:

```bash
# Upload only if the object doesn't already exist
gsutil -h "x-goog-if-generation-match:0" cp report.csv gs://my-bucket/reports/
```

If another process already created the object, this fails with a 412 Precondition Failed instead of silently overwriting.

**5. The JSON API vs XML API difference**

Cloud Storage has two APIs. Some tools use the JSON API, others use the XML API. Both are strongly consistent, but if you write via one API and read via the other, and there's any intermediary caching, you might see stale data.

### Preconditions: The Concurrency Safety Net

Cloud Storage supports preconditions on all mutating operations. These are HTTP headers that make the operation conditional:

| Header | Meaning |
|--------|---------|
| `x-goog-if-generation-match` | Only succeed if the object's generation matches this value |
| `x-goog-if-generation-not-match` | Only succeed if the object's generation does NOT match |
| `x-goog-if-metageneration-match` | Only succeed if the metadata generation matches |
| `x-goog-if-metageneration-not-match` | Only succeed if the metadata generation does NOT match |

Every object has a **generation number** — a unique, monotonically increasing ID assigned on creation or overwrite. Every metadata update increments the **metageneration number**.

```bash
# Get the current generation
gsutil stat gs://my-bucket/reports/report.csv
```

```
gs://my-bucket/reports/report.csv:
    Creation time:    Mon, 15 Jan 2024 10:30:00 GMT
    Update time:      Mon, 15 Jan 2024 10:30:00 GMT
    Storage class:    STANDARD
    Content-Length:   1234
    Content-Type:     text/csv
    Metadata:
        goog-reserved-file-mtime: 1705312200
    Generation:       1705312200123456
    Metageneration:   1
```

Use the generation for conditional updates:

```bash
# Overwrite only if the generation hasn't changed (no one else modified it)
gsutil -h "x-goog-if-generation-match:1705312200123456" \
  cp new-report.csv gs://my-bucket/reports/report.csv
```

If someone else overwrote the object between your read and your write, this fails with 412 instead of silently losing their changes. This is optimistic concurrency control — the same pattern as metadata fingerprints in Compute Engine (Chapter ch03-04).

### The Listing Consistency Detail

Bucket listings are strongly consistent for object existence (an object appears in listings immediately after creation, disappears immediately after deletion). However, there's a nuance with **listing order and pagination**.

If you list a bucket with thousands of objects and paginate through the results:

```bash
gsutil ls gs://my-bucket/** | wc -l
```

And an object is created or deleted during the pagination, the listing might or might not include the new/deleted object depending on where the pagination cursor is relative to the object's name in lexicographic order. This isn't eventual consistency — it's a snapshot isolation boundary within a paginated query. Each page is consistent, but the full listing across pages reflects changes that happened during enumeration.

For critical workflows that depend on listing completeness, use the `list-objects` API with a single non-paginated call (if the bucket is small enough) or use Cloud Storage notifications (Pub/Sub) to react to changes instead of polling with listings.

### Cloud Storage Notifications

Instead of polling for changes, subscribe to real-time notifications:

```bash
# Create a Pub/Sub notification for all object changes
gcloud storage buckets notifications create gs://my-bucket \
  --topic=projects/my-project/topics/storage-changes
```

Every object create, delete, overwrite, and metadata update generates a Pub/Sub message. This eliminates the need for listing-based change detection and avoids any consistency concerns entirely.

## The Fix

### For Pipelines: Use Preconditions and Notifications

Don't poll for object existence. Either:

1. Use the upload response as the trigger (the 200 response from `gsutil cp` means the object is immediately consistent)
2. Use Pub/Sub notifications to trigger the next pipeline step
3. Use preconditions to detect conflicts

```python
from google.cloud import storage

client = storage.Client()
bucket = client.bucket("my-bucket")
blob = bucket.blob("reports/report.csv")

# Upload with precondition: only if object doesn't exist
try:
    blob.upload_from_filename(
        "report.csv",
        if_generation_match=0,  # 0 means "object must not exist"
    )
except google.api_core.exceptions.PreconditionFailed:
    print("Object already exists — someone else created it first")
```

### For Config Files: Use Generation-Based Reads

```python
# Read with generation tracking
blob = bucket.blob("config.json")
blob.reload()  # Get current metadata
generation = blob.generation

# ... later, check if it changed ...
blob.reload()
if blob.generation != generation:
    print("Config was updated — re-reading")
    new_config = blob.download_as_text()
```

### For CDN: Set Appropriate Cache-Control

If you use CDN-backed buckets, set cache-control headers on objects that change:

```bash
gsutil setmeta -h "Cache-Control:no-cache, max-age=0" gs://my-bucket/config.json
```

Or set it at upload time:

```bash
gsutil -h "Cache-Control:no-cache" cp config.json gs://my-bucket/
```

For objects that rarely change (images, static assets), use longer cache times:

```bash
gsutil -h "Cache-Control:public, max-age=86400" cp logo.png gs://my-bucket/
```

### Remove sleeps

If you have `sleep` calls in your pipeline waiting for consistency, remove them. They're no longer needed with strong consistency. If removing them causes failures, the problem is caching (client, CDN, or application), not Cloud Storage consistency.

## The Deeper Lesson

Cloud Storage's consistency model changed in 2021, but the internet's collective memory hasn't caught up. Advice about eventual consistency in GCS is still everywhere — in blog posts, Stack Overflow answers, system design documents, and even in some official examples that predate the change.

The principle: **verify the current behavior of the system, not the historical documentation.** Cloud services evolve. What was true three years ago may not be true today. GCP's consistency model, API behavior, default settings, and even pricing change regularly.

The practical takeaway for Cloud Storage specifically: if you're seeing stale data, look at your caching layers (CDN, client libraries, application cache), not at Storage itself. And use preconditions for any workflow where concurrent writes are possible — strong consistency means you always see the latest version, but it doesn't prevent two writers from overwriting each other.

## Quick Reference

| Task | Command |
|------|---------|
| Check object generation | `gsutil stat gs://BUCKET/OBJECT` |
| Upload with precondition (new only) | `gsutil -h "x-goog-if-generation-match:0" cp FILE gs://BUCKET/OBJECT` |
| Upload with precondition (known gen) | `gsutil -h "x-goog-if-generation-match:GEN" cp FILE gs://BUCKET/OBJECT` |
| Set no-cache header | `gsutil setmeta -h "Cache-Control:no-cache, max-age=0" gs://BUCKET/OBJECT` |
| Create Pub/Sub notification | `gcloud storage buckets notifications create gs://BUCKET --topic=TOPIC` |
| List notifications | `gcloud storage buckets notifications list gs://BUCKET` |
| Invalidate CDN cache | `gcloud compute url-maps invalidate-cdn-cache MAP --path="/PATH/*"` |
| Current consistency model | Strong consistency for all operations (since Feb 2021) |
| Common stale-data causes | Client caching, CDN, application cache, race conditions |
