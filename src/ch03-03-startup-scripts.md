# Startup Scripts: Execution Order, Logging, and Silent Failures

## The Symptom

You add a startup script to a VM that installs your application and starts it:

```bash
gcloud compute instances create my-vm \
  --zone=us-central1-a \
  --metadata=startup-script='#!/bin/bash
    apt-get update
    apt-get install -y nginx
    systemctl start nginx
    echo "READY" > /tmp/startup-complete
  '
```

The VM is created. You SSH in. Nginx isn't installed. The file `/tmp/startup-complete` doesn't exist. The startup script didn't run — or it failed. But the VM is "RUNNING" in the Console. There's no error in `gcloud compute instances describe`. The VM looks perfectly healthy from the outside.

Or a more insidious version: the startup script ran but failed partway through. `apt-get update` succeeded, `apt-get install` failed because of a transient mirror issue, and everything after it didn't execute. Your VM is "running" but misconfigured, and you don't find out until the application misbehaves.

## What You Probably Tried

You SSH'd into the VM and checked manually. The startup script wasn't there:

```bash
cat /var/run/google.startup.script
```

File not found. You checked the metadata:

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/attributes/startup-script"
```

The script is in the metadata. So it's there, but it didn't execute — or it executed and failed.

## What's Actually Happening

### How Startup Scripts Work

Startup scripts are executed by the **Google Guest Agent** (formerly the `google-compute-daemon`), not by the OS init system directly. The guest agent runs as a systemd service and watches instance metadata for startup and shutdown scripts.

The execution flow:

1. VM boots, OS initializes
2. The Google Guest Agent starts (systemd service: `google-guest-agent`)
3. The agent queries the metadata server for startup script content
4. The agent writes the script to a temporary file and executes it
5. The script runs as **root**
6. The agent logs the output to the serial port and to syslog

The critical detail: **startup scripts run after the OS is fully booted and the guest agent is running.** This means the VM's status changes to "RUNNING" in the API *before* the startup script completes. There is no GCP-level mechanism to know when a startup script finishes.

### Execution Order

When a VM boots, multiple initialization systems run in sequence:

```
1. BIOS/UEFI
2. Bootloader (GRUB)
3. Kernel
4. Init system (systemd)
   ├── systemd services (including google-guest-agent)
   │   ├── google-guest-agent starts
   │   │   ├── Queries metadata server
   │   │   ├── Sets up SSH keys (OS Login or metadata-based)
   │   │   ├── Runs startup script
   │   │   └── Startup script completes (or fails)
   │   └── Other services start
   └── Login prompt available
```

Key ordering facts:
- The startup script runs **after** networking is available (the guest agent needs to reach the metadata server)
- The startup script runs **after** SSH keys are configured (you can usually SSH before the startup script completes)
- The startup script runs on **every boot**, not just the first boot (unless you add your own guard)
- Shutdown scripts run on every shutdown (with time limits — see Chapter ch03-02 for preemption)

### The startup-script vs startup-script-url Decision

Two ways to provide a startup script:

**Inline (`startup-script` metadata key):**
```bash
gcloud compute instances add-metadata my-vm --zone=us-central1-a \
  --metadata=startup-script='#!/bin/bash
    echo "Hello from startup"
  '
```

Limited by metadata size: **256 KB** maximum for all metadata combined. For large scripts, this limit is easy to hit.

**URL-based (`startup-script-url` metadata key):**
```bash
gcloud compute instances add-metadata my-vm --zone=us-central1-a \
  --metadata=startup-script-url=gs://my-bucket/startup.sh
