# Preemptible/Spot VMs: The Shutdown Signal You're Not Handling

## The Symptom

You're running batch processing jobs on Spot VMs (the successor to preemptible VMs) to save 60-91% on compute costs. The jobs run for a few hours each. Most complete successfully. But every few days, a job fails partway through with no clear error — the process just stops, the output is incomplete, and there's nothing useful in the application logs.

You check the VM's serial output:

```bash
gcloud compute instances get-serial-port-output my-spot-vm --zone=us-central1-a
```

Near the end:

```
[  123.456789] reboot: Power down
```

The VM was preempted. Google reclaimed the capacity. Your job was killed mid-execution. The partial output is garbage. You have to start over.

Or a subtler version: you're running a web service on Spot VMs behind a managed instance group (MIG). The MIG replaces preempted VMs, but during the replacement window (30 seconds to a few minutes), requests to the old VM fail and users see 502 errors.

## What You Probably Tried

You set up the MIG with auto-healing and hoped that was enough. The MIG does recreate preempted VMs, but it doesn't handle the graceful shutdown of the old VM. If your application doesn't handle the preemption signal, it gets SIGKILL'd after a short grace period and can't clean up.

You might have set a longer startup script to handle recovery, but the fundamental problem is on the shutdown side, not the startup side.

## What's Actually Happening

### Preemptible vs Spot VMs

| Feature | Preemptible (Legacy) | Spot |
|---------|---------------------|------|
| Maximum lifetime | 24 hours (hard limit) | No maximum |
| Can be preempted? | Yes, at any time | Yes, at any time |
| Preemption notice | 30 seconds (ACPI G2 soft-off signal) | 30 seconds (same) |
| Pricing | 60-91% discount | 60-91% discount (same) |
| Availability | Still works but Spot is recommended | Preferred going forward |
| Live migration? | No — always preempted, never migrated | No — same |

Spot VMs replaced preemptible VMs as the recommended option. The key difference is that Spot VMs have no 24-hour lifetime limit. But for preemption behavior, they're identical.

### The 30-Second Warning

When Google needs to reclaim a Spot/preemptible VM, the following happens:

1. **T+0s**: GCP sends an ACPI G2 soft-off signal to the VM. This is the same signal as pressing the power button on a physical machine.
2. **T+0s**: The VM's operating system receives the signal and begins shutdown.
3. **T+0s**: The metadata server endpoint `http://metadata.google.internal/computeMetadata/v1/instance/preempted` changes from `FALSE` to `TRUE`.
4. **T+30s**: If the VM is still running, GCP sends SIGKILL (hard termination). The VM is stopped forcibly.

You have **30 seconds**. That's it. After 30 seconds, the VM is killed regardless of what your application is doing.

### How the OS Handles the ACPI Signal

The ACPI soft-off signal triggers the OS shutdown sequence:

- **systemd-based Linux**: sends SIGTERM to all services, waits for `DefaultTimeoutStopSec` (default: 90 seconds, but you only have 30), then SIGKILL
- **The VM's shutdown scripts**: `gcloud` shutdown scripts run, but they share the 30-second budget with everything else

The problem: most applications don't handle SIGTERM gracefully. They don't checkpoint their state, flush buffers, or deregister from load balancers. They just die.

### Detecting Preemption Programmatically

From inside the VM, you can poll the metadata server:

```bash
while true; do
  PREEMPTED=$(curl -s -H "Metadata-Flavor: Google" \
    "http://metadata.google.internal/computeMetadata/v1/instance/preempted")
  if [ "$PREEMPTED" = "TRUE" ]; then
    echo "PREEMPTION DETECTED — starting graceful shutdown"
    # Save state, flush buffers, deregister from service discovery
    break
  fi
  sleep 1
done
```

Or use the `wait_for_change` mechanism for instant notification (no polling delay):

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/preempted?wait_for_change=true"
# This blocks until preemption happens, then returns "TRUE"
```

For Python applications:

```python
import requests
import signal
import sys

def watch_for_preemption():
    """Blocks until preemption is detected."""
    url = ("http://metadata.google.internal/computeMetadata/v1/"
           "instance/preempted?wait_for_change=true")
    headers = {"Metadata-Flavor": "Google"}
    try:
        response = requests.get(url, headers=headers, timeout=None)
        if response.text == "TRUE":
            return True
    except requests.exceptions.RequestException:
        pass
    return False

def graceful_shutdown(signum, frame):
    print("Received shutdown signal, saving state...")
    # Checkpoint current progress
    # Flush buffers
    # Close connections cleanly
    sys.exit(0)

