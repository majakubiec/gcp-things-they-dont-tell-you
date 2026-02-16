# Connection Limits, Cloud SQL Proxy, and the Unix Socket vs TCP Decision

## The Symptom

Your application has been running for months, connecting to Cloud SQL. Then it starts failing intermittently:

```
OperationalError: (2003, "Can't connect to MySQL server on '10.45.0.3' (111)")
```

Or for PostgreSQL:

```
psycopg2.OperationalError: could not connect to server: Connection refused
    Is the server running on host "10.45.0.3" and accepting connections on port 5432?
```

The database is running. Other applications can still connect. But your application's connections are being refused. You check the Cloud SQL instance metrics and see:

```
Active connections: 97 / 100 (max_connections)
```

You've hit the connection limit. Every new connection attempt is rejected. And you're not even doing anything unusual — just a moderately busy web application.

Or a different scenario: you're using the Cloud SQL Auth Proxy and it suddenly starts logging:

```
[my-project:us-central1:my-instance] Connection refused: too many connections
```

The proxy is working but the underlying database has exhausted its connection pool.

## What You Probably Tried

You tried restarting your application to drop stale connections. That helped temporarily, but the problem came back within hours. You tried increasing `max_connections` on the Cloud SQL instance, but the setting is tied to the instance's memory:

```bash
gcloud sql instances patch my-instance --database-flags=max_connections=500
```

This might work for a while, but each connection uses memory. With a small instance, setting `max_connections=500` means each connection gets less memory for query execution, leading to OOM kills or degraded performance.

## What's Actually Happening

### Default Connection Limits

Cloud SQL sets `max_connections` based on the instance's memory:

| Instance Tier | RAM | Default max_connections (MySQL) | Default max_connections (PostgreSQL) |
|---------------|-----|-------------------------------|-------------------------------------|
| db-f1-micro | 0.6 GB | 25 | 25 |
| db-g1-small | 1.7 GB | 50 | 50 |
| db-n1-standard-1 | 3.75 GB | 200 | 100 |
| db-n1-standard-4 | 15 GB | 800 | 400 |
| db-n1-standard-8 | 30 GB | 1,600 | 800 |
| db-n1-standard-16 | 60 GB | 4,000 | 1,600 |

These are defaults. You can override them, but increasing beyond the recommended value degrades performance because each connection consumes memory for buffers and execution context.

### The Connection Leak Problem

Most connection limit issues aren't caused by too many legitimate concurrent operations. They're caused by **connection leaks** — application code that opens database connections but doesn't close them:

```python
# BAD: connection leak
def get_user(user_id):
    conn = psycopg2.connect(host="10.45.0.3", database="mydb")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    return cursor.fetchone()
    # Connection never closed! It stays open until GC collects it (maybe never)
```

```python
# GOOD: explicit cleanup
def get_user(user_id):
    conn = psycopg2.connect(host="10.45.0.3", database="mydb")
    try:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
        return cursor.fetchone()
    finally:
        conn.close()
```

```python
# BEST: connection pooling
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql://user:pass@10.45.0.3/mydb",
    pool_size=5,
    max_overflow=10,
    pool_recycle=1800,  # Recycle connections after 30 minutes
)
```

### Connection Pooling: The Real Fix

Instead of each request opening a new database connection, use a connection pool:

| Approach | Max Connections to DB | Latency per Query |
|----------|----------------------|-------------------|
| New connection per request | Unbounded (hits limit quickly) | High (TCP + TLS + auth per request) |
| Application-level pool (SQLAlchemy, HikariCP) | Bounded by pool size | Low (reuse existing connection) |
| External proxy pool (PgBouncer, ProxySQL) | Bounded by pool config | Low (connection multiplexing) |

For Cloud Run and Cloud Functions, application-level connection pools are tricky because instances scale to zero and each new instance creates its own pool. A pool of 5 connections × 100 Cloud Run instances = 500 database connections.

### The Cloud SQL Auth Proxy

