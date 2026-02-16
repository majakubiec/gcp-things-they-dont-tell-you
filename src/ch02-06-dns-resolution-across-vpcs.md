# DNS Resolution Across VPC Peers and Shared VPCs

## The Symptom

You have two VPCs peered together: `vpc-app` and `vpc-services`. A VM in `vpc-services` hosts an internal service and you've given it a DNS name using Cloud DNS private zones. From `vpc-services`:

```bash
dig my-service.internal.example.com
```

```
;; ANSWER SECTION:
my-service.internal.example.com. 300 IN A 10.1.0.5
```

Works. Now from a VM in `vpc-app` (which is peered with `vpc-services`):

```bash
dig my-service.internal.example.com
```

```
;; ANSWER SECTION:
;; (empty)

;; AUTHORITY SECTION:
. 10800 IN SOA a.root-servers.net. ...
```

NXDOMAIN. The private DNS zone exists, the peering is active, the VMs can ping each other by IP. But DNS resolution doesn't cross the peering boundary.

## What You Probably Tried

You checked that VPC peering is active and that routes are exchanged. They are — IP connectivity works fine. You checked the Cloud DNS private zone:

```bash
gcloud dns managed-zones describe internal-zone
```

```yaml
dnsName: internal.example.com.
visibility: private
privateVisibilityConfig:
  networks:
  - networkUrl: https://www.googleapis.com/compute/v1/projects/my-project/global/networks/vpc-services
```

There it is: the private zone is only visible to `vpc-services`. It was never attached to `vpc-app`.

## What's Actually Happening

### Cloud DNS Private Zones Are Per-Network

A Cloud DNS private zone is authoritative for a domain within specific VPC networks. When you create a private zone, you specify which networks can see it. By default, that's just the network you specify at creation time. VPC peering does **not** automatically share DNS zones.

This is a deliberate separation. VPC peering shares routes (IP connectivity). Cloud DNS manages name resolution. They're independent systems.

```
vpc-app ←──peering──→ vpc-services

IP connectivity: ✓ (routes exchanged via peering)
DNS resolution: ✗ (DNS zones are not shared via peering)
```

### Three Ways to Share DNS Across VPCs

**1. Add the peered VPC to the zone's visibility config**

The simplest approach — make the private zone visible to both networks:

```bash
gcloud dns managed-zones update internal-zone \
  --networks=vpc-services,vpc-app
```

Now both VPCs can resolve names in the zone. This works across projects too, but the networks must be in the same organization.

Limitation: this requires the DNS zone administrator to know about every VPC that needs access. In a hub-and-spoke model with many spokes, maintaining this list becomes tedious.

**2. DNS Peering**

Cloud DNS supports a dedicated **DNS peering** feature, separate from VPC peering. A DNS peering zone forwards queries from one VPC to another VPC's DNS resolution:

```bash
# In vpc-app's project, create a DNS peering zone
gcloud dns managed-zones create peer-to-services \
  --dns-name="internal.example.com." \
  --visibility=private \
  --networks=vpc-app \
  --description="DNS peering to vpc-services" \
  --peer-network=vpc-services
```

This tells Cloud DNS: "when a VM in `vpc-app` queries `internal.example.com`, forward that query to `vpc-services`'s DNS resolution." The query follows `vpc-services`'s private zone configuration.

Important: DNS peering is **also non-transitive**, just like VPC peering (Chapter ch02-03). If `vpc-app` DNS-peers with `vpc-services`, and `vpc-services` DNS-peers with `vpc-data`, queries from `vpc-app` for a zone in `vpc-data` will NOT be forwarded through `vpc-services` to `vpc-data`.

**3. DNS Forwarding**

For more complex scenarios (on-premises integration, third-party DNS), you can use Cloud DNS forwarding zones:

```bash
gcloud dns managed-zones create forward-to-onprem \
  --dns-name="corp.example.com." \
  --visibility=private \
  --networks=vpc-app \
  --forwarding-targets="10.0.0.53,10.0.0.54"
```

This forwards queries to specific DNS server IPs. The forwarding targets can be in the same VPC, a peered VPC, or reachable via VPN/Interconnect.

### Shared VPC DNS Behavior

In a Shared VPC setup, DNS works differently because all service projects share the host project's VPC. Private zones attached to the Shared VPC network are automatically visible to all service projects using that network.

```
Host Project (VPC owner)
  └── VPC: shared-network
      ├── DNS Zone: internal.example.com (attached to shared-network)
      │
      ├── Service Project A (uses shared-network) → Can resolve ✓
      ├── Service Project B (uses shared-network) → Can resolve ✓
      └── Service Project C (uses shared-network) → Can resolve ✓
```

This is one of the significant advantages of Shared VPC over VPC peering for multi-project architectures — DNS "just works" because everyone shares the same network.

However, there's a gotcha: **service projects can also create their own private zones for the same domain.** If Service Project A creates a private zone for `internal.example.com` attached to the shared network, it overrides the host project's zone for that domain for the entire network. Cloud DNS uses the most specific zone match, and if multiple zones match the same domain, the behavior depends on which zones are attached to the querying VM's network.

### Automatic Internal DNS

Compute Engine automatically creates DNS records for VMs:

```
INSTANCE_NAME.ZONE.c.PROJECT_ID.internal
```

For example: `my-vm.us-central1-a.c.my-project.internal`

