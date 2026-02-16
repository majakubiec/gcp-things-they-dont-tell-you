# Cloud SQL: The Private IP That Requires a VPC Peering You Didn't Know About

## The Symptom

You create a Cloud SQL instance with a private IP so your VMs can connect without going over the internet. You follow the Console wizard, select "Private IP," choose your VPC, and click Create.

The instance creation fails after several minutes:

```
ERROR: (gcloud.sql.instances.create) Operation ... is taking longer than expected.
```

Or it eventually succeeds, but when you try to connect from a VM in the same VPC:

```bash
mysql -h 10.45.0.3 -u root -p
```

```
ERROR 2003 (HY000): Can't connect to MySQL server on '10.45.0.3' (110)
```

Connection timed out. The Cloud SQL instance has a private IP. Your VM is in the same VPC. They should be able to talk. But they can't, because there's a hidden VPC peering requirement that nobody mentioned.

## What You Probably Tried

You checked the firewall rules — there's no deny rule blocking the traffic. You verified the Cloud SQL instance has a private IP:

```bash
gcloud sql instances describe my-instance --format="get(ipAddresses)"
```

```
[{'ipAddress': '10.45.0.3', 'type': 'PRIVATE'}]
```

You tried pinging the IP from the VM — no response (Cloud SQL doesn't respond to ICMP, so this is expected). You tried telnet:

```bash
telnet 10.45.0.3 3306
```

Connection timed out. The IP exists but is unreachable.

## What's Actually Happening

### The Hidden VPC Peering

Cloud SQL private IP works through **VPC Network Peering** with a Google-managed VPC. When you enable private IP on a Cloud SQL instance, Google:

1. Creates a VPC peering between your VPC and a Google-managed VPC (called the **Service Networking** VPC)
2. Allocates an IP range from a reserved range in your VPC for the peering
3. Places the Cloud SQL instance in the Google-managed VPC with an IP from that range
4. Routes traffic between your VPC and the Cloud SQL instance through the peering connection

This peering is managed through the **Service Networking API** (`servicenetworking.googleapis.com`) and uses the **Private Services Access** feature.

The full setup requires:

1. **Allocate an IP range** for the peering
2. **Create the private connection** (VPC peering to Google's service network)
3. **Enable the Service Networking API**
4. **Create the Cloud SQL instance** with private IP

If any of these steps are missing or misconfigured, the private IP either doesn't get assigned or is unreachable.

### The Setup Nobody Tells You About

Here's what the Console wizard does behind the scenes (and what you need to do manually with `gcloud`):

**Step 1: Enable the Service Networking API**

```bash
gcloud services enable servicenetworking.googleapis.com --project=my-project
```

**Step 2: Allocate an IP range**

You reserve a CIDR range in your VPC for Google to use for the peering. This range must not overlap with any of your existing subnets:

```bash
gcloud compute addresses create google-managed-services-range \
  --global \
  --purpose=VPC_PEERING \
  --addresses=10.45.0.0 \
  --prefix-length=16 \
  --network=my-vpc
```

The `/16` gives Google 65,536 IPs for service instances. You can use a smaller range, but Google recommends at least `/24` and preferably `/16` to avoid running out of IPs as you create more instances.

**Step 3: Create the private connection**

```bash
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-range \
  --network=my-vpc
```

This creates the actual VPC peering between your VPC and Google's service networking VPC. It takes a few minutes.

**Step 4: Create the Cloud SQL instance with private IP**

```bash
gcloud sql instances create my-instance \
  --database-version=MYSQL_8_0 \
  --tier=db-n1-standard-4 \
  --region=us-central1 \
  --network=my-vpc \
  --no-assign-ip  # No public IP, private only
```

### Why the Console Sometimes Works and gcloud Doesn't

The Cloud Console wizard handles steps 1-3 automatically when you select "Private IP" and choose your VPC. It allocates a range, creates the connection, and then creates the instance. This is why it works in the Console but fails when you try to replicate it with `gcloud` — you're doing step 4 without doing steps 1-3.

### The IP Range Exhaustion Trap

The allocated IP range is shared across ALL Cloud SQL instances (and other services using Private Services Access, like Memorystore, Filestore, etc.) in the same VPC and region. If you allocated a `/24` (256 IPs) and create many instances, you can exhaust the range:

```
ERROR: (gcloud.sql.instances.create) [ERROR_RESMGR_NO_AVAILABLE_IP_RANGE]
No available IP range. Please allocate a new range or expand the existing range.
```

Check current usage:

```bash
gcloud services vpc-peerings list --network=my-vpc --service=servicenetworking.googleapis.com
```

To expand the range, allocate an additional range and update the connection:

```bash
gcloud compute addresses create google-services-range-2 \
  --global \
  --purpose=VPC_PEERING \
  --addresses=10.46.0.0 \
  --prefix-length=16 \
  --network=my-vpc

gcloud services vpc-peerings update \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-range,google-services-range-2 \
  --network=my-vpc
```

### Cross-VPC Connectivity

Because Cloud SQL private IP uses VPC peering, all the peering limitations apply (Chapter ch02-03):

- **Non-transitive**: if VPC-A peers with your VPC, and your VPC peers with Google's service network, VPC-A CANNOT reach your Cloud SQL instance. Only your VPC can.
- **Shared VPC**: if you're using Shared VPC, the private connection must be created in the **host project**, not the service project. The Cloud SQL instance can be in a service project but uses the host project's VPC peering.
- **Cross-region**: the peering is global (not regional), so Cloud SQL instances in any region can use the same private connection. But Cloud SQL instances are regional — an instance in `us-central1` is in that region regardless of where you connect from.

### The DNS Resolution Detail

When you create a Cloud SQL instance with private IP, the instance gets:
- A private IP (e.g., `10.45.0.3`)
- A connection name (e.g., `my-project:us-central1:my-instance`)

The connection name is used by the Cloud SQL Auth Proxy (more in Chapter ch06-02). For direct private IP connections, you use the IP address. There's no automatic DNS name for the private IP — you either hardcode the IP or create your own Cloud DNS record:

```bash
gcloud dns record-sets create my-db.internal.example.com. \
  --zone=internal-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=10.45.0.3
```

### Terraform Configuration

The Terraform setup makes the peering dependency explicit:

```hcl
# Step 1: Allocate IP range
resource "google_compute_global_address" "private_ip_range" {
  name          = "google-managed-services"
  purpose       = "VPC_PEERING"
  address_type  = "INTERNAL"
  prefix_length = 16
  network       = google_compute_network.my_vpc.id
}

# Step 2: Create private connection
resource "google_service_networking_connection" "private_vpc_connection" {
  network                 = google_compute_network.my_vpc.id
  service                 = "servicenetworking.googleapis.com"
  reserved_peering_ranges = [google_compute_global_address.private_ip_range.name]
}

# Step 3: Create Cloud SQL instance
resource "google_sql_database_instance" "main" {
  name             = "my-instance"
  database_version = "MYSQL_8_0"
  region           = "us-central1"

  depends_on = [google_service_networking_connection.private_vpc_connection]

  settings {
    tier = "db-n1-standard-4"
    ip_configuration {
      ipv4_enabled    = false  # No public IP
      private_network = google_compute_network.my_vpc.id
    }
  }
}
```

The `depends_on` is critical — without it, Terraform might try to create the Cloud SQL instance before the peering is established.

## The Fix

### From Scratch

```bash
# 1. Enable the API
gcloud services enable servicenetworking.googleapis.com

# 2. Allocate IP range
gcloud compute addresses create google-managed-services \
  --global --purpose=VPC_PEERING \
  --addresses=10.45.0.0 --prefix-length=16 \
  --network=my-vpc

# 3. Create private connection
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services \
  --network=my-vpc

# 4. Wait for the peering to be established
gcloud services vpc-peerings list --network=my-vpc

# 5. Create Cloud SQL instance
gcloud sql instances create my-instance \
  --database-version=MYSQL_8_0 \
  --tier=db-n1-standard-4 \
  --region=us-central1 \
  --network=my-vpc \
  --no-assign-ip
```

### Verify Connectivity

```bash
# From a VM in the same VPC
# 1. Check the Cloud SQL private IP
gcloud sql instances describe my-instance --format="get(ipAddresses[0].ipAddress)"

# 2. Test TCP connectivity (not ICMP — Cloud SQL doesn't respond to ping)
nc -zv 10.45.0.3 3306

# 3. Connect with the client
mysql -h 10.45.0.3 -u root -p
```

### If the Instance Exists but Is Unreachable

Check that the VPC peering exists:

```bash
gcloud compute networks peerings list --network=my-vpc
```

You should see a peering named something like `servicenetworking-googleapis-com`. If it's missing, create the private connection (steps 2-3 above).

Check that the allocated range covers the Cloud SQL instance's IP:

```bash
gcloud compute addresses list --global --filter="purpose=VPC_PEERING"
```

If the Cloud SQL IP is outside the allocated range, something went wrong during provisioning. You may need to recreate the instance.

## The Deeper Lesson

Cloud SQL's private IP feature uses VPC peering to a Google-managed network. This is an implementation detail that has significant architectural implications — peering limits, non-transitivity, IP range planning — that aren't obvious from the "check the Private IP box" UI experience.

The broader pattern: **managed services that "join your VPC" often do so through peering, not by actually placing resources in your network.** Memorystore (Redis/Memcached), Filestore, and other services use the same Private Services Access mechanism. Understanding it once (the IP range allocation, the peering creation, the non-transitivity) applies to all of them.

The planning principle: **allocate generous IP ranges for Private Services Access.** A `/16` costs you nothing in terms of billing — it's just reserved address space. Running out of IPs in the allocated range is painful to fix because you can't resize an allocation, only add new ones.

## Quick Reference

| Task | Command |
|------|---------|
| Enable Service Networking API | `gcloud services enable servicenetworking.googleapis.com` |
| Allocate IP range for peering | `gcloud compute addresses create NAME --global --purpose=VPC_PEERING --addresses=IP --prefix-length=LEN --network=VPC` |
| Create private connection | `gcloud services vpc-peerings connect --service=servicenetworking.googleapis.com --ranges=RANGE_NAME --network=VPC` |
| List peerings | `gcloud compute networks peerings list --network=VPC` |
| List allocated ranges | `gcloud compute addresses list --global --filter="purpose=VPC_PEERING"` |
| Create Cloud SQL with private IP | `gcloud sql instances create NAME --network=VPC --no-assign-ip ...` |
| Check Cloud SQL private IP | `gcloud sql instances describe NAME --format="get(ipAddresses)"` |
| Test connectivity | `nc -zv PRIVATE_IP PORT` (from a VM in the same VPC) |
| Recommended range size | `/16` (65,536 IPs) |
| Peering non-transitive? | Yes — same as all VPC peering (Chapter ch02-03) |
