# Requester Pays Buckets and the Billing Surprise

## The Symptom

You're accessing a public dataset hosted on Cloud Storage. Or you're reading from a bucket owned by another team in your organization. You run:

```bash
gsutil ls gs://other-teams-bucket/data/
```

```
AccessDeniedException: 403 Bucket is requester pays bucket but no user project has been provided.
```

Or from a client library:

```python
from google.cloud import storage

client = storage.Client()
bucket = client.bucket("other-teams-bucket")
blobs = list(bucket.list_blobs())
```

```
google.api_core.exceptions.Forbidden: 403 Bucket is a requester pays bucket
but no user project has been provided.
```

You have read access to the bucket. The objects are there. But every operation fails with this "requester pays" error until you provide a billing project — at which point the operations succeed, and the costs appear on *your* bill.

## What You Probably Tried

You tried adding `--billing-project` or `-u` to the command:

```bash
gsutil -u my-project ls gs://other-teams-bucket/data/
```

It works. But now you're worried: who's paying for what? How much will this cost? Did you just accept charges for someone else's data?

## What's Actually Happening

### What Requester Pays Means

Normally, the **bucket owner** pays for all costs associated with their bucket: storage, operations (list, get, put), and egress (data transfer out of the bucket). This is the default.

With **Requester Pays** enabled, the cost model changes:

| Cost | Normal Bucket | Requester Pays Bucket |
|------|---------------|----------------------|
| Storage (per GB/month) | Bucket owner | Bucket owner |
| Operations (list, get, put) | Bucket owner | **Requester** |
| Egress (data out) | Bucket owner | **Requester** |

The bucket owner still pays for storing the data. But anyone who reads, lists, or downloads data from the bucket pays the operation and egress costs themselves.

This is used for:
- **Public datasets**: data owners share data without paying for everyone's download costs (e.g., Google's public datasets, genomics data, satellite imagery)
- **Cross-team data sharing**: when team A hosts data that team B consumes heavily, team B pays for their consumption
- **Cost allocation**: in large organizations, charge-back data access costs to the consuming team

### The Billing Project Requirement

Every request to a Requester Pays bucket must include a **billing project** — the GCP project that will be charged for the operation. Without it, the request is rejected.

The billing project must:
1. Be a valid GCP project you have access to
2. Have the Cloud Storage API enabled
3. Have billing enabled
4. You must have `serviceusage.services.use` permission on the project (included in most roles)

The billing project does NOT need to own or have any relationship to the bucket. It's purely a billing target.

### The Cost Breakdown

Cloud Storage costs for operations and egress:

| Cost Type | Approximate Rate (Standard storage, US) |
|-----------|---------------------------------------|
| Class A operations (list, create) | $0.005 per 10,000 operations |
| Class B operations (get, metadata) | $0.0004 per 10,000 operations |
| Egress (same region) | Free |
| Egress (different region, same continent) | $0.01/GB |
| Egress (inter-continent) | $0.08-0.23/GB |
| Egress (to internet) | $0.12/GB (first 1 TB/month) |

For small datasets, these costs are trivial. For large datasets, they're significant. If you download 10 TB from a Requester Pays bucket to your laptop (internet egress):

```
10,000 GB × $0.12/GB = $1,200
```

That's the bill you just accepted by providing your billing project. If you're reading the data into a GCP VM in the same region as the bucket, egress is free — only operation costs apply.

### Same-Region vs Cross-Region

The egress cost depends on where you're reading the data. If the bucket is in `us-central1` and your VM is also in `us-central1`, egress within the same region is free. If your VM is in `europe-west1`, you pay inter-continental egress.

For public datasets, Google often hosts copies in multiple regions. Check if there's a copy in your region before downloading.

### How to Enable/Disable Requester Pays

As the bucket owner:

```bash
# Enable
gcloud storage buckets update gs://my-bucket --requester-pays

# Disable
gcloud storage buckets update gs://my-bucket --no-requester-pays

# Check status
gcloud storage buckets describe gs://my-bucket --format="get(requesterPays)"
```

### The API Surface

For `gsutil`, use the `-u` flag:

```bash
gsutil -u my-billing-project ls gs://requester-pays-bucket/
gsutil -u my-billing-project cp gs://requester-pays-bucket/data.csv .
```

For `gcloud storage`:

```bash
gcloud storage ls gs://requester-pays-bucket/ --billing-project=my-billing-project
gcloud storage cp gs://requester-pays-bucket/data.csv . --billing-project=my-billing-project
```

For client libraries (Python):

```python
from google.cloud import storage

client = storage.Client()

# Option 1: Set user_project on the bucket
bucket = client.bucket("requester-pays-bucket", user_project="my-billing-project")
blobs = list(bucket.list_blobs())

# Option 2: Set it on the client
client = storage.Client(project="my-billing-project")
# This sets the default project but doesn't automatically set user_project
# You still need to set user_project on the bucket object
```

For REST API:

```bash
curl -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  "https://storage.googleapis.com/storage/v1/b/requester-pays-bucket/o?userProject=my-billing-project"
```

### The Signed URL Complication

Signed URLs (Chapter ch04-03) for Requester Pays buckets must include the `userProject` query parameter:

