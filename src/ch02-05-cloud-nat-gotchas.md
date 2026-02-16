# Cloud NAT Gotchas: Port Exhaustion, Timeouts, and Logging Gaps

## The Symptom

Your application cluster has been running fine for months behind Cloud NAT. Then one morning, connections to external APIs start failing intermittently:

```
curl: (7) Failed to connect to api.stripe.com port 443: Connection timed out
```

But only from some VMs. Other VMs in the same subnet can reach the same endpoint. The failures are transient — retry and it might work. Wait a minute and it fails again.

Your monitoring shows a spike in the Cloud NAT metric `nat/dropped_sent_packets_count`. The NAT gateway is dropping packets. But you haven't added any VMs recently. The traffic hasn't changed dramatically. What broke?

Or a different variant: you configure Cloud NAT, test it, and it works. Then you notice that all your outbound connections through NAT share a single external IP, and rate-limiting on the destination side is treating your entire cluster as one abusive client.

## What You Probably Tried

You checked the Cloud NAT configuration:

```bash
gcloud compute routers nats describe my-nat \
  --router=my-router \
  --region=us-central1
```

Everything looks normal. You checked the Cloud Router:

```bash
gcloud compute routers describe my-router --region=us-central1
```

Also normal. You tried restarting the NAT by deleting and recreating it. The problem went away briefly, then came back.

## What's Actually Happening

### How Cloud NAT Allocates Ports

Cloud NAT performs source NAT — it replaces the VM's internal source IP with an external NAT IP and maps the connection to a source port on that NAT IP. Each unique outbound connection requires a unique `(NAT IP, source port, destination IP, destination port)` tuple.

The critical resource is **source ports**. Each NAT IP address has 64,512 usable ports (1024–65535). Cloud NAT allocates these ports to VMs in chunks.

The default allocation:

- **Minimum ports per VM**: 64
- **Maximum ports per VM**: 65,536 (when dynamic port allocation is enabled)
- **Static allocation**: by default, each VM gets a fixed number of ports, pre-allocated

With static allocation (the default), if you have 1,000 VMs and 64 ports per VM, you need 64,000 ports. One NAT IP gives you 64,512. You're right at the limit. Add a few more VMs or spike in connections and you're out of ports.

### Port Exhaustion

Port exhaustion happens when a VM needs more simultaneous outbound connections than it has allocated ports. The symptoms:

- Intermittent connection timeouts (not failures — timeouts, because the SYN packet is dropped)
- `nat/dropped_sent_packets_count` metric increases
- Some VMs affected, others not (depends on individual VM connection patterns)
- The problem comes and goes with traffic patterns

Check the port allocation:

```bash
gcloud compute routers get-nat-mapping-info my-router \
  --region=us-central1
```

This shows each VM's allocated NAT IP and port range. If a VM's allocated range is small and its connection count is high, that's your exhaustion source.

### The 64-Port Default Is Tiny

64 ports means a VM can have at most 64 simultaneous connections to the **same destination IP and port**. If your application makes 100 concurrent HTTPS connections to `api.stripe.com:443`, 36 of them will fail because there aren't enough source ports.

Actually, it's slightly more nuanced: the 64 ports are shared across ALL destinations, not per-destination. So 64 concurrent connections total (without endpoint-independent mapping enabled). With endpoint-independent mapping disabled (which is the default for TCP), ports are allocated per-destination-tuple, which is more efficient but still bounded by the total allocation.

### Connection Timeouts vs Idle Timeouts

Cloud NAT has several timeout values:

| Timeout | Default | What It Does |
|---------|---------|-------------|
| TCP established idle | 1,200 seconds (20 min) | Closes NAT mapping for idle TCP connections |
| TCP transitory idle | 30 seconds | Closes NAT mapping for half-open connections |
| TCP time wait | 120 seconds | Holds port after connection closes (prevents reuse) |
| UDP idle | 30 seconds | Closes NAT mapping for idle UDP flows |
| ICMP idle | 30 seconds | Closes NAT mapping for idle ICMP flows |

The **TCP time wait** is a silent killer. After a TCP connection closes, Cloud NAT holds the port for 120 seconds before it can be reused. If your application opens and closes many short-lived connections to the same destination, ports accumulate in TIME_WAIT faster than they're released.

For an application making 1 request per second to the same destination, each holding a port for 120 seconds in TIME_WAIT: you need at least 120 ports just for the TIME_WAIT backlog, plus ports for active connections. The default 64-port allocation is exhausted immediately.

### The Logging Gap

Cloud NAT logging is disabled by default. When you enable it, you get to choose what to log:

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --enable-logging \
  --log-filter=ALL
```

Log filter options:
- `ERRORS_ONLY` — only log when packets are dropped (port exhaustion, etc.)
- `TRANSLATIONS_ONLY` — log every NAT translation (high volume!)
- `ALL` — log everything

**The gap**: even with logging enabled, Cloud NAT logs don't tell you *which VM process* made the connection. They show the VM IP, the NAT IP, the destination, and the port mapping. But if you have multiple applications on one VM, you can't distinguish them from NAT logs alone.

Also, NAT logs are written to Cloud Logging asynchronously. During a port exhaustion event, the logs might lag behind the actual drops by seconds to minutes. You see the drops in the metric before you see them in the logs.

### Endpoint-Independent Mapping

Cloud NAT has a feature called **endpoint-independent mapping** (EIM). When enabled, the same source port is reused for connections from the same VM to different destinations:

- **Without EIM** (default for TCP): each `(dest IP, dest port)` pair gets its own source port allocation. More secure but uses more ports.
- **With EIM**: the same `(NAT IP, source port)` maps to the VM regardless of destination. Fewer ports needed but less isolation.

For most workloads, enabling EIM reduces port consumption significantly. But it changes the NAT behavior in ways that some applications (particularly those behind strict firewalls or using protocols that embed IP addresses) don't handle well.

### Auto-Allocated vs Manual NAT IPs

When you create Cloud NAT with `--auto-allocate-nat-external-ips`, Google assigns and manages the NAT IPs. If port usage grows, Cloud NAT can allocate additional IPs automatically.

With manual allocation, you provide specific IPs:

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --nat-external-ip-pool=nat-ip-1,nat-ip-2
```

