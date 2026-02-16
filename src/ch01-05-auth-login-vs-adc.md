# When gcloud auth login and gcloud auth application-default login Are Different Accounts

## The Symptom

You're developing a Python application locally that reads from BigQuery. You authenticated with `gcloud auth login` this morning. You can run `gcloud` commands against BigQuery just fine:

```bash
gcloud query --use-legacy-sql=false 'SELECT 1'
```

Works. Then you run your Python application:

```python
from google.cloud import bigquery

client = bigquery.Client()
results = client.query("SELECT 1").result()
```

And you get:

```
google.api_core.exceptions.Forbidden: 403 Access Denied: Project my-project:
User does not have bigquery.jobs.create permission in project my-project.
```

Or, more confusingly, the code runs but queries a completely different project than you expected. Or it works but authenticates as `other-colleague@example.com` instead of you — because they ran `gcloud auth application-default login` on this machine three weeks ago and nobody cleared it.

The problem: `gcloud auth login` and `gcloud auth application-default login` are **two completely independent credential stores** that serve different consumers. `gcloud` uses one. Client libraries use the other. They can point at different accounts, different projects, and different permission sets — simultaneously.

## What You Probably Tried

You checked `gcloud auth list`:

```bash
gcloud auth list
```

```
   ACTIVE  ACCOUNT
*  you@example.com
```

You're authenticated as the right user. So why is the Python client library using a different identity?

You might have also run:

```bash
gcloud config get-value project
```

```
my-project
```

Correct project. Everything looks right from `gcloud`'s perspective. The disconnect is that your Python application isn't using `gcloud`'s credentials at all.

## What's Actually Happening

### Two Credential Systems, One Machine

`gcloud` maintains two separate credential paths:

| Command | What It Does | Who Uses It | Stored At |
|---------|-------------|-------------|-----------|
| `gcloud auth login` | Authenticates a user account for `gcloud` CLI usage | `gcloud` commands only | `~/.config/gcloud/credentials.db` |
| `gcloud auth application-default login` | Creates Application Default Credentials (ADC) | Client libraries (Python, Java, Go, Node.js, etc.), Terraform, `curl` with ADC | `~/.config/gcloud/application_default_credentials.json` |

These are not the same credential. They don't share a token cache. They can be different accounts. Changing one does not affect the other.

When you run `gcloud auth login`, the CLI performs an OAuth flow and stores the resulting refresh token in its internal credential database (`credentials.db`). This credential is used exclusively by the `gcloud` CLI. No other tool reads it.

When you run `gcloud auth application-default login`, a separate OAuth flow runs and writes a JSON credential file to `~/.config/gcloud/application_default_credentials.json`. This file is what the ADC chain (see Chapter ch01-03) finds at step 2 — before it even tries the metadata server.

### The Confusion Matrix

Here's every combination and what happens:

| `gcloud auth login` | `gcloud auth application-default login` | `gcloud` commands auth as | Client libraries auth as |
|---------------------|----------------------------------------|--------------------------|-------------------------|
| you@example.com | Not run | you@example.com | Error: `DefaultCredentialsError` (if not on GCP infra) |
| you@example.com | you@example.com | you@example.com | you@example.com |
| you@example.com | colleague@example.com | you@example.com | colleague@example.com |
| you@example.com | Run, then revoked | you@example.com | Error: `DefaultCredentialsError` |
| Not run | you@example.com | Error: no active account | you@example.com |

The third row is the killer. You and a colleague share a dev machine (or you switch Google accounts). You run `gcloud auth login` as yourself. But `application_default_credentials.json` still has your colleague's tokens from last week. Your `gcloud` commands work as you. Your application runs as them. Permission errors ensue, or worse — no errors, but data access under the wrong identity.

### The Project Dimension

It gets worse. ADC credentials from `gcloud auth application-default login` can include a `quota_project` that overrides the project used for billing and quota:

```bash
gcloud auth application-default login --project=billing-project
```

This writes a `quota_project_id` field into the ADC file. Some client libraries use this as the default project for API calls. So even if `gcloud config get-value project` returns `my-project`, your Python client might be making calls against `billing-project`.

You can also set it after the fact:

```bash
gcloud auth application-default set-quota-project billing-project
```

To inspect what's actually in the ADC file:

```bash
cat ~/.config/gcloud/application_default_credentials.json | python3 -m json.tool
```

```json
{
  "client_id": "764086051850-6qr4p6gpi6hn506pt8ejuq83di341hur.apps.googleusercontent.com",
  "client_secret": "d-FL95Q19q7MQmFpd7hHD0Ty",
  "quota_project_id": "billing-project",
  "refresh_token": "1//0dN...",
  "type": "authorized_user"
}
```

Note: the `client_id` and `client_secret` shown here are Google's public OAuth client credentials for the `gcloud` tool. They're not secret. The `refresh_token` is the sensitive part.

### The GOOGLE_APPLICATION_CREDENTIALS Override

If the `GOOGLE_APPLICATION_CREDENTIALS` environment variable is set, it takes precedence over everything — both the `gcloud` credential store and the ADC file. This is step 1 in the ADC chain (Chapter ch01-03).

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
```

With this set, your client libraries use the service account key file, regardless of what `gcloud auth application-default login` set up. This creates a third possible identity: `gcloud` is you, ADC file is your colleague, and `GOOGLE_APPLICATION_CREDENTIALS` is a service account. Three different identities on the same machine.

### What About gcloud auth activate-service-account?

```bash
gcloud auth activate-service-account deploy-sa@my-project.iam.gserviceaccount.com \
  --key-file=/path/to/key.json
