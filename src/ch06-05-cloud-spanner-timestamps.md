# Cloud Spanner: It's Globally Consistent but Your Timestamps Might Not Be

## The Symptom

You're using Cloud Spanner for a globally distributed application. You write a row with a `commit_timestamp` column:

```sql
INSERT INTO events (event_id, created_at, data)
VALUES ('evt-123', PENDING_COMMIT_TIMESTAMP(), 'user clicked button');
```

Spanner assigns a commit timestamp — a globally consistent, TrueTime-based timestamp. You then read the events sorted by timestamp:

```sql
SELECT * FROM events ORDER BY created_at DESC LIMIT 10;
```

You expect the events to be in the exact order they were committed. But you notice that event B, which you're sure happened *after* event A from a user's perspective, has an *earlier* timestamp than event A.

Or you're comparing Spanner's `commit_timestamp` with `CURRENT_TIMESTAMP()` in application code:

```python
import datetime

# Application captures "now" before the write
app_time = datetime.datetime.utcnow()

# Write to Spanner
spanner_client.execute(
    "INSERT INTO events VALUES ('evt-123', PENDING_COMMIT_TIMESTAMP(), 'data')"
)

# Read back the commit timestamp
result = spanner_client.execute("SELECT created_at FROM events WHERE event_id = 'evt-123'")
commit_time = result[0][0]

print(f"App time: {app_time}")
print(f"Commit time: {commit_time}")
# App time: 2024-01-15 14:30:00.123456
# Commit time: 2024-01-15 14:30:00.456789
# Difference: 333ms — but the write was "instant"
```

The commit timestamp is 333ms *after* your application's timestamp. Where did the 333ms go? And can you trust the ordering?

## What You Probably Tried

You assumed that timestamps from your application server and timestamps from Spanner are directly comparable. You built business logic around "if event B's timestamp is after event A's timestamp, then B happened after A." This assumption holds within Spanner but breaks when you mix Spanner timestamps with non-Spanner timestamps.

## What's Actually Happening

### TrueTime: Spanner's Secret Weapon

Spanner's global consistency is built on **TrueTime** — Google's proprietary time synchronization system. TrueTime provides a global clock with bounded uncertainty. Instead of saying "the time is 14:30:00.123," TrueTime says "the time is between 14:30:00.120 and 14:30:00.126" (an interval, not a point).

Spanner uses this to assign commit timestamps that are:
1. **Globally unique** across all Spanner nodes worldwide
2. **Causally consistent** — if transaction A completes before transaction B starts, A's timestamp is guaranteed to be earlier than B's
3. **Real-time ordered** — timestamps correspond to actual wall-clock time (within TrueTime's uncertainty bounds)

The typical TrueTime uncertainty is **under 7 milliseconds**. This means commit timestamps are accurate to within ~7ms of actual wall-clock time.

### Why Commit Timestamps Differ from Application Timestamps

When you call `PENDING_COMMIT_TIMESTAMP()`, Spanner assigns the timestamp at **commit time**, not at the time your application issued the statement. The commit happens after:

1. Your application sends the SQL statement to Spanner
2. Spanner's transaction coordinator processes it
3. Spanner runs the two-phase commit across replicas
4. The commit timestamp is chosen based on TrueTime
5. The response returns to your application

Steps 1-5 take time — typically 5-50ms for single-region, 50-200ms for multi-region. The commit timestamp reflects when Spanner committed the transaction, not when your application decided to write.

Your application's `datetime.utcnow()` reflects a different clock (the application server's NTP-synchronized clock) at a different point in time (before the write). The two are never exactly aligned.

### The Causal Ordering Guarantee (and Its Limits)

Spanner guarantees: **if transaction T1 commits before transaction T2 begins, then T1's commit timestamp < T2's commit timestamp.**

This is called **external consistency** (also known as linearizability). It's the strongest consistency guarantee any database offers.

But this guarantee applies to **Spanner transactions**, not to events in your application:

