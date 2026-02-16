# The --project Flag Doesn't Always Do What You Think

## The Symptom

You have access to two GCP projects: `dev-project` and `prod-project`. You want to list Cloud Storage buckets in `dev-project`. You run:

```bash
gcloud storage ls --project=dev-project
```

You see the dev buckets. Good. Now you want to create a firewall rule in `dev-project`:

```bash
gcloud compute firewall-rules create allow-ssh \
  --project=dev-project \
  --network=default \
  --allow=tcp:22
```

This fails:

```
ERROR: (gcloud.compute.firewall-rules.create) Could not fetch resource:
 - The resource 'projects/prod-project/global/networks/default' was not found
```

Wait — you passed `--project=dev-project`. Why is `gcloud` looking for the network in `prod-project`?

Or here's another version: you create a GKE cluster with `--project=dev-project`, but the cluster's node pools end up pulling container images from `prod-project`'s Container Registry because the node service account has its IAM bindings in `prod-project`. You passed the flag. It should have scoped everything to `dev-project`. But it didn't.

## What You Probably Tried

You verified your project setting:

```bash
gcloud config get-value project
```

```
prod-project
```

That explains it — your default project is `prod-project`. But you passed `--project=dev-project`. That should override the default, right?

So you tried being more explicit. You passed `--project` on every flag that seemed project-related. Still got errors referencing the wrong project. You started questioning whether the flag is broken.

## What's Actually Happening

### --project Sets the API Project, Not All Resource References

The `--project` flag tells `gcloud` which project to make the API call against. For most simple commands — "list resources in this project," "create a resource in this project" — it does what you expect.

But many GCP resources reference *other* resources by their path. When you create a firewall rule, you specify a network. When you create a VM, you specify a subnet, a disk image, a service account. These cross-references use fully qualified resource paths internally, and `gcloud` resolves relative references (like `--network=default`) using a **separate project context** that may differ from `--project`.

Here's what happened in the firewall example:

1. `--project=dev-project` told `gcloud` to create the firewall rule in `dev-project`.
2. `--network=default` was a relative reference. `gcloud` needed to resolve it to a full path: `projects/???/global/networks/default`.
3. For the network resolution, some `gcloud` commands use the `--project` flag. Others use the `core/project` config property. The behavior isn't consistent across all commands and subcommands.

In this case, the network was resolved using `prod-project` (the config default) while the firewall rule creation targeted `dev-project`. The API received a request to create a firewall in `dev-project` referencing a network in `prod-project` — which either doesn't exist there or isn't accessible.

### The Inconsistency Across Commands

The `--project` flag behavior varies by command group:

**Commands where --project controls everything** (resource creation project AND resource references):
- `gcloud storage ls --project=X` — lists buckets in project X
- `gcloud pubsub topics list --project=X` — lists topics in project X
- Most "list" and "describe" commands

**Commands where --project controls the target but not all references**:
- `gcloud compute instances create` — `--project` sets where the VM is created, but `--image-project` separately controls where the boot image comes from
- `gcloud compute firewall-rules create` — `--project` sets the firewall project, but `--network` resolution may use the default project
- `gcloud container clusters create` — `--project` sets the cluster project, but `--subnetwork` might need a full path if the subnet is in a Shared VPC host project

**Commands with separate project flags for cross-references**:
- `--image-project` for boot disk images
- `--source-disk-project` for disk snapshots
- `--network-project` for Shared VPC networks (on some commands)

### The config/project Default

When you don't pass `--project`, `gcloud` falls back to:

1. The `CLOUDSDK_CORE_PROJECT` environment variable
2. The `core/project` property in the active configuration (`gcloud config get-value project`)

This default is used as the project for the API call AND often as the project for resolving relative resource references. When you override with `--project`, you change the API call target but not necessarily the resolution context for every sub-resource.

### Full Resource Paths Bypass the Problem

The safest approach is to use fully qualified resource paths for cross-references:

```bash
# Instead of:
gcloud compute firewall-rules create allow-ssh \
  --project=dev-project \
  --network=default \
  --allow=tcp:22

# Use:
gcloud compute firewall-rules create allow-ssh \
  --project=dev-project \
  --network=projects/dev-project/global/networks/default \
  --allow=tcp:22
```

With the full path, there's no ambiguity. `gcloud` doesn't need to resolve the network reference — you've provided the complete resource URI.

### The --configuration Approach

`gcloud` supports multiple named configurations. Each configuration stores its own `project`, `account`, `zone`, and `region`:

```bash
# Create configs
gcloud config configurations create dev
gcloud config set project dev-project
gcloud config set account you@example.com
gcloud config set compute/zone us-central1-a

gcloud config configurations create prod
gcloud config set project prod-project
gcloud config set account you@example.com
gcloud config set compute/zone us-east1-b
```

Switch between them:

```bash
gcloud config configurations activate dev
# Now everything defaults to dev-project, us-central1-a

gcloud config configurations activate prod
# Now everything defaults to prod-project, us-east1-b
```

