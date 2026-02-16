# Why Your Cloud Function Works Locally But Fails in Production (Application Default Credentials Chain)

## The Symptom

You develop a Cloud Function locally. It reads from Firestore, writes to Cloud Storage, and publishes to Pub/Sub. You test it:

```bash
functions-framework --target=my_function --port=8080
curl http://localhost:8080
```

Everything works. Firestore reads succeed. Storage writes succeed. Pub/Sub publishes succeed. You deploy:

```bash
gcloud functions deploy my_function \
  --runtime=python312 \
  --trigger-http \
  --region=us-central1
```

You hit the deployed endpoint and get:

```json
{
  "error": "403 Permission 'datastore.entities.get' denied on resource 'projects/my-project/databases/(default)/documents/users/abc123'."
}
```

Or maybe Firestore works but Storage fails:

```
google.api_core.exceptions.Forbidden: 403 my-function@appspot.gserviceaccount.com does not have storage.objects.create access to the Google Cloud Storage object.
```

The code is identical. The APIs are identical. But locally it works and in production it doesn't. The difference is *who* is making the calls — and that depends entirely on how Application Default Credentials resolve in each environment.

## What You Probably Tried

You checked the function's service account in the Cloud Console. It's the default App Engine service account (`PROJECT_ID@appspot.gserviceaccount.com`). You looked at its IAM bindings and it has `roles/editor`. Editor should cover Firestore, Storage, and Pub/Sub, right?

Actually, `roles/editor` doesn't include all Firestore permissions in all configurations. And it doesn't include some newer API permissions. But even when the role looks right, you might be hitting a different issue: maybe the service account is right but it's in the wrong project, or there's an Organization Policy blocking it (Chapter ch01-08), or the API isn't enabled.

The point is: you're debugging *permissions* when the actual problem is *identity*. You need to understand which identity is making the call in each environment.

## What's Actually Happening

### The ADC Chain, Revisited

Application Default Credentials (ADC) resolve differently depending on where your code runs. This was covered at a high level in Chapter ch01-03. Here's the detailed chain with every step that matters in practice:

**Step 1: `GOOGLE_APPLICATION_CREDENTIALS` environment variable**

If this env var is set, ADC loads the file it points to. This can be:
- A service account key JSON file (`"type": "service_account"`)
- An external credentials config for Workload Identity Federation (`"type": "external_account"`)
- An impersonated service account config (`"type": "impersonated_service_account"`)

If the file doesn't exist or is malformed, you get an error immediately. If it exists, this identity is used — no further steps are checked.

**Step 2: User credentials from `gcloud auth application-default login`**

ADC checks for `~/.config/gcloud/application_default_credentials.json`. On Linux and macOS, the full path is `$HOME/.config/gcloud/application_default_credentials.json`. On Windows, it's `%APPDATA%\gcloud\application_default_credentials.json`.

If this file exists, the credentials inside are used. This is typically a user account (from `gcloud auth application-default login`) with `"type": "authorized_user"`.

**Step 3: Attached service account (metadata server)**

If steps 1 and 2 find nothing, ADC queries the metadata server at `http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`. If the code is running on GCP infrastructure (Compute Engine, GKE, Cloud Run, Cloud Functions, App Engine), this endpoint returns an access token for the attached service account.

**Step 4: No credentials**

```
google.auth.exceptions.DefaultCredentialsError: Could not automatically determine credentials.
```

### The Local vs Production Identity Gap

Here's the crux. When you develop locally:

- Step 1: `GOOGLE_APPLICATION_CREDENTIALS` is probably not set (unless you explicitly set it)
- Step 2: `application_default_credentials.json` exists because you ran `gcloud auth application-default login`. It contains your user account credentials.
- Result: **Your code runs as you** — `you@example.com` — with all your personal IAM permissions.

When you deploy to Cloud Functions:

