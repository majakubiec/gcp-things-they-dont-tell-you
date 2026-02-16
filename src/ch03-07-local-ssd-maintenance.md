# Local SSD Data Doesn't Survive Maintenance Events

## The Symptom

You're running a high-performance application — maybe Elasticsearch, Redis, or a machine learning training job — on a VM with local SSDs for the IOPS. You chose local SSDs because they offer 680,000 read IOPS and sub-100μs latency, compared to Persistent Disk's ~100,000 IOPS at higher latency.

The application has been running for weeks. You've accumulated indices, caches, or training checkpoints on the local SSD. Then one morning:

```bash
ls /mnt/local-ssd/data/
```

Empty. Everything is gone. The VM is running. It didn't reboot (you check `uptime` — 25 days). The persistent disk is fine. But the local SSD was wiped.

You check Cloud Logging:

```
resource.type="gce_instance"
protoPayload.methodName="v1.compute.instances.migrateOnHostMaintenance"
```

A live migration happened. Your VM was transparently moved to new hardware. The persistent disks came with it. The local SSDs did not.

## What You Probably Tried

You assumed local SSDs behaved like persistent disks — that they were attached to the VM and followed it wherever it went. The word "attached" in the documentation encourages this mental model. But local SSDs aren't attached to the VM in the same way persistent disks are. They're attached to the **physical host**. The VM is a guest on that host. When the guest moves, the local disks stay behind.

## What's Actually Happening

### Local SSDs vs Persistent Disks

