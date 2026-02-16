# VPC Peering Is Not Transitive and It Will Bite You

## The Symptom

You have three VPCs:

- `vpc-hub` — your shared services network (monitoring, logging, CI/CD)
- `vpc-app` — your application workloads
- `vpc-data` — your databases and data pipelines

You set up VPC peering between `vpc-hub` and `vpc-app`. Works great — VMs in `vpc-app` can reach services in `vpc-hub`. You set up VPC peering between `vpc-hub` and `vpc-data`. Also works — VMs in `vpc-data` can reach services in `vpc-hub`.

Now you need VMs in `vpc-app` to reach databases in `vpc-data`. Both are peered with `vpc-hub`. Traffic should flow `vpc-app` → `vpc-hub` → `vpc-data`, right?

```bash
# From a VM in vpc-app:
ping 10.2.0.5  # IP of a database VM in vpc-data
```

```
PING 10.2.0.5 (10.2.0.5) 56(84) bytes of data.
^C
--- 10.2.0.5 ping statistics ---
5 packets transmitted, 0 received, 100% packet loss
```

Nothing. No route. No error. Just dropped packets.

## What You Probably Tried

You checked the peering connections:

```bash
gcloud compute networks peerings list --network=vpc-hub
```

```
NAME          NETWORK  PEER_NETWORK
peer-to-app   vpc-hub  vpc-app
peer-to-data  vpc-hub  vpc-data
```

Both peerings are active. You checked the routes:

```bash
gcloud compute routes list --filter="network=vpc-app"
```

You see routes for `vpc-hub`'s subnets (imported via peering) but **no routes for `vpc-data`'s subnets**. The routes stop at one hop.

You might have tried adding a static route in `vpc-app` pointing to `vpc-data`'s CIDR with the next hop in `vpc-hub`. This doesn't work either — you can't set a next-hop that's in a peered network for traffic destined to another peered network.

## What's Actually Happening

### The Non-Transitive Rule

VPC peering in GCP is explicitly **non-transitive**. This is documented, but the implication doesn't sink in until you design a hub-and-spoke topology and discover it doesn't work.

The rule: if VPC-A peers with VPC-B, and VPC-B peers with VPC-C, VPC-A **cannot** reach VPC-C through VPC-B. Peering only exchanges routes between directly peered networks. Those routes are not re-exported to other peers.

Visually:

```
vpc-app ←──peering──→ vpc-hub ←──peering──→ vpc-data
   │                     │                     │
   │  Can reach vpc-hub  │  Can reach vpc-hub  │
   │                     │                     │
   └──── CANNOT reach vpc-data ────────────────┘
```

This is a fundamental property of GCP VPC peering. It's not a bug, it's not a misconfiguration, and it can't be worked around with routes, firewall rules, or any combination of settings. The peering fabric itself won't forward traffic transitively.

### Why It's Non-Transitive

Google's VPC peering is implemented at the network fabric level, not as a routing protocol. When you create a peering, the two VPCs exchange subnet routes (and optionally custom routes). Each VPC installs the peer's routes in its own route table. But route installation is one level deep — a VPC doesn't re-export learned peering routes to its other peers.

This is a deliberate design choice. Transitive peering would create:

- **Blast radius problems**: peering VPC-A with VPC-B would implicitly expose VPC-A to every other VPC peered with VPC-B
- **Route conflicts**: overlapping CIDR ranges in different peers would create ambiguous routing
- **Security boundary violations**: teams managing VPC-A might not want implicit connectivity to VPC-C

AWS has the same limitation with VPC peering (though Transit Gateway solves it). Azure's VNet peering is also non-transitive. This is an industry pattern, not a GCP quirk.

### The Hub-and-Spoke Dream vs Reality

The hub-and-spoke topology is natural: one central VPC for shared services, multiple spoke VPCs for workloads. It works in traditional networking with a router at the hub. In GCP VPC peering, the hub can talk to each spoke, but spokes can't talk to each other through the hub.