```python
url = blob.generate_signed_url(
    version="v4",
    expiration=datetime.timedelta(hours=1),
    method="GET",
    query_parameters={"userProject": "my-billing-project"},
)
```

If the `userProject` is missing from the signed URL, the request fails with the "no user project" error, even though the URL's signature is valid.

### Terraform Considerations

If Terraform manages resources in a Requester Pays bucket (like uploading objects), you need to specify the billing project:

```hcl
provider "google" {
  project               = "my-project"
  user_project_override = true  # Use project for billing on requester-pays
}
```

Or per-resource:

```hcl
resource "google_storage_bucket_object" "data" {
  bucket  = "requester-pays-bucket"
  name    = "data.csv"
  source  = "data.csv"

  # Terraform's google provider handles requester-pays via the provider's project
}
```

### The Accidental Requester Pays Trap

Sometimes engineers enable Requester Pays on a bucket without realizing the implications for other teams:

1. Team A creates a shared data bucket
2. Team A enables Requester Pays to track consumption costs
3. Team B's pipeline, which reads from the bucket, starts failing because it doesn't specify a billing project
4. Team B adds `-u their-project` and their costs increase unexpectedly
5. Team B complains; Team A didn't communicate the change

If you're enabling Requester Pays on a bucket that others access, **communicate the change first.** Publish the bucket's Requester Pays status in your documentation. Consider providing a helper script or documentation snippet for consumers.

## The Fix

### For Consumers: Always Specify a Billing Project

```bash
# Set it as a default for all gsutil commands
gsutil -u my-billing-project COMMAND

# Or set it in .boto
echo -e "[GSUtil]\ndefault_project_id = my-billing-project" >> ~/.boto
```

For `gcloud`:

```bash
gcloud config set billing/quota_project my-billing-project
```

### For Bucket Owners: Monitor Consumption

Enable Cloud Storage request logs or use Cloud Monitoring to track:

```bash
# Check bucket billing in the billing console
# Filter by bucket name and look for storage operations/egress
```

### Minimize Egress Costs

1. **Process data in the same region** as the bucket. Run your VM or Dataflow job in the bucket's region. Same-region egress is free.

2. **Use Cloud Storage JSON API with field selection** to download only the metadata you need, not full objects:

    ```bash
    curl "https://storage.googleapis.com/storage/v1/b/BUCKET/o?fields=items(name,size)&userProject=PROJECT" \
      -H "Authorization: Bearer $(gcloud auth print-access-token)"
    ```

3. **Cache data locally** after the first download. Don't re-download the same objects repeatedly.

4. **Use `gcloud storage rsync`** to only download changed files:

    ```bash
    gcloud storage rsync gs://requester-pays-bucket/data/ /local/data/ \
      --billing-project=my-billing-project
    ```

### Check if a Bucket is Requester Pays Before Accessing

```bash
gcloud storage buckets describe gs://unknown-bucket --format="get(requesterPays)"
```

If `True`, you know to include a billing project.

## The Deeper Lesson

Requester Pays is a cost-allocation mechanism, not a security mechanism. It doesn't change who can access the data — IAM controls that. It changes who pays for the access.

The confusion arises because the "no user project" error looks like a permissions error (403), and engineers debug it as a permissions problem. It's not — it's a billing problem. You have access; you just need to tell Google who to charge.

The broader principle in GCP billing: **costs can be incurred by actions you didn't explicitly authorize.** If someone gives you read access to a Requester Pays bucket containing 50 TB, and you download it all, you get the egress bill. The access was granted (IAM), and the cost allocation was defined (Requester Pays). Neither party did anything wrong — but if you didn't know the bucket was Requester Pays, the bill is a surprise.

Always check the Requester Pays status of shared buckets before building pipelines that access them. And always estimate the egress costs before downloading large datasets, especially across regions or to the internet. See Chapter ch09-03 for a broader treatment of egress cost surprises.

## Quick Reference

| Task | Command |
|------|---------|
| Check if bucket is Requester Pays | `gcloud storage buckets describe gs://BUCKET --format="get(requesterPays)"` |
| Enable Requester Pays (owner) | `gcloud storage buckets update gs://BUCKET --requester-pays` |
| Disable Requester Pays (owner) | `gcloud storage buckets update gs://BUCKET --no-requester-pays` |
| Access with gsutil | `gsutil -u BILLING_PROJECT COMMAND gs://BUCKET/...` |
| Access with gcloud storage | `gcloud storage COMMAND gs://BUCKET/... --billing-project=PROJECT` |
| Set default billing project (gsutil) | Add `default_project_id = PROJECT` in `[GSUtil]` section of `~/.boto` |
| Set default billing project (gcloud) | `gcloud config set billing/quota_project PROJECT` |
| Python: set user_project | `bucket = client.bucket("BUCKET", user_project="PROJECT")` |
| REST API parameter | `?userProject=PROJECT` |
| Signed URL parameter | Include `userProject` in query parameters |
| Storage cost (requester) | Operations + egress |
| Storage cost (owner) | Storage only |
| Same-region egress | Free |
| Internet egress | ~$0.12/GB (first 1 TB/month) |
