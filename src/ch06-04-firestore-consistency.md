# Firestore: The Read-After-Write Consistency That Isn't (in Multi-Region)

## The Symptom

You're using Firestore in Native mode. You write a document and immediately read it back:

```python
from google.cloud import firestore

db = firestore.Client()

# Write
db.collection("users").document("alice").set({"name": "Alice", "score": 100})

# Read immediately
doc = db.collection("users").document("alice").get()
print(doc.to_dict())
# Expected: {"name": "Alice", "score": 100}
# Got: {"name": "Alice", "score": 100} ← Works!
```

That works. Firestore provides strong read-after-write consistency for single-document reads. So what's the problem?

The problem shows up with **queries**:

```python
# Write
db.collection("users").document("alice").set({"name": "Alice", "score": 100})

# Query immediately
users = db.collection("users").where("score", ">=", 90).get()
for user in users:
    print(user.to_dict())
# Expected: includes Alice
# Sometimes: Alice is missing from the query results
```

Or with **multi-region deployments** where your Firestore database is in `nam5` (United States multi-region) and you have clients reading from different locations. A write from a client in `us-east1` might not be visible to a query from a client in `us-west1` for a brief period.

## What You Probably Tried

You assumed Firestore is strongly consistent for everything because Google's marketing says "strong consistency." You designed your application around the assumption that any write is immediately visible to any subsequent read or query. Then you started seeing phantom bugs — tests that pass locally but fail intermittently in production, race conditions that shouldn't exist with strong consistency.

## What's Actually Happening

### Firestore's Consistency Model

Firestore provides different consistency guarantees for different operations:

| Operation | Consistency | Details |
|-----------|------------|---------|
| Single document read (`get()`) | **Strongly consistent** | Always returns the latest version |
| Document write + read same document | **Strongly consistent** | Read-after-write guaranteed |
| Transaction (read + write) | **Strongly consistent** (serializable) | Transactions provide serializable isolation |
| Query (non-transactional) | **Strongly consistent** (with caveats) | Eventually consistent for recently written indexes |
| Real-time listeners | **Eventually consistent** | May receive updates with slight delay |

The "with caveats" on queries is the trap. Let's unpack it.

### The Index Propagation Delay

Firestore uses indexes to serve queries. When you write a document, two things happen:

1. The document data is written to storage (immediate, strongly consistent)
2. The document's index entries are updated (usually immediate, but can lag by a few hundred milliseconds)

For single-region Firestore databases, this lag is negligible — index updates are typically synchronous with the write. But for **multi-region** databases (`nam5`, `eur3`), the index update can lag behind the document write because indexes are replicated across regions.

In practice, this means:

- `document.get()` always returns the latest data (reads from the leader replica)
- A query that should match the document might briefly return stale results (reads from a potentially stale index replica)

The window is usually **under 1 second**, often milliseconds. But it exists, and if your application writes a document and immediately queries for it, you can hit it.

### Multi-Region vs Single-Region

| Database Location | Type | Query Consistency |
|------------------|------|-------------------|
| `us-east1` (single region) | Regional | Strongly consistent (indexes update synchronously) |
| `nam5` (US multi-region) | Multi-region | Strongly consistent for reads from same region; brief index lag possible for cross-region reads |
| `eur3` (Europe multi-region) | Multi-region | Same as nam5 |

Multi-region databases provide higher availability (survive entire region outages) at the cost of slightly looser consistency for index-based queries. Single-region databases are strongly consistent for everything but don't survive region outages.

### Stale Reads in Multi-Region

In a multi-region setup like `nam5`:
- The leader replica handles writes and strong reads
- Follower replicas in other regions serve eventually consistent reads
- Firestore routes reads to the nearest replica for lower latency

If your application writes from `us-east1` (where the leader might be) and reads from `us-west1` (a follower), the read might hit a follower that hasn't received the latest write yet.

To force a strongly consistent read, use a transaction:

```python
@firestore.transactional
def get_user_in_transaction(transaction, user_id):
    doc_ref = db.collection("users").document(user_id)
    doc = doc_ref.get(transaction=transaction)
    return doc.to_dict()

transaction = db.transaction()
user = get_user_in_transaction(transaction, "alice")
```

Transactional reads are always served from the leader, ensuring strong consistency at the cost of slightly higher latency (traffic must go to the leader region).

### Firestore in Datastore Mode

If you're using Firestore in **Datastore mode** (the legacy API), the consistency model is different:

| Operation (Datastore mode) | Consistency |
|---------------------------|------------|
| Lookup by key | Strongly consistent |
| Ancestor query | Strongly consistent |
| Non-ancestor query | **Eventually consistent** (by default) |
| Query with `read_consistency=STRONG` | Strongly consistent |

