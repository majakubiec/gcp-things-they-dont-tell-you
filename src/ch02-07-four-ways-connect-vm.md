# The 4 Different Ways to Connect to a VM (and When Each One Silently Fails)

## The Symptom

You need to SSH into a VM. You run:

```bash
gcloud compute ssh my-vm --zone=us-central1-a
```

It hangs. Or it fails with:

```
ERROR: (gcloud.compute.ssh) Could not SSH into the instance.  It is possible that your SSH key has not propagated to the instance yet.
Try running this command again.  If you still cannot connect, verify that the firewall and instance are set to accept ssh traffic.
```

Or it works but takes 45 seconds to connect. Or it used to work and stopped working after the VM lost its external IP. Or it works from one machine but not another.

SSH to a GCP VM has four distinct connection paths, each with its own prerequisites and failure modes. The error message above is generic — it doesn't tell you which path failed or why.

## What You Probably Tried

You retried the command (as the error suggests). When that didn't work, you checked if the VM is running:

```bash
gcloud compute instances describe my-vm --zone=us-central1-a --format="get(status)"
```

```
RUNNING
```

You checked for the SSH firewall rule:

```bash
gcloud compute firewall-rules list --filter="name~ssh"
```

You see `default-allow-ssh`. So SSH should be allowed. But the VM still won't connect.

## What's Actually Happening

### The Four Connection Methods

| Method | Path | Requires External IP? | Requires Firewall Rule? | Requires IAP? |
|--------|------|----------------------|------------------------|---------------|
| **Direct SSH (external IP)** | Your laptop → VM's external IP:22 | Yes | Yes (ingress TCP:22 from your IP) | No |
| **IAP TCP Tunneling** | Your laptop → IAP → VM's internal IP:22 | No | Yes (ingress TCP:22 from `35.235.240.0/20`) | Yes |
| **OS Login** | Any of the above, but with Google-managed SSH keys | Depends on path | Depends on path | Depends on path |
| **Serial Console** | Browser → serial port (no SSH) | No | No | No (but requires enablement) |

`gcloud compute ssh` tries to be smart: it detects whether the VM has an external IP and whether IAP tunneling is available, and chooses a path automatically. But the automatic selection isn't always right, and when it fails, the error message doesn't tell you which path it tried.

### Method 1: Direct SSH via External IP

The simplest path: your SSH client connects to the VM's external IP on port 22.

**Prerequisites:**
- VM has an external IP
- A firewall rule allows ingress TCP:22 from your IP (or `0.0.0.0/0`)
- The VM's SSH daemon is running
- Your SSH key is on the VM (managed by `gcloud` or OS Login)

**Silent failure modes:**

1. **Your corporate firewall blocks outbound port 22.** You can reach port 443 to the same IP but not port 22. The connection just times out. `gcloud` doesn't tell you it's your local network.

2. **The firewall rule source range is wrong.** `default-allow-ssh` allows from `0.0.0.0/0`, but someone might have replaced it with a rule that allows from a specific CIDR. If your IP isn't in that range, you're blocked.

3. **A higher-priority deny rule.** A deny rule at priority 500 blocking all ingress overrides the SSH allow at priority 65534.

4. **The external IP changed.** If the VM was stopped and started (not just rebooted), its ephemeral external IP changed. Your DNS or connection string points to the old IP.

### Method 2: IAP TCP Tunneling

Identity-Aware Proxy (IAP) tunneling wraps your SSH connection inside an HTTPS tunnel to Google's IAP service. Traffic flows: your laptop → IAP endpoint (HTTPS/443) → VM internal IP:22.