# Handle SIGTERM
signal.signal(signal.SIGTERM, graceful_shutdown)
```

### The Maintenance Event Alternative

For non-Spot VMs, Google uses **live migration** instead of preemption for maintenance events. The VM is transparently moved to another host while running. Spot VMs don't get live migration — they always get terminated.

You can check the VM's scheduling policy:

```bash
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(scheduling)"
```

For Spot VMs, you'll see:

```yaml
automaticRestart: false
onHostMaintenance: TERMINATE
preemptible: true  # or provisioningModel: SPOT
```

The `onHostMaintenance: TERMINATE` means the VM will be killed, not migrated, for maintenance events. And `automaticRestart: false` means GCP won't restart it after termination (for preemptible; Spot VMs with MIGs handle restart through the MIG, not through this flag).

### Preemption Rates

Google doesn't publish preemption rates, and they vary by:

- Region and zone
- Machine type
- Time of day / demand patterns
- Overall capacity utilization

In practice, smaller machine types in less popular zones get preempted less frequently. Large GPU instances in popular zones get preempted more often. There's no SLA on Spot VM availability.

You can check historical preemption rates for your VMs in Cloud Monitoring:

```
compute.googleapis.com/instance/uptime
```

Filter by instances with the `spot` label and look at the average uptime before termination.

### What Doesn't Survive Preemption

- **Ephemeral external IP**: released (as with any stop)
- **Local SSD data**: destroyed (Chapter ch03-07)
- **In-memory state**: lost
- **Unsaved disk writes**: anything in the OS write cache that hasn't been flushed to persistent disk is lost
- **Ephemeral OS disk** (if configured): destroyed

What survives:
- **Persistent disk data**: anything written and fsynced to a persistent disk is safe
- **Static external IP**: remains reserved (but not attached to the terminated VM)
- **Internal IP reservation**: remains

## The Fix

### 1. Handle SIGTERM in Your Application

This is the minimum viable preemption handling:

```python
import signal
import sys

def handle_sigterm(signum, frame):
    # You have ~25 seconds (30 minus OS overhead)
    save_checkpoint()
    flush_all_buffers()
    close_connections()
    sys.exit(0)

signal.signal(signal.SIGTERM, handle_sigterm)
```

### 2. Use Shutdown Scripts

For applications you can't modify, use a GCP shutdown script:

```bash
gcloud compute instances create my-spot-vm \
  --zone=us-central1-a \
  --provisioning-model=SPOT \
  --instance-termination-action=STOP \
  --metadata=shutdown-script='#!/bin/bash
    # Upload partial results
    gsutil cp /tmp/partial-results.csv gs://my-bucket/partial/
    # Deregister from service discovery
    curl -X DELETE http://consul:8500/v1/agent/service/deregister/my-service
  '
```

Remember: the shutdown script shares the 30-second budget. Keep it fast.

### 3. Design for Restartability

The best approach is to make your workload idempotent and checkpointed:

- **Batch jobs**: checkpoint progress every N minutes to Cloud Storage or a database. On restart, resume from the last checkpoint.
- **Web services**: use a load balancer with health checks. The MIG replaces preempted VMs; the LB drains connections from dying VMs (if you handle SIGTERM and stop accepting new requests).
- **Data pipelines**: use frameworks that handle checkpointing (Dataflow, Apache Beam, Spark with checkpointing).

### 4. Use Managed Instance Groups with Autohealing

```bash
# Create instance template with Spot
gcloud compute instance-templates create spot-template \
  --machine-type=e2-standard-4 \
  --provisioning-model=SPOT \
  --instance-termination-action=STOP \
  --metadata=startup-script='#!/bin/bash
    # Resume from last checkpoint
    CHECKPOINT=$(gsutil cat gs://my-bucket/checkpoint/latest.txt 2>/dev/null)
    /opt/app/start --resume-from=$CHECKPOINT
  '

# Create MIG
gcloud compute instance-groups managed create my-mig \
  --template=spot-template \
  --size=3 \
  --zone=us-central1-a

# Add autohealing
gcloud compute instance-groups managed update my-mig \
  --zone=us-central1-a \
  --health-check=my-health-check \
  --initial-delay=120
```

### 5. Mix Spot and On-Demand

For critical workloads, use a MIG with a mix:

```bash
# In the MIG's instance template, use on-demand
# Create a second template with Spot
# Use the MIG's update policy to run a fraction as Spot
```

Or use GKE with a mix of Spot and standard node pools, letting the scheduler place critical pods on standard nodes and tolerant pods on Spot nodes.

## The Deeper Lesson

Spot VMs are a trade: you get 60-91% cheaper compute in exchange for accepting that Google can take it back at any time with 30 seconds notice. The savings are real and significant. But they're only useful if your workload can handle abrupt termination.

The principle: **cheap compute is not free compute — you pay for it with engineering effort to handle preemption.** If your application can't checkpoint and restart, you'll spend more on re-running failed jobs and debugging data corruption than you save on compute.

The 30-second window is the contract. Design your shutdown path to complete in 20 seconds (leaving 10 for OS overhead). If you need more time, you need a different instance type.

For batch processing, Spot VMs with checkpointing are almost always the right choice. For stateful services, weigh the engineering cost of preemption handling against the compute savings. For anything user-facing with low latency requirements, mix Spot and on-demand rather than going all-Spot.

## Quick Reference

| Task | Command |
|------|---------|
| Create Spot VM | `gcloud compute instances create VM --provisioning-model=SPOT --instance-termination-action=STOP` |
| Check preemption from inside VM | `curl -s -H "Metadata-Flavor: Google" "http://metadata.google.internal/computeMetadata/v1/instance/preempted"` |
| Wait for preemption (blocking) | `curl -s -H "Metadata-Flavor: Google" "http://metadata.google.internal/computeMetadata/v1/instance/preempted?wait_for_change=true"` |
| Check scheduling policy | `gcloud compute instances describe VM --zone=ZONE --format="get(scheduling)"` |
| Set shutdown script | `--metadata=shutdown-script='#!/bin/bash ...'` |
| Preemption notice duration | 30 seconds (hard limit) |
| Spot VM pricing discount | 60-91% vs on-demand |
| Live migration for Spot VMs? | No — always terminated, never migrated |
| Max lifetime (preemptible) | 24 hours |
| Max lifetime (Spot) | No limit (but can be preempted at any time) |
| Local SSD on preemption | Data destroyed |
| Persistent disk on preemption | Data safe (if fsynced) |
