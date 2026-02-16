# Why Your Cloud SQL Instance Is Unreachable After a Maintenance Window

## The Symptom

Monday morning. Your application starts logging database connection errors:

```
OperationalError: (2013, 'Lost connection to MySQL server during query')
```

Or:

```
psycopg2.OperationalError: server closed the connection unexpectedly
```

The errors started at exactly 4:00 AM — the Cloud SQL maintenance window you configured months ago and forgot about. The maintenance completed at 4:15 AM, but your application is still failing at 9:00 AM. The database is up. You can connect manually. But the application can't.

## What You Probably Tried

You checked the Cloud SQL instance — it's running, healthy, and accepting new connections. You tried connecting from the command line — it works. You restarted the application and everything recovered.

So the database was fine all along. The problem was the application's reaction to the maintenance event, not the event itself.

## What's Actually Happening

### Cloud SQL Maintenance Events

Cloud SQL performs maintenance for:
- Database engine version updates (minor versions, patches)
- Infrastructure updates (host OS, security patches)
- Configuration changes that require restart

During maintenance, the instance is **restarted**. This means:
- All active connections are terminated
- The instance is briefly unavailable (typically 30 seconds to several minutes)
- The instance comes back with a potentially new IP (for instances with only public IPs)
- For HA instances, a failover to the standby may occur

### The Maintenance Window

You configure when maintenance can happen:

```bash
gcloud sql instances patch my-instance \
  --maintenance-window-day=SUN \
  --maintenance-window-hour=4
```

This tells Google: "perform maintenance on Sundays starting at 4:00 AM UTC." Google uses this window for scheduled updates. Emergency patches may happen outside the window.

You can also set a **maintenance deny period** — a range of dates when no maintenance should happen (useful for freezes around launch events):

```bash
gcloud sql instances patch my-instance \
  --deny-maintenance-period-start-date=2024-12-20 \
  --deny-maintenance-period-end-date=2025-01-05
```

### Why the Application Stays Broken

The database restarts in minutes. But the application fails for hours. The root causes:

**1. Stale connections in the connection pool**

When the database restarts, all existing TCP connections are terminated. But the application's connection pool doesn't know this immediately. The pool holds references to these dead connections. When the application tries to use one:

- The query fails with "connection reset" or "server closed connection"
- Some pool implementations return the dead connection to the pool instead of discarding it
- The next request gets the same dead connection
- Repeat

Without `pool_pre_ping` (or equivalent), the pool keeps recycling dead connections indefinitely.

**2. No reconnection logic**

The application catches the database error but doesn't retry:

```python
# BAD: fails permanently after maintenance
try:
    result = engine.execute("SELECT * FROM users")
except OperationalError:
    return "Database error", 500  # Returns 500 forever
```

```python
# GOOD: retry with backoff
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
def get_users():
    with engine.connect() as conn:
        return conn.execute(text("SELECT * FROM users")).fetchall()
```

**3. The Cloud SQL Proxy doesn't auto-recover (older versions)**

Older versions of the Cloud SQL Auth Proxy didn't automatically reconnect after a database restart. The proxy process itself stayed running but its connection to the Cloud SQL instance was broken. Modern versions (v2.x) handle this correctly, but if you're running an older version, upgrade:

```bash
# Check version
cloud-sql-proxy --version

# Update to latest
gcloud components update
```

**4. DNS caching (public IP instances)**

If your instance has only a public IP, maintenance might change the IP. If your application caches DNS, it keeps connecting to the old IP. This is less common with private IP (the IP usually stays the same across restarts) but possible.

### High Availability and Failover

Cloud SQL HA instances have a primary and a standby in a different zone. During maintenance:

1. The standby is updated first
2. A failover is triggered — the standby becomes the primary
3. The old primary is updated
4. The old primary becomes the new standby

This reduces downtime but doesn't eliminate it. The failover itself takes 30-120 seconds, during which connections are dropped.

For HA instances, the connection behavior during failover:

| Connection Type | Behavior During Failover |
|----------------|------------------------|
| Private IP | IP stays the same (usually). Connections are dropped but reconnect to the same IP. |
| Public IP | IP may change. DNS is updated automatically. |
| Cloud SQL Proxy | Proxy handles reconnection automatically (v2.x). |
| Direct TCP | Connections drop. Application must reconnect. |

### Maintenance Notifications

Cloud SQL sends maintenance notifications:

```bash
# Check upcoming maintenance
gcloud sql instances describe my-instance \
  --format="get(scheduledMaintenance)"
```

You can also set up notifications via the Cloud Console (Cloud SQL → Instance → Maintenance tab) or through Cloud Monitoring alerts.

Google sends notifications at least 1 week before scheduled maintenance. The notification includes the exact time and the type of update.