Or use per-command without switching:

```bash
gcloud compute instances list --configuration=dev
```

This is more reliable than `--project` alone because the configuration sets ALL defaults — project, zone, region, account — consistently.

### Environment Variable Override

For scripts, you can override the project with:

```bash
export CLOUDSDK_CORE_PROJECT=dev-project
```

This affects all `gcloud` commands in the current shell and is equivalent to the default project in the active configuration. It's respected by both the API call project and resource reference resolution.

### Terraform's Parallel Problem

If you use Terraform, the same issue exists. The `provider` block sets the project:

```hcl
provider "google" {
  project = "dev-project"
  region  = "us-central1"
}
```

But individual resources can reference resources in other projects. A `google_compute_firewall` with `network = "default"` resolves `default` against the provider's project. If you need to reference a network in a different project (Shared VPC), you must use the full self-link:

```hcl
resource "google_compute_firewall" "allow-ssh" {
  project = "dev-project"
  network = "projects/host-project/global/networks/shared-vpc"
  # ...
}
```

## The Fix

### Rule 1: Use Fully Qualified Resource Paths for Cross-References

Whenever a `gcloud` command takes a resource reference (network, subnet, image, disk, service account), use the full path:

```bash
# Networks
--network=projects/PROJECT/global/networks/NETWORK

# Subnets
--subnet=projects/PROJECT/regions/REGION/subnetworks/SUBNET

# Images
--image=projects/PROJECT/global/images/IMAGE

# Service accounts
--service-account=SA_NAME@PROJECT.iam.gserviceaccount.com
```

### Rule 2: Use Named Configurations Instead of --project

```bash
# Set up once
gcloud config configurations create dev
gcloud config set project dev-project
gcloud config set compute/zone us-central1-a
gcloud config set compute/region us-central1

# Use consistently
gcloud config configurations activate dev
gcloud compute firewall-rules create allow-ssh --network=default --allow=tcp:22
# Everything resolves against dev-project
```

### Rule 3: In Scripts, Set the Environment Variable

```bash
#!/bin/bash
export CLOUDSDK_CORE_PROJECT=dev-project
export CLOUDSDK_COMPUTE_ZONE=us-central1-a
export CLOUDSDK_COMPUTE_REGION=us-central1

gcloud compute instances create my-vm --machine-type=e2-micro
# No ambiguity about which project
```

### Rule 4: When Debugging, Add --verbosity=debug

```bash
gcloud compute firewall-rules create allow-ssh \
  --project=dev-project \
  --network=default \
  --allow=tcp:22 \
  --verbosity=debug
```

The debug output shows the exact API request, including the fully resolved resource paths. You'll see exactly which project each resource reference resolved to.

### Rule 5: Verify the Active Config Before Running Commands

```bash
gcloud config list
```

```
[core]
account = you@example.com
project = dev-project

[compute]
region = us-central1
zone = us-central1-a
```

Make this a habit before running any destructive or cross-project command.

## The Deeper Lesson

The `--project` flag creates a false sense of security. It looks like it scopes everything to a project, but it only sets the target for the top-level API call. Cross-references to other resources may still resolve against a different project context.

This is a symptom of a deeper GCP architectural reality: **resources reference other resources by path, and those paths can span projects.** A VM in `project-a` can use a network in `project-b` (Shared VPC). A firewall in `project-a` can reference a network in `project-b`. An instance template in `project-a` can use an image from `project-c`. These cross-project references are a feature, not a bug — but they mean that a single "project" flag can't possibly control all resource resolution.

The defensive practice is simple: **be explicit about every resource path, especially when working across projects.** Relative references save typing in simple cases but introduce ambiguity in every other case. The cost of typing `projects/my-project/global/networks/default` instead of `default` is a few seconds. The cost of accidentally referencing the wrong project's network is an outage — or worse, a security boundary violation.

This same principle applies to `--zone` and `--region` flags, which can also resolve differently than expected when working with resources that span regions (like global load balancers referencing regional backends).

## Quick Reference

| Task | Command |
|------|---------|
| Check default project | `gcloud config get-value project` |
| Set default project | `gcloud config set project PROJECT` |
| Override project per command | `gcloud COMMAND --project=PROJECT` |
| Override via env var | `export CLOUDSDK_CORE_PROJECT=PROJECT` |
| Create named configuration | `gcloud config configurations create NAME` |
| Switch configuration | `gcloud config configurations activate NAME` |
| Use config per command | `gcloud COMMAND --configuration=NAME` |
| List all configurations | `gcloud config configurations list` |
| Show full resolved request | `gcloud COMMAND --verbosity=debug` |
| Full network path format | `projects/PROJECT/global/networks/NETWORK` |
| Full subnet path format | `projects/PROJECT/regions/REGION/subnetworks/SUBNET` |
| Full image path format | `projects/PROJECT/global/images/IMAGE` |
