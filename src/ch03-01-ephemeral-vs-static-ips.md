# Ephemeral vs Static IPs: What Happens on Stop, Delete, and Live Migration

## The Symptom

You set up a VM, configure DNS to point at its external IP, tell your team the address, and move on. Two weeks later, someone stops the VM over the weekend to save costs. Monday morning, the VM is started back up. DNS still points to the old IP. But the VM has a different IP now, and nobody can reach it.

Or worse: you stop and start a VM during a maintenance window, and a downstream service that hardcoded the IP starts failing silently. Nobody notices until customers report errors hours later.

```bash
# Before stop
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
# 34.70.123.45

gcloud compute instances stop my-vm --zone=us-central1-a
gcloud compute instances start my-vm --zone=us-central1-a

# After start
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
# 34.70.89.12  ← Different IP!
```

## What You Probably Tried

You assumed the IP was permanent because it was assigned to your VM. In most on-premises environments, an IP is an IP — it stays until someone changes it. In GCP, the default external IP type is **ephemeral**, which means "temporary, assigned for the lifetime of the current run."

You might have tried re-assigning the old IP, but it's gone — returned to Google's pool and potentially assigned to another customer.

## What's Actually Happening

### Two Types of External IPs

| Type | Lifetime | Survives Stop/Start? | Survives Delete? | Cost When Unattached |
|------|----------|---------------------|-----------------|---------------------|
| **Ephemeral** | Until VM is stopped or deleted | No | No | N/A (released immediately) |
| **Static** | Until you explicitly release it | Yes | Yes (remains reserved) | **$0.010/hour** (~$7.30/month) |

Ephemeral IPs are the default. When you create a VM without specifying an IP type, you get an ephemeral external IP. It works identically to a static IP while the VM is running. The difference only matters when the VM stops.

### What Happens During Each Operation

**Stop + Start:**
- Ephemeral external IP: **released on stop**, new IP assigned on start
- Static external IP: **retained** across stop/start
- Internal IP: **retained** (always, for both types)