- Step 1: `GOOGLE_APPLICATION_CREDENTIALS` is not set by default
- Step 2: There's no `application_default_credentials.json` in the function's container
- Step 3: The metadata server responds with the function's attached service account
- Result: **Your code runs as the function's service account** — typically `PROJECT_ID@appspot.gserviceaccount.com` (the default) or a custom service account you specified

Your user account probably has `roles/owner` or broad permissions. The function's service account might have `roles/editor` or something more restrictive. The permissions gap between these two identities is the permissions gap between "works locally" and "fails in production."

### The Identity Map Across Environments

| Environment | ADC Resolves To | Common Surprise |
|-------------|----------------|-----------------|
| Your laptop (after `gcloud auth application-default login`) | Your user account | Has broad permissions; masks production permission gaps |
| Your laptop (with `GOOGLE_APPLICATION_CREDENTIALS` set) | The service account in the key file | Might be a different SA than production uses |
| Cloud Functions (default) | `PROJECT_ID@appspot.gserviceaccount.com` | Shared with App Engine; changing its permissions affects both |
| Cloud Functions (custom SA) | The SA you specified at deploy time | Must be explicitly configured |
| Cloud Run (default) | Default Compute Engine SA: `PROJECT_NUMBER-compute@developer.gserviceaccount.com` | Overly broad; has `roles/editor` by default |
| Cloud Run (custom SA) | The SA you specified at deploy time | Must be explicitly configured |
| Compute Engine | The SA attached to the VM | Scoped by both IAM AND access scopes (Chapter ch01-01) |
| GKE (without Workload Identity) | The node's SA | All pods on the node share this identity |
| GKE (with Workload Identity) | The KSA-mapped GSA | Requires Workload Identity setup (Chapter ch08-02) |
| Cloud Build | Cloud Build service account | `PROJECT_NUMBER@cloudbuild.gserviceaccount.com` |
| App Engine | `PROJECT_ID@appspot.gserviceaccount.com` | Same as Cloud Functions default |

### The Default Service Accounts Are a Trap

GCP creates several default service accounts automatically:

**Default Compute Engine service account**: `PROJECT_NUMBER-compute@developer.gserviceaccount.com`
- Automatically gets `roles/editor` on the project
- Used by VMs and Cloud Run by default
- `roles/editor` is way too broad for most workloads

**Default App Engine service account**: `PROJECT_ID@appspot.gserviceaccount.com`
- Used by Cloud Functions and App Engine by default
- Also gets `roles/editor` by default
- Shared between Cloud Functions and App Engine — permission changes affect both

Using these defaults is easy. That's the point. But they're shared identities with overly broad permissions, and "works because `roles/editor` covers everything" masks real permission design until the day you need to restrict something and discover 15 different services are using the same SA.

### The Project Dimension (Again)

ADC resolves the project differently per environment:

- Locally: the project comes from `gcloud config get-value project` or `GOOGLE_CLOUD_PROJECT` env var. If neither is set, some libraries default to the project in the ADC file's `quota_project_id`.
- On GCP: the project comes from the metadata server (`http://metadata.google.internal/computeMetadata/v1/project/project-id`), unless overridden by `GOOGLE_CLOUD_PROJECT`.

If your code does `bigquery.Client()` without specifying a project, it gets the default. Locally, that's your gcloud config project. In production, that's the project the function runs in. If these differ, your queries target different datasets.

Always set the project explicitly in code:

```python
client = bigquery.Client(project="my-project")
```

## The Fix

### Step 1: Know Who You Are in Every Environment

Add identity logging to your function:

```python
import google.auth

def my_function(request):
    credentials, project = google.auth.default()
    
    # Log the identity
    if hasattr(credentials, 'service_account_email'):
        print(f"Running as: {credentials.service_account_email}")
    elif hasattr(credentials, 'signer_email'):
        print(f"Running as: {credentials.signer_email}")
    else:
        print(f"Running as: {type(credentials).__name__}")
    
    print(f"Project: {project}")
    
    # ... rest of function
```

### Step 2: Test Locally with the Production Identity

Instead of developing with your user credentials, impersonate the production service account locally:

