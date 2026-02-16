# Why Your Internal Load Balancer Only Works From Certain Subnets

## The Symptom

You deploy an Internal TCP/UDP Load Balancer (ILB) in `us-central1` to front a group of backend VMs. You create the forwarding rule, backend service, health checks — everything looks right. The health checks pass. The backends are healthy.

From a client VM in the same subnet as the backends (`10.0.1.0/24`), you can reach the load balancer:

```bash
curl http://10.0.1.100  # ILB's IP
```

```
HTTP/1.1 200 OK
```

From a client VM in a different subnet in the same VPC (`10.0.2.0/24`, also in `us-central1`), you can also reach it. But from a client VM in a subnet in a different region (`10.0.3.0/24` in `us-east1`):

```bash
curl http://10.0.1.100
```

```
curl: (7) Failed to connect to 10.0.1.100 port 80: Connection timed out
```

Or from a peered VPC:

```bash
curl http://10.0.1.100
```

Same timeout. The ILB's IP is routable (it's in the subnet range, which is exchanged via peering). But traffic doesn't reach the backends.

## What You Probably Tried

You verified the ILB is healthy:

```bash
gcloud compute backend-services get-health my-backend-service --region=us-central1
```

```yaml
backend: https://www.googleapis.com/compute/v1/projects/my-project/zones/us-central1-a/instanceGroups/my-ig
status:
  healthStatus:
  - healthState: HEALTHY
    instance: https://www.googleapis.com/compute/v1/projects/.../instances/backend-1
  - healthState: HEALTHY
    instance: https://www.googleapis.com/compute/v1/projects/.../instances/backend-2
```

Healthy. You checked firewall rules — the ILB's health check ranges and the client's IP ranges are allowed. You checked that the client can ping the backend VMs directly (bypassing the ILB) — that works. The problem is specific to traffic through the load balancer.

## What's Actually Happening

### Regional vs Global Internal Load Balancers

GCP has two types of internal load balancers, and they have very different reachability:

**Regional Internal TCP/UDP Load Balancer (Network passthrough LB)**
- Also known as the "internal passthrough network load balancer"
- Layer 4 (TCP/UDP)
- Regional scope by default
- Accessible from the same region only (unless global access is enabled)
- Does NOT require a proxy subnet

**Regional Internal HTTP(S) Load Balancer (Application LB)**
- Also known as the "internal Application Load Balancer"
- Layer 7 (HTTP/HTTPS)
- Regional scope by default
- Requires a **proxy-only subnet** in the same region
- Accessible from the same region only (unless global access is enabled)

**Cross-region Internal Load Balancer (Global)**
- Layer 7
- Global scope
- Requires proxy-only subnets in each region
- Accessible from any region

### The Global Access Flag

By default, a regional ILB is only accessible from clients in the **same region** as the ILB. A client in `us-east1` cannot reach an ILB in `us-central1`, even though both are in the same VPC and the IP is routable.

This is not a routing issue — it's a load balancer configuration issue. The ILB's forwarding rule has a `allowGlobalAccess` flag that defaults to `false`.

Check the current setting:

```bash
gcloud compute forwarding-rules describe my-ilb-rule --region=us-central1 \
  --format="get(allowGlobalAccess)"
```

If it returns `False` or empty, cross-region access is disabled.

### The Proxy-Only Subnet Requirement

Internal HTTP(S) Load Balancers (Layer 7) use Envoy proxies managed by Google. These proxies need IP addresses, which come from a dedicated **proxy-only subnet** in the same region.

If you create an internal HTTP(S) LB without a proxy-only subnet:

```
ERROR: (gcloud.compute.forwarding-rules.create) Could not fetch resource:
- Invalid value for field 'resource': '...'. A]proxy-only subnet must exist in the same region as the forwarding rule.
```

The proxy-only subnet is a subnet with `purpose=REGIONAL_MANAGED_PROXY`:

