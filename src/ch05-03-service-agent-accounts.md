# Service Agent Accounts: The Hidden Service Accounts You Can't Delete

## The Symptom

You're auditing your project's IAM policy and find service accounts you didn't create:

```bash
gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members~serviceAccount" \
  --format="table(bindings.members, bindings.role)"
```

```
MEMBERS                                                              ROLE
serviceAccount:service-123456789@gcp-sa-cloudsql.iam.gserviceaccount.com   roles/cloudsql.serviceAgent
serviceAccount:service-123456789@compute-system.iam.gserviceaccount.com    roles/compute.serviceAgent
serviceAccount:service-123456789@gcp-sa-pubsub.iam.gserviceaccount.com    roles/pubsub.serviceAgent
serviceAccount:123456789@cloudservices.gserviceaccount.com                 roles/editor
serviceAccount:123456789-compute@developer.gserviceaccount.com             roles/editor
serviceAccount:service-123456789@containerregistry.iam.gserviceaccount.com roles/containerregistry.ServiceAgent
```

You didn't create any of these. Some have `roles/editor` — a very broad role. Your security policy says no service account should have `roles/editor`. You try to remove the binding:

```bash
gcloud projects remove-iam-policy-binding my-project \
  --member="serviceAccount:123456789@cloudservices.gserviceaccount.com" \
  --role="roles/editor"
```

It succeeds. Five minutes later, random GCP services start breaking. Cloud SQL can't create instances. GKE can't provision nodes. Pub/Sub subscriptions stop delivering. You've just revoked permissions from a Google-managed service agent that GCP services depend on to function.

## What You Probably Tried

You tried to clean up the IAM policy by removing "unknown" service accounts. Or you tried to delete the service accounts themselves:

```bash
gcloud iam service-accounts delete \
  service-123456789@gcp-sa-cloudsql.iam.gserviceaccount.com
```

```
ERROR: (gcloud.iam.service-accounts.delete) PERMISSION_DENIED: Permission
iam.serviceAccounts.delete denied on resource (or it may not exist).
```

You can't delete it. It's not in your project's service account list. It's managed by Google.

## What's Actually Happening

### Three Categories of Service Accounts

GCP has three distinct types of service accounts, and conflating them causes confusion:

**1. User-managed service accounts**

These are the service accounts you create:

```bash
gcloud iam service-accounts create my-app-sa
```

They live in your project (`my-sa@my-project.iam.gserviceaccount.com`). You control them — create, delete, manage keys, set IAM. They count against your project's service account quota (100 per project).

**2. Default service accounts**

These are created automatically when you enable certain APIs:

| Service | Default SA Email | Created When |
|---------|-----------------|-------------|
| Compute Engine | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` | Compute Engine API enabled |
| App Engine | `PROJECT_ID@appspot.gserviceaccount.com` | App Engine created |

These live in your project. You *can* delete them (but shouldn't — Chapter ch01-07 explains why they matter). They're automatically granted `roles/editor`, which is why security audits flag them.

**3. Service agents (Google-managed)**

These are the mysterious ones. Service agents are service accounts created and managed by Google to operate GCP services on your behalf. They follow naming patterns like:

```
service-PROJECT_NUMBER@gcp-sa-SERVICE.iam.gserviceaccount.com
```

Examples:

| Service | Agent Email Pattern | Role |
|---------|-------------------|------|
| Cloud SQL | `service-NUM@gcp-sa-cloudsql.iam.gserviceaccount.com` | `roles/cloudsql.serviceAgent` |
| GKE | `service-NUM@container-engine-robot.iam.gserviceaccount.com` | `roles/container.serviceAgent` |
| Pub/Sub | `service-NUM@gcp-sa-pubsub.iam.gserviceaccount.com` | `roles/pubsub.serviceAgent` |
| Cloud Build | `service-NUM@gcp-sa-cloudbuild.iam.gserviceaccount.com` | `roles/cloudbuild.serviceAgent` |
| Dataflow | `service-NUM@dataflow-service-producer-prod.iam.gserviceaccount.com` | `roles/dataflow.serviceAgent` |
| Cloud Functions | `service-NUM@gcf-admin-robot.iam.gserviceaccount.com` | `roles/cloudfunctions.serviceAgent` |

And the special one:

| Name | Email | Role |
|------|-------|------|
| Google APIs Service Agent | `PROJECT_NUMBER@cloudservices.gserviceaccount.com` | `roles/editor` |

The Google APIs Service Agent (`@cloudservices.gserviceaccount.com`) is the most important and the most dangerous to touch. It's used by the resource manager, deployment manager, and various cross-service operations. Removing its `roles/editor` binding breaks a wide range of GCP functionality.

### Why Service Agents Need Permissions

Service agents perform operations on your behalf that you don't directly initiate. Examples:

- **Cloud SQL agent**: manages replicas, performs backups, handles failover. It needs to create disks, manage networks, and interact with your VPC.
- **GKE agent**: provisions nodes, configures networking, manages load balancers. It needs compute, networking, and IAM permissions.
- **Pub/Sub agent**: manages subscription delivery to endpoints like Cloud Run. It needs to invoke services on your behalf.
- **Cloud Build agent**: builds containers, pushes to registries, deploys to Cloud Run/GKE. It needs broad access to your project's resources.

These permissions are granted through dedicated `serviceAgent` roles that contain exactly the permissions the service needs. These roles are managed by Google and updated as services evolve.

### The roles/editor on cloudservices Dilemma

The `PROJECT_NUMBER@cloudservices.gserviceaccount.com` agent has `roles/editor`, which is very broad. This exists for historical reasons — it predates the per-service agent model and was the original "GCP needs to manage your stuff" service account.

You cannot safely remove this binding in most projects. If you must restrict it for compliance, contact Google Cloud support for guidance specific to your project's service usage.

### What Happens When You Break Service Agents

If you remove a service agent's IAM binding:

| Action | Result |
|--------|--------|
| Remove Cloud SQL agent's `roles/cloudsql.serviceAgent` | Cloud SQL operations fail: can't create instances, backups fail, replicas break |
| Remove GKE agent's `roles/container.serviceAgent` | Node pool operations fail, cluster upgrades break, auto-repair stops |
| Remove Pub/Sub agent's role | Push subscriptions stop delivering messages |
| Remove `@cloudservices` agent's `roles/editor` | Widespread service failures across multiple GCP products |

The failures are often delayed — things that are already running continue to run, but new operations (create, update, delete) fail. This makes the cause hard to correlate with the IAM change.

### Restoring Service Agent Bindings

If you've accidentally removed a service agent's binding:

```bash
# Restore the Google APIs Service Agent
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:PROJECT_NUMBER@cloudservices.gserviceaccount.com" \
  --role="roles/editor"