```bash
gcloud config set auth/impersonate_service_account \
  my-function-sa@my-project.iam.gserviceaccount.com
```

Or use ADC with impersonation:

```bash
gcloud auth application-default login \
  --impersonate-service-account=my-function-sa@my-project.iam.gserviceaccount.com
```

Now your local code runs with the same identity and permissions as production. Permission failures will manifest locally, where they're easier to debug.

### Step 3: Use Custom Service Accounts

Stop using the default service accounts. Create a dedicated SA for each function/service:

```bash
# Create a dedicated SA
gcloud iam service-accounts create my-function-sa \
  --display-name="My Function Service Account"

# Grant only the permissions it needs
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:my-function-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/datastore.user"

gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:my-function-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectCreator"

# Deploy with the custom SA
gcloud functions deploy my_function \
  --runtime=python312 \
  --trigger-http \
  --region=us-central1 \
  --service-account=my-function-sa@my-project.iam.gserviceaccount.com
```

### Step 4: Set the Project Explicitly in Code

```python
from google.cloud import bigquery, storage, firestore

# Always explicit
bq_client = bigquery.Client(project="my-project")
storage_client = storage.Client(project="my-project")
db = firestore.Client(project="my-project")
```

Or use an environment variable:

```bash
# In your deployment config / Cloud Function env vars
GOOGLE_CLOUD_PROJECT=my-project
```

```python
import os
project = os.environ.get("GOOGLE_CLOUD_PROJECT", "my-project")
```

### Step 5: Check API Enablement

A common secondary failure: the API isn't enabled in the production project. Locally you might be hitting a different project where the API is enabled.

```bash
gcloud services list --enabled --project=my-project | grep -i firestore
gcloud services list --enabled --project=my-project | grep -i storage
gcloud services list --enabled --project=my-project | grep -i pubsub
```

If an API isn't listed:

```bash
gcloud services enable firestore.googleapis.com --project=my-project
```

See Appendix C for APIs that commonly need explicit enabling.

## The Deeper Lesson

The ADC chain is a convenience that trades explicitness for simplicity. It answers "who am I?" with "it depends on where you're running" — which is fine when the environments are similar and dangerous when they're not.

The core problem is that **local development and production are different environments with different identity models**, but ADC makes them *feel* the same. Your code doesn't change. The `Client()` constructor looks identical. But the credential behind it changes completely, and that credential determines what your code can and cannot do.

The fix is twofold:

1. **Test with the production identity locally.** Impersonation (Chapter ch01-04) lets you do this without managing key files.
2. **Use dedicated service accounts with least-privilege IAM.** Don't rely on the overly broad defaults.

This is the same principle behind infrastructure-as-code: the fewer implicit defaults you rely on, the fewer surprises when environments diverge. Credentials should be as explicit as your other infrastructure configuration.

## Quick Reference

| Task | Command |
|------|---------|
| Check ADC identity locally | `python3 -c "import google.auth; c, p = google.auth.default(); print(getattr(c, 'service_account_email', type(c).__name__), p)"` |
| Impersonate production SA locally | `gcloud auth application-default login --impersonate-service-account=SA_EMAIL` |
| Deploy function with custom SA | `gcloud functions deploy NAME --service-account=SA_EMAIL` |
| Deploy Cloud Run with custom SA | `gcloud run deploy NAME --service-account=SA_EMAIL` |
| Check enabled APIs | `gcloud services list --enabled --project=PROJECT` |
| Enable an API | `gcloud services enable API_NAME --project=PROJECT` |
| Default Cloud Functions SA | `PROJECT_ID@appspot.gserviceaccount.com` |
| Default Compute Engine SA | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` |
| Default Cloud Build SA | `PROJECT_NUMBER@cloudbuild.gserviceaccount.com` |
| Set project in env var | `export GOOGLE_CLOUD_PROJECT=my-project` |
| ADC chain order | 1. `GOOGLE_APPLICATION_CREDENTIALS` → 2. `~/.config/gcloud/application_default_credentials.json` → 3. Metadata server → 4. Error |
