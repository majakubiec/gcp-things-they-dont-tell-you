# Metadata Propagation Delays After Instance Updates

## The Symptom

You update a custom metadata key on a running VM to push a configuration change:

```bash
gcloud compute instances add-metadata my-vm --zone=us-central1-a \
  --metadata=app-config-version=v2
```

The command succeeds immediately. Inside the VM, your application polls the metadata server for the new value:

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/attributes/app-config-version"
```

It still returns `v1`. You wait a few seconds and try again. Still `v1`. Ten seconds later, it's `v2`.

For most use cases, a few seconds doesn't matter. But if your automation depends on the metadata value being available immediately after the `gcloud` command returns — for example, a script that updates metadata and then SSHs into the VM to read it — you'll hit a race condition.

## What You Probably Tried

You added a `sleep 5` after the metadata update. That works most of the time but feels fragile, and it is. The propagation delay isn't deterministic — it's usually under 5 seconds but can occasionally be longer under load.

## What's Actually Happening

### The Metadata Propagation Path

When you run `gcloud compute instances add-metadata`, here's what happens:

1. `gcloud` sends a PATCH request to the Compute Engine API
2. The API validates and stores the new metadata in the control plane
3. The API returns success to `gcloud`
4. The control plane propagates the change to the metadata server endpoint that the VM queries
5. The VM's metadata server serves the updated value

Steps 1-3 are synchronous — `gcloud` waits for the API response. Steps 4-5 are asynchronous. The `gcloud` command returns before the VM's metadata server has the new value.

The delay between step 3 (API confirms) and step 5 (metadata server has the update) is the propagation delay. It's typically **1-5 seconds** but not guaranteed.

### The wait_for_change Mechanism

The metadata server supports a long-polling endpoint that blocks until a change occurs:

```bash
# Get current ETag
ETAG=$(curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/attributes/" \
  -D - -o /dev/null 2>/dev/null | grep ETag | awk '{print $2}' | tr -d '\r')

# Wait for change (blocks until metadata changes)
curl -s -H "Metadata-Flavor: Google" \
  "http://metadata.google.internal/computeMetadata/v1/instance/attributes/?wait_for_change=true&last_etag=$ETAG"
```

This is the correct way to react to metadata changes — rather than polling on a timer, use the `wait_for_change` parameter with the last known ETag. The request blocks until the metadata changes (or a timeout occurs, default 60 seconds).

The Google Guest Agent uses this mechanism internally to detect metadata updates (like SSH key changes or startup script modifications).

### What Gets Delayed

Not all metadata updates have the same propagation characteristics:

| Metadata Type | Update Path | Typical Delay |
|---------------|------------|---------------|
| Custom instance metadata (`instance/attributes/`) | API → metadata server | 1-5 seconds |
| Custom project metadata (`project/attributes/`) | API → metadata server | 1-5 seconds |
| Service account scopes | Requires VM stop/start | Immediate on boot |
| SSH keys (metadata-based) | API → metadata server → guest agent | 1-10 seconds (metadata) + agent poll interval |
| Tags (network tags) | API → network fabric | Near-instant for firewall rules |
| Labels | API → metadata server | 1-5 seconds |

SSH keys have an additional delay: even after the metadata server has the new keys, the guest agent has to detect the change and update `~/.ssh/authorized_keys`. The guest agent polls for metadata changes using the `wait_for_change` mechanism, so the key is usually available within seconds of the metadata update.

### The Fingerprint Concurrency Problem

Every metadata update includes a **fingerprint** — a hash of the current metadata state. When you update metadata, you must provide the current fingerprint, and the API rejects the update if the fingerprint doesn't match (optimistic concurrency control).

`gcloud` handles this automatically — it reads the current metadata, gets the fingerprint, and sends the update. But if two processes update metadata simultaneously, one will fail:

```
ERROR: (gcloud.compute.instances.add-metadata) Could not fetch resource:
 - Condition not met (fingerprint mismatch)
```

This means someone else modified the metadata between your read and your write. `gcloud` doesn't retry automatically. You need to retry the command.

In Terraform, this manifests as a plan/apply race when multiple resources try to modify the same instance's metadata:

```hcl
# These can conflict if applied simultaneously
resource "google_compute_instance_metadata" "a" {
  instance = google_compute_instance.vm.name
  metadata = { key_a = "value_a" }
}

resource "google_compute_instance_metadata" "b" {
  instance = google_compute_instance.vm.name
  metadata = { key_b = "value_b" }
}
```

Use `google_compute_instance_metadata_item` for individual keys to reduce conflicts, or manage all metadata in a single resource.

### Project-Level vs Instance-Level Metadata

Metadata exists at two levels:

- **Project-level**: applies to all VMs in the project. Set with `gcloud compute project-info add-metadata`.
- **Instance-level**: applies to a specific VM. Set with `gcloud compute instances add-metadata`.

Instance-level metadata overrides project-level metadata for the same key. The metadata server presents a merged view.

Propagation delays can differ between the two levels. A project-level metadata change needs to propagate to the metadata servers for all VMs in the project, which can take slightly longer than an instance-level change.

## The Fix

### Use wait_for_change Instead of Polling

For applications that need to react to metadata changes:

```python
import requests
import json

METADATA_URL = "http://metadata.google.internal/computeMetadata/v1"
HEADERS = {"Metadata-Flavor": "Google"}

def watch_metadata(key, callback):
    """Watch a metadata key and call callback when it changes."""
    url = f"{METADATA_URL}/instance/attributes/{key}"
    
    # Get initial value and ETag
    resp = requests.get(url, headers=HEADERS)
    last_etag = resp.headers.get("ETag")
    callback(resp.text)
    
    while True:
        try:
            resp = requests.get(
                url,
                headers={**HEADERS},
                params={
                    "wait_for_change": "true",
                    "last_etag": last_etag,
                    "timeout_sec": 60,
                },
                timeout=70,  # slightly longer than server timeout
            )
            if resp.status_code == 200:
                new_etag = resp.headers.get("ETag")
                if new_etag != last_etag:
                    last_etag = new_etag
                    callback(resp.text)
        except requests.exceptions.Timeout:
            continue  # Timeout is normal, just re-poll
```

### For Automation: Poll Until Change Is Visible

If you update metadata from outside and need to verify it's propagated:

```bash
gcloud compute instances add-metadata my-vm --zone=us-central1-a \
  --metadata=deploy-version=v42

# Poll until the VM sees it
gcloud compute ssh my-vm --zone=us-central1-a -- \
  'while [ "$(curl -s -H "Metadata-Flavor: Google" \
    http://metadata.google.internal/computeMetadata/v1/instance/attributes/deploy-version)" \
    != "v42" ]; do sleep 1; done; echo "Propagated"'
```

### For Terraform: Use a Single Metadata Block

```hcl
resource "google_compute_instance" "vm" {
  # ...
  metadata = {
    startup-script  = file("startup.sh")
    app-config      = jsonencode(var.app_config)
    deploy-version  = var.deploy_version
  }
}
```

This avoids fingerprint conflicts by managing all metadata as a single atomic operation.

### Consider Alternatives to Metadata for Config

Metadata is convenient for simple key-value config, but for complex or frequently updated configuration, consider:

- **Secret Manager**: for sensitive values (API keys, passwords)
- **Cloud Storage**: for large config files (download on boot or on change)
- **Firestore / Cloud Datastore**: for structured config that changes frequently
- **Environment variables** (via instance templates): for values set at creation time

Metadata is best for values that are set at VM creation and rarely change, or for simple signals (like a deploy version that triggers a restart).

## The Deeper Lesson

Metadata propagation is an instance of the broader "control plane vs data plane" consistency gap in cloud systems. The control plane (the Compute Engine API) has confirmed your change. The data plane (the metadata server the VM queries) hasn't received it yet. The API gives you a synchronous "success" response for an operation that's asynchronously propagated.

This pattern appears throughout GCP: IAM changes propagate asynchronously (Chapter ch05-04), DNS changes propagate asynchronously (Chapter ch07-02), firewall rule changes propagate asynchronously (usually sub-second, but not zero). Any time you change something through an API and then immediately check the data plane, you might see stale data.

The defensive habit: **never assume a control plane change is immediately visible on the data plane.** Either poll/wait for the change to appear, or design your system to tolerate brief inconsistency.

## Quick Reference

| Task | Command |
|------|---------|
| Set instance metadata | `gcloud compute instances add-metadata VM --zone=ZONE --metadata=KEY=VALUE` |
| Set project metadata | `gcloud compute project-info add-metadata --metadata=KEY=VALUE` |
| Read metadata (inside VM) | `curl -s -H "Metadata-Flavor: Google" "http://metadata.google.internal/computeMetadata/v1/instance/attributes/KEY"` |
| Wait for change (inside VM) | Add `?wait_for_change=true&last_etag=ETAG` to the metadata URL |
| Typical propagation delay | 1-5 seconds |
| Metadata size limit | 256 KB total per instance (all keys combined) |
| Fingerprint conflict error | "Condition not met (fingerprint mismatch)" — retry the operation |
| Instance overrides project? | Yes — instance-level metadata overrides project-level for same key |
| Merged metadata view | `curl -s -H "Metadata-Flavor: Google" "http://metadata.google.internal/computeMetadata/v1/instance/attributes/?recursive=true"` |
