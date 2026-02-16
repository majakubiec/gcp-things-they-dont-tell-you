# Summary

# Part I: Identity & Auth (The #1 Source of Confusion)

- [Scopes vs IAM: Two Permission Systems That Both Say "Permission Denied"](./ch01-01-scopes-vs-iam.md)
- [gcloud Token Caching and When Your Credentials Lie to You](./ch01-02-gcloud-token-caching.md)
- [The Metadata Server: Your VM's Secret Identity Card](./ch01-03-metadata-server.md)
- [Service Account Impersonation vs Service Account Keys](./ch01-04-service-account-impersonation-vs-keys.md)
- [When gcloud auth login and gcloud auth application-default login Are Different Accounts](./ch01-05-auth-login-vs-adc.md)
- [The --project Flag Doesn't Always Do What You Think](./ch01-06-project-flag.md)
- [Why Your Cloud Function Works Locally But Fails in Production](./ch01-07-adc-chain.md)
- [Organization Policies That Silently Override Your IAM](./ch01-08-org-policies-override-iam.md)

# Part II: Networking (Where Dreams Go to Die)

- [Why Your VM Can't Reach the Internet Even Though It Has an External IP](./ch02-01-vm-cant-reach-internet.md)
- [Private Google Access: The Setting You Always Forget](./ch02-02-private-google-access.md)
- [VPC Peering Is Not Transitive and It Will Bite You](./ch02-03-vpc-peering-not-transitive.md)
- [Firewall Rules: Priority, Direction, and Why "Allow All" Isn't Allowing All](./ch02-04-firewall-rules.md)
- [Cloud NAT Gotchas: Port Exhaustion, Timeouts, and Logging Gaps](./ch02-05-cloud-nat-gotchas.md)
- [DNS Resolution Across VPC Peers and Shared VPCs](./ch02-06-dns-resolution-across-vpcs.md)
- [The 4 Different Ways to Connect to a VM](./ch02-07-four-ways-connect-vm.md)
- [Why Your Internal Load Balancer Only Works From Certain Subnets](./ch02-08-internal-load-balancer-subnets.md)

# Part III: Compute (Things That Aren't in the Quickstart)

- [Ephemeral vs Static IPs: What Happens on Stop, Delete, and Live Migration](./ch03-01-ephemeral-vs-static-ips.md)
- [Preemptible/Spot VMs: The Shutdown Signal You're Not Handling](./ch03-02-preemptible-spot-vms.md)
- [Startup Scripts: Execution Order, Logging, and Silent Failures](./ch03-03-startup-scripts.md)
- [Metadata Propagation Delays After Instance Updates](./ch03-04-metadata-propagation-delays.md)
- [Live Migration: Why Your Long-Running Process Randomly Hiccupped](./ch03-05-live-migration.md)
- [The Difference Between Stop+Start vs Reset](./ch03-06-stop-start-vs-reset.md)
- [Local SSD Data Doesn't Survive Maintenance Events](./ch03-07-local-ssd-maintenance.md)

# Part IV: Cloud Storage (Simple Until It Isn't)

- [Eventual Consistency: The Operations That Can Return Stale Data](./ch04-01-eventual-consistency.md)
- [Object Versioning vs Object Holds vs Retention Policies](./ch04-02-versioning-holds-retention.md)
- [Signed URLs: Clock Skew, Expiration, and Service Account Permissions](./ch04-03-signed-urls.md)
- [Why Your gsutil Copy Is Slow](./ch04-04-gsutil-copy-slow.md)
- [The 5 TB Object Limit and the Compose Workaround Nobody Tells You About](./ch04-05-5tb-object-limit.md)
- [Requester Pays Buckets and the Billing Surprise](./ch04-06-requester-pays.md)

# Part V: IAM & Organization (Enterprise Traps)

- [Resource Hierarchy: How a Deny Policy Three Folders Up Ruins Your Day](./ch05-01-resource-hierarchy-deny.md)
- [Custom Roles and the Permissions That Silently Disappear](./ch05-02-custom-roles.md)
- [Service Agent Accounts: The Hidden Service Accounts You Can't Delete](./ch05-03-service-agent-accounts.md)
- [Why Removing a Binding Isn't Instant (IAM Propagation Delays)](./ch05-04-iam-propagation-delays.md)
- [The Difference Between roles/owner and Actually Having All Permissions](./ch05-05-roles-owner-myth.md)
- [Cross-Project Service Account Usage and the iam.serviceAccountTokenCreator Maze](./ch05-06-cross-project-service-accounts.md)

# Part VI: Cloud SQL, Databases & State

- [Cloud SQL: The Private IP That Requires a VPC Peering You Didn't Know About](./ch06-01-cloud-sql-private-ip.md)
- [Connection Limits, Cloud SQL Proxy, and the Unix Socket vs TCP Decision](./ch06-02-connection-limits-proxy.md)
- [Why Your Cloud SQL Instance Is Unreachable After a Maintenance Window](./ch06-03-cloud-sql-maintenance.md)
- [Firestore: The Read-After-Write Consistency That Isn't (in Multi-Region)](./ch06-04-firestore-consistency.md)
- [Cloud Spanner: It's Globally Consistent but Your Timestamps Might Not Be](./ch06-05-cloud-spanner-timestamps.md)