```bash
gcloud compute networks subnets create proxy-subnet \
  --network=my-vpc \
  --region=us-central1 \
  --range=10.100.0.0/24 \
  --purpose=REGIONAL_MANAGED_PROXY \
  --role=ACTIVE
```

Important details:
- The proxy-only subnet is shared by ALL internal HTTP(S) LBs in that region and VPC
- It must be large enough for the number of proxy instances (Google scales these automatically)
- Recommended: at least a `/24` or larger
- This subnet's IPs are NOT usable by VMs — it's exclusively for Envoy proxies
- You need one per region where you have internal L7 LBs

### VPC Peering and Internal Load Balancers

Traffic from a peered VPC to an ILB follows these rules:

**For Regional Internal TCP/UDP LB (passthrough):**
- The ILB's IP is in a subnet range. Peered VPCs receive subnet routes, so the IP is routable.
- But the load balancer only handles traffic from the same VPC by default.
- To allow peered VPC traffic: enable `allowGlobalAccess` on the forwarding rule AND ensure the peered VPC has a route to the ILB's subnet.

Actually, it's more nuanced. For passthrough (L4) ILBs with peered VPC access:

```bash
gcloud compute forwarding-rules update my-ilb-rule \
  --region=us-central1 \
  --allow-global-access
```

With global access enabled, the ILB accepts traffic from any region AND from peered VPCs. Without it, even peered VPCs in the same region may not be able to reach the ILB (depending on the GCP API version and specific configuration).