```

The guest agent downloads the script from the URL (Cloud Storage, HTTP) before executing it. This supports arbitrarily large scripts but adds a dependency on the URL being reachable at boot time.

If both `startup-script` and `startup-script-url` are set, `startup-script` takes precedence.

### Windows vs Linux

On Windows VMs, the metadata keys are different:

| Platform | Startup Key | Shutdown Key |
|----------|-------------|-------------|
| Linux | `startup-script` / `startup-script-url` | `shutdown-script` / `shutdown-script-url` |
| Windows | `windows-startup-script-cmd`, `windows-startup-script-ps1`, `windows-startup-script-bat`, `windows-startup-script-url` | `windows-shutdown-script-*` |

PowerShell scripts use `windows-startup-script-ps1`. Execution order for Windows: `cmd` → `bat` → `ps1` → `url`.

### Silent Failures

Startup scripts fail silently from the GCP API's perspective. The VM status is "RUNNING" regardless of whether the script succeeded or failed. There is no "startup script failed" status or alert.

The only ways to know if a startup script failed:

**1. Serial port output:**

```bash
gcloud compute instances get-serial-port-output my-vm --zone=us-central1-a
```

The guest agent logs the startup script's stdout and stderr to the serial port. Look for lines like:

```
startup-script: + apt-get update
startup-script: Hit:1 http://deb.debian.org/debian bookworm InRelease
startup-script: + apt-get install -y nginx
startup-script: E: Unable to locate package nginx
startup-script: startup-script exit status 100
```

The `exit status` line tells you the script's return code. Non-zero means failure.

**2. Syslog (from inside the VM):**

```bash
sudo journalctl -u google-guest-agent
```

Or:

```bash
grep "startup-script" /var/log/syslog
```

**3. Cloud Logging (if the logging agent is installed):**

If the VM has the Ops Agent or legacy logging agent installed, syslog entries (including startup script output) are shipped to Cloud Logging:

```
resource.type="gce_instance"
logName="projects/my-project/logs/syslog"
textPayload:"startup-script"
```

### The "Runs on Every Boot" Gotcha

Startup scripts run on every boot: first boot, restart, stop/start, live migration recovery. If your script is not idempotent, running it twice can cause problems:

```bash
#!/bin/bash
# BAD: appends on every boot
echo "127.0.0.1 myapp.local" >> /etc/hosts
# After 5 reboots, you have 5 duplicate lines
```

```bash
#!/bin/bash
# GOOD: idempotent
grep -q "myapp.local" /etc/hosts || echo "127.0.0.1 myapp.local" >> /etc/hosts
```

If you want a script that only runs on first boot, use a sentinel file:

```bash
#!/bin/bash
if [ -f /var/lib/startup-script-done ]; then
  echo "Startup script already ran, skipping"
  exit 0
fi

# First-boot setup
apt-get update && apt-get install -y nginx
systemctl enable nginx

touch /var/lib/startup-script-done
```

### The Race with SSH

Because the startup script runs after the VM status becomes "RUNNING" and after SSH keys are configured, there's a window where you can SSH into the VM before the startup script completes. If you SSH in and try to use the application, it might not be installed yet.

Automated workflows that create a VM and immediately SSH to run commands are particularly vulnerable:

```bash
# This often fails because the startup script hasn't finished
gcloud compute instances create my-vm --zone=us-central1-a \
  --metadata=startup-script='#!/bin/bash
    apt-get update && apt-get install -y nginx
  '

gcloud compute ssh my-vm --zone=us-central1-a -- "systemctl status nginx"
# ERROR: Unit nginx.service could not be found.
```

You need to either:
- Poll for a completion signal (check for `/tmp/startup-complete` or similar)
- Use the serial port output to detect the exit status
- Build a proper health check

### Metadata Propagation Delays

If you update the startup script on a running VM and then restart it:

```bash
gcloud compute instances add-metadata my-vm --zone=us-central1-a \
  --metadata=startup-script='#!/bin/bash
    echo "New version"
  '

gcloud compute instances reset my-vm --zone=us-central1-a
```

There can be a brief delay between the metadata update and the guest agent reading the new value. In practice, this is usually under a second, but see Chapter ch03-04 for edge cases with metadata propagation.

## The Fix

### Make Startup Scripts Observable

Always add logging and exit code handling:

```bash
#!/bin/bash
set -euxo pipefail  # Exit on error, print commands, fail on pipe errors

