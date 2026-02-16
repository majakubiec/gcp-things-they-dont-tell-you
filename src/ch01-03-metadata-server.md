# The Metadata Server: Your VM's Secret Identity Card

## The Symptom

You're writing an application that runs on a Compute Engine VM. You need to call the Cloud Storage API. The documentation says to use Application Default Credentials and everything will "just work." So you write:

```python
from google.cloud import storage

client = storage.Client()
buckets = list(client.list_buckets())
```

And it does work. Tokens appear from nowhere. No credentials file, no environment variable, no key file. Magic.

Then you try to run the same code on your laptop and get:

```
google.auth.exceptions.DefaultCredentialsError: Could not automatically determine credentials.
```

Or worse — you deploy to a different environment (Cloud Run, GKE, a different VM) and suddenly the code authenticates as the *wrong* service account, hits scope limits, or gets permission denied on resources it could reach before.

The root cause in every case: you don't understand where those credentials are actually coming from. The answer is the **metadata server**, and understanding it is foundational to every authentication scenario in GCP.

## What You Probably Tried

When things broke, you probably started setting `GOOGLE_APPLICATION_CREDENTIALS` to point at a service account key file:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/key.json"
```

This works. But it's a crutch that bypasses the metadata server entirely, introduces a long-lived key that needs rotation and secure storage, and masks the actual problem: you don't know how credential resolution works in GCP.

Some engineers go further and hardcode credentials in application config. This is worse for obvious reasons, but it persists because the alternative — understanding the credential chain — isn't explained well anywhere.

## What's Actually Happening

### The Metadata Server

Every Compute Engine VM, Cloud Run container, Cloud Function, App Engine instance, and GKE node has access to a special HTTP endpoint:

```
http://metadata.google.internal
```

This resolves to `169.254.169.254`, a link-local address that's routed to a Google-managed metadata server. It's not on the internet. It's not on your VPC. It's a virtual endpoint injected into your instance's network stack by the hypervisor.

The metadata server serves two categories of information:

1. **Instance metadata** — machine type, zone, hostname, network interfaces, attached disks, custom metadata key-value pairs, startup/shutdown scripts.
2. **Service account credentials** — access tokens, identity tokens, and scope information for the service account attached to the instance.

Every request to the metadata server **must** include the header `Metadata-Flavor: Google`. This is a security measure to prevent SSRF attacks — if an attacker tricks your application into making a request to `169.254.169.254`, the missing header causes the request to be rejected.

```bash
# This works
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/zone" \
  -H "Metadata-Flavor: Google"

# This gets rejected with a 403
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/zone"
```

### The Credential Chain (Application Default Credentials)

When a Google Cloud client library initializes without explicit credentials, it walks through the **Application Default Credentials (ADC)** chain. This is the order:

1. **`GOOGLE_APPLICATION_CREDENTIALS` environment variable.** If set, load the key file it points to (service account key JSON or external credentials config).

2. **User credentials from `gcloud auth application-default login`.** Check for `~/.config/gcloud/application_default_credentials.json`. If it exists, use those user credentials.

3. **Attached service account (metadata server).** If running on GCP infrastructure, query `http://metadata.google.internal` for the attached service account's access token.

4. **No credentials found.** Raise `DefaultCredentialsError`.

The critical insight: **step 3 is invisible.** There's no config file, no environment variable, nothing in your code that says "use the metadata server." The client library just tries it, and if it gets a response, it uses those credentials. This is why code "just works" on a VM and breaks on your laptop — your laptop doesn't have a metadata server.

### What the Metadata Server Provides

#### Access Tokens

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" \
  -H "Metadata-Flavor: Google"
```

```json
{
  "access_token": "ya29.c.b0AXv0zTP...",
  "expires_in": 3598,
  "token_type": "Bearer"
}
```

This is an OAuth 2.0 access token for the service account attached to the VM. The `default` in the URL path means "the default service account for this instance." If you attached a specific service account, `default` resolves to that one.

These tokens are scoped according to the scopes configured on the instance (see Chapter ch01-01). The metadata server handles token refresh automatically — it maintains a fresh token and rotates it before expiration.

#### Identity Tokens (OIDC)

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/identity?audience=https://my-service.run.app" \
  -H "Metadata-Flavor: Google"
```

