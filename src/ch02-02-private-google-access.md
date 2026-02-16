# Private Google Access: The Setting You Always Forget

## The Symptom

You followed security best practices. Your VMs don't have external IPs. You configured Cloud NAT for outbound internet access. Everything works — your VMs can install packages, reach external APIs, and talk to each other.

Then you try to access a Google Cloud service:

```bash
gsutil ls gs://my-bucket
```

```
ServiceException: 401 Anonymous caller does not have storage.objects.list access to the Google Cloud Storage bucket.
```

Or with a Python client:

```python
from google.cloud import storage
client = storage.Client()
list(client.list_buckets())
```

```
google.api_core.exceptions.Forbidden: 403 Request had insufficient authentication scopes.
```

Wait — you've seen that error before (Chapter ch01-01). But this time the scopes are fine. What's actually happening is the request is hitting the public Google API endpoint, going out through Cloud NAT, and coming back in — but the authentication headers are getting mangled or the token doesn't work because the request path isn't what Google expects for internal VM traffic.

Or maybe it's simpler: you didn't configure Cloud NAT, and without an external IP, the VM simply can't reach `storage.googleapis.com` at all:

```bash
curl -v https://storage.googleapis.com
```

```
* Could not resolve host: storage.googleapis.com
```

The fix for both scenarios: **Private Google Access** — a subnet-level setting that lets VMs without external IPs reach Google APIs through an internal network path, without Cloud NAT and without an external IP.

## What You Probably Tried

If you already have Cloud NAT configured, you might not realize there's a problem at all — Google API traffic goes out through NAT, over the internet, and back to Google. It works. But it's suboptimal:

- Traffic exits Google's network and re-enters it, adding latency
- You pay egress charges for traffic that could stay internal
- Cloud NAT port allocation and connection tracking applies unnecessarily
- You're dependent on Cloud NAT's availability for Google API access

If you don't have Cloud NAT, you tried adding an external IP to the VM. This works but defeats the purpose of keeping VMs internal-only.

## What's Actually Happening

### The Routing Problem

Google Cloud APIs (`storage.googleapis.com`, `bigquery.googleapis.com`, etc.) resolve to public IP addresses. When your VM sends a request to `storage.googleapis.com`:

1. DNS resolves to a public IP (e.g., `142.250.x.x`)
2. The VM tries to route to that IP
3. Without an external IP or Cloud NAT, there's no route — the packet has no source address for the return trip
4. The connection fails

Even with Cloud NAT, the traffic takes the public internet path: VM → Cloud NAT → public internet → Google's front-end servers → back to your project. This is functional but wasteful.

### What Private Google Access Does

Private Google Access (PGA) is a subnet-level setting that creates a special routing exception. When enabled:

1. DNS still resolves Google API endpoints to public IPs
2. But the VPC route table has a special route that intercepts traffic to Google API IP ranges
3. That traffic is routed internally through Google's network, never leaving it
4. The VM's internal IP is used as the source address — no external IP or NAT needed
5. Google's API servers accept the request because they recognize it as internal GCP traffic

The key: **PGA only applies to Google APIs and services.** It doesn't give VMs general internet access. A VM with PGA enabled but no external IP and no Cloud NAT can reach `storage.googleapis.com` but cannot reach `api.github.com`.

### What PGA Covers

PGA enables access to:

- All Google Cloud APIs (`*.googleapis.com`)
- Google's restricted VIP ranges (`199.36.153.4/30` for `restricted.googleapis.com`)
- Google's private VIP ranges (`199.36.153.8/30` for `private.googleapis.com`)
- Container Registry / Artifact Registry (`gcr.io`, `pkg.dev`)
- Google-managed services that use Google API endpoints

PGA does NOT cover:
- General internet access
- Third-party APIs
- Google Workspace web applications (unless accessed via API)
- Any non-Google endpoint

### The Three Flavors of Google API Access

GCP actually offers three VIP (Virtual IP) options for accessing Google APIs from internal VMs. PGA enables the first, but you can configure the others for stricter security:

| VIP | DNS Target | IP Range | What It Allows |
|-----|-----------|----------|---------------|
| Default (PGA) | `*.googleapis.com` (standard DNS) | Google's public ranges | All Google APIs |
| `private.googleapis.com` | `private.googleapis.com` | `199.36.153.8/30` | All Google APIs (same as default, but via explicit VIP) |
| `restricted.googleapis.com` | `restricted.googleapis.com` | `199.36.153.4/30` | Only APIs supported by VPC Service Controls |

To use `restricted.googleapis.com`, you configure Cloud DNS to override `*.googleapis.com` to resolve to `199.36.153.4/30`:

```bash
# Create a DNS zone for googleapis.com
gcloud dns managed-zones create googleapis \
  --dns-name="googleapis.com." \
  --visibility=private \
  --networks=my-vpc \
  --description="Route Google API traffic to restricted VIP"

# Add CNAME record
gcloud dns record-sets create "*.googleapis.com." \
  --zone=googleapis \
  --type=CNAME \
  --ttl=300 \
  --rrdatas="restricted.googleapis.com."

# Add A records for the restricted VIP
gcloud dns record-sets create "restricted.googleapis.com." \
  --zone=googleapis \
  --type=A \
  --ttl=300 \
  --rrdatas="199.36.153.4,199.36.153.5,199.36.153.6,199.36.153.7"
```