```
     vpc-spoke-1
         │
      peering
         │
    vpc-hub (shared services)
         │
      peering
         │
     vpc-spoke-2

spoke-1 → hub: ✓
spoke-2 → hub: ✓
spoke-1 → spoke-2 via hub: ✗
```

### Subnet Route Import/Export

Peering has configuration options for route exchange:

```bash
gcloud compute networks peerings update peer-to-app \
  --network=vpc-hub \
  --export-custom-routes \
  --import-custom-routes
```

These flags control whether **custom** routes (static routes and routes learned from Cloud Router/BGP) are exchanged. Subnet routes are always exchanged. But even with `--export-custom-routes`, routes learned from *other peerings* are not exported. Only routes native to the VPC (its own subnets and its own static/BGP routes) are exported.

### Route Import/Export Nuances

When you enable custom route import/export on a peering, here's what gets exchanged:

| Route Type | Exported to Peer? |
|-----------|------------------|
| Subnet routes (automatic) | Always, by default |
| Static routes in this VPC | Yes, if `export-custom-routes` is set |
| BGP routes from Cloud Router in this VPC | Yes, if `export-custom-routes` is set |
| Routes learned from OTHER peerings | **Never** |
| Routes learned from Cloud VPN in a peered VPC | **Never** (unless re-advertised) |

This "never re-export peering routes" rule is the non-transitivity enforcement.

## The Fix

### Option 1: Direct Peering Between All VPCs

The simplest solution: create direct peering between every pair of VPCs that need connectivity.

```bash
# Peer vpc-app directly with vpc-data
gcloud compute networks peerings create peer-app-to-data \
  --network=vpc-app \
  --peer-network=vpc-data

gcloud compute networks peerings create peer-data-to-app \
  --network=vpc-data \
  --peer-network=vpc-app
```