This returns a signed JWT (identity token) that proves the identity of the calling service account. These are used for service-to-service authentication, particularly with Cloud Run, Cloud Functions, and IAP-protected resources. The `audience` parameter must match the target service.

#### Service Account Email

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email" \
  -H "Metadata-Flavor: Google"
```

```
my-sa@my-project.iam.gserviceaccount.com
```

This tells you *which* service account the VM is running as. Essential for debugging "why am I getting permission denied" — the first question is always "who am I?"

#### Instance Identity

```bash
# Project ID
curl -s "http://metadata.google.internal/computeMetadata/v1/project/project-id" \
  -H "Metadata-Flavor: Google"

# Zone (full path)
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/zone" \
  -H "Metadata-Flavor: Google"
# Returns: projects/123456789/zones/us-central1-a

# Instance name
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/name" \
  -H "Metadata-Flavor: Google"

# Machine type
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/machine-type" \
  -H "Metadata-Flavor: Google"

# Network interfaces
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/network-interfaces/" \
  -H "Metadata-Flavor: Google"
```

#### Custom Metadata

Any key-value pairs you set on the instance or project are available:

```bash
# Instance-level metadata
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/attributes/my-key" \
  -H "Metadata-Flavor: Google"

# Project-level metadata
curl -s "http://metadata.google.internal/computeMetadata/v1/project/attributes/my-key" \
  -H "Metadata-Flavor: Google"
```

This is commonly used for passing configuration to VMs without baking it into images — database connection strings, feature flags, environment identifiers. Startup scripts are delivered through this mechanism (`startup-script` metadata key).

### Security Considerations

The metadata server is accessible to **any process running on the VM**. There is no per-process isolation. If a container, sidecar, or compromised process can make HTTP requests to `169.254.169.254`, it can obtain the service account's access token.

This has direct implications:

- **Don't run untrusted code on VMs with powerful service accounts.** If your VM's service account has `roles/owner`, any process on that VM can get an owner-level token.
- **The `Metadata-Flavor: Google` header is not real security.** It prevents accidental SSRF from web applications (because browsers won't send custom headers in simple requests), but any code running on the VM can trivially include it.
- **On GKE, use Workload Identity** (Chapter ch08-02) to give individual pods their own service account identity instead of inheriting the node's service account.

### The Metadata Server on Other Platforms

The metadata server isn't unique to Compute Engine. It appears (with slight variations) on:

| Platform | Metadata Server | Access Token Endpoint |
|----------|----------------|----------------------|
| Compute Engine | `http://metadata.google.internal` | `/computeMetadata/v1/instance/service-accounts/default/token` |
| GKE (node) | Same as Compute Engine | Same path |
| GKE (Workload Identity) | GKE metadata server (intercepts requests) | Same path, returns pod-specific SA token |
| Cloud Run | Available | Same path |
| Cloud Functions | Available | Same path |
| App Engine | Available | Same path (slightly different paths for some attributes) |
| Cloud Build | Available | Same path |
| Your laptop | Not available | `DefaultCredentialsError` |

The consistency of the interface is intentional. Code that calls the metadata server for tokens works across all these environments without modification. That's the whole point of ADC — write once, deploy anywhere on GCP.

### The `wait-for-change` Endpoint

The metadata server supports long-polling for changes. This is how the guest agent detects metadata updates:

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/attributes/?recursive=true&wait_for_change=true&last_etag=ETAG" \
  -H "Metadata-Flavor: Google"