exec > >(tee /var/log/startup-script.log) 2>&1

echo "=== Startup script started at $(date) ==="

apt-get update
apt-get install -y nginx
systemctl start nginx
systemctl enable nginx

echo "=== Startup script completed successfully at $(date) ==="
touch /tmp/startup-complete
```

The `set -euxo pipefail` combination ensures:
- `-e`: exit immediately on any command failure
- `-u`: treat unset variables as errors
- `-x`: print each command before execution (visible in serial output)
- `-o pipefail`: pipe failure is detected

### Add a Health Check Endpoint

For automated workflows, don't rely on the startup script finishing — use a health check:

```bash
#!/bin/bash
set -euxo pipefail

# ... install and configure application ...

# Signal readiness
echo "HEALTHY" > /var/www/html/health
```

Then poll from outside:

```bash
while ! curl -s "http://$VM_IP/health" | grep -q "HEALTHY"; do
  echo "Waiting for startup..."
  sleep 5
done
echo "VM is ready"
```

### Use Instance Templates for Consistency

Instead of per-instance startup scripts, use instance templates:

```bash
gcloud compute instance-templates create my-template \
  --machine-type=e2-standard-2 \
  --metadata=startup-script-url=gs://my-bucket/startup-v3.sh \
  --tags=web-server
```

Store the startup script in Cloud Storage with versioning. When you update the script, update the template. This gives you version control, auditability, and consistency across all VMs created from the template.

### Use Cloud-Init for First-Boot Configuration

For first-boot setup (installing packages, configuring users, writing files), consider `cloud-init` instead of raw startup scripts. Most GCP images support it:

```yaml
#cloud-config
packages:
  - nginx
  - certbot

write_files:
  - path: /etc/nginx/sites-available/default
    content: |
      server {
          listen 80;
          server_name _;
          root /var/www/html;
      }

runcmd:
  - systemctl enable nginx
  - systemctl start nginx
```

Set via metadata:

```bash
gcloud compute instances create my-vm --zone=us-central1-a \
  --metadata-from-file=user-data=cloud-init.yaml
```

`cloud-init` has built-in idempotency, module ordering, and logging that raw bash scripts lack.

## The Deeper Lesson

Startup scripts are the most common way to bootstrap GCP VMs, and they're the most common source of "the VM is running but nothing works" problems. The fundamental issue is that GCP's definition of "running" (the VM's OS has booted) doesn't match your definition of "running" (the application is ready to serve traffic).

The principle: **never trust the VM status as a proxy for application readiness.** Always implement an application-level health check or readiness signal. This principle extends beyond startup scripts to managed instance groups (which use health checks for autohealing), load balancers (which use health checks for routing), and GKE (which uses readiness probes).

The debugging habit: when a VM isn't behaving as expected, check the serial port output first. It's the most reliable record of what happened during boot, and it's available even when SSH doesn't work (Chapter ch10-05).

## Quick Reference

| Task | Command |
|------|---------|
| Set startup script inline | `--metadata=startup-script='#!/bin/bash ...'` |
| Set startup script from file | `--metadata-from-file=startup-script=script.sh` |
| Set startup script from GCS | `--metadata=startup-script-url=gs://bucket/script.sh` |
| Check serial port output | `gcloud compute instances get-serial-port-output VM --zone=ZONE` |
| Check startup logs (inside VM) | `sudo journalctl -u google-guest-agent` or `grep "startup-script" /var/log/syslog` |
| Metadata size limit | 256 KB total (all keys combined) |
| Runs on every boot? | Yes — add idempotency guards if needed |
| Runs as which user? | root |
| VM status during script execution | RUNNING (no "script in progress" status) |
| Precedence | `startup-script` overrides `startup-script-url` |
| Shutdown script time limit | Best-effort; 90 seconds for normal shutdown, 30 seconds for preemption |