The gotcha with manual allocation: **Cloud NAT won't exceed the ports available on your specified IPs.** If you provide 2 IPs, you have ~129,024 ports total. If demand exceeds that, packets are dropped. With auto-allocation, Google adds IPs as needed (up to project quota).

The gotcha with auto-allocation: **the NAT IP can change.** If a destination allowlists your NAT IP, it might stop working when Cloud NAT assigns a new IP. For stable outbound IPs, use manual allocation — but then you own capacity planning.

## The Fix

### Increase Minimum Ports Per VM

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --min-ports-per-vm=1024
```

This gives each VM 1,024 ports instead of 64. Calculate based on your expected peak concurrent connections per VM, plus TIME_WAIT overhead.

### Enable Dynamic Port Allocation

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --enable-dynamic-port-allocation \
  --min-ports-per-vm=256 \
  --max-ports-per-vm=4096
```

Dynamic allocation starts each VM at the minimum and scales up as connection demand grows. This is more efficient than a high static allocation because idle VMs don't waste ports.

### Reduce TIME_WAIT

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --tcp-time-wait-timeout=30
```

Reducing from the default 120 seconds to 30 seconds frees ports faster. The trade-off: if a delayed packet from an old connection arrives and the port has been reused, it could be misrouted. For most modern TCP stacks with proper sequence number randomization, this is a negligible risk.

### Add More NAT IPs

For manual allocation:

```bash
# Reserve additional IPs
gcloud compute addresses create nat-ip-3 --region=us-central1

# Add to the NAT pool
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --nat-external-ip-pool=nat-ip-1,nat-ip-2,nat-ip-3
```

Each additional IP adds ~64,512 ports to the pool.

### Enable Logging for Diagnostics

```bash
gcloud compute routers nats update my-nat \
  --router=my-router \
  --region=us-central1 \
  --enable-logging \
  --log-filter=ERRORS_ONLY
```

Start with `ERRORS_ONLY` to see drops without the volume of full translation logging. Switch to `ALL` temporarily when debugging.

### Monitor the Right Metrics

Set up alerting on these Cloud NAT metrics:

| Metric | What to Alert On |
|--------|-----------------|
| `nat/dropped_sent_packets_count` | Any non-zero value |
| `nat/port_usage` | Approaching max allocation |
| `nat/nat_allocation_failed` | Any occurrence |
| `nat/allocated_ports` | Per-VM port allocation nearing limit |

```bash
# Quick check via gcloud
gcloud compute routers get-nat-mapping-info my-router --region=us-central1
```

### Use Connection Pooling in Your Application

The most effective fix is often application-level: reuse connections instead of opening new ones. HTTP keep-alive, connection pooling, and persistent connections dramatically reduce port consumption:

```python
# Bad: new connection per request
import requests
for url in urls:
    requests.get(url)  # Opens and closes a connection each time

# Good: reuse connections
import requests
session = requests.Session()
for url in urls:
    session.get(url)  # Reuses the underlying TCP connection
```

## The Deeper Lesson

Cloud NAT is an invisible piece of infrastructure that works perfectly until it doesn't. The failure mode — intermittent connection timeouts — is particularly insidious because it looks like a network problem, a DNS problem, or a destination-side problem. Port exhaustion doesn't produce clear error messages on the client side. The connection just... doesn't happen.

The capacity planning principle: **Cloud NAT ports are a finite resource that must be sized for peak load plus TIME_WAIT overhead.** The default of 64 ports per VM is adequate for light usage (a VM making occasional API calls) and completely inadequate for anything that maintains multiple concurrent outbound connections (web scrapers, API aggregators, microservices calling external APIs).

The monitoring principle: **alert on `nat/dropped_sent_packets_count` before it becomes a customer-visible outage.** This metric is the canary. If it's non-zero, you're dropping traffic, even if users haven't noticed yet.

## Quick Reference

| Task | Command |
|------|---------|
| Check NAT config | `gcloud compute routers nats describe NAT --router=ROUTER --region=REGION` |
| Check port allocation per VM | `gcloud compute routers get-nat-mapping-info ROUTER --region=REGION` |
| Set min ports per VM | `gcloud compute routers nats update NAT --router=ROUTER --region=REGION --min-ports-per-vm=N` |
| Enable dynamic port allocation | `--enable-dynamic-port-allocation --min-ports-per-vm=N --max-ports-per-vm=N` |
| Reduce TIME_WAIT | `--tcp-time-wait-timeout=SECONDS` (default: 120) |
| Enable logging | `--enable-logging --log-filter=ERRORS_ONLY` |
| Disable logging | `--no-enable-logging` |
| Key metric: dropped packets | `nat/dropped_sent_packets_count` |
| Key metric: port usage | `nat/port_usage` |
| Ports per NAT IP | ~64,512 (ports 1024–65535) |
| Default min ports per VM | 64 |
| Default TCP TIME_WAIT | 120 seconds |
| Default TCP established idle | 1,200 seconds (20 minutes) |