**Reset (reboot):**
- Ephemeral external IP: **retained** (the VM doesn't stop, it reboots in place)
- Static external IP: **retained**
- Internal IP: **retained**

**Delete:**
- Ephemeral external IP: **released**
- Static external IP: **detached from VM but remains reserved** in your project (and billed!)
- Internal IP: **released**

**Live Migration:**
- Ephemeral external IP: **retained** (the VM doesn't stop from the network's perspective)
- Static external IP: **retained**
- Internal IP: **retained**

**Suspend + Resume:**
- Ephemeral external IP: **released on suspend**, new IP on resume
- Static external IP: **retained**
- Internal IP: **retained**

The critical distinction: **stop/start changes ephemeral IPs. Reset does not.** This is because stop/start involves deallocating and reallocating the VM on potentially different hardware (see Chapter ch03-06), while reset just reboots the OS on the same hardware.

### The Billing Trap: Unused Static IPs

Static IPs that are reserved but not attached to a running VM are billed at approximately **$0.010/hour** ($7.30/month per IP). This adds up when you:

1. Delete a VM but forget to release its static IP
2. Stop a VM for an extended period (the static IP is still reserved and attached, but since the VM isn't running, you're paying for the IP without using it)
3. Reserve IPs "for later" and forget about them

Check for orphaned static IPs:

```bash
gcloud compute addresses list --filter="status=RESERVED"
```

Any address with `status=RESERVED` and no `users` field is unattached and costing you money. See Chapter ch09-02 for a full treatment of orphaned resources.

### Internal IPs

Internal IPs have their own ephemeral vs static distinction:

```bash
# Reserve a static internal IP
gcloud compute addresses create my-internal-ip \
  --subnet=my-subnet \
  --region=us-central1 \
  --addresses=10.0.1.50

# Use it when creating a VM
gcloud compute instances create my-vm \
  --zone=us-central1-a \
  --subnet=my-subnet \
  --private-network-ip=10.0.1.50
```

Internal IPs (both ephemeral and static) are retained across stop/start — they don't change. The ephemeral vs static distinction for internal IPs matters only for reservation: a static internal IP can be reserved before a VM is created and remains reserved after the VM is deleted.

### The Auto-Mode Subnet Complication

In auto-mode VPCs (including the `default` network), subnets are created automatically with predefined CIDR ranges. Ephemeral internal IPs are assigned from these ranges. If you need a specific internal IP, you must use a static reservation.

In custom-mode VPCs, you define the subnets and can plan your IP allocation. Static internal IP reservations are more common in custom VPCs.

## The Fix

### Promote an Ephemeral IP to Static

If a VM already has an ephemeral IP that you want to keep:

```bash
# Get the current IP
CURRENT_IP=$(gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)")

# Promote it to static
gcloud compute addresses create my-static-ip \
  --addresses=$CURRENT_IP \
  --region=us-central1
```

This reserves the current IP as a static address without any downtime. The VM continues using the same IP, but now it's static and will survive stop/start.

### Create a VM with a Static IP from the Start

```bash
# Reserve a static IP
gcloud compute addresses create my-static-ip --region=us-central1

# Get the reserved IP
gcloud compute addresses describe my-static-ip --region=us-central1 \
  --format="get(address)"
# 34.70.200.100

# Create VM with the static IP
gcloud compute instances create my-vm \
  --zone=us-central1-a \
  --address=my-static-ip
```

### In Terraform

```hcl
resource "google_compute_address" "static" {
  name   = "my-static-ip"
  region = "us-central1"
}

resource "google_compute_instance" "vm" {
  name         = "my-vm"
  machine_type = "e2-micro"
  zone         = "us-central1-a"

  network_interface {
    subnetwork = "my-subnet"
    access_config {
      nat_ip = google_compute_address.static.address
    }
  }
}
```

### Release Unused Static IPs

```bash
# List all reserved (unattached) static IPs
gcloud compute addresses list --filter="status=RESERVED"

# Release one
gcloud compute addresses delete my-old-ip --region=us-central1
```

### Don't Use IPs at All: Use DNS

The best long-term fix is to stop depending on IP addresses. Use Cloud DNS or internal DNS names:

```bash
# Automatic internal DNS (always available)
# Format: INSTANCE_NAME.ZONE.c.PROJECT_ID.internal
ping my-vm.us-central1-a.c.my-project.internal
```

For external access, point a DNS record at the static IP and always use the DNS name in configurations. If the IP changes (or you migrate to a load balancer later), you update DNS, not every downstream configuration.

## The Deeper Lesson

Ephemeral IPs are the default because GCP wants you to treat VMs as replaceable. In a well-designed architecture, individual VMs come and go — they're behind load balancers, in managed instance groups, or part of auto-scaling clusters. No individual VM's IP matters.

The moment you hardcode an IP — in a firewall rule, a DNS record, a config file, a partner's allowlist — you've created a coupling to a specific VM identity that GCP's infrastructure model doesn't guarantee. Static IPs are the escape hatch for when you need that coupling, but they come with a cost (literal billing and operational overhead of managing reserved IPs).

The principle: **use static IPs only when a specific IP must be stable (allowlists, DNS A records, legacy integrations). For everything else, use DNS names, load balancers, or service discovery.** And when you do use static IPs, put them in Terraform so they're tracked as infrastructure, not forgotten in a billing line item.

## Quick Reference

| Task | Command |
|------|---------|
| Check IP type | `gcloud compute instances describe VM --zone=ZONE --format="get(networkInterfaces[0].accessConfigs[0].type)"` |
| Reserve static external IP | `gcloud compute addresses create NAME --region=REGION` |
| Reserve static internal IP | `gcloud compute addresses create NAME --subnet=SUBNET --region=REGION --addresses=IP` |
| Promote ephemeral to static | `gcloud compute addresses create NAME --addresses=CURRENT_IP --region=REGION` |
| List all static IPs | `gcloud compute addresses list` |
| List orphaned static IPs | `gcloud compute addresses list --filter="status=RESERVED"` |
| Release a static IP | `gcloud compute addresses delete NAME --region=REGION` |
| Cost of unused static IP | ~$0.010/hour (~$7.30/month) |
| Internal IP behavior on stop/start | Retained (both ephemeral and static) |
| External ephemeral on stop/start | Released and reassigned |
| External ephemeral on reset | Retained |
| External ephemeral on live migration | Retained |
