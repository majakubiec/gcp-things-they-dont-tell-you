# The Difference Between Stop+Start vs Reset (and Why It Matters for Disks)

## The Symptom

Your production VM is misbehaving — high CPU, unresponsive application, maybe a kernel issue. You need to restart it. You have two options in `gcloud`:

```bash
# Option A
gcloud compute instances reset my-vm --zone=us-central1-a

# Option B
gcloud compute instances stop my-vm --zone=us-central1-a
gcloud compute instances start my-vm --zone=us-central1-a
```

You pick one. The VM restarts. But depending on which one you picked:

- Your ephemeral external IP might have changed (or not)
- Your local SSD data might be gone (or not... actually, it's gone either way, but for different reasons)
- The VM might be running on different hardware (or the same)
- The startup script might have run (or it ran but with different metadata)
- Your disk might have been silently resized (or not)

Or worse: you stop+start a VM and discover that it won't start at all because the machine type you were using is no longer available in that zone, or the VM lands on hardware that doesn't support your accelerator configuration.

## What You Probably Tried

You used whichever option seemed obvious. `reset` sounds like "restart this machine" and `stop` + `start` sounds like "turn it off and on again." They feel interchangeable. They're not.

## What's Actually Happening

### Reset: Reboot on the Same Hardware

`gcloud compute instances reset` is the equivalent of pressing the hardware reset button on a physical machine. It performs an **ungraceful reboot**:

1. The VM's virtual hardware is reset (CPU, memory cleared)
2. The VM reboots on the **same physical host**
3. The boot disk is intact (it's a persistent disk, not affected by reset)
4. The OS goes through a full boot sequence
5. Startup scripts run again

What **stays the same** after reset:
- Physical host (same hardware)
- Ephemeral external IP
- Internal IP
- Local SSD data (**preserved** — this is the key difference)
- Attached persistent disks (intact, but unflushed writes in the OS cache may be lost)
- Machine type, scheduling policy, all instance config

What's **lost** after reset:
- In-memory state
- Unflushed disk writes (reset doesn't trigger a clean shutdown — the OS doesn't get a chance to flush buffers)
- Running processes

**Warning**: `reset` is **not** a graceful reboot. It does not send SIGTERM to processes. It does not run shutdown scripts. It does not unmount filesystems cleanly. It's the equivalent of pulling the power cord. If your application has unflushed writes, they may be lost or the filesystem may need recovery (fsck) on reboot.

For a graceful reboot, SSH into the VM and run:

```bash
sudo reboot
```

This sends SIGTERM to processes, unmounts filesystems, runs shutdown scripts, and then restarts the OS — all on the same hardware, preserving the same properties as `reset` but cleanly.

### Stop + Start: Deallocate and Reallocate

`gcloud compute instances stop` followed by `start` is fundamentally different:

**Stop:**
1. A graceful shutdown is attempted (ACPI shutdown signal sent to the OS)
2. The OS has a window to shut down cleanly (typically 90 seconds)
3. If the OS doesn't shut down in time, the VM is forcibly stopped
4. The VM is **deallocated** — it releases its physical host
5. Persistent disks remain attached (but the VM no longer occupies the host)
6. Billing for the VM stops (persistent disk billing continues)

**Start:**
1. The scheduler finds a physical host with available capacity
2. The VM may land on a **different physical host** than before
3. The VM boots from scratch
4. Startup scripts run
5. Billing resumes

What **changes** after stop+start:
- Physical host (may be different hardware)
- Ephemeral external IP (**new IP assigned**)
- Local SSD data (**destroyed** — local SSDs are tied to the physical host)
- The host may have different characteristics (newer CPU stepping, different microcode)

What **stays the same** after stop+start:
- Static external IP (if assigned)
- Internal IP
- Persistent disk data (fully preserved)
- Machine type, scheduling policy, all instance config (unless you changed them while stopped)

### The Complete Comparison

| Behavior | Reset | Sudo Reboot | Stop + Start |
|----------|-------|-------------|-------------|
| Graceful shutdown? | No (hard reset) | Yes (SIGTERM, clean unmount) | Yes (ACPI shutdown) |
| Shutdown scripts run? | No | Yes | Yes |
| Same physical host? | Yes | Yes | No (may change) |
| Ephemeral external IP? | Preserved | Preserved | **New IP** |
| Local SSD data? | Preserved | Preserved | **Destroyed** |
| In-memory state? | Lost | Lost | Lost |
| Unflushed disk writes? | **May be lost** | Flushed before reboot | Flushed during shutdown |
| Startup scripts run? | Yes (on reboot) | Yes (on reboot) | Yes (on boot) |
| Billing interruption? | No | No | Yes (VM billing stops while stopped) |
| Can change machine type while stopped? | N/A | N/A | **Yes** |

### When Stop+Start Fails

Stop+start can fail on start if:

1. **No capacity**: the zone doesn't have available hosts for your machine type. This is rare for standard machine types but common for GPU-attached instances or custom machine types.

```
ERROR: (gcloud.compute.instances.start) Could not fetch resource:
 - The zone 'projects/my-project/zones/us-central1-a' does not have enough resources available to fulfill the request.
```

2. **Resource policy conflict**: if the VM has a sole-tenant node affinity or placement policy, the required node might not be available.

3. **Quota exhaustion**: if you've used up your CPU or GPU quota since stopping the VM.

Reset never has these problems because the VM stays on the same host.

### The Local SSD Caveat

This is the most important behavioral difference. Local SSDs are physically attached to the host machine. They provide very high IOPS and low latency, but:

- **Reset**: local SSD data **survives** (same host, same physical disk)
- **Stop+Start**: local SSD data is **destroyed** (the VM moves to a new host with different physical disks)
- **Live migration**: local SSD data is **destroyed** (the VM moves to a new host)

Wait — live migration destroys local SSD data? Yes. For VMs with local SSDs, the migration process doesn't include the local SSD data (it's too large to copy in real-time). The local SSDs are recreated empty on the new host. This is covered in detail in Chapter ch03-07.

### The "Change While Stopped" Trick

One advantage of stop+start: you can modify certain instance properties while the VM is stopped. You can't do this with a reset (the VM stays on the same hardware, so hardware-dependent properties can't change).