Datastore mode's non-ancestor queries are eventually consistent by default. This is a historical holdover from the original Cloud Datastore, which was built on Megastore with weaker consistency guarantees for global indexes.

If you're using Datastore mode and seeing stale queries, check whether you're using ancestor queries or non-ancestor queries.

### Real-Time Listeners

Firestore's `on_snapshot` listeners provide real-time updates:

```python
def on_snapshot(doc_snapshot, changes, read_time):
    for doc in doc_snapshot:
        print(f"Updated: {doc.to_dict()}")

db.collection("users").on_snapshot(on_snapshot)
```

Listeners are eventually consistent. After a write, the listener may not fire immediately — there's a propagation delay (typically milliseconds to low seconds). For multi-region databases, this delay can be slightly longer for listeners in non-leader regions.

Don't use listeners for read-after-write scenarios where you need immediate consistency. Use a direct `get()` instead.

### The Write Contention Gotcha

Firestore limits write throughput to a single document to **1 write per second**. If multiple clients write to the same document concurrently:

```
Client A writes document X
Client B writes document X (within 1 second)
Client C writes document X (within 1 second)
```

One of these writes may fail with:

```
google.api_core.exceptions.Aborted: 409 Too much contention on these documents.
Please try again.
```

This isn't a consistency issue — it's a throughput limit. The fix is to design your data model to avoid hot documents:

```python
# BAD: counter on a single document (hot spot)
db.collection("counters").document("page_views").update({
    "count": firestore.Increment(1)
})

# GOOD: distributed counter (sharded across N documents)
shard_id = random.randint(0, 9)
db.collection("counters").document("page_views").collection("shards").document(str(shard_id)).update({
    "count": firestore.Increment(1)
})
# To read total: sum all shards
```

## The Fix

### For Read-After-Write: Use Transactions

```python
@firestore.transactional
def create_and_verify(transaction, user_id, data):
    doc_ref = db.collection("users").document(user_id)
    transaction.set(doc_ref, data)
    # Read within the same transaction guarantees consistency
    return doc_ref.get(transaction=transaction)
```

### For Queries After Write: Add a Small Delay or Use Direct Gets

```python
# Option 1: Use get() instead of query if you know the document ID
doc = db.collection("users").document("alice").get()

# Option 2: If you must query, accept brief inconsistency
# or retry the query
import time

db.collection("users").document("alice").set({"score": 100})

# Query with retry
for attempt in range(3):
    results = db.collection("users").where("score", ">=", 90).get()
    if any(doc.id == "alice" for doc in results):
        break
    time.sleep(0.5)  # Brief wait for index propagation
```

### For High-Contention Scenarios: Shard Your Data

Use distributed counters, sharded writes, or batch commits that touch different documents.

### Choose the Right Database Location

If your application requires strong consistency for all operations and can tolerate a single region failure:

```bash
# Single-region (strong consistency, no multi-region redundancy)
gcloud firestore databases create --location=us-east1

# Multi-region (higher availability, brief query inconsistency possible)
gcloud firestore databases create --location=nam5
```

## The Deeper Lesson

"Strongly consistent" is a spectrum, not a binary. Firestore is strongly consistent for the most common operations (single document reads and writes, transactions) but has edge cases for queries and cross-region reads in multi-region deployments.

The principle: **understand what "consistent" means for each specific operation, not just the service in general.** Marketing materials say "strong consistency." The technical specification says "strong consistency for single-document reads; index propagation delay possible for queries in multi-region mode." These are different statements.

The practical rule: if your application logic depends on reading back a write immediately, use a single-document `get()` or a transaction, not a query. Queries should be treated as "best-effort current" rather than "guaranteed latest."

## Quick Reference

| Task | Command / Code |
|------|----------------|
| Create regional Firestore | `gcloud firestore databases create --location=REGION` |
| Create multi-region Firestore | `gcloud firestore databases create --location=nam5` (or `eur3`) |
| Strong read (single document) | `doc_ref.get()` — always strongly consistent |
| Strong read (query) | Use within a transaction |
| Transactional read + write | `@firestore.transactional` decorator |
| Write contention limit | ~1 write/second per document |
| Distributed counter pattern | Shard writes across N sub-documents, sum on read |
| Real-time listener consistency | Eventually consistent (propagation delay) |
| Datastore mode default query consistency | Eventually consistent (non-ancestor queries) |
| Index propagation delay (multi-region) | Usually <1 second, occasionally longer |
