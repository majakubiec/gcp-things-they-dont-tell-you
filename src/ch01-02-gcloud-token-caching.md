# gcloud Token Caching and When Your Credentials Lie to You

## The Symptom

You just fixed an IAM permission. Maybe you granted `roles/storage.admin` to your user account, or you changed the scopes on a VM and restarted it (see Chapter ch01-01). You run your `gcloud` command again. Same error:

```
ERROR: (gcloud.storage.ls) User [you@example.com] does not have permission to access b/my-bucket
(or it may not exist).
```

You check the IAM binding. It's there. You wait thirty seconds, try again. Still failing. You start doubting whether IAM propagation is the issue, whether the binding actually saved, whether the Console is lying to you. You open a new terminal, run the same command — still fails.

Then, forty-five minutes later, you try on a whim and it works. No explanation. Nothing changed. You shrug and move on with your life.

What happened is that `gcloud` was using a cached access token that was issued *before* your IAM or scope change, and that token didn't reflect the new state. You were authenticated correctly. Your permissions were correct. But the credential artifact `gcloud` was handing to the API was stale.

## What You Probably Tried

You probably ran `gcloud auth list` to confirm you're using the right account:

```bash
gcloud auth list
```

```
   ACTIVE  ACCOUNT
*  you@example.com
```

Looks fine. You might have even tried `gcloud auth print-access-token` to prove you have a valid token:

```bash
gcloud auth print-access-token
```

And it printed a token. So credentials are working. The problem must be IAM propagation, right?

Not necessarily. That token `gcloud auth print-access-token` just printed? It might be the cached one from an hour ago, issued before your permission change. And `gcloud auth list` only tells you which account is active — it says nothing about whether the token for that account is fresh or stale.

## What's Actually Happening

### The Token Cache

`gcloud` doesn't request a new access token for every command. That would be slow and wasteful. Instead, it caches access tokens locally and reuses them until they expire.

The cache lives at:

```
~/.config/gcloud/access_tokens.db
```

This is a SQLite database. Each row contains an access token, the account it belongs to, the scopes it was issued with, and its expiration time.

When you run any `gcloud` command, the CLI checks this database first. If there's a non-expired token for the active account, it uses that token without contacting Google's token endpoint. The command runs faster, but you're operating with whatever permissions and scopes were in effect when that token was minted.

### Token Lifetime

Access tokens issued by Google have a default lifetime of **3,600 seconds (1 hour)**. This means:

- If you fix a scope issue at 2:15 PM and the cached token was issued at 2:00 PM, `gcloud` will keep using the old token until 3:00 PM.
- If you revoke a permission and someone has a cached token, they can continue using that permission for up to an hour.
- If you rotate a service account key, existing tokens issued with the old key remain valid until they expire.

The token lifetime is not configurable on the client side. It's set by Google's token service.

### Where Tokens Come From

The token source depends on your authentication method:

| Auth Method | Token Source | Cached At |
|-------------|-------------|-----------|
| `gcloud auth login` (user account) | OAuth 2.0 refresh token → access token | `access_tokens.db` + `credentials.db` |
| `gcloud auth activate-service-account` | Service account key → access token | `access_tokens.db` |
| VM metadata server | Metadata endpoint → access token | `access_tokens.db` (by gcloud) + metadata server's own cache |
| Application Default Credentials | Depends on environment | `~/.config/gcloud/application_default_credentials.json` + runtime cache |

The refresh token (for user accounts) or service account key (for SA auth) is the long-lived credential. The access token is the short-lived artifact derived from it. `gcloud` caches the access token to avoid re-deriving it on every call.

### The Metadata Server's Own Cache

On Compute Engine VMs, there's a second layer of caching you need to know about. The metadata server at `http://metadata.google.internal` serves access tokens for the VM's service account. These tokens are also cached — by the metadata server itself, not just by `gcloud`.

When you query the token endpoint:

```bash
curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" \
  -H "Metadata-Flavor: Google"
```

You get back:

```json
{
  "access_token": "ya29.c.b0AXv0zTP...",
  "expires_in": 3456,
  "token_type": "Bearer"
}
```

The `expires_in` field tells you how many seconds remain. The metadata server typically refreshes its cached token a few minutes before expiration, so you'll usually see a value between 3,000 and 3,600 seconds.

If you changed scopes (which requires a VM stop/start), the metadata server gets a fresh token on boot. But if you only changed IAM bindings, the existing token remains valid with its original scope set. The IAM change takes effect immediately for new authorization checks — the token doesn't need to be re-issued for IAM changes, only for scope changes. This is a subtle but important distinction.

### When Caching Actually Bites

The most common scenarios where token caching causes confusion:

1. **Scope changes on a VM.** You change scopes and restart the VM, but `gcloud` inside the VM still has the old token cached in `access_tokens.db`. The metadata server has a fresh token, but `gcloud` doesn't ask for it because the cached one hasn't expired yet.

