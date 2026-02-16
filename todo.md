# Book Progress: Things They Don't Tell You — The Unofficial GCP Survival Guide

## Part I: Identity & Auth

- [x] ch01-01 — Scopes vs IAM: Two Permission Systems That Both Say "Permission Denied"
- [x] ch01-02 — gcloud Token Caching and When Your Credentials Lie to You
- [x] ch01-03 — The Metadata Server: Your VM's Secret Identity Card
- [x] ch01-04 — Service Account Impersonation vs Service Account Keys
- [x] ch01-05 — When gcloud auth login and gcloud auth application-default login Are Different Accounts
- [x] ch01-06 — The --project Flag Doesn't Always Do What You Think
- [x] ch01-07 — Why Your Cloud Function Works Locally But Fails in Production (ADC chain)
- [x] ch01-08 — Organization Policies That Silently Override Your IAM

## Part II: Networking

- [x] ch02-01 — Why Your VM Can't Reach the Internet Even Though It Has an External IP
- [x] ch02-02 — Private Google Access: The Setting You Always Forget
- [x] ch02-03 — VPC Peering Is Not Transitive and It Will Bite You
- [x] ch02-04 — Firewall Rules: Priority, Direction, and Why "Allow All" Isn't Allowing All
- [x] ch02-05 — Cloud NAT Gotchas: Port Exhaustion, Timeouts, and Logging Gaps
- [x] ch02-06 — DNS Resolution Across VPC Peers and Shared VPCs
- [x] ch02-07 — The 4 Different Ways to Connect to a VM
- [x] ch02-08 — Why Your Internal Load Balancer Only Works From Certain Subnets

## Part III: Compute

- [x] ch03-01 — Ephemeral vs Static IPs: What Happens on Stop, Delete, and Live Migration
- [x] ch03-02 — Preemptible/Spot VMs: The Shutdown Signal You're Not Handling
- [x] ch03-03 — Startup Scripts: Execution Order, Logging, and Silent Failures
- [x] ch03-04 — Metadata Propagation Delays After Instance Updates
- [x] ch03-05 — Live Migration: Why Your Long-Running Process Randomly Hiccupped
- [x] ch03-06 — The Difference Between Stop+Start vs Reset
- [x] ch03-07 — Local SSD Data Doesn't Survive Maintenance Events

## Part IV: Cloud Storage

- [x] ch04-01 — Eventual Consistency: The Operations That Can Return Stale Data
- [x] ch04-02 — Object Versioning vs Object Holds vs Retention Policies
- [x] ch04-03 — Signed URLs: Clock Skew, Expiration, and Service Account Permissions
- [x] ch04-04 — Why Your gsutil Copy Is Slow
- [x] ch04-05 — The 5 TB Object Limit and the Compose Workaround
- [x] ch04-06 — Requester Pays Buckets and the Billing Surprise

## Part V: IAM & Organization

- [x] ch05-01 — Resource Hierarchy: How a Deny Policy Three Folders Up Ruins Your Day
- [x] ch05-02 — Custom Roles and the Permissions That Silently Disappear
- [x] ch05-03 — Service Agent Accounts: The Hidden Service Accounts You Can't Delete
- [x] ch05-04 — Why Removing a Binding Isn't Instant (IAM propagation delays)
- [x] ch05-05 — The Difference Between roles/owner and Actually Having All Permissions
- [x] ch05-06 — Cross-Project Service Account Usage

## Part VI: Cloud SQL, Databases & State

- [x] ch06-01 — Cloud SQL: The Private IP That Requires a VPC Peering You Didn't Know About
- [x] ch06-02 — Connection Limits, Cloud SQL Proxy, and the Unix Socket vs TCP Decision
- [x] ch06-03 — Why Your Cloud SQL Instance Is Unreachable After a Maintenance Window
- [x] ch06-04 — Firestore: The Read-After-Write Consistency That Isn't (in multi-region)
- [x] ch06-05 — Cloud Spanner: Globally Consistent but Your Timestamps Might Not Be

## Part VII: Cloud DNS

- [ ] ch07-01 — Managed Zones vs Registered Domains: GCP Doesn't Buy Domains for You
- [ ] ch07-02 — Propagation Delays and TTL: Why Your Change "Didn't Work"
- [ ] ch07-03 — Split-Horizon DNS: Private vs Public Zones on the Same Domain
- [ ] ch07-04 — DNSSEC: Enabling It Is Easy, Debugging It Is Not
- [ ] ch07-05 — Automatic Internal DNS: The .internal Names You Didn't Know Exist

## Part VIII: GKE & Containers

- [ ] ch08-01 — Node Pool Scopes Apply to All Pods
- [ ] ch08-02 — Workload Identity: The Right Way Nobody Sets Up Initially
- [ ] ch08-03 — GKE Autopilot Resource Limits You Can't Override
- [ ] ch08-04 — Why Your Pod Can't Pull Images from Another Project's Container Registry
- [ ] ch08-05 — Ingress vs Gateway API vs Service Mesh

## Part IX: Billing & Costs

- [ ] ch09-01 — The Resources That Keep Billing After You "Deleted Everything"
- [ ] ch09-02 — Orphaned Disks, Static IPs, and Idle Load Balancers
- [ ] ch09-03 — Egress Costs: The Bill Nobody Reads Until It's $5,000
- [ ] ch09-04 — Committed Use Discounts vs Sustained Use
- [ ] ch09-05 — How to Actually Shut Down a Project Without Surprise Charges

## Part X: Debugging & Observability

- [ ] ch10-01 — --verbosity=debug: The Flag That Should Be Your First Instinct
- [ ] ch10-02 — Cloud Logging: The Logs That Exist but Aren't Enabled by Default
- [ ] ch10-03 — Audit Logs: Admin Activity vs Data Access
- [ ] ch10-04 — Error Reporting Groups and Why Your 500s Aren't Showing Up
- [ ] ch10-05 — Serial Port Output: How to Debug a VM That Won't Boot

## Appendices

- [ ] Appendix A — The Metadata Server Cheatsheet
- [ ] Appendix B — gcloud Config and Credential File Locations
- [ ] Appendix C — Every API That Needs Explicit Enabling Before Use