Properties you can change while stopped:
- Machine type
- Access scopes (Chapter ch01-01)
- Attached service account
- Minimum CPU platform
- Accelerators (GPUs)
- Disk configuration (add/remove persistent disks)

```bash
gcloud compute instances stop my-vm --zone=us-central1-a

# Change machine type
gcloud compute instances set-machine-type my-vm \
  --zone=us-central1-a \
  --machine-type=e2-standard-8

# Change scopes
gcloud compute instances set-service-account my-vm \
  --zone=us-central1-a \
  --scopes=cloud-platform

gcloud compute instances start my-vm --zone=us-central1-a
```

### Suspend and Resume

There's a third option that's less commonly known: **suspend**.

```bash
gcloud compute instances suspend my-vm --zone=us-central1-a
gcloud compute instances resume my-vm --zone=us-central1-a
```

Suspend saves the VM's memory state to persistent disk and deallocates the VM. Resume restores the memory state and resumes execution. The VM continues from exactly where it left off — in-memory state is preserved.

| Behavior | Suspend + Resume |
|----------|-----------------|
| In-memory state? | **Preserved** |
| Ephemeral external IP? | **New IP** (deallocated during suspend) |
| Local SSD data? | **Destroyed** |
| Billing? | Reduced (no VM charge, but disk charge + suspend storage charge) |
| Physical host? | May change |

Suspend is useful for development VMs that you want to pause without losing state, but the local SSD and ephemeral IP caveats apply.

## The Fix

### Choosing the Right Restart Method

| Situation | Use |
|-----------|-----|
| Application hung, need quick restart | `sudo reboot` (graceful) or `reset` (hard) |
| Need to change machine type or scopes | Stop + Start |
| Need to preserve ephemeral IP | `reset` or `sudo reboot` |
| Need to preserve local SSD data | `reset` or `sudo reboot` — **never** stop+start |
| Need a clean filesystem state | `sudo reboot` (graceful shutdown flushes writes) |
| Want to save costs while VM is idle | Stop (billing pauses) |
| Need to preserve in-memory state | Suspend + Resume |

### Protect Against Unflushed Writes on Reset

If you must use `reset` (e.g., the VM is completely unresponsive to SSH):

```bash
# After reset, check filesystem health
gcloud compute ssh my-vm --zone=us-central1-a -- "sudo dmesg | grep -i 'error\|corrupt\|recovery\|fsck'"
```

For ext4 filesystems (the default on most GCP images), journaling usually handles recovery automatically. But if you're using local SSDs without proper filesystem configuration, data corruption after a hard reset is possible.

### Always Use Persistent Disks for Important Data

If your workload uses local SSDs for performance, treat them as ephemeral cache:

```bash
# On startup, rebuild local SSD data from persistent storage
rsync -av /mnt/persistent/data/ /mnt/local-ssd/data/

# Periodically flush important data back
while true; do
  rsync -av /mnt/local-ssd/results/ /mnt/persistent/results/
  sleep 60
done
```

## The Deeper Lesson

"Restart a VM" is not a single operation — it's at least four different operations (reset, reboot, stop+start, suspend+resume), each with different guarantees about state preservation, hardware placement, and IP addressing. The choice matters for data integrity, availability, and cost.

The principle: **know what you're preserving and what you're sacrificing with each restart method.** In particular:

- If local SSD data matters: never stop+start
- If a stable IP matters: never stop+start (unless you have a static IP)
- If clean filesystem state matters: never hard reset
- If you need to change hardware config: stop+start is the only option

Most production workloads should be designed to tolerate any restart method — persistent disks for data, static IPs or DNS for addressing, idempotent startup scripts for configuration. If your workload is sensitive to the restart method, that's a design smell that should be addressed.

## Quick Reference

| Task | Command |
|------|---------|
| Hard reset (same host) | `gcloud compute instances reset VM --zone=ZONE` |
| Graceful reboot (from inside) | `sudo reboot` |
| Stop (deallocate) | `gcloud compute instances stop VM --zone=ZONE` |
| Start (reallocate) | `gcloud compute instances start VM --zone=ZONE` |
| Suspend (save memory) | `gcloud compute instances suspend VM --zone=ZONE` |
| Resume | `gcloud compute instances resume VM --zone=ZONE` |
| Change machine type (while stopped) | `gcloud compute instances set-machine-type VM --zone=ZONE --machine-type=TYPE` |
| Reset preserves ephemeral IP? | Yes |
| Stop+start preserves ephemeral IP? | No |
| Reset preserves local SSD? | Yes |
| Stop+start preserves local SSD? | No (destroyed) |
| Reset triggers graceful shutdown? | No (hard reset) |
| Stop triggers graceful shutdown? | Yes (ACPI signal, ~90s window) |
