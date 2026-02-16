# Firewall Rules: Priority, Direction, and Why "Allow All" Isn't Allowing All

## The Symptom

You've deployed a web application on a Compute Engine VM. You need it to be reachable on port 8080. You create a firewall rule:

```bash
gcloud compute firewall-rules create allow-web \
  --network=default \
  --allow=tcp:8080 \
  --source-ranges=0.0.0.0/0
```

The rule is created successfully. You try to hit the VM from your laptop:

```bash
curl http://34.70.123.45:8080
```

Connection timed out. The firewall rule says allow. The VM is running and listening on 8080. But traffic isn't getting through.

Or the inverse: you create a deny rule to block SSH from the internet, but SSH still works. You add more deny rules. SSH still works. You start to wonder if firewall rules are just suggestions.

## What You Probably Tried

You verified the firewall rule exists:

```bash
gcloud compute firewall-rules describe allow-web
```

```yaml
allowed:
- IPProtocol: tcp
  ports:
  - '8080'
direction: INGRESS
disabled: false
network: https://www.googleapis.com/compute/v1/projects/my-project/global/networks/default
priority: 1000
sourceRanges:
- 0.0.0.0/0
```

Looks correct. You checked that the VM is listening:

```bash
# From inside the VM
sudo netstat -tlnp | grep 8080
```

```
tcp6  0  0  :::8080  :::*  LISTEN  1234/java
```

Listening. External IP exists. Firewall rule exists. But the connection times out.

## What's Actually Happening

### GCP Firewall Rules Are Not iptables

GCP firewall rules operate at the VPC network level, outside the VM. They're evaluated by the network fabric before traffic hits the VM's network interface. They're also **stateful** — if an ingress rule allows traffic in, the return traffic is automatically allowed out, and vice versa.

But the evaluation model has subtleties that trip up everyone:

### Priority: Lower Number Wins

Every firewall rule has a priority between 0 and 65535. Lower numbers are evaluated first. The **first matching rule** determines the action; subsequent rules are ignored.

The default network comes with these rules:

| Rule | Direction | Priority | Action | Matches |
|------|-----------|----------|--------|---------|
| `default-allow-internal` | INGRESS | 65534 | ALLOW | TCP, UDP, ICMP from `10.128.0.0/9` |
| `default-allow-icmp` | INGRESS | 65534 | ALLOW | ICMP from `0.0.0.0/0` |
| `default-allow-rdp` | INGRESS | 65534 | ALLOW | TCP:3389 from `0.0.0.0/0` |
| `default-allow-ssh` | INGRESS | 65534 | ALLOW | TCP:22 from `0.0.0.0/0` |
| *Implied deny-all ingress* | INGRESS | 65535 | DENY | Everything |
| *Implied allow-all egress* | EGRESS | 65535 | ALLOW | Everything |

The implied rules at 65535 are invisible in `gcloud compute firewall-rules list` (you can see them in the Console by toggling "Show implied rules").

Your `allow-web` rule at priority 1000 should beat the implied deny at 65535. So why isn't it working?

### Target Tags and Target Service Accounts

Here's the most common reason an "allow" rule doesn't allow: **the rule doesn't apply to your VM.**

Firewall rules can target:
1. **All instances in the network** (no target specified) — this is the default
2. **Instances with specific network tags** (`--target-tags=web-server`)
3. **Instances running as a specific service account** (`--target-service-accounts=my-sa@...`)

If you created your allow rule without a target, it applies to all VMs. But if someone else created a deny rule with a broader match at a higher priority (lower number), that deny rule wins.

Or — and this is more common — someone created the firewall rule **with a target tag** and forgot to tag the VM:

```bash
# Rule that requires a tag
gcloud compute firewall-rules create allow-web \
  --network=default \
  --allow=tcp:8080 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server  # This tag must be on the VM!
```

```bash
# Check if the VM has the tag
gcloud compute instances describe my-vm --zone=us-central1-a \
  --format="get(tags.items)"
```

If the output is empty or doesn't include `web-server`, the firewall rule doesn't apply to this VM.

Add the tag:

```bash
gcloud compute instances add-tags my-vm --zone=us-central1-a --tags=web-server
```

### Direction: INGRESS vs EGRESS

Every firewall rule has a direction:

- **INGRESS**: matches traffic coming *into* a VM
- **EGRESS**: matches traffic going *out of* a VM

The direction determines which address fields are relevant:

| Direction | Filter by source | Filter by destination | Targets |
|-----------|-----------------|----------------------|---------|
| INGRESS | `--source-ranges`, `--source-tags`, `--source-service-accounts` | N/A (destination is always the VM) | The VM receiving traffic |
| EGRESS | N/A (source is always the VM) | `--destination-ranges` | The VM sending traffic |

A common mistake: creating an egress rule when you need an ingress rule, or specifying `--destination-ranges` on an ingress rule (which is not a valid parameter and gets silently ignored or errors).

### The "Allow All" That Doesn't Allow All

You create what you think is an "allow all" rule:

```bash
gcloud compute firewall-rules create allow-everything \
  --network=default \
  --allow=all \
  --priority=100
```

But SSH still gets denied from a specific IP range. Why?

Check for deny rules at a lower priority number (higher priority):

```bash
gcloud compute firewall-rules list --filter="network=default" \
  --sort-by=priority \
  --format="table(name, direction, priority, action, sourceRanges.list():label=SRC, allowed[].map().firewall_rule().list():label=ALLOW, denied[].map().firewall_rule().list():label=DENY)"
```

If there's a deny rule at priority 50, it beats your allow at priority 100. The first match wins.

### Firewall Rule Evaluation Order

For a given packet:

1. Find all firewall rules that match the packet's direction, protocol, port, source/destination, and target
2. Sort by priority (ascending — lower number first)
3. Apply the **first matching rule**
4. If no rules match, apply the implied rule (deny for ingress, allow for egress)

There's no "most specific match wins" logic like in IP routing. It's purely priority-based. A deny rule matching `0.0.0.0/0` at priority 100 beats an allow rule matching `10.0.0.1/32` at priority 200.

### The Logging Gap

By default, firewall rules don't log. When traffic is denied, there's no indication in Cloud Logging. The packet just disappears. To diagnose, enable firewall rule logging:

```bash
gcloud compute firewall-rules update allow-web --enable-logging
```

Logs appear in Cloud Logging under `resource.type="gce_subnetwork"` with log name `compute.googleapis.com/firewall`. Each log entry shows:

```json
{
  "connection": {
    "dest_ip": "10.128.0.2",
    "dest_port": 8080,
    "protocol": 6,
    "src_ip": "203.0.113.1",
    "src_port": 54321
  },
  "disposition": "ALLOWED",
  "rule_details": {
    "action": "ALLOW",
    "direction": "INGRESS",
    "priority": 1000,
    "reference": "network:default/firewall:allow-web"
  }
}
```

If the disposition is `DENIED` and the reference is `network:default/firewall:implied-deny-ingress`, you know no explicit rule matched.

**Cost warning**: firewall logging generates log entries for every matched packet. For high-traffic rules, this can generate significant Cloud Logging volume and cost. Enable it for debugging, disable it when done.

### Hierarchical Firewall Policies

If your project is in an organization or folder, **hierarchical firewall policies** can override your project-level rules. These are set by org admins and evaluated *before* VPC-level rules:

```
Packet arrives
      │
      ▼
Org-level firewall policy (if exists)
      │
  Match found → action: ALLOW / DENY / GOTO_NEXT
      │
      ▼ (if GOTO_NEXT or no match)
Folder-level firewall policy (if exists)
      │
  Match found → action: ALLOW / DENY / GOTO_NEXT
      │
      ▼ (if GOTO_NEXT or no match)
VPC firewall rules (your project-level rules)
      │
  Priority-based evaluation
      │
      ▼ (if no match)
Implied rules
```

A hierarchical policy with `DENY` action will block traffic before your VPC-level allow rules are even evaluated. This is similar to Organization Policies (Chapter ch01-08) — something above your project can override your configuration.

Check if hierarchical policies exist:

```bash
# At the organization level
gcloud compute firewall-policies list --organization=ORG_ID

# At a folder level
gcloud compute firewall-policies list --folder=FOLDER_ID
```

## The Fix

### Diagnostic Checklist

When a firewall rule isn't working as expected:

**1. Confirm the rule applies to the VM:**