The Cloud SQL Auth Proxy is a sidecar that handles authentication and encryption for Cloud SQL connections. It's the recommended way to connect from GKE, Cloud Run, and Compute Engine.

```bash
# Start the proxy
cloud-sql-proxy my-project:us-central1:my-instance \
  --port=5432
```

Your application connects to `localhost:5432`, and the proxy forwards to Cloud SQL with automatic TLS and IAM authentication.

**The proxy does NOT pool connections.** It's a 1:1 pass-through. Every connection your application opens through the proxy becomes a connection to Cloud SQL. The proxy handles auth and encryption, not connection management.

### Unix Socket vs TCP

The Cloud SQL Auth Proxy supports two connection modes:

**TCP mode (default for most platforms):**

```bash
cloud-sql-proxy my-project:us-central1:my-instance --port=5432
# Application connects to: localhost:5432
```

**Unix socket mode (default on Linux, common in Cloud Run/GKE):**

```bash
cloud-sql-proxy my-project:us-central1:my-instance \
  --unix-socket=/cloudsql
# Application connects to: /cloudsql/my-project:us-central1:my-instance
```

In Cloud Run and Cloud Functions, the proxy runs as a built-in sidecar with Unix sockets at `/cloudsql/`:

```python
# Cloud Run / Cloud Functions connection
engine = create_engine(
    "postgresql://user:pass@/mydb",
    connect_args={
        "host": "/cloudsql/my-project:us-central1:my-instance"
    }
)
```

**When to use which:**

| Mode | Use When | Advantages |
|------|----------|-----------|
| Unix socket | Cloud Run, Cloud Functions, GKE (Linux) | No port conflicts, slightly faster (no TCP overhead), default on managed platforms |
| TCP | Windows, local development, when you need a network port | Works everywhere, easier debugging (can use `mysql -h localhost`) |

The common mistake: configuring TCP mode on Cloud Run when Unix sockets are expected, or vice versa. If your connection string says `host=localhost` but the proxy is in Unix socket mode, you get "connection refused."

### Cloud Run and Cloud Functions Connection Gotchas

**Cloud Run:**

The Cloud SQL proxy runs as a sidecar. Configure it in the service definition:

```bash
gcloud run deploy my-service \
  --add-cloudsql-instances=my-project:us-central1:my-instance \
  --set-env-vars="DB_HOST=/cloudsql/my-project:us-central1:my-instance"
```

Gotchas:
- Each Cloud Run instance has its own proxy and connection pool
- Cloud Run scales to many instances, each opening connections → connection limit hit
- Cloud Run instances are ephemeral — connections are created and destroyed frequently
- **Set `pool_size` low** (2-5 per instance) and rely on Cloud Run scaling for throughput

**Cloud Functions:**

Similar to Cloud Run, but even more ephemeral. Each function invocation may reuse or create a new connection. Use module-level initialization to share connections across invocations within the same instance:

```python
import sqlalchemy

# Module-level: shared across invocations in the same instance
engine = None

def get_engine():
    global engine
    if engine is None:
        engine = sqlalchemy.create_engine(
            "postgresql://user:pass@/mydb",
            connect_args={"host": "/cloudsql/my-project:us-central1:my-instance"},
            pool_size=1,
            max_overflow=2,
            pool_recycle=1800,
        )
    return engine

def my_function(request):
    with get_engine().connect() as conn:
        result = conn.execute(sqlalchemy.text("SELECT 1"))
        return str(result.fetchone())
```

### The Connection Limit Math

Calculate your connection budget:

```
Available connections = max_connections - reserved_connections (for admin, replication)

Per-instance pool size × number of application instances ≤ available connections
```

Example:
- Cloud SQL `max_connections = 100` (db-g1-small)
- Reserve 5 for admin/monitoring
- Available: 95
- Cloud Run max instances: 50
- Pool size per instance: `95 / 50 = 1.9` → use `pool_size=1, max_overflow=1`