```

This makes the service account the active `gcloud` identity (similar to `gcloud auth login` but for service accounts). It does **not** set ADC. Your client libraries won't see this credential unless you also set `GOOGLE_APPLICATION_CREDENTIALS` to the same key file.

### Credential Precedence Summary

For `gcloud` CLI:
1. `--account` flag (per-command)
2. `CLOUDSDK_CORE_ACCOUNT` env var
3. `gcloud config get-value account` (active config)
4. `gcloud auth login` / `gcloud auth activate-service-account` credentials

For client libraries (ADC chain):
1. `GOOGLE_APPLICATION_CREDENTIALS` env var → key file
2. `~/.config/gcloud/application_default_credentials.json` → user or external credentials
3. Metadata server → attached service account
4. Error

These are completely independent paths. Changing one has zero effect on the other.

## The Fix

### Align Your Credentials

The simplest fix: run both auth commands with the same account:

```bash
gcloud auth login you@example.com
gcloud auth application-default login
```

The second command opens a browser OAuth flow. Make sure you authenticate as the same account. After both complete:

```bash
# Verify gcloud identity
gcloud auth list

# Verify ADC identity
cat ~/.config/gcloud/application_default_credentials.json | python3 -m json.tool
# Check the account by exchanging the refresh token:
gcloud auth application-default print-access-token > /dev/null && echo "ADC configured"
```

### Check for GOOGLE_APPLICATION_CREDENTIALS

```bash
echo $GOOGLE_APPLICATION_CREDENTIALS
```

If this is set and you didn't set it, something in your shell profile (`.bashrc`, `.zshrc`, `.env`) is setting it. Find it and remove it if you want ADC to use your user credentials.

```bash
grep -r "GOOGLE_APPLICATION_CREDENTIALS" ~/.bashrc ~/.zshrc ~/.profile ~/.bash_profile 2>/dev/null
```

### Use --project Consistently

For client libraries, set the project explicitly rather than relying on ADC's `quota_project_id`:

```python
from google.cloud import bigquery
client = bigquery.Client(project="my-project")
```

Or set it via environment variable:

```bash
export GCLOUD_PROJECT=my-project
# or
export GOOGLE_CLOUD_PROJECT=my-project
```

Different libraries check different env vars. `GOOGLE_CLOUD_PROJECT` is the most widely supported.

### Clean Slate

When you're truly confused about what credentials are active:

```bash
# Revoke everything
gcloud auth revoke --all
gcloud auth application-default revoke

# Remove any stale files
rm -f ~/.config/gcloud/application_default_credentials.json
rm -f ~/.config/gcloud/access_tokens.db

# Check for env var override
unset GOOGLE_APPLICATION_CREDENTIALS

# Re-authenticate
gcloud auth login
gcloud auth application-default login
```

### For CI/CD and Production

In CI/CD and production, you should never use `gcloud auth login` or `gcloud auth application-default login`. These are developer-workstation tools. Instead:

- On GCP infrastructure: use the metadata server (automatic, no setup needed)
- On external CI: use Workload Identity Federation (Chapter ch01-04)
- In containers: use the attached service account identity

The dual-credential confusion is strictly a local development problem.

## The Deeper Lesson

The split between `gcloud` credentials and ADC exists because `gcloud` predates the Application Default Credentials convention. The CLI was built with its own credential management, and ADC was designed later as a cross-tool, cross-language standard. Rather than breaking backward compatibility by merging them, Google kept them separate.

This is a recurring pattern in GCP: **features that were designed at different times often have overlapping but non-identical mechanisms.** Scopes and IAM (Chapter ch01-01) are another example — two authorization systems from different eras that both need to agree.

The practical principle: **never assume that authentication in one tool implies authentication in another.** Always verify identity from the perspective of the tool or library you're actually using, not from the perspective of `gcloud`. The identity that matters is the one making the API call, and that depends on which credential path the calling tool uses.

A corollary: when you see a permission error from a client library, the first question isn't "does this account have the permission?" It's "which account is this library actually using?" Check ADC, not `gcloud auth list`.

## Quick Reference

| Task | Command |
|------|---------|
| Authenticate gcloud CLI | `gcloud auth login` |
| Authenticate ADC (client libraries) | `gcloud auth application-default login` |
| Check gcloud identity | `gcloud auth list` |
| Check ADC file contents | `cat ~/.config/gcloud/application_default_credentials.json \| python3 -m json.tool` |
| Check for env var override | `echo $GOOGLE_APPLICATION_CREDENTIALS` |
| Set ADC quota project | `gcloud auth application-default set-quota-project PROJECT` |
| Revoke gcloud credentials | `gcloud auth revoke --all` |
| Revoke ADC credentials | `gcloud auth application-default revoke` |
| gcloud credential store | `~/.config/gcloud/credentials.db` |
| ADC credential file | `~/.config/gcloud/application_default_credentials.json` |
| ADC env var override | `GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json` |
| Set project for client libraries | `export GOOGLE_CLOUD_PROJECT=my-project` |