# Restore a service-specific agent
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:service-PROJECT_NUMBER@gcp-sa-cloudsql.iam.gserviceaccount.com" \
  --role="roles/cloudsql.serviceAgent"
```

If you're not sure which agents should have which roles, compare against a healthy project or check the [Google-managed service agents documentation](https://cloud.google.com/iam/docs/service-agents).

### Re-creating Service Agents

If a service agent was deleted (not just its binding removed), you may need to recreate it:

```bash
# Trigger recreation by disabling and re-enabling the API
gcloud services disable cloudsql.googleapis.com --project=my-project
gcloud services enable cloudsql.googleapis.com --project=my-project
```

Warning: disabling an API may delete resources managed by that API. Check the API's documentation before disabling.

## The Fix

### Rule 1: Don't Touch Service Agent Bindings

When auditing IAM, filter out service agents:

```bash
# List only user-managed bindings (exclude service agents)
gcloud projects get-iam-policy my-project \
  --flatten="bindings[].members" \
  --filter="bindings.members~serviceAccount AND NOT bindings.members~@gcp-sa- AND NOT bindings.members~@cloudservices AND NOT bindings.members~@container-engine-robot AND NOT bindings.members~-compute@developer" \
  --format="table(bindings.members, bindings.role)"
```

### Rule 2: Understand What You're Auditing

Before removing any service account binding, identify the account:

```bash
# Check if it's a service agent
SA_EMAIL="service-123456789@gcp-sa-cloudsql.iam.gserviceaccount.com"

# If it matches service-*@gcp-sa-* → it's a Google-managed service agent. Don't touch it.
# If it matches *@developer.gserviceaccount.com → it's a default compute SA
# If it matches *@appspot.gserviceaccount.com → it's a default App Engine SA
# If it matches *@PROJECT_ID.iam.gserviceaccount.com → it's user-managed
```

### Rule 3: Use IAM Recommender for Safe Cleanup

IAM Recommender (Chapter ch05-02) is aware of service agents and won't recommend removing their bindings. Use it instead of manual auditing:

```bash
gcloud recommender recommendations list \
  --project=my-project \
  --location=global \
  --recommender=google.iam.policy.Recommender
```

### Rule 4: Restrict Default Service Accounts, Not Agents

If your security policy says "no `roles/editor`," the safe targets are the default compute and App Engine service accounts — not the service agents:

```bash
# Remove roles/editor from the default compute SA (replace with specific roles)
gcloud projects remove-iam-policy-binding my-project \
  --member="serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
  --role="roles/editor"

# Grant specific roles instead
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com" \
  --role="roles/compute.instanceAdmin"
```

But do NOT remove `roles/editor` from `PROJECT_NUMBER@cloudservices.gserviceaccount.com`.

## The Deeper Lesson

GCP's service account ecosystem has three layers of trust:

1. **Your service accounts**: you create them, you control them, you're responsible for their permissions
2. **Default service accounts**: GCP creates them for convenience, you can (and should) tighten their permissions
3. **Service agents**: Google creates and manages them, you should not modify their permissions

The confusion arises because all three appear in the same IAM policy listing. There's no visual distinction between a service account you created and one that Google manages. The naming conventions are the only clue.

The principle: **know which service accounts are yours and which are Google's.** Filter your IAM audits to focus on accounts you manage. Leave service agents alone unless you're working with Google support on a specific issue.

## Quick Reference

| Task | Command |
|------|---------|
| List all SA bindings in project | `gcloud projects get-iam-policy PROJECT --flatten="bindings[].members" --filter="bindings.members~serviceAccount"` |
| Identify service agents | Email pattern: `service-*@gcp-sa-*` or `*@cloudservices.gserviceaccount.com` |
| Identify default SAs | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` and `PROJECT_ID@appspot.gserviceaccount.com` |
| Identify user-managed SAs | `*@PROJECT_ID.iam.gserviceaccount.com` |
| Restore agent binding | `gcloud projects add-iam-policy-binding PROJECT --member="serviceAccount:AGENT_EMAIL" --role="roles/SERVICE.serviceAgent"` |
| Recreate agent (last resort) | Disable and re-enable the API (may delete resources!) |
| Google APIs Service Agent | `PROJECT_NUMBER@cloudservices.gserviceaccount.com` — has `roles/editor`, do NOT remove |
| Service account quota | 100 user-managed SAs per project |
| Safe to modify | User-managed SAs, default SAs (carefully) |
| Do NOT modify | Service agents (`@gcp-sa-*`, `@cloudservices`, `@container-engine-robot`, etc.) |