**Prerequisites:**
- IAP API enabled (`iap.googleapis.com`)
- IAM: you need `roles/iap.tunnelResourceAccessor` on the VM (or project)
- A firewall rule allows ingress TCP:22 from `35.235.240.0/20` (IAP's IP range)
- The VM's SSH daemon is running

**To force IAP tunneling:**

```bash
gcloud compute ssh my-vm --zone=us-central1-a --tunnel-through-iap
```

**Silent failure modes:**

1. **Missing firewall rule for IAP's source range.** The default `default-allow-ssh` allows from `0.0.0.0/0`, which includes `35.235.240.0/20`. But if someone replaced it with a more restrictive rule, IAP traffic is blocked. Many teams create specific allow rules for IAP:

    ```bash
    gcloud compute firewall-rules create allow-ssh-iap \
      --network=default \
      --allow=tcp:22 \
      --source-ranges=35.235.240.0/20 \
      --target-tags=allow-iap-ssh
    ```

2. **Missing IAM binding.** The error message is better for this one:

    ```
    ERROR: (gcloud.compute.ssh) Error while connecting [4033: 'not authorized'].
    ```

    Fix:

    ```bash
    gcloud projects add-iam-policy-binding my-project \
      --member="user:you@example.com" \
      --role="roles/iap.tunnelResourceAccessor"
    ```

3. **IAP API not enabled.** Enable it:

    ```bash
    gcloud services enable iap.googleapis.com
    ```

4. **Organization Policy blocking IAP.** The constraint `constraints/iap.requireGlobalIapWebDisabled` can block IAP tunneling at the org level (Chapter ch01-08).

5. **VM doesn't have an internal IP route reachable from IAP.** This is rare but can happen with very custom networking setups.

### Method 3: OS Login

OS Login is an alternative SSH key management system. Instead of `gcloud` pushing SSH keys to VM metadata, OS Login uses your Google identity to manage POSIX user accounts and SSH keys centrally.

**Prerequisites (in addition to Method 1 or 2 prerequisites):**
- OS Login enabled on the VM or project metadata: `enable-oslogin=TRUE`
- IAM: `roles/compute.osLogin` (regular access) or `roles/compute.osAdminLogin` (sudo access)
- For external users: `roles/compute.osLoginExternalUser`
- The OS Login agent must be running in the VM

**Silent failure modes:**

1. **OS Login is enabled but you don't have the IAM role.** The error looks like a generic SSH key rejection:

    ```
    Permission denied (publickey,keyboard-interactive).
    ```

    This error doesn't mention OS Login or IAM. You think it's an SSH key issue. Check if OS Login is enabled:

    ```bash
    gcloud compute instances describe my-vm --zone=us-central1-a \
      --format="get(metadata.items[key='enable-oslogin'].value)"
    ```

    If it returns `TRUE`, you need the OS Login IAM role, not SSH key management.

2. **OS Login is enabled at the project level but you're checking instance metadata.** Project-level metadata can enable OS Login for all VMs:

    ```bash
    gcloud compute project-info describe \
      --format="get(commonInstanceMetadata.items[key='enable-oslogin'].value)"
    ```

3. **Two-factor authentication required.** If `enable-oslogin-2fa=TRUE` is set, SSH requires a second factor. The prompt for 2FA can look like a hang if you're not expecting it.

4. **Username mismatch.** OS Login generates POSIX usernames from your Google identity. The username might be `you_example_com` instead of `you`. Use `gcloud compute ssh` (which handles this automatically) rather than raw `ssh`.

### Method 4: Serial Console

When SSH is completely broken (VM won't boot, SSH daemon crashed, firewall misconfigured, OS Login locked you out), the serial console is your last resort.

**Prerequisites:**
- Serial port logging enabled on the VM: `serial-port-enable=TRUE` in metadata
- IAM: `roles/compute.instanceAdmin.v1` (or more specific `compute.instances.getSerialPortOutput`)
- Interactive serial console: `enable-oslogin=TRUE` AND the `serial-port-enable=TRUE` metadata AND you need `roles/compute.osAdminLogin`

**Access serial console output (non-interactive):**

```bash
gcloud compute instances get-serial-port-output my-vm --zone=us-central1-a
```

This shows boot logs, kernel messages, and startup script output. Invaluable for debugging a VM that won't boot (Chapter ch10-05).

**Interactive serial console (SSH to the serial port):**

```bash
gcloud compute connect-to-serial-port my-vm --zone=us-central1-a
```

This gives you a serial terminal session. It doesn't use SSH to the VM — it's a separate channel through the hypervisor. But it requires OS Login to be enabled and the VM must have a login prompt on the serial port (which most Linux images do, but custom images might not).

### How gcloud Chooses the Method

When you run `gcloud compute ssh my-vm`:

1. If `--tunnel-through-iap` is specified: use IAP
2. If `--internal-ip` is specified: connect directly to the internal IP (requires VPN, Interconnect, or same network)
3. If the VM has an external IP: try direct SSH to the external IP
4. If the VM has no external IP: try IAP tunneling automatically

The automatic fallback to IAP is relatively recent. Older versions of `gcloud` would just fail if the VM had no external IP. Update `gcloud` if you're seeing failures for VMs without external IPs:

```bash
gcloud components update
```

## The Fix

### Decision Tree

```
Need to connect to a VM?
      │
      ├── Does the VM have an external IP?
      │   ├── Yes → Try: gcloud compute ssh VM --zone=ZONE
      │   │         If timeout → check firewall rules, your local network
      │   │
      │   └── No → Try: gcloud compute ssh VM --zone=ZONE --tunnel-through-iap
      │             If auth error → check IAP IAM roles
      │             If timeout → check firewall for 35.235.240.0/20
      │
      ├── SSH key issues?
      │   ├── Check if OS Login is enabled
      │   │   ├── Yes → Need roles/compute.osLogin IAM role
      │   │   └── No → gcloud manages SSH keys via metadata
      │   │
      │   └── Force key refresh: gcloud compute ssh VM --zone=ZONE --ssh-key-expire-after=1m
      │
      └── VM won't boot / SSH broken?
          └── gcloud compute instances get-serial-port-output VM --zone=ZONE
```

### Quick Diagnostic Commands

```bash
# Check if VM has external IP
gcloud compute instances describe VM --zone=ZONE \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"

# Check SSH firewall rules
gcloud compute firewall-rules list \
  --filter="network=NETWORK AND allowed.ports=22" \
  --format="table(name, sourceRanges, targetTags, priority)"

# Check if OS Login is enabled (instance level)
gcloud compute instances describe VM --zone=ZONE \
  --format="get(metadata.items[key='enable-oslogin'].value)"

# Check if OS Login is enabled (project level)
gcloud compute project-info describe \
  --format="get(commonInstanceMetadata.items[key='enable-oslogin'].value)"

# Check IAP permissions
gcloud projects get-iam-policy PROJECT \
  --flatten="bindings[].members" \
  --filter="bindings.role=roles/iap.tunnelResourceAccessor AND bindings.members:YOUR_EMAIL"

# Get serial port output (last resort)
gcloud compute instances get-serial-port-output VM --zone=ZONE
```

## The Deeper Lesson

SSH to a VM seems like a simple operation — connect to IP, authenticate, get a shell. But in GCP, the "connect to IP" part involves choosing between four different network paths, each with its own set of prerequisites spanning IAM, firewall rules, API enablement, and network configuration.

The practical strategy: **standardize on IAP tunneling for all SSH access.** It works with and without external IPs, it integrates with IAM (so you have an audit trail of who SSH'd where), it works through corporate firewalls (it's just HTTPS on port 443), and it doesn't require exposing port 22 to the internet.

The firewall setup for IAP-only SSH:

```bash
# Allow SSH only from IAP
gcloud compute firewall-rules create allow-ssh-from-iap \
  --network=default \
  --allow=tcp:22 \
  --source-ranges=35.235.240.0/20

# Delete the default rule that allows SSH from everywhere
gcloud compute firewall-rules delete default-allow-ssh
```

This reduces your attack surface while maintaining SSH access for anyone with the right IAM permissions.

## Quick Reference

| Task | Command |
|------|---------|
| SSH via auto-detect | `gcloud compute ssh VM --zone=ZONE` |
| SSH via IAP | `gcloud compute ssh VM --zone=ZONE --tunnel-through-iap` |
| SSH via internal IP | `gcloud compute ssh VM --zone=ZONE --internal-ip` |
| Serial port output | `gcloud compute instances get-serial-port-output VM --zone=ZONE` |
| Interactive serial console | `gcloud compute connect-to-serial-port VM --zone=ZONE` |
| IAP source IP range | `35.235.240.0/20` |
| IAP IAM role | `roles/iap.tunnelResourceAccessor` |
| OS Login IAM role (regular) | `roles/compute.osLogin` |
| OS Login IAM role (sudo) | `roles/compute.osAdminLogin` |
| Enable OS Login (project) | `gcloud compute project-info add-metadata --metadata enable-oslogin=TRUE` |
| Enable serial port | `gcloud compute instances add-metadata VM --zone=ZONE --metadata serial-port-enable=TRUE` |
| Check external IP | `gcloud compute instances describe VM --zone=ZONE --format="get(networkInterfaces[0].accessConfigs[0].natIP)"` |