```
Timeline:
  App server A: user clicks button → app captures time → writes to Spanner → commit
  App server B: user clicks button → app captures time → writes to Spanner → commit

If A's commit completes before B's commit begins:
  Spanner guarantees: A's commit_timestamp < B's commit_timestamp ✓

If A and B are concurrent (overlapping transactions):
  Spanner assigns timestamps that maintain serializability
  But the order may not match the "real-world" order of the button clicks ✗
```

Two users click buttons at the same instant on different continents. Their writes arrive at Spanner concurrently. Spanner serializes them and assigns timestamps, but which click "happened first" depends on network latency, not user intent. Spanner can't know the user's intent — it can only order the transactions it receives.

### Stale Reads: The Performance Optimization

Spanner offers **stale reads** that read data as of a past timestamp:

```python
# Read data as of 15 seconds ago
with database.snapshot(exact_staleness=datetime.timedelta(seconds=15)) as snapshot:
    results = snapshot.execute_sql("SELECT * FROM events ORDER BY created_at DESC LIMIT 10")
```

Stale reads are faster than strong reads because they can be served from any replica without coordinating with the leader. But they return data that may be up to `exact_staleness` seconds old.

A common gotcha: using stale reads without realizing it. Some Spanner client libraries default to bounded staleness for read-only transactions. If you need the latest data, explicitly request a strong read:

```python
# Strong read (latest data, must go to leader)
with database.snapshot(strong=True) as snapshot:
    results = snapshot.execute_sql("SELECT * FROM events")
```

### The PENDING_COMMIT_TIMESTAMP() Gotcha

`PENDING_COMMIT_TIMESTAMP()` can only be used in INSERT and UPDATE DML statements. It cannot be used in:
- SELECT queries
- Computed columns
- CHECK constraints

And the column must be of type `TIMESTAMP` with the `allow_commit_timestamp=true` option in the schema:

```sql
CREATE TABLE events (
    event_id STRING(36) NOT NULL,
    created_at TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp = true),
    data STRING(MAX),
) PRIMARY KEY (event_id);
```

If you forget the `OPTIONS` clause:

```
INVALID_ARGUMENT: Cannot write commit timestamp because the allow_commit_timestamp
column option is not set to true for column created_at
```

### The Hot-Spot Problem with Timestamp Keys

If you use `commit_timestamp` as part of the primary key:

```sql
CREATE TABLE events (
    created_at TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp = true),
    event_id STRING(36) NOT NULL,
) PRIMARY KEY (created_at, event_id);
```

**This creates a write hot-spot.** Spanner distributes data across splits based on key ranges. Monotonically increasing timestamps concentrate all recent writes at the end of the keyspace, overloading a single split.

The fix: use a hash prefix, UUID, or reverse the timestamp to distribute writes:

```sql
-- GOOD: UUID prefix distributes writes across splits
CREATE TABLE events (
    event_id STRING(36) NOT NULL,
    created_at TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp = true),
    data STRING(MAX),
) PRIMARY KEY (event_id);
-- event_id is a UUID → writes distribute evenly

-- ALSO GOOD: shard key prefix
CREATE TABLE events (
    shard_id INT64 NOT NULL,
    created_at TIMESTAMP NOT NULL OPTIONS (allow_commit_timestamp = true),
    event_id STRING(36) NOT NULL,
    data STRING(MAX),
) PRIMARY KEY (shard_id, created_at, event_id);
-- shard_id = hash(event_id) % 1000
```

Spanner's documentation explicitly warns against monotonically increasing primary keys. This applies to timestamps, auto-incrementing integers, and any sequentially ordered value.

### Multi-Region Latency vs Consistency

Spanner multi-region configurations (e.g., `nam6`, `nam-eur-asia1`) provide global strong consistency, but write latency increases because the two-phase commit must synchronize across regions:

| Configuration | Write Latency | Read Latency (strong) | Read Latency (stale) |
|--------------|--------------|----------------------|---------------------|
| Regional (single region) | 5-10ms | 5-10ms | 1-5ms |
| Multi-region (continental) | 10-20ms | 10-20ms (from leader region), higher from non-leader | 1-5ms (from any region) |
| Multi-region (global) | 50-200ms+ | Similar | 1-5ms (from nearest replica) |

For latency-sensitive reads, stale reads from a nearby replica are dramatically faster than strong reads that must go to the leader. Design your application to use stale reads where acceptable and strong reads only where necessary.

## The Fix

### Use commit_timestamp for Ordering Within Spanner

```sql
-- Spanner-assigned timestamps are globally ordered
INSERT INTO events (event_id, created_at, data)
VALUES (@event_id, PENDING_COMMIT_TIMESTAMP(), @data);

-- Queries using commit_timestamp are correctly ordered
SELECT * FROM events ORDER BY created_at DESC LIMIT 10;
```

### Don't Compare Spanner Timestamps with Application Timestamps

```python
# BAD: comparing different clocks
app_time = datetime.utcnow()
# ... write to Spanner ...
if commit_time > app_time:
    # This is always true and meaningless

# GOOD: use Spanner timestamps for Spanner ordering
# Use application timestamps for application-level ordering
# Don't mix them
```

### Avoid Timestamp-Based Primary Keys

```sql
-- BAD: hot-spot
PRIMARY KEY (created_at, event_id)

-- GOOD: distributed writes
PRIMARY KEY (event_id)

-- If you need time-range queries, use a secondary index:
CREATE INDEX events_by_time ON events (created_at DESC);
```

### Use Stale Reads Where Acceptable

```python
# Dashboard that can tolerate 10-second staleness
with database.snapshot(exact_staleness=datetime.timedelta(seconds=10)) as snapshot:
    results = snapshot.execute_sql("SELECT COUNT(*) FROM events WHERE created_at > @cutoff",
                                   params={"cutoff": one_hour_ago},
                                   param_types={"cutoff": spanner.param_types.TIMESTAMP})
```

### For Global Applications: Read from Nearest Replica

Configure your client to read from the nearest replica for stale reads:

```python
# The Spanner client automatically routes to the nearest replica for stale reads
# Strong reads always go to the leader
```

## The Deeper Lesson

Spanner's external consistency guarantee is real and powerful — it's the strongest consistency model available in any globally distributed database. But "globally consistent" doesn't mean "timestamps match your application server's clock" or "events are ordered by user intent."

The principle: **Spanner's timestamps are a coordination mechanism, not a wall clock.** They provide a globally consistent ordering of transactions. But the mapping between that ordering and real-world events depends on when transactions arrive at Spanner, which depends on network latency, client-side processing time, and the inherent uncertainty of distributed systems.

The practical rules:
1. Use `PENDING_COMMIT_TIMESTAMP()` for all ordering needs — don't use application-generated timestamps
2. Don't use monotonically increasing values (including timestamps) as primary keys
3. Use stale reads where possible for better performance
4. Don't compare Spanner timestamps with non-Spanner timestamps

## Quick Reference

| Task | Command / Code |
|------|----------------|
| Use commit timestamp | `PENDING_COMMIT_TIMESTAMP()` in INSERT/UPDATE |
| Enable on column | `OPTIONS (allow_commit_timestamp = true)` in schema |
| Strong read | `database.snapshot(strong=True)` |
| Stale read (exact) | `database.snapshot(exact_staleness=timedelta(seconds=N))` |
| Stale read (bounded) | `database.snapshot(max_staleness=timedelta(seconds=N))` |
| TrueTime uncertainty | Typically <7ms |
| Write latency (single region) | 5-10ms |
| Write latency (multi-region) | 50-200ms+ |
| Stale read latency | 1-5ms (from nearest replica) |
| Hot-spot avoidance | Don't use timestamps or sequential values as primary key prefix |
| Write contention | Transactions touching the same rows are serialized |