2. **Switching between accounts.** You run `gcloud auth login` with a different account but the old account's token is still cached. If you switch back with `gcloud config set account`, it picks up the old (possibly stale) token.

3. **Service account key rotation.** You delete an old key and create a new one, but tokens issued with the old key are still valid for up to an hour.

4. **Cross-project permission changes.** You grant a service account access to a resource in another project. The IAM change propagates (usually within 60 seconds for allow grants), but if the service account's cached token was issued before the change, you might see inconsistent behavior depending on whether `gcloud` uses the cached token or fetches a new one.

## The Fix

### Nuclear Option: Delete the Cache

```bash
rm ~/.config/gcloud/access_tokens.db
```

The next `gcloud` command will request a fresh token using your stored refresh token or service account key. This is safe — you're only deleting derived tokens, not the underlying credentials.

### Targeted Option: Revoke and Re-authenticate

```bash
gcloud auth revoke you@example.com
gcloud auth login
```

This clears both the access token and the refresh token for that account, then starts a fresh OAuth flow. More disruptive but guarantees a completely clean state.

### For Application Default Credentials

If you're debugging an application (not `gcloud` itself), the application's runtime may have its own token cache in memory. Restarting the application forces a fresh token request.

For the ADC file itself:

```bash
gcloud auth application-default revoke
gcloud auth application-default login
```

### On a VM: Force gcloud to Use a Fresh Metadata Token

```bash
rm ~/.config/gcloud/access_tokens.db
gcloud auth print-access-token
```

The second command forces `gcloud` to hit the metadata server for a new token and cache it.

### Verify Token Freshness

You can decode an access token to check when it was issued (though Google's access tokens are opaque, you can check the token info endpoint):

```bash
TOKEN=$(gcloud auth print-access-token)
curl -s "https://oauth2.googleapis.com/tokeninfo?access_token=$TOKEN"
```

This returns:

```json
{
  "azp": "...",
  "aud": "...",
  "scope": "https://www.googleapis.com/auth/cloud-platform ...",
  "exp": "1700000000",
  "expires_in": "2847",
  "access_type": "offline"
}
```

The `scope` field tells you what scopes the token was issued with. The `expires_in` tells you how much life it has left. If the scopes are wrong or the token was issued before your permission change, now you know.

### The --verbosity=debug Trick

When all else fails, add `--verbosity=debug` to your `gcloud` command:

```bash
gcloud storage ls gs://my-bucket --verbosity=debug 2>&1 | head -50
```

In the debug output, you'll see lines like:

```
DEBUG: Credentials loaded, token expiry: 2024-01-15T14:30:00Z
```

This tells you exactly when the token expires, which lets you calculate when it was issued (subtract 1 hour).

## The Deeper Lesson

Token caching is an optimization that creates a temporal gap between "what permissions you have" and "what permissions your requests actually carry." This gap is usually invisible — your token is valid, your permissions haven't changed, everything works. But the moment you change something in the permission chain (scopes, IAM bindings, key rotation), you enter a window where your local state and the server-side state disagree.

The principle: **in distributed systems, cached credentials are a form of eventual consistency.** Your IAM change might be immediately consistent on the server side, but the client is operating with a snapshot from the past.

This comes up again with IAM propagation delays (Chapter ch05-04), where the server-side change itself takes time to propagate. In that case, even a fresh token won't help — you need to wait for IAM's own replication. The two delays can stack: IAM propagation delay (up to 7 minutes for deny, 60 seconds for allow) plus token cache lifetime (up to 60 minutes). In the worst case, a revoked permission could remain usable for over an hour.

The defensive habit: **whenever you change a credential or permission and need to verify it, clear the token cache first.** Make `rm ~/.config/gcloud/access_tokens.db` as instinctive as `Ctrl-C`. It costs you one extra second of token refresh time and eliminates an entire category of debugging confusion.

## Quick Reference

| Task | Command |
|------|---------|
| Token cache location | `~/.config/gcloud/access_tokens.db` |
| Credentials (refresh tokens, SA keys) location | `~/.config/gcloud/credentials.db` |
| ADC credentials location | `~/.config/gcloud/application_default_credentials.json` |
| Delete cached tokens | `rm ~/.config/gcloud/access_tokens.db` |
| Revoke and re-auth (user) | `gcloud auth revoke ACCOUNT && gcloud auth login` |
| Revoke and re-auth (ADC) | `gcloud auth application-default revoke && gcloud auth application-default login` |
| Check token scopes and expiry | `curl -s "https://oauth2.googleapis.com/tokeninfo?access_token=$(gcloud auth print-access-token)"` |
| Check token on VM metadata server | `curl -s "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token" -H "Metadata-Flavor: Google"` |
| Debug credential loading | `gcloud COMMAND --verbosity=debug` |
| Default access token lifetime | 3,600 seconds (1 hour), not client-configurable |