These automatic records are resolved by the metadata server's DNS resolver (`169.254.169.254`). They're always available within the project. But what about across peered VPCs?

By default, automatic internal DNS names are **not resolvable across VPC peers**. A VM in `vpc-app` cannot resolve `my-vm.us-central1-a.c.services-project.internal` even though the VMs are in peered networks.

For cross-project automatic DNS, you need to use the full internal DNS name and enable **cross-project DNS resolution** via Cloud DNS:

```bash
gcloud dns managed-zones create cross-project-peer \
  --dns-name="services-project.internal." \
  --visibility=private \
  --networks=vpc-app \
  --peer-network=vpc-services \
  --peer-project=services-project
```

Or simply use IP addresses. In many cases, DNS-based service discovery across VPCs is better handled by Private Service Connect (Chapter ch02-03) or a service mesh, not by raw DNS resolution.

### The Response Policy Zone Wrinkle

Cloud DNS Response Policy Zones (RPZ) let you override DNS responses for specific names:

```bash
gcloud dns response-policies create my-policy \
  --networks=vpc-app \
  --description="DNS overrides"

gcloud dns response-policies rules create block-external \
  --response-policy=my-policy \
  --dns-name="malicious.example.com." \
  --behavior=behaviorUnspecified \
  --local-data="malicious.example.com.,A,10.0.0.1"
```

RPZs are evaluated before normal DNS resolution. If you have an RPZ in one VPC but not a peered VPC, the same DNS query returns different results depending on which VPC the query originates from. This is a feature (per-network DNS policy), but it can cause confusion when debugging DNS discrepancies between peered networks.

## The Fix

### For Simple Peering: Add Both Networks to the Zone

```bash
# Check current zone config
gcloud dns managed-zones describe internal-zone \
  --format="get(privateVisibilityConfig.networks)"

# Add the peered network
gcloud dns managed-zones update internal-zone \
  --networks=vpc-services,vpc-app
```

### For Hub-and-Spoke: Use DNS Peering Zones

In each spoke VPC, create a DNS peering zone pointing to the hub:

```bash
# In each spoke project
gcloud dns managed-zones create peer-to-hub \
  --dns-name="internal.example.com." \
  --visibility=private \
  --networks=vpc-spoke \
  --peer-network=vpc-hub
```

Remember: this is non-transitive. Each spoke must DNS-peer directly with the VPC that hosts the zone.

### For On-Premises Integration: Forwarding Zones + Inbound Forwarding

If on-premises clients need to resolve Cloud DNS names:

```bash
# Enable inbound DNS forwarding in the VPC
gcloud dns policies create inbound-policy \
  --networks=vpc-services \
  --enable-inbound-forwarding
```

This creates forwarding addresses in the VPC that on-premises DNS servers can forward to. Check the assigned addresses:

```bash
gcloud dns policies describe inbound-policy
```

Then configure your on-premises DNS to forward `internal.example.com` queries to those addresses.

### Verify DNS Resolution

From inside a VM:

```bash
# Test resolution
dig my-service.internal.example.com

# Check which DNS server is being used
dig my-service.internal.example.com +short +identify

# Query the metadata server directly
dig @169.254.169.254 my-service.internal.example.com
```

From outside (to verify the zone configuration):

```bash
# List record sets
gcloud dns record-sets list --zone=internal-zone
```

## The Deeper Lesson

DNS and network connectivity are separate planes in GCP. VPC peering gives you IP reachability. Cloud DNS gives you name resolution. They must be configured independently, and each has its own visibility model.

This separation is actually a strength — you can have DNS configurations that don't follow the network topology. A VPC can resolve names from a zone it's not peered with (via DNS peering), and two peered VPCs can have completely different DNS views of the same domain.

But it means you can't assume that "peered networks can reach each other" implies "peered networks can resolve each other's names." Always configure DNS explicitly for every network that needs resolution.

The same principle applies in Shared VPCs, but in reverse: DNS sharing is automatic (because there's one network), which can cause unexpected zone conflicts when multiple service projects create zones for the same domain.

For more on automatic internal DNS names, see Chapter ch07-05.

## Quick Reference

| Task | Command |
|------|---------|
| Create private DNS zone | `gcloud dns managed-zones create ZONE --dns-name="DOMAIN." --visibility=private --networks=VPC` |
| Add network to existing zone | `gcloud dns managed-zones update ZONE --networks=VPC1,VPC2` |
| Create DNS peering zone | `gcloud dns managed-zones create ZONE --dns-name="DOMAIN." --visibility=private --networks=LOCAL_VPC --peer-network=REMOTE_VPC` |
| Create forwarding zone | `gcloud dns managed-zones create ZONE --dns-name="DOMAIN." --visibility=private --networks=VPC --forwarding-targets="IP1,IP2"` |
| Enable inbound forwarding | `gcloud dns policies create POLICY --networks=VPC --enable-inbound-forwarding` |
| List zones | `gcloud dns managed-zones list` |
| Check zone visibility | `gcloud dns managed-zones describe ZONE --format="get(privateVisibilityConfig.networks)"` |
| List records in zone | `gcloud dns record-sets list --zone=ZONE` |
| Test from inside VM | `dig HOSTNAME` or `dig @169.254.169.254 HOSTNAME` |
| DNS peering transitivity | Non-transitive (same as VPC peering) |
| Automatic internal DNS format | `INSTANCE.ZONE.c.PROJECT.internal` |