This is commonly used with VPC Service Controls to ensure that API traffic goes through the restricted path and is subject to perimeter checks.

### PGA and the Metadata Server

PGA does not affect access to the metadata server (`169.254.169.254`). The metadata server is always reachable from any VM regardless of PGA settings — it's a link-local address handled by the hypervisor, not routed through the VPC.

This matters because ADC (Chapter ch01-07) uses the metadata server for credentials. Even without PGA, your VM can get access tokens. It just can't use them to reach Google APIs if there's no route to the API endpoints.

### PGA and Cloud DNS

PGA also enables access to Cloud DNS. Without PGA (and without an external IP), a VM can't resolve DNS through Google's public DNS servers. However, Compute Engine VMs use the metadata server (169.254.169.254) for DNS resolution by default, which handles resolution internally. The issue arises when:

- You've configured custom DNS servers that are external
- You're using DNS forwarding to on-premises and the forwarding path is broken
- You've overridden `/etc/resolv.conf` to point to external DNS servers

### The Subnet-Level Trap

PGA is configured **per subnet**, not per VPC and not per VM. This means:

- Two VMs in different subnets of the same VPC can have different PGA settings
- You can forget to enable it on one subnet while having it on another
- New subnets don't inherit PGA from existing subnets — you have to enable it explicitly on each one

```bash
# Check PGA status for all subnets in a network
gcloud compute networks subnets list --network=my-vpc \
  --format="table(name, region, privateIpGoogleAccess)"
```

If you see `False` for any subnet that has VMs without external IPs, those VMs can't reach Google APIs (unless Cloud NAT is configured).

## The Fix

### Enable Private Google Access on a Subnet

```bash
gcloud compute networks subnets update my-subnet \
  --region=us-central1 \
  --enable-private-google-access
```

This takes effect within seconds. No VM restart needed.

### Verify It's Enabled

```bash
gcloud compute networks subnets describe my-subnet \
  --region=us-central1 \
  --format="get(privateIpGoogleAccess)"
```

Should return `True`.

### Verify API Access from the VM

```bash
# Test from inside the VM (without external IP)
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" \
  | python3 -m json.tool

# Then test API access
gsutil ls gs://my-bucket
```

### Enable PGA on All Subnets in a VPC (Script)

```bash
for SUBNET in $(gcloud compute networks subnets list \
  --network=my-vpc \
  --format="csv[no-heading](name,region)"); do
  
  NAME=$(echo $SUBNET | cut -d',' -f1)
  REGION=$(echo $SUBNET | cut -d',' -f2)
  
  echo "Enabling PGA on $NAME in $REGION"
  gcloud compute networks subnets update "$NAME" \
    --region="$REGION" \
    --enable-private-google-access
done
```

### In Terraform

```hcl
resource "google_compute_subnetwork" "my_subnet" {
  name                     = "my-subnet"
  ip_cidr_range            = "10.0.0.0/24"
  region                   = "us-central1"
  network                  = google_compute_network.my_vpc.id
  private_ip_google_access = true  # This is the setting
}
```

### When PGA Isn't Enough

If your VMs need both Google API access AND general internet access without external IPs, you need **both** PGA and Cloud NAT:

- PGA handles Google API traffic (internal path, no egress cost)
- Cloud NAT handles everything else (external path, egress cost applies)

They don't conflict. PGA routes take precedence for Google API destinations, and Cloud NAT handles the rest.

## The Deeper Lesson

Private Google Access is one of those settings that should arguably be on by default but isn't, because it was added after VPC subnets were designed. The default assumption in early GCP was that VMs would have external IPs. The shift toward internal-only VMs came later, and PGA was the retrofit.

The broader pattern: **GCP networking defaults assume simple, internet-facing architectures.** The moment you move to a more secure posture (internal IPs only, Cloud NAT, Private Service Connect), you enter a world where multiple settings need to be explicitly enabled, and forgetting any one of them breaks connectivity in non-obvious ways.

A practical rule: **any time you create a subnet for VMs that won't have external IPs, enable Private Google Access in the same operation.** Make it part of your subnet creation template, Terraform module, or automation script. The cost of enabling PGA on a subnet that doesn't need it is zero. The cost of forgetting it on a subnet that does is a debugging session at 2 AM.

## Quick Reference

| Task | Command |
|------|---------|
| Enable PGA on a subnet | `gcloud compute networks subnets update SUBNET --region=REGION --enable-private-google-access` |
| Check PGA status | `gcloud compute networks subnets describe SUBNET --region=REGION --format="get(privateIpGoogleAccess)"` |
| Check all subnets in a VPC | `gcloud compute networks subnets list --network=VPC --format="table(name, region, privateIpGoogleAccess)"` |
| Disable PGA | `gcloud compute networks subnets update SUBNET --region=REGION --no-enable-private-google-access` |
| Terraform setting | `private_ip_google_access = true` in `google_compute_subnetwork` |
| Restricted VIP range | `199.36.153.4/30` (`restricted.googleapis.com`) |
| Private VIP range | `199.36.153.8/30` (`private.googleapis.com`) |
| PGA scope | Google APIs only — does NOT provide general internet access |
| PGA granularity | Per subnet (not per VPC, not per VM) |
| Requires VM restart? | No — takes effect within seconds |