| Property | Local SSD | Persistent Disk (pd-ssd) |
|----------|-----------|-------------------------|
| Physical location | On the host machine | Network-attached (Google's storage backend) |
| IOPS (read) | Up to 680,000 | Up to 100,000 |
| Latency | Sub-100μs | Sub-1ms |
| Survives VM stop/start | **No** | Yes |
| Survives VM reset | **Yes** (same host) | Yes |
| Survives live migration | **No** | Yes |
| Survives host maintenance | **No** | Yes |
| Survives preemption | **No** | Yes |
| Snapshots supported | **No** | Yes |
| Can be detached and reattached | **No** | Yes |
| Data encrypted at rest | Yes (automatic) | Yes (automatic) |
| Redundancy | **None** (single physical device) | Replicated across zones |
| Max per VM | 24 (depending on machine type) | 128 |
| Fixed size per device | 375 GB | Configurable (10 GB to 64 TB) |

The key column: "Survives live migration: No." This is the gotcha.

### Every Event That Destroys Local SSD Data

1. **Live migration** (host maintenance for non-Spot VMs)
2. **VM stop** (gcloud compute instances stop)
3. **VM suspend**
4. **Preemption** (Spot/preemptible VMs)
5. **Host failure** (the physical machine dies)
6. **VM deletion**

Events that **preserve** local SSD data:
1. **VM reset** (hard reboot, same host)
2. **OS-level reboot** (`sudo reboot`, same host)
3. **Application restart** (obviously)

The only way local SSD data survives is if the VM stays on the same physical host. Any operation that moves the VM to a different host destroys the data.

### The Live Migration + Local SSD Interaction

For VMs **without** local SSDs, the default host maintenance behavior is `MIGRATE` — live migration. The VM moves transparently.

For VMs **with** local SSDs, the default behavior depends on the machine type and configuration. Historically, VMs with local SSDs were set to `TERMINATE` on maintenance (stop and restart, losing local SSD data). More recently, GCP introduced live migration support for some local SSD configurations, but with a catch: **the local SSDs are recreated empty on the new host.**

So even when live migration is used for VMs with local SSDs, the data is still lost. The VM stays "running" (no reboot), but the local SSD mount points become empty or show a fresh filesystem.

Check your VM's current maintenance behavior:

```bash
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(scheduling.onHostMaintenance)"
```

- `MIGRATE`: VM will be live migrated (local SSDs wiped but VM stays running)
- `TERMINATE`: VM will be stopped and restarted (local SSDs obviously gone)

### How Often Does Maintenance Happen?

Google doesn't publish maintenance frequency, but in practice:

- Host maintenance events happen **several times per year** per host
- The frequency varies by zone and machine type
- You'll see more events if your VM has been running for months
- Security patches (like Spectre/Meltdown mitigations) can cause waves of maintenance

For a VM that runs 24/7, expect local SSD data loss events at least a few times per year. If you're using local SSDs as your primary data store, this is unacceptable.

### TRIM and Formatting After Migration

After a live migration wipes local SSDs, the devices are presented as fresh, unformatted block devices. If your application expects a formatted filesystem with data, it will encounter errors:

```
mount: /dev/sdb: can't read superblock
```

Your startup or recovery script needs to handle this:

```bash
#!/bin/bash
DEVICE=/dev/sdb
MOUNT=/mnt/local-ssd

# Check if the device has a filesystem
if ! blkid $DEVICE > /dev/null 2>&1; then
  echo "Local SSD is unformatted — formatting and mounting"
  mkfs.ext4 -F $DEVICE
fi

mount -o discard,defaults $DEVICE $MOUNT
```

### The RAID Configuration Wrinkle

Many workloads stripe multiple local SSDs into a RAID-0 array for maximum throughput:

```bash
mdadm --create /dev/md0 --level=0 --raid-devices=4 \
  /dev/nvme0n1 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
mkfs.ext4 -F /dev/md0
mount /dev/md0 /mnt/local-ssd
```

After a maintenance event, the RAID array is destroyed because all member devices are wiped. The `mdadm` configuration in `/etc/mdadm/mdadm.conf` still references the array, but the devices are blank. On reboot, the array fails to assemble, and the mount fails.

Your recovery script needs to detect this and rebuild the array:

```bash
#!/bin/bash
if ! mdadm --detail /dev/md0 > /dev/null 2>&1; then
  echo "RAID array missing — rebuilding"
  mdadm --create /dev/md0 --level=0 --raid-devices=4 --force \
    /dev/nvme0n1 /dev/nvme0n2 /dev/nvme0n3 /dev/nvme0n4
  mkfs.ext4 -F /dev/md0
fi
mount -o discard,defaults /dev/md0 /mnt/local-ssd
```

## The Fix

### Rule 1: Never Store Irreplaceable Data on Local SSDs

This is the foundational rule. Local SSDs are for:
- Caches (can be rebuilt from a source of truth)
- Scratch/temp space (intermediate computation results)
- Buffers (write-ahead logs that are replicated elsewhere)
- Working sets (data that's also stored on Persistent Disk or Cloud Storage)

Local SSDs are NOT for:
- Primary database storage
- The only copy of any data
- State that can't be reconstructed

### Rule 2: Implement Automatic Recovery

Your VM should automatically detect empty local SSDs and rebuild:

```bash
#!/bin/bash
# startup-script or systemd service

LOCAL_SSD_MOUNT=/mnt/local-ssd
DEVICE=/dev/nvme0n1

# Format if needed
if ! blkid $DEVICE > /dev/null 2>&1; then
  mkfs.ext4 -F $DEVICE
fi

# Mount
mount -o discard,defaults,nobarrier $DEVICE $LOCAL_SSD_MOUNT

# Check if data needs to be restored
if [ ! -f $LOCAL_SSD_MOUNT/.initialized ]; then
  echo "Rebuilding local SSD cache..."
  
  # Restore from Persistent Disk or Cloud Storage
  gsutil -m rsync -r gs://my-bucket/cache/ $LOCAL_SSD_MOUNT/cache/
  # Or: rsync -av /mnt/persistent/data/ $LOCAL_SSD_MOUNT/data/
  
  touch $LOCAL_SSD_MOUNT/.initialized
  echo "Local SSD cache rebuilt"
fi
```

### Rule 3: Periodically Back Up to Persistent Storage

For data that accumulates on local SSDs (like search indices or ML checkpoints):

```bash
# Cron job: every 15 minutes, sync local SSD to Cloud Storage
*/15 * * * * gsutil -m rsync -r /mnt/local-ssd/indices/ gs://my-bucket/indices-backup/
```

Or use a background sync process:

```python
import time
import subprocess

while True:
    subprocess.run([
        "gsutil", "-m", "rsync", "-r",
        "/mnt/local-ssd/data/",
        "gs://my-bucket/data-backup/"
    ])
    time.sleep(300)  # Every 5 minutes
```

### Rule 4: Use Persistent Disk (pd-ssd) When Durability Matters More Than Latency

For many workloads, `pd-ssd` provides sufficient performance:

```bash
gcloud compute instances create my-vm \
  --zone=us-central1-a \
  --create-disk=name=data-disk,size=500GB,type=pd-ssd,auto-delete=no
```

`pd-ssd` gives you:
- Up to 100,000 IOPS (per disk, more with multiple disks)
- Sub-millisecond latency
- Survives all VM events
- Snapshots, resizing, cross-zone attachment
- Automatic replication

For the 10x IOPS difference to matter, your workload needs to actually be I/O-bound at the Persistent Disk level. Many applications that "need local SSDs" actually don't — they're CPU-bound or memory-bound, and the I/O difference is irrelevant.

Profile your actual I/O before choosing local SSDs:

```bash
# Monitor disk I/O from inside the VM
iostat -x 5
```

### Rule 5: Consider Hyperdisk

For workloads that need higher IOPS than `pd-ssd` but also need durability, **Hyperdisk Extreme** offers up to 350,000 IOPS with the durability guarantees of persistent storage. It's more expensive than `pd-ssd` but cheaper than the operational cost of managing local SSD recovery.

## The Deeper Lesson

Local SSDs are the fastest storage option in GCP and the most operationally dangerous. The performance characteristics (680K IOPS, sub-100μs latency) are seductive, especially for engineers coming from bare-metal environments where local disks are the default.

The mental model shift: **in cloud computing, "local" means "ephemeral."** The disk is physically local to the host, and the VM's relationship to the host is temporary. Any event that changes the host-VM relationship destroys the local storage.

This is a fundamental trade-off in cloud architecture: **performance vs durability is a spectrum, not a binary choice.** Local SSD is at the high-performance, low-durability end. Persistent Disk is in the middle. Cloud Storage is at the high-durability, higher-latency end. Choose the right point on the spectrum for each data category in your application.

The safest pattern: use local SSDs as a cache layer in front of durable storage. The cache provides the performance. The durable storage provides the safety. When the cache is wiped, it rebuilds automatically from the durable layer. This is how production systems at Google itself work — local storage is always treated as a cache, never as the source of truth.

## Quick Reference

| Task | Command |
|------|---------|
| Create VM with local SSD | `gcloud compute instances create VM --zone=ZONE --local-ssd=interface=NVME,size=375` |
| Check local SSD devices (inside VM) | `ls /dev/nvme0n*` or `lsblk` |
| Format local SSD | `mkfs.ext4 -F /dev/nvme0n1` |
| Mount with TRIM support | `mount -o discard,defaults /dev/nvme0n1 /mnt/local-ssd` |
| Create RAID-0 from local SSDs | `mdadm --create /dev/md0 --level=0 --raid-devices=N /dev/nvme0n*` |
| Check maintenance policy | `gcloud compute instances describe VM --zone=ZONE --format="get(scheduling.onHostMaintenance)"` |
| Local SSD size | 375 GB per device (fixed) |
| Max local SSDs per VM | Varies by machine type (up to 24) |
| Survives live migration? | No (data wiped) |
| Survives stop/start? | No (data wiped) |
| Survives reset? | Yes (same host) |
| Survives preemption? | No (data wiped) |
| Alternative for high IOPS + durability | Hyperdisk Extreme (up to 350K IOPS) |
