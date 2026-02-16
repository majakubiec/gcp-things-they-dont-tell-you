# Why Your VM Can't Reach the Internet Even Though It Has an External IP

## The Symptom

You create a VM with an external IP. You SSH in and try to install packages:

```bash
sudo apt-get update
```

It hangs. Eventually:

```
Err:1 http://deb.debian.org/debian bookworm InRelease
  Could not connect to deb.debian.org:80 (151.101.86.132), connection timed out
0% [Connecting to security.debian.org (151.101.130.132)]
```

Or you try to `curl` an external endpoint:

```bash
curl -v https://api.example.com
```

```
*   Trying 93.184.216.34:443...
* connect to 93.184.216.34 port 443 failed: Connection timed out
```

You check the VM in the Console. It has an external IP — `34.70.x.x` — right there in the network interface details. You can SSH to it from your laptop (via IAP or the external IP). It's running. It just can't reach the internet.

## What You Probably Tried

First, you checked that the VM has an external IP:

```bash
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
```

```
34.70.123.45
```

It's there. Then you checked the route table:

```bash
gcloud compute routes list --filter="network=default"
```

You see a default internet gateway route:

```
NAME                  NETWORK  DEST_RANGE  NEXT_HOP                  PRIORITY
default-route-...     default  0.0.0.0/0   default-internet-gateway  1000
```

The route exists. The external IP exists. It should work. But it doesn't.

## What's Actually Happening

Having an external IP and a default route is necessary but not sufficient. Outbound internet access from a VM requires **all** of the following to be true simultaneously:

### 1. The VM Has an External IP (or Cloud NAT is configured)

An external IP is the source address for outbound NAT. Without one, the VM has no public-routable return address, so responses from the internet have nowhere to go. Cloud NAT is the alternative — it provides outbound NAT for VMs without external IPs.

You've confirmed this. Check.

### 2. A Route to 0.0.0.0/0 Exists via the Default Internet Gateway

The VPC route table must have a route with destination `0.0.0.0/0` and next hop `default-internet-gateway`. This is created automatically in the `default` network and in any auto-mode VPC. In custom-mode VPCs, it exists by default but can be deleted.

You've confirmed this. Check.

### 3. Firewall Rules Allow the Egress Traffic

Here's where most people stop checking. GCP VPCs have an **implied allow-all egress rule** at priority 65535. This rule allows all outbound traffic from all instances to all destinations. You can see it in the Console under VPC network → Firewall → "Show implied rules."

But — and this is the critical part — **explicit deny rules at lower priority numbers override the implied allow.** If someone created a firewall rule like this:

```bash
gcloud compute firewall-rules create deny-all-egress \
  --network=default \
  --direction=EGRESS \
  --action=DENY \
  --rules=all \
  --destination-ranges=0.0.0.0/0 \
  --priority=1000
```

That rule at priority 1000 beats the implied allow at priority 65535 (lower number = higher priority). Your VM has an external IP, a route to the internet, and a firewall rule that blocks it from using either.

Check your egress firewall rules:

```bash
gcloud compute firewall-rules list --filter="network=default AND direction=EGRESS" \
  --format="table(name, direction, action, priority, destinationRanges.list():label=DEST, allowed[].map().firewall_rule().list():label=ALLOW, denied[].map().firewall_rule().list():label=DENY)"
```

### 4. No Organization Policy Blocking External IPs

The constraint `constraints/compute.vmExternalIpAccess` (Chapter ch01-08) can prevent VMs from having external IPs. If this was enforced *after* the VM was created, the VM keeps its external IP but routing behavior may be inconsistent. More commonly, this constraint prevents you from creating VMs with external IPs in the first place.

### 5. The Subnet's Routing Configuration

If the VM is in a subnet that uses a custom route to a network appliance (like a virtual firewall) for `0.0.0.0/0` traffic, the default internet gateway route might be overridden by a more specific or higher-priority route:

```bash
gcloud compute routes list --filter="network=my-vpc" \
  --format="table(name, destRange, nextHopInstance, nextHopIp, nextHopGateway, priority)"
```

Look for routes to `0.0.0.0/0` with next hops other than `default-internet-gateway`. A route to a network virtual appliance (NVA) at priority 900 will override the default gateway route at priority 1000.

### 6. VPC Service Controls (Less Common)

If the project is inside a VPC Service Controls perimeter, some outbound API calls might be blocked even though general internet access works. This manifests differently — you can `curl` arbitrary websites but calls to `storage.googleapis.com` or other Google APIs fail with a VPC-SC violation. This is not the same as "no internet" but gets conflated with it.

### The Diagnostic Flow

When a VM can't reach the internet, check in this order:

```
1. Does the VM have an external IP or Cloud NAT?
   └── No → Add external IP or configure Cloud NAT
   └── Yes ↓

2. Does a route to 0.0.0.0/0 via default-internet-gateway exist?
   └── No → Create the route (or check if a custom route is overriding it)
   └── Yes ↓

3. Are there EGRESS deny firewall rules?
   └── Yes → Check priority; they may override the implied allow
   └── No ↓

4. Is the traffic being routed to an NVA or VPN instead?
   └── Yes → Check the NVA/VPN configuration
   └── No ↓

5. Is there an org policy blocking external access?
   └── Yes → Request exception or use Cloud NAT + IAP
   └── No ↓

6. Check from inside the VM: DNS resolution, iptables, OS-level firewall
```

### The OS-Level Firewall (The One Everyone Forgets)