If you need more throughput than this allows, you need a bigger Cloud SQL instance or an external connection pooler.

### External Connection Pooling

For high-connection scenarios, run PgBouncer (PostgreSQL) or ProxySQL (MySQL) as an intermediary:

```
Application (100 instances, 5 connections each = 500 connections)
    ↓
PgBouncer (multiplexes 500 app connections into 50 DB connections)
    ↓
Cloud SQL (50 actual connections)
```

GCP doesn't offer a managed connection pooler (as of this writing), so you run PgBouncer on Compute Engine, GKE, or Cloud Run.

Google has introduced **Cloud SQL Connector** libraries (Go, Python, Java) that handle auth and encryption without the proxy binary, which can be more efficient in serverless environments:

```python
from google.cloud.sql.connector import Connector

connector = Connector()

def getconn():
    return connector.connect(
        "my-project:us-central1:my-instance",
        "pg8000",
        user="my-user",
        password="my-password",
        db="mydb",
    )

engine = create_engine("postgresql+pg8000://", creator=getconn)
```

## The Fix

### Right-Size Your Connection Pool

```python
# For Cloud Run / Cloud Functions: keep pools small
engine = create_engine(
    connection_string,
    pool_size=2,         # Base connections per instance
    max_overflow=3,      # Extra connections under load
    pool_recycle=1800,   # Recycle every 30 minutes
    pool_pre_ping=True,  # Verify connection is alive before using
)
```

### Monitor Connection Count

```bash
# Check current connections
gcloud sql instances describe my-instance \
  --format="get(settings.databaseFlags)"

# In the database itself
# MySQL:
SHOW STATUS LIKE 'Threads_connected';

# PostgreSQL:
SELECT count(*) FROM pg_stat_activity;
```

Set up Cloud Monitoring alerts on the `database/network/connections` metric.

### Increase max_connections (Carefully)

```bash
gcloud sql instances patch my-instance \
  --database-flags=max_connections=200
```

This requires a restart. And more connections mean more memory per connection — don't raise it beyond what your instance's RAM can support.

## The Deeper Lesson

Database connections are a finite resource that's easy to exhaust in cloud-native architectures. On-premises, you might have 5 application servers with 20 connections each — 100 total, well within limits. In the cloud, autoscaling can spin up 200 serverless instances, each opening connections independently.

The principle: **connection pooling is not optional in cloud architectures.** Every application that connects to Cloud SQL should use a connection pool with explicit limits. And the total pool size across all instances must be less than `max_connections`.

The architectural takeaway: the move to serverless (Cloud Run, Cloud Functions) pushes connection management from a solved problem (fixed number of app servers) to an active challenge (dynamic number of instances). Plan your connection budget as carefully as your compute budget.

## Quick Reference

| Task | Command |
|------|---------|
| Check max_connections | `gcloud sql instances describe INSTANCE --format="get(settings.databaseFlags)"` |
| Set max_connections | `gcloud sql instances patch INSTANCE --database-flags=max_connections=N` (restarts instance) |
| Start Cloud SQL Proxy (TCP) | `cloud-sql-proxy PROJECT:REGION:INSTANCE --port=PORT` |
| Start Cloud SQL Proxy (Unix) | `cloud-sql-proxy PROJECT:REGION:INSTANCE --unix-socket=/cloudsql` |
| Cloud Run with Cloud SQL | `gcloud run deploy --add-cloudsql-instances=CONNECTION_NAME` |
| Check active connections (MySQL) | `SHOW STATUS LIKE 'Threads_connected';` |
| Check active connections (PG) | `SELECT count(*) FROM pg_stat_activity;` |
| Connection metric | `database/network/connections` in Cloud Monitoring |
| Pool sizing formula | `pool_size × max_instances ≤ max_connections - reserved` |
| Recommended pool_size (Cloud Run) | 2-5 per instance |
| Recommended pool_recycle | 1,800 seconds (30 minutes) |