### The Self-Service Maintenance Option

You can apply maintenance proactively instead of waiting for the window:

```bash
gcloud sql instances patch my-instance --maintenance-version=MAINTENANCE_ID
```

This lets you control when the restart happens — during a planned deployment window, for example, instead of during the auto-scheduled window.

## The Fix

### 1. Configure Connection Pool Resilience

```python
from sqlalchemy import create_engine

engine = create_engine(
    connection_string,
    pool_pre_ping=True,     # Test connection before using (SQLAlchemy 1.2+)
    pool_recycle=1800,       # Don't reuse connections older than 30 min
    pool_size=5,
    max_overflow=10,
    pool_timeout=30,         # Wait max 30s for a connection from pool
    connect_args={
        "connect_timeout": 10,  # TCP connect timeout
    },
)
```

`pool_pre_ping=True` is the critical setting. Before every use, SQLAlchemy issues a lightweight query (`SELECT 1`) to verify the connection is alive. Dead connections are discarded and replaced.

For other languages:
- **Java (HikariCP)**: `connectionTestQuery: "SELECT 1"` or `validationTimeout`
- **Go (database/sql)**: `db.SetConnMaxLifetime(30 * time.Minute)`
- **Node.js (knex)**: `pool.afterCreate` with a verification query

### 2. Implement Retry Logic

```python
import time
from sqlalchemy.exc import OperationalError

def execute_with_retry(engine, query, max_retries=3):
    for attempt in range(max_retries):
        try:
            with engine.connect() as conn:
                return conn.execute(query)
        except OperationalError as e:
            if attempt == max_retries - 1:
                raise
            wait_time = 2 ** attempt  # Exponential backoff: 1s, 2s, 4s
            print(f"Database error, retrying in {wait_time}s: {e}")
            time.sleep(wait_time)
```

### 3. Use HA for Reduced Downtime

```bash
gcloud sql instances patch my-instance \
  --availability-type=REGIONAL  # Enables HA
```

HA doesn't eliminate downtime during maintenance, but reduces it from minutes to ~30-120 seconds.

### 4. Use the Cloud SQL Proxy v2

```bash
# Ensure you're on v2
cloud-sql-proxy --version
# cloud-sql-proxy v2.x.x

# v2 handles reconnection automatically
cloud-sql-proxy my-project:us-central1:my-instance
```

### 5. Set a Maintenance Window During Low Traffic

```bash
gcloud sql instances patch my-instance \
  --maintenance-window-day=SUN \
  --maintenance-window-hour=4
```

And set the maintenance order preference:

```bash
gcloud sql instances patch my-instance \
  --maintenance-release-channel=week5
```

`week5` means your instance gets updates 5 weeks after the canary release, giving you more time to prepare.

### 6. Monitor and Alert

Set up alerts on:
- `database/up` metric (0 = instance down)
- `database/network/connections` (sudden drop = connections killed)
- Cloud SQL maintenance notifications

## The Deeper Lesson

Database maintenance is inevitable. Cloud SQL abstracts away the infrastructure management but can't abstract away the application's responsibility to handle connection interruptions gracefully.

The principle: **any connection to a database can be terminated at any time, for any reason.** Maintenance windows are scheduled, but connection drops can also happen due to network issues, failover events, or resource limits. Applications that assume database connections are permanent will fail.

The defensive practice: every database connection should be:
1. **Pooled** (don't create connections per request)
2. **Validated before use** (`pool_pre_ping` or equivalent)
3. **Recycled periodically** (`pool_recycle`)
4. **Retried on transient failure** (with exponential backoff)

These four properties make your application resilient not just to maintenance events but to any transient database interruption. Implement them before you need them, not after the first 3 AM incident.

## Quick Reference

| Task | Command |
|------|---------|
| Set maintenance window | `gcloud sql instances patch INSTANCE --maintenance-window-day=DAY --maintenance-window-hour=HOUR` |
| Set deny period | `gcloud sql instances patch INSTANCE --deny-maintenance-period-start-date=DATE --deny-maintenance-period-end-date=DATE` |
| Check scheduled maintenance | `gcloud sql instances describe INSTANCE --format="get(scheduledMaintenance)"` |
| Enable HA | `gcloud sql instances patch INSTANCE --availability-type=REGIONAL` |
| SQLAlchemy pre-ping | `pool_pre_ping=True` |
| SQLAlchemy pool recycle | `pool_recycle=1800` (30 minutes) |
| Cloud SQL Proxy v2 | `cloud-sql-proxy PROJECT:REGION:INSTANCE` (auto-reconnects) |
| Typical maintenance downtime | 30 seconds to several minutes |
| HA failover downtime | 30-120 seconds |
| Maintenance notification lead time | At least 1 week |