Downsides:
- **O(n^2) peering connections**: 3 VPCs need 3 peerings. 10 VPCs need 45.
- **Peering limit**: each VPC has a maximum of 25 peering connections (can be increased by quota request, but there's a hard cap).
- **No centralized control**: traffic between spokes doesn't pass through the hub, so you can't inspect or filter it centrally.
- **CIDR overlap restrictions**: peered VPCs cannot have overlapping subnet CIDRs. With many VPCs, this becomes a real IP planning challenge.

### Option 2: Shared VPC (Instead of Peering)

If the VPCs are in the same organization, **Shared VPC** might be a better architecture. Instead of separate VPCs peered together, you have one host project with the VPC, and service projects that share its subnets:

```bash
# Enable Shared VPC on the host project
gcloud compute shared-vpc enable host-project

# Associate service projects
gcloud compute shared-vpc associated-projects add app-project \
  --host-project=host-project

gcloud compute shared-vpc associated-projects add data-project \
  --host-project=host-project
```

With Shared VPC, all workloads share the same VPC and can reach each other through normal routing. The transitivity problem disappears because there's only one network.

Downsides:
- Requires organizational buy-in (centralized network management)
- Subnet-level IAM needed to control which projects can use which subnets
- All DNS is shared (Chapter ch02-06)
- Firewall rules are centralized (may conflict with team autonomy)

### Option 3: HA VPN Between Spoke VPCs

For spoke-to-spoke connectivity without direct peering, you can create HA VPN tunnels:

```bash
# This is more complex but allows transit routing
# Create VPN gateways in both spoke VPCs
gcloud compute vpn-gateways create gw-app \
  --network=vpc-app \
  --region=us-central1

gcloud compute vpn-gateways create gw-data \
  --network=vpc-data \
  --region=us-central1

# Create VPN tunnels between them (with Cloud Router and BGP)
# ... (full configuration omitted for brevity)
```

VPN tunnels use BGP to exchange routes, and BGP routes CAN be exported to peered networks (if `export-custom-routes` is set). This is the workaround for transitivity: replace peering with VPN for the connections that need transit.

Downsides:
- VPN has bandwidth limits (3 Gbps per tunnel, up to 4 tunnels for HA)
- VPN adds latency (encryption/decryption)
- More complex to manage
- VPN costs money (per tunnel-hour)

### Option 4: Network Connectivity Center (NCC)

Google's **Network Connectivity Center** is the intended solution for hub-and-spoke topologies. It creates a hub that spokes connect to via VPN tunnels or VLAN attachments, and NCC handles transit routing:

```bash
# Create an NCC hub
gcloud network-connectivity hubs create my-hub

# Create spokes (VPN-based)
gcloud network-connectivity spokes create spoke-app \
  --hub=my-hub \
  --vpn-tunnels=tunnel-app-1,tunnel-app-2 \
  --region=us-central1
```

NCC provides transitive routing between spokes through the hub. It's the "right" solution architecturally but adds complexity and cost.

### Option 5: Private Service Connect (For Specific Services)

If you only need spoke VPCs to reach specific services (not full network connectivity), **Private Service Connect** (PSC) lets you publish a service from one VPC and consume it from another without peering:

```bash
# In vpc-data: publish a service
gcloud compute service-attachments create db-service \
  --producer-forwarding-rule=db-ilb \
  --connection-preference=ACCEPT_AUTOMATIC \
  --nat-subnets=psc-nat-subnet

# In vpc-app: consume the service
gcloud compute forwarding-rules create db-endpoint \
  --network=vpc-app \
  --subnet=app-subnet \
  --target-service-attachment=projects/data-project/regions/us-central1/serviceAttachments/db-service
```

PSC creates a unidirectional, service-level connection. No peering needed. No transitivity issues. The consumer gets a forwarding rule (IP address) in their VPC that routes to the producer's service.

## The Deeper Lesson

VPC peering is a point-to-point construct, not a networking fabric. It solves the specific problem of "these two VPCs need to talk to each other" and nothing more. The moment you need three or more VPCs with interconnectivity, you've outgrown peering.

The progression of networking complexity in GCP typically goes:

1. **Single VPC**: everything can reach everything (simplest)
2. **Shared VPC**: multiple projects, one network (still simple routing)
3. **VPC peering**: two isolated networks that need connectivity (point-to-point)
4. **NCC / VPN mesh**: multiple networks with transit requirements (full mesh)
5. **Private Service Connect**: service-level connectivity without network-level connectivity (most granular)

Most teams start with peering because it's simple to set up. Then they hit the transitivity wall and have to re-architect. If you're designing a multi-VPC architecture from scratch, consider Shared VPC or NCC from the start.

The same non-transitivity applies to Cloud DNS peering zones (Chapter ch02-06) — DNS queries can be forwarded from one VPC to a peered VPC, but the peered VPC won't further forward them to its own peers. The pattern is consistent across GCP networking.

## Quick Reference

| Task | Command |
|------|---------|
| Create VPC peering | `gcloud compute networks peerings create NAME --network=VPC --peer-network=PEER_VPC` |
| List peerings | `gcloud compute networks peerings list --network=VPC` |
| Enable custom route export | `gcloud compute networks peerings update NAME --network=VPC --export-custom-routes` |
| Enable custom route import | `gcloud compute networks peerings update NAME --network=VPC --import-custom-routes` |
| Check peered routes | `gcloud compute routes list --filter="network=VPC" --format="table(name, destRange, nextHopPeering)"` |
| Peering limit per VPC | 25 (default, can request increase) |
| Transitive routing? | No — peering routes are never re-exported to other peers |
| Alternative for hub-and-spoke | Shared VPC, NCC, or VPN mesh |
| Alternative for service access | Private Service Connect |
| Subnet overlap in peered VPCs? | Not allowed — CIDR ranges must not overlap |
