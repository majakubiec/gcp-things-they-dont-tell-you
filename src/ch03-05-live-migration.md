# Live Migration: Why Your Long-Running Process Randomly Hiccupped

## The Symptom

Your production VM has been running perfectly for weeks. Then one afternoon, your monitoring fires:

- Latency spike: P99 jumped from 50ms to 2,000ms for about 30 seconds
- A handful of TCP connections reset
- One long-running database query timed out
- A streaming job had a brief gap in output

No deployment happened. No config change. The VM didn't restart — `uptime` inside the VM shows it's been running for 18 days. Nothing in the application logs explains the blip.

You check Cloud Logging and find:

```
severity: INFO
jsonPayload: {
  "event_subtype": "compute.instances.migrateOnHostMaintenance"
  "event_type": "GCE_OPERATION_DONE"
}
```

Your VM was **live migrated**. Google moved it from one physical host to another while it was running. The process is designed to be transparent, and for most workloads it is. But for latency-sensitive or stateful workloads, the migration window is visible.

## What You Probably Tried

You checked `uptime` — the VM didn't reboot. You checked the application logs — no errors. You checked deployment history — nothing changed. You might have blamed the network, the upstream service, or cosmic rays before finding the audit log entry.

## What's Actually Happening

### What Live Migration Is

Google regularly needs to perform maintenance on the physical hosts that run your VMs: hardware repairs, firmware updates, security patches, host OS upgrades. Rather than stopping your VM for maintenance, GCP uses **live migration** to move the VM to a different physical host while it continues running.

The process:

1. Google selects a target host for migration
2. Memory pages are copied from the source host to the target host (while the VM continues running)
3. Dirty pages (memory modified during the copy) are re-copied iteratively
4. When the remaining dirty pages are small enough, the VM is briefly paused
5. Final memory state, CPU state, and device state are transferred
6. VM resumes on the new host
7. Network traffic is rerouted to the new host

The pause in step 4-6 is the "brownout" — typically **less than a second** for most VMs, but can be several seconds for VMs with large amounts of memory or high memory write rates.

### The Brownout Window

During the pause:

- **CPU**: completely halted. No instructions execute.
- **Network**: packets are buffered or retransmitted. TCP connections survive (the IP address doesn't change). UDP packets may be dropped.
- **Disk I/O**: paused. In-flight I/O operations resume after migration.
- **Clock**: the VM's wall clock jumps forward by the pause duration. If your application is time-sensitive, it may notice a time gap.

For most web applications, the brownout is invisible — TCP handles the retransmission, and the brief latency spike is lost in the noise. But specific workloads are affected:

| Workload | Impact |
|----------|--------|
| Low-latency trading / HPC | Unacceptable. Sub-second jitter matters. |
| Long-running computations | Brief pause, no data loss. Usually fine. |
| Streaming / real-time data | Gap in processing. May need to catch up. |
| Database servers | Query timeouts if the pause exceeds the client's timeout. |
| Stateful TCP connections | Connections survive but may trigger retransmission. |
| UDP-based protocols | Packets during pause are dropped. |
| Distributed consensus (Raft/Paxos) | May trigger leader election if pause exceeds heartbeat timeout. |
| NTP-sensitive workloads | Clock jump can confuse time-dependent logic. |

### When Live Migration Happens

You don't control when live migration occurs. Google triggers it for:

- **Host maintenance**: scheduled hardware/software updates
- **Host failure prediction**: if the host's hardware shows signs of imminent failure
- **Resource rebalancing**: occasionally, to optimize host utilization

You can see upcoming maintenance events:

```bash
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(scheduling.maintenanceEvents)"
```

Or check for upcoming maintenance in the zone:

```bash
gcloud compute instances list --filter="zone:us-central1-a AND scheduling.automaticRestart=true" \
  --format="table(name, scheduling.onHostMaintenance)"
```

Google sends **maintenance notifications** at least 1 week before scheduled maintenance for VMs that have been running for more than 7 days. The notification is visible via:

- Cloud Console (instance details)
- The `gcloud compute instances describe` command
- The metadata server endpoint: `http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event`
- Pub/Sub notifications (if configured)

### The Metadata Server Maintenance Signal

From inside the VM, you can detect an impending or in-progress migration:

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event"
```

Returns:
- `NONE` — no maintenance scheduled
- `MIGRATE_ON_HOST_MAINTENANCE` — migration is imminent or in progress

You can use `wait_for_change` to block until a maintenance event is signaled:

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event?wait_for_change=true"
```

### Opting Out: TERMINATE Instead of MIGRATE

If your workload cannot tolerate the migration brownout, you can configure the VM to terminate instead of migrate:

```bash
gcloud compute instances set-scheduling my-vm --zone=us-central1-a \
  --on-host-maintenance=TERMINATE \
  --automatic-restart
```

With `TERMINATE`:
- The VM is stopped before maintenance
- `--automatic-restart` causes GCP to restart it on a different host after maintenance
- There's a full cold-boot cycle (tens of seconds to minutes of downtime)
- Your startup scripts run again (Chapter ch03-03)

This gives you a clean restart instead of a brownout, but the total downtime is much longer. It's appropriate for workloads where a brief unknown-length pause is worse than a known-length restart (e.g., distributed systems that handle node restarts better than network partitions).

Spot/preemptible VMs always use `TERMINATE` — they never get live migration.

### How to Observe Migrations

**Cloud Audit Logs:**

```
resource.type="gce_instance"
protoPayload.methodName="v1.compute.instances.migrateOnHostMaintenance"
```

**Cloud Monitoring:**

The metric `compute.googleapis.com/instance/uptime` shows a continuous line during live migration (no gap), confirming the VM wasn't restarted.

The metric `compute.googleapis.com/instance/live_migration_count` tracks cumulative migrations per instance.

**From inside the VM:**

```bash
# Check system log for migration events
sudo dmesg | grep -i "migration\|suspend\|resume"
```

On Linux, the kernel may log:

```
[12345.678901] clocksource: timekeeping watchdog on CPU0: hpet read-back delay of 123456ns
```

Large clock watchdog delays are a signature of the migration pause — the CPU was halted and the clock jumped.

### Memory Size and Migration Duration

The migration brownout duration correlates with:

1. **Memory size**: more memory = longer copy time = potentially longer pause
2. **Memory write rate**: high write rates mean more dirty pages to re-copy
3. **VM generation**: newer VM types have better migration support

For a VM with 64 GB of RAM and moderate write activity, the pause is typically under 1 second. For a 416 GB VM with high memory churn (like an in-memory database), the pause can be several seconds.

There's no way to predict the exact duration. If your workload requires guaranteed pause-free operation, you need either:
- Hardware that doesn't require maintenance (not available in public cloud)
- Redundancy that absorbs the pause (multiple replicas behind a load balancer)

## The Fix

### For Latency-Sensitive Workloads: Add Redundancy

Don't run a single instance of a latency-sensitive service. Use multiple VMs behind a load balancer. When one VM is migrated, the others absorb traffic:

```bash
gcloud compute instance-groups managed create my-mig \
  --template=my-template \
  --size=3 \
  --zone=us-central1-a

gcloud compute backend-services create my-backend \
  --protocol=TCP \
  --health-checks=my-health-check \
  --global

gcloud compute backend-services add-backend my-backend \
  --instance-group=my-mig \
  --instance-group-zone=us-central1-a \
  --global
```

Spread instances across multiple zones for even more resilience:

```bash
gcloud compute instance-groups managed create my-mig \
  --template=my-template \
  --size=3 \
  --region=us-central1  # Regional MIG: distributes across zones
```

### For Databases: Use Managed Services or Replicas

Single-node database VMs are the most vulnerable to migration brownouts. Options:
- Use Cloud SQL, Cloud Spanner, or other managed database services (Google handles the redundancy)
- Run database replicas and fail over during maintenance
- Configure the client's query timeout to exceed the expected migration pause (5-10 seconds as a safe margin)

### For Distributed Systems: Tune Heartbeat Timeouts

If your system uses heartbeats or leader election (ZooKeeper, etcd, Consul, Raft-based systems), set the heartbeat timeout to at least 10 seconds to absorb migration pauses without triggering false failovers.

### For Streaming Workloads: Handle Clock Jumps

After a live migration, the wall clock jumps forward. If your application uses wall clock time for sequencing or gap detection:

```python
import time

last_time = time.monotonic()  # Use monotonic clock, not wall clock
while True:
    current_time = time.monotonic()
    elapsed = current_time - last_time
    if elapsed > 5.0:  # More than 5 seconds since last iteration
        print(f"Possible migration detected: {elapsed:.1f}s gap")
        # Handle catch-up logic
    last_time = current_time
    process_next_batch()
    time.sleep(0.1)
```

### Proactive Detection

Set up a metadata watcher to detect upcoming maintenance:

```bash
#!/bin/bash
# Run as a background service
while true; do
  EVENT=$(curl -s -H "Metadata-Flavor: Google" \
    "http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event?wait_for_change=true&timeout_sec=60")
  
  if [ "$EVENT" = "MIGRATE_ON_HOST_MAINTENANCE" ]; then
    echo "Migration imminent — preparing..."
    # Drain connections, finish in-flight work, log the event
    # The migration will happen regardless, but you can prepare
  fi
done
```

## The Deeper Lesson

Live migration is one of GCP's strongest infrastructure features — it enables Google to maintain physical hardware without customer-visible downtime in most cases. But "most cases" is not "all cases," and the brownout window is a real phenomenon that affects real workloads.

The principle: **design for the pause.** Assume that any VM can experience a sub-second to multi-second pause at any time, without warning. This is true not just for live migration but also for host-level issues, network micropartitions, and other infrastructure events that cloud providers don't publicize.

The practical implication is the same principle behind distributed systems design: **redundancy absorbs transient failures.** A single VM is a single point of failure for both permanent failures (hardware death) and transient failures (migration pauses). Multiple VMs behind a load balancer handle both.

## Quick Reference

| Task | Command |
|------|---------|
| Check scheduling policy | `gcloud compute instances describe VM --zone=ZONE --format="get(scheduling)"` |
| Set to terminate instead of migrate | `gcloud compute instances set-scheduling VM --zone=ZONE --on-host-maintenance=TERMINATE --automatic-restart` |
| Set to migrate (default) | `gcloud compute instances set-scheduling VM --zone=ZONE --on-host-maintenance=MIGRATE` |
| Check for maintenance events (inside VM) | `curl -s -H "Metadata-Flavor: Google" "http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event"` |
| Wait for maintenance signal | Add `?wait_for_change=true` to the URL above |
| Audit log query | `protoPayload.methodName="v1.compute.instances.migrateOnHostMaintenance"` |
| Migration count metric | `compute.googleapis.com/instance/live_migration_count` |
| Typical brownout duration | Sub-second for most VMs; several seconds for large/busy VMs |
| Maintenance notification lead time | At least 1 week for VMs running >7 days |
| Spot VMs and migration | Never migrated — always terminated |
