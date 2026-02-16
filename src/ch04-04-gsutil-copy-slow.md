# Why Your gsutil Copy Is Slow (Parallelism, Sliced Uploads, and the Composing Trick)

## The Symptom

You need to upload 500 GB of data to Cloud Storage. You start the transfer:

```bash
gsutil cp -r /data/exports/ gs://my-bucket/exports/
```

The first file starts uploading at 50 MB/s. Not bad, but with 500 GB, that's almost 3 hours. You have a VM with a 32 Gbps network interface. At full bandwidth, this should take 2 minutes. You're using 1.2% of your available bandwidth.

Or you're downloading a single large file:

```bash
gsutil cp gs://my-bucket/huge-dataset.tar.gz /data/
```

It downloads at 100 MB/s. Respectable, but still nowhere near your network capacity. The transfer is single-threaded, and you know the VM can do better.

## What You Probably Tried

You ran multiple `gsutil cp` commands in parallel from different terminals. That helped for uploading many files, but for a single large file, you're still limited by one connection.

You might have heard about `gsutil -m` for parallel operations and tried it, but the improvement wasn't as dramatic as expected.

## What's Actually Happening

### Default gsutil Behavior

By default, `gsutil cp` operates with conservative settings:

- **Single-threaded**: one file at a time, one connection per file
- **No slicing**: large files are uploaded as a single stream
- **No parallel composite uploads**: disabled by default
- **Resumable uploads**: enabled for files >8 MB (adds overhead but provides restart capability)

These defaults are safe and reliable but slow. They're optimized for correctness over throughput.

### The -m Flag: Multi-threaded Operations

The `-m` flag enables multi-threaded execution for operations involving multiple files:

```bash
gsutil -m cp -r /data/exports/ gs://my-bucket/exports/
```

With `-m`, `gsutil` uploads multiple files simultaneously. The number of parallel threads is controlled by two settings in `.boto`:

```ini
# ~/.boto or /etc/boto.cfg
[GSUtil]
parallel_thread_count = 24      # Threads per process
parallel_process_count = 12     # Parallel processes
```

The default is typically 4 threads and 1 process. With the settings above, you get 24 × 12 = 288 parallel streams. This saturates your network much better when uploading many files.

**But `-m` doesn't help with single large files.** A single 100 GB file is still one upload stream, even with `-m`. You need sliced uploads for that.

### Sliced Object Downloads

For downloads, `gsutil` supports slicing a large file into parallel range requests:

```ini
# ~/.boto
[GSUtil]
sliced_object_download_threshold = 150M
sliced_object_download_max_components = 8
```

With these settings, any file over 150 MB is downloaded in 8 parallel slices. Each slice is a separate HTTP range request. The slices are reassembled into the final file locally. This can dramatically improve single-file download speed.

You can verify it's working:

```bash
gsutil -D cp gs://my-bucket/huge-file.tar.gz /data/ 2>&1 | grep -i slice
```

### Parallel Composite Uploads: The Big Gun

For uploads of single large files, `gsutil` supports **parallel composite uploads**:

```ini
# ~/.boto
[GSUtil]
parallel_composite_upload_threshold = 150M
parallel_composite_upload_component_size = 50M
```