```

This request blocks until the metadata changes (or times out). It returns the new metadata along with a new ETag. Applications that need to react to metadata changes (like config updates pushed via `gcloud compute instances add-metadata`) use this mechanism.

Note: there can be propagation delays when updating metadata on a running instance. See Chapter ch03-04 for the specifics.

## The Fix

There's no single "fix" here — this chapter is about building the right mental model. But here are the practical takeaways:

### Know Who You Are

Before debugging any permission issue on any GCP compute resource, establish identity first:

```bash
# On a VM / Cloud Run / Cloud Function
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email" \
  -H "Metadata-Flavor: Google"
```

If this returns a service account you didn't expect (like the default Compute Engine service account `PROJECT_NUMBER-compute@developer.gserviceaccount.com`), that's your problem. You're authenticating as the wrong identity.

### Don't Use Keys When You Have a Metadata Server

If your code runs on GCP infrastructure, you almost never need a service account key file. The metadata server provides credentials without any key management burden. Setting `GOOGLE_APPLICATION_CREDENTIALS` on a VM is usually a sign that someone doesn't trust the metadata server — or doesn't know it exists.

The exceptions are narrow:
- Running locally during development (use `gcloud auth application-default login` instead of a key)
- Authenticating from outside GCP (on-premises servers, other clouds)
- Specific CI/CD systems that don't support Workload Identity Federation

### Test ADC Resolution Explicitly

To see exactly what credentials ADC resolves to:

```python
import google.auth
credentials, project = google.auth.default()
print(f"Project: {project}")
print(f"Credential type: {type(credentials).__name__}")

# For service account credentials, get the email
if hasattr(credentials, 'service_account_email'):
    print(f"Service account: {credentials.service_account_email}")
```

Or from the command line:

```bash
gcloud auth application-default print-access-token 2>/dev/null && echo "ADC is configured" || echo "No ADC found"
```

## The Deeper Lesson

The metadata server is GCP's answer to "how does code running on cloud infrastructure identify itself?" Every major cloud has the same concept (AWS has its Instance Metadata Service, Azure has its Instance Metadata Service). The pattern is the same: a link-local HTTP endpoint that provides credentials and instance information without requiring any configuration in the application.

The broader principle: **on GCP, identity flows from the infrastructure, not from the application.** Your VM has an identity (its service account). Your container has an identity. Your Cloud Function has an identity. Your code doesn't need to "log in" — it inherits the identity of the thing it's running on.

This is powerful when it works and confusing when it doesn't, because the mechanism is invisible. There's no login screen, no config file, no explicit "I am authenticating now" step. The client library silently hits the metadata server, gets a token, and attaches it to your API call. When something goes wrong, you need to know this invisible step exists so you can inspect it.

Understanding the ADC chain and the metadata server isn't optional. It's the foundation for every authentication topic in this book — from scope issues (Chapter ch01-01) to token caching (Chapter ch01-02) to the difference between `gcloud auth login` and `gcloud auth application-default login` (Chapter ch01-05).

## Quick Reference

| Task | Command |
|------|---------|
| Get access token | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" -H "Metadata-Flavor: Google"` |
| Get identity token | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/identity?audience=AUDIENCE" -H "Metadata-Flavor: Google"` |
| Get service account email | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email" -H "Metadata-Flavor: Google"` |
| Get scopes | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes" -H "Metadata-Flavor: Google"` |
| Get project ID | `curl -s "http://metadata.google.internal/computeMetadata/v1/project/project-id" -H "Metadata-Flavor: Google"` |
| Get instance zone | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/zone" -H "Metadata-Flavor: Google"` |
| Get instance name | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/name" -H "Metadata-Flavor: Google"` |
| Get custom metadata | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/attributes/KEY" -H "Metadata-Flavor: Google"` |
| List all instance metadata | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/?recursive=true" -H "Metadata-Flavor: Google"` |
| Required header for all requests | `Metadata-Flavor: Google` |
| Metadata IP (alternative to DNS) | `169.254.169.254` |
| ADC resolution order | 1. `GOOGLE_APPLICATION_CREDENTIALS` env var → 2. `~/.config/gcloud/application_default_credentials.json` → 3. Metadata server → 4. Error |