**For Internal HTTP(S) LB (Layer 7):**
- The Envoy proxies need to reach the backends. If the proxy-only subnet is in the same VPC as the backends, this works.
- Client traffic from peered VPCs hits the forwarding rule IP, which must be in the VPC where the LB is configured.
- Peered VPC clients can reach the ILB IP (it's in a subnet range exchanged via peering), but the LB must accept connections from outside its network.

### Firewall Rules for Health Checks

Internal load balancers use Google's health check probes, which come from specific IP ranges:

| Health Check Type | Source IP Ranges |
|------------------|-----------------|
| Legacy health checks | `35.191.0.0/16`, `130.211.0.0/22` |
| Health checks (current) | `35.191.0.0/16`, `130.211.0.0/22` |
| Regional health checks | Same ranges |

If you've restricted ingress firewall rules and don't allow these ranges, health checks fail and the LB marks all backends as unhealthy:

```bash
gcloud compute firewall-rules create allow-health-checks \
  --network=my-vpc \
  --allow=tcp:80 \
  --source-ranges=35.191.0.0/16,130.211.0.0/22 \
  --target-tags=backend
```

A common mistake: creating a firewall rule that allows traffic from the client subnet but forgetting the health check ranges. The LB shows all backends as UNHEALTHY, and traffic fails even though the firewall "allows" it.

### The Source IP Preservation Trap

Internal TCP/UDP LBs (passthrough) preserve the client's source IP — the backend sees the actual client IP. This means:

- Firewall rules on backends must allow the client IP ranges
- The backend must send return traffic directly to the client (not back through the LB)
- If the client is in a peered VPC, the backend needs a return route to the client's subnet

Internal HTTP(S) LBs (proxy-based) use the proxy's IP as the source. The backend sees an IP from the proxy-only subnet, not the client's IP. This affects:

- Firewall rules: backends must allow the proxy-only subnet range
- Application logging: to get the real client IP, read the `X-Forwarded-For` header
- IP-based access control in the application doesn't work without `X-Forwarded-For`

## The Fix

### Enable Global Access for Cross-Region/Cross-VPC Connectivity

```bash
# For an existing forwarding rule
gcloud compute forwarding-rules update my-ilb-rule \
  --region=us-central1 \
  --allow-global-access

# When creating a new forwarding rule
gcloud compute forwarding-rules create my-ilb-rule \
  --network=my-vpc \
  --subnet=my-subnet \
  --region=us-central1 \
  --ip-protocol=TCP \
  --ports=80 \
  --backend-service=my-backend-service \
  --backend-service-region=us-central1 \
  --allow-global-access
```

### Create Proxy-Only Subnet (for L7 ILBs)

```bash
gcloud compute networks subnets create proxy-subnet \
  --network=my-vpc \
  --region=us-central1 \
  --range=10.100.0.0/24 \
  --purpose=REGIONAL_MANAGED_PROXY \
  --role=ACTIVE
```

### Ensure Health Check Firewall Rules

```bash
gcloud compute firewall-rules create allow-health-checks \
  --network=my-vpc \
  --allow=tcp \
  --source-ranges=35.191.0.0/16,130.211.0.0/22 \
  --target-tags=backend
```

### Ensure Client-to-Backend Firewall Rules

For passthrough (L4) ILBs:
```bash
# Allow from client subnets (including peered VPCs)
gcloud compute firewall-rules create allow-clients \
  --network=my-vpc \
  --allow=tcp:80 \
  --source-ranges=10.0.0.0/8 \
  --target-tags=backend
```

For proxy-based (L7) ILBs:
```bash
# Allow from the proxy-only subnet
gcloud compute firewall-rules create allow-proxy \
  --network=my-vpc \
  --allow=tcp:80 \
  --source-ranges=10.100.0.0/24 \
  --target-tags=backend
```

### Diagnostic Commands

```bash
# Check forwarding rule config
gcloud compute forwarding-rules describe RULE --region=REGION

# Check backend health
gcloud compute backend-services get-health BACKEND_SERVICE --region=REGION

# Check for proxy-only subnets
gcloud compute networks subnets list --filter="purpose=REGIONAL_MANAGED_PROXY" --network=VPC

# Test connectivity
gcloud network-management connectivity-tests create test \
  --source-instance=CLIENT_VM \
  --destination-ip=ILB_IP \
  --destination-port=PORT \
  --protocol=TCP
```

## The Deeper Lesson

Internal load balancers in GCP have a "region-local by default" behavior that surprises everyone building multi-region or multi-VPC architectures. The `allowGlobalAccess` flag is the single most forgotten setting in ILB configuration.

The broader pattern: **GCP defaults to the most restrictive scope, and you must explicitly opt in to broader access.** Subnets default to regional. ILBs default to regional. Private Google Access defaults to off. This is a security-first design philosophy, but it means that anything beyond a single-region, single-VPC deployment requires explicitly enabling multiple cross-boundary features.

The proxy-only subnet requirement for L7 ILBs is a second trap: it's a subnet you don't put VMs in, with a purpose you've never seen before, and the error message when it's missing is clear but unexpected. Include proxy-only subnets in your Terraform modules for any VPC where you might use internal L7 load balancers.

For a full treatment of network accessibility patterns, see Chapter ch02-01 (external access) and Chapter ch02-03 (VPC peering transitivity — relevant because ILBs in hub VPCs need global access to serve spoke VPCs).

## Quick Reference

| Task | Command |
|------|---------|
| Enable global access on ILB | `gcloud compute forwarding-rules update RULE --region=REGION --allow-global-access` |
| Check global access setting | `gcloud compute forwarding-rules describe RULE --region=REGION --format="get(allowGlobalAccess)"` |
| Create proxy-only subnet | `gcloud compute networks subnets create NAME --network=VPC --region=REGION --range=CIDR --purpose=REGIONAL_MANAGED_PROXY --role=ACTIVE` |
| List proxy-only subnets | `gcloud compute networks subnets list --filter="purpose=REGIONAL_MANAGED_PROXY"` |
| Health check source ranges | `35.191.0.0/16`, `130.211.0.0/22` |
| Check backend health | `gcloud compute backend-services get-health SERVICE --region=REGION` |
| L4 ILB source IP behavior | Client IP preserved (passthrough) |
| L7 ILB source IP behavior | Proxy subnet IP (check `X-Forwarded-For` for client IP) |
| Default ILB scope | Regional only (same region, same VPC) |
| Global access scope | All regions in same VPC + peered VPCs |