With this enabled, `gsutil` splits a large file into 50 MB components, uploads them in parallel, and then uses the [Compose API](https://cloud.google.com/storage/docs/composing-objects) to combine them into the final object server-side. No data is re-transferred — the compose is a metadata operation.

This is dramatically faster for large files. A 10 GB file with 50 MB components means 200 parallel uploads. On a VM with sufficient bandwidth, the upload can complete in a fraction of the time.

**The catch**: parallel composite uploads create temporary component objects in the bucket (named like `OBJECT_.gstmp_COMPONENT_N`). If the upload fails partway through, these orphan components remain and take up space. `gsutil` tries to clean them up, but if the process is killed, they're left behind.

**The CRC32C catch**: the final composed object has a CRC32C checksum that's different from the CRC32C of the original local file. This is because the composed object's checksum is computed differently (it's the checksum of the composition, not the original data). `gsutil` handles this correctly for integrity verification, but third-party tools that check CRC32C against the local file will report a mismatch.

Also note: parallel composite uploads are **not supported** for objects with customer-managed encryption keys (CMEK) or customer-supplied encryption keys (CSEK).

### gcloud storage: The Modern Alternative

Google recommends `gcloud storage` as the successor to `gsutil`. It has better defaults and performance:

```bash
gcloud storage cp -r /data/exports/ gs://my-bucket/exports/
```

`gcloud storage` automatically:
- Uses parallel threads for multi-file operations
- Uses sliced uploads/downloads for large files
- Has better default tuning for modern network speeds
- Supports resumable transfers

### The Transfer Service: For Really Big Moves

For transfers in the hundreds of GB to TB range, consider the **Storage Transfer Service**:

```bash
gcloud transfer jobs create \
  gs://source-bucket gs://destination-bucket \
  --schedule-starts=2024-01-15T10:00:00Z
```

Or for on-premises to GCS, use the **Transfer Service for On-Premises Data**:

```bash
gcloud transfer agents install --pool=my-transfer-pool
```

Storage Transfer Service runs on Google's infrastructure, handles retries, checksums, and bandwidth throttling, and can run on a schedule.

### Network Considerations

Even with optimal `gsutil` settings, your transfer speed is bounded by:

**1. VM network bandwidth**

The network bandwidth scales with the number of vCPUs:

| Machine Type | Max Egress Bandwidth |
|-------------|---------------------|
| e2-micro (2 vCPU shared) | 1 Gbps |
| e2-standard-4 (4 vCPU) | 8 Gbps |
| e2-standard-8 (8 vCPU) | 16 Gbps |
| n2-standard-32 (32 vCPU) | 32 Gbps |
| n2-standard-80 (80 vCPU) | 50 Gbps (with Tier_1 networking) |

If you're on an e2-micro and wondering why your transfer is slow, the network is the bottleneck, not `gsutil`.

**2. Persistent Disk throughput**

If you're reading from or writing to a Persistent Disk, disk throughput may be the bottleneck. PD-SSD throughput scales with disk size:

```bash
# Check disk throughput capacity
gcloud compute disks describe my-disk --zone=us-central1-a \
  --format="get(provisionedThroughput)"
```

A 500 GB pd-ssd provides about 240 MB/s read and 240 MB/s write. If your network can do 4 GB/s but your disk only does 240 MB/s, the disk is the bottleneck.

**3. Object size distribution**

Many small files are much slower to transfer than a few large files, regardless of parallelism. Each object creation requires an HTTP request, authentication, and metadata storage. Uploading 1,000,000 files of 1 KB each (1 GB total) is far slower than uploading one 1 GB file.

For many small files, consider:
- Tarring them into larger archives before upload
- Using `gcloud storage` with maximum parallelism
- Using Transfer Service (which optimizes for small files)

### The .boto Configuration File

The full set of performance-relevant `gsutil` settings:

```ini
# ~/.boto

[GSUtil]
# Multi-threading
parallel_thread_count = 24
parallel_process_count = 8

# Sliced downloads
sliced_object_download_threshold = 150M
sliced_object_download_max_components = 8
sliced_object_download_component_size = 50M

# Parallel composite uploads
parallel_composite_upload_threshold = 150M
parallel_composite_upload_component_size = 50M

# Resumable upload threshold
resumable_threshold = 8M

# HTTP connection settings
http_socket_send_buffer_size = 262144
http_socket_recv_buffer_size = 262144

# Task estimation (reduces overhead for large directory copies)
task_estimation_threshold = 0
```

## The Fix

### For Many Files: Use -m and Tune Parallelism

```bash
gsutil -m -o "GSUtil:parallel_thread_count=24" -o "GSUtil:parallel_process_count=8" \
  cp -r /data/ gs://my-bucket/data/
```

### For Single Large Files: Enable Parallel Composite Upload

```bash
gsutil -o "GSUtil:parallel_composite_upload_threshold=150M" \
  cp huge-file.tar.gz gs://my-bucket/
```

### For Downloads: Enable Sliced Downloads

```bash
gsutil -o "GSUtil:sliced_object_download_threshold=150M" \
  -o "GSUtil:sliced_object_download_max_components=8" \
  cp gs://my-bucket/huge-file.tar.gz /data/
```

### Use gcloud storage for Better Defaults

```bash
# Just works with good defaults
gcloud storage cp -r /data/ gs://my-bucket/data/
```

### For Bulk Transfers: Use Transfer Service

```bash
# Between buckets
gcloud transfer jobs create gs://source/ gs://dest/

# From on-premises
gcloud transfer agents install --pool=my-pool
gcloud transfer jobs create posix:///data/ gs://dest/ --source-agent-pool=my-pool
```

### Verify Transfer Integrity

After any large transfer, verify checksums:

```bash
# Verify all objects match local files
gsutil -m rsync -n -d /data/ gs://my-bucket/data/
```

The `-n` flag is dry-run (shows what would change). If the output is empty, all files match.

## The Deeper Lesson

`gsutil` (and `gcloud storage`) defaults prioritize safety and simplicity over speed. For casual use, the defaults are fine. For production data pipelines, the defaults leave 90%+ of your available bandwidth unused.

The performance tuning principle: **identify the bottleneck before tuning.** Is it single-thread bandwidth? Add parallelism. Is it many small files? Reduce per-file overhead. Is it disk throughput? Use a larger/faster disk. Is it network bandwidth? Use a bigger VM. Tuning `gsutil` parameters when the bottleneck is disk throughput won't help.

The migration path: `gsutil` → `gcloud storage` → Storage Transfer Service, in order of increasing throughput and operational overhead. Use the simplest tool that meets your performance requirements.

## Quick Reference

| Task | Command |
|------|---------|
| Multi-threaded copy | `gsutil -m cp -r SOURCE DEST` |
| Set parallel threads | `-o "GSUtil:parallel_thread_count=24"` |
| Enable parallel composite upload | `-o "GSUtil:parallel_composite_upload_threshold=150M"` |
| Enable sliced download | `-o "GSUtil:sliced_object_download_threshold=150M"` |
| Use gcloud storage (recommended) | `gcloud storage cp -r SOURCE DEST` |
| Create transfer job | `gcloud transfer jobs create SOURCE DEST` |
| Verify transfer integrity | `gsutil -m rsync -n -d LOCAL gs://BUCKET/` |
| Check VM network bandwidth | Scales with vCPU count (see docs) |
| Check disk throughput | `gcloud compute disks describe DISK --zone=ZONE` |
| .boto config location | `~/.boto` or `/etc/boto.cfg` |