```bash
# Check target tags on the rule
gcloud compute firewall-rules describe RULE_NAME --format="get(targetTags)"

# Check tags on the VM
gcloud compute instances describe VM --zone=ZONE --format="get(tags.items)"
```

**2. Check for higher-priority deny rules:**

```bash
gcloud compute firewall-rules list --filter="network=NETWORK" \
  --sort-by=priority \
  --format="table(name, direction, priority, action)"
```

**3. Check for hierarchical policies:**

```bash
gcloud compute firewall-policies list --organization=ORG_ID 2>/dev/null
gcloud compute firewall-policies list --folder=FOLDER_ID 2>/dev/null
```

**4. Enable logging on the relevant rules:**

```bash
gcloud compute firewall-rules update RULE_NAME --enable-logging
```

**5. Check from inside the VM:**

```bash
# Is the service listening?
sudo ss -tlnp | grep PORT

# Is the OS firewall blocking?
sudo iptables -L -n
```

**6. Use Connectivity Tests:**

GCP's Network Intelligence Center has a Connectivity Tests feature that traces the path of a packet through the network, including firewall rule evaluation:

```bash
gcloud network-management connectivity-tests create my-test \
  --source-instance=projects/my-project/zones/us-central1-a/instances/client-vm \
  --destination-instance=projects/my-project/zones/us-central1-a/instances/server-vm \
  --destination-port=8080 \
  --protocol=TCP

gcloud network-management connectivity-tests describe my-test
```

This shows exactly which firewall rule allowed or denied the packet, and at which step in the evaluation chain.

### Common Fix Patterns

**Tag mismatch:**
```bash
gcloud compute instances add-tags VM --zone=ZONE --tags=TAG
```

**Priority conflict:**
```bash
# Lower the priority number (higher priority) for your allow rule
gcloud compute firewall-rules update allow-web --priority=100
```

**Missing rule for a specific port:**
```bash
gcloud compute firewall-rules create allow-custom \
  --network=NETWORK \
  --allow=tcp:PORT \
  --source-ranges=0.0.0.0/0 \
  --target-tags=TAG
```

## The Deeper Lesson

GCP firewall rules look deceptively simple — allow or deny, source, destination, port, done. But the interaction between priority ordering, target tags, hierarchical policies, and implied rules creates a system where the effective policy is the emergent behavior of multiple overlapping rules, not any single rule in isolation.

The debugging principle: **never assume your firewall rule is the only one in play.** Always list all rules sorted by priority and check for hierarchical policies. The rule you created might be correct in isolation and still ineffective because of something else in the stack.

Two habits that prevent most firewall debugging sessions:

1. **Always use target tags** and keep your tagging scheme consistent. A rule that applies to all instances is a rule that will eventually conflict with something.
2. **Use Connectivity Tests** before debugging manually. The tool does the evaluation for you and shows exactly which rule matched.

## Quick Reference

| Task | Command |
|------|---------|
| List all firewall rules sorted by priority | `gcloud compute firewall-rules list --filter="network=NETWORK" --sort-by=priority` |
| Describe a rule | `gcloud compute firewall-rules describe RULE` |
| Create ingress allow rule | `gcloud compute firewall-rules create NAME --network=NET --allow=PROTOCOL:PORT --source-ranges=CIDR --target-tags=TAG` |
| Create egress deny rule | `gcloud compute firewall-rules create NAME --network=NET --direction=EGRESS --action=DENY --rules=PROTOCOL:PORT --destination-ranges=CIDR` |
| Enable logging | `gcloud compute firewall-rules update RULE --enable-logging` |
| Disable logging | `gcloud compute firewall-rules update RULE --no-enable-logging` |
| Check VM tags | `gcloud compute instances describe VM --zone=ZONE --format="get(tags.items)"` |
| Add tag to VM | `gcloud compute instances add-tags VM --zone=ZONE --tags=TAG` |
| Run connectivity test | `gcloud network-management connectivity-tests create NAME --source-instance=SRC --destination-instance=DST --destination-port=PORT --protocol=TCP` |
| View firewall logs | Cloud Logging: `resource.type="gce_subnetwork"` log `compute.googleapis.com/firewall` |
| Priority range | 0 (highest) to 65535 (lowest, implied rules) |
| Default rule priority | 65534 (default-allow-*), 65535 (implied deny/allow) |