GCP firewall rules operate at the VPC level — they filter traffic before it reaches the VM's network interface. But the VM's operating system can have its own firewall:

```bash
# Check iptables
sudo iptables -L -n

# Check nftables (newer systems)
sudo nft list ruleset

# Check if ufw is active (Ubuntu)
sudo ufw status
```

If someone installed and configured `ufw` or `iptables` rules inside the VM, those can block egress independently of GCP firewall rules. This is especially common with hardened VM images.

### DNS as a Hidden Dependency

Even if TCP/IP egress works, your VM needs DNS to resolve hostnames. By default, Compute Engine VMs use Google's internal DNS (169.254.169.254, the metadata server, which proxies DNS). If custom DNS servers are configured (via DHCP options or `/etc/resolv.conf`), DNS resolution might fail even though network connectivity is fine:

```bash
# Check DNS configuration
cat /etc/resolv.conf

# Test raw IP connectivity (bypasses DNS)
curl -v http://142.250.80.46  # Google's IP

# Test DNS resolution
dig deb.debian.org
nslookup deb.debian.org
```

If raw IP works but DNS doesn't, the problem is DNS configuration, not network connectivity.

## The Fix

### Scenario 1: Egress Firewall Rule is Blocking

Identify the blocking rule:

```bash
gcloud compute firewall-rules list \
  --filter="network=default AND direction=EGRESS AND action=DENY" \
  --format="table(name, priority, denied[].map().firewall_rule().list():label=DENIED)"
```

Either delete it, raise its priority number (to make it less important), or create a more specific allow rule at a lower priority number:

```bash
# Allow HTTP/HTTPS egress at higher priority than the deny rule
gcloud compute firewall-rules create allow-web-egress \
  --network=default \
  --direction=EGRESS \
  --action=ALLOW \
  --rules=tcp:80,tcp:443 \
  --destination-ranges=0.0.0.0/0 \
  --priority=900
```

### Scenario 2: No External IP and No Cloud NAT

If the VM intentionally doesn't have an external IP (security best practice for many workloads), configure Cloud NAT:

```bash
# Create a Cloud Router
gcloud compute routers create my-router \
  --network=default \
  --region=us-central1

# Create a Cloud NAT configuration
gcloud compute routers nats create my-nat \
  --router=my-router \
  --region=us-central1 \
  --auto-allocate-nat-external-ips \
  --nat-all-subnet-ip-ranges
```

This gives all VMs in the region outbound internet access without external IPs. See Chapter ch02-05 for Cloud NAT gotchas.

### Scenario 3: Custom Route Overriding Default Gateway

If traffic is being routed to an NVA or VPN:

```bash
gcloud compute routes list --filter="network=my-vpc AND destRange=0.0.0.0/0" \
  --sort-by=priority
```

You'll see multiple routes. The lowest priority number wins. If the NVA route has a lower number than the default gateway route, traffic goes to the NVA. Either fix the NVA's forwarding configuration or create a more specific route for your traffic.

### Scenario 4: Need Both Internal-Only and Internet Access

For VMs that need to access Google APIs but not the general internet, use **Private Google Access** (Chapter ch02-02) instead of an external IP:

```bash
gcloud compute networks subnets update my-subnet \
  --region=us-central1 \
  --enable-private-google-access
```

This allows VMs without external IPs to reach Google APIs (Storage, BigQuery, etc.) through an internal route, without Cloud NAT.

## The Deeper Lesson

Internet access from a GCP VM is not a single toggle — it's the conjunction of multiple independent systems: IP addressing, routing, firewall rules, organization policies, and OS-level configuration. Each can independently block traffic, and diagnosing the failure requires checking all of them.

The mental model: think of outbound internet traffic as passing through a series of gates:

```
VM process → OS firewall → VPC firewall (egress) → Route table → NAT (external IP or Cloud NAT) → Internet
```

A failure at any gate blocks the traffic. The error message (or lack thereof — timeouts don't produce useful errors) doesn't tell you which gate failed. You have to test each one systematically.

This layered model is why `--verbosity=debug` on `gcloud` commands doesn't help for connectivity issues — the problem isn't in the `gcloud` request, it's in the network path. Use `curl -v`, `dig`, `traceroute`, and firewall rule inspection instead.

A practical habit: when creating VMs for workloads that need internet access, verify connectivity as part of your setup automation, not as an afterthought when `apt-get update` fails ten minutes into configuring the machine.

## Quick Reference

| Task | Command |
|------|---------|
| Check VM's external IP | `gcloud compute instances describe VM --zone=ZONE --format="get(networkInterfaces[0].accessConfigs[0].natIP)"` |
| List routes for a network | `gcloud compute routes list --filter="network=NETWORK"` |
| List egress firewall rules | `gcloud compute firewall-rules list --filter="network=NETWORK AND direction=EGRESS"` |
| Check implied firewall rules | Console → VPC network → Firewall → check "Show implied rules" |
| Test raw IP connectivity | `curl -v http://142.250.80.46` (from inside VM) |
| Test DNS resolution | `dig example.com` or `nslookup example.com` (from inside VM) |
| Check OS firewall | `sudo iptables -L -n` or `sudo ufw status` |
| Create Cloud NAT | `gcloud compute routers nats create NAT --router=ROUTER --region=REGION --auto-allocate-nat-external-ips --nat-all-subnet-ip-ranges` |
| Enable Private Google Access | `gcloud compute networks subnets update SUBNET --region=REGION --enable-private-google-access` |
| Debug network path | `traceroute -n DESTINATION` (from inside VM) |
