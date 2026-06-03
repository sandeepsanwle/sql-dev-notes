# PostgreSQL Partitioning, Replication, Performance Tuning & Security

## Difficulty Level

* Advanced

## 1. Basic Definition

This covers PostgreSQL's production-grade operations: **declarative partitioning**, **streaming/logical replication**, **performance tuning** (config + queries), and **security** (roles, RLS, encryption).

## 2. Simple Explanation

The toolkit for running Postgres at scale safely: split big tables (partitioning), keep synced copies (replication), make it fast (tuning), and lock it down (security).

## 3. Why It Is Used

* Partitioning → manageability + pruning.
* Replication → HA + read scaling.
* Tuning → latency/throughput.
* Security → protect data and meet compliance.

## 4. Key Points

### Partitioning
* **Declarative** `PARTITION BY RANGE/LIST/HASH` (PG10+); pruning skips irrelevant partitions.

### Replication
* **Physical streaming** (WAL-based) for hot standbys + read replicas.
* **Logical replication** (publications/subscriptions) for selective tables, upgrades, CDC.
* Sync vs async; `synchronous_commit` controls durability.

### Performance Tuning
* `shared_buffers` (~25% RAM), `effective_cache_size` (~50–75% RAM), `work_mem` (per-sort), `maintenance_work_mem`.
* `pg_stat_statements`, `EXPLAIN (ANALYZE, BUFFERS)`, keep `ANALYZE` stats fresh, autovacuum tuned.

### Security
* Roles + `GRANT`; **Row-Level Security** for multi-tenancy; TLS; `pgcrypto`; `pg_hba.conf` controls connections.

## 5. Syntax

```sql
-- Range partition
CREATE TABLE events (id BIGINT, ts TIMESTAMPTZ) PARTITION BY RANGE (ts);
CREATE TABLE events_2026_06 PARTITION OF events
    FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- Logical replication
CREATE PUBLICATION p FOR TABLE orders;
-- on replica: CREATE SUBSCRIPTION s CONNECTION '...' PUBLICATION p;

-- Row-level security (multi-tenant)
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_iso ON orders
    USING (tenant_id = current_setting('app.tenant')::int);
```

## 6. Example

```sql
-- Inspect top queries and a plan with buffer stats
SELECT query, calls, mean_exec_time FROM pg_stat_statements
ORDER BY mean_exec_time DESC LIMIT 5;

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM events WHERE ts >= now() - interval '1 day';
```

## 7. Real World Use Case

* Time-partitioned events with `pg_partman` + read replicas serving analytics.
* Multi-tenant SaaS isolated via RLS.
* Tuning `work_mem` to stop large sorts spilling to disk.

## 8. Interview Questions

1. **Q:** Physical vs logical replication?
   **A:** Physical streams the entire WAL (byte-identical standby); logical replicates selected tables via decoded changes (flexible, cross-version, CDC).
2. **Q:** Key memory settings to tune?
   **A:** `shared_buffers`, `effective_cache_size`, `work_mem`, `maintenance_work_mem`.
3. **Q:** What is `work_mem` and its risk?
   **A:** Memory per sort/hash operation; too high × many concurrent ops can exhaust RAM.
4. **Q:** How does Postgres do multi-tenancy securely?
   **A:** Row-Level Security policies filtering rows by a tenant key set per session.
5. **Q:** What controls who can connect?
   **A:** `pg_hba.conf` (host-based authentication) plus roles and TLS.

## 9. Common Mistakes

- ❌ Setting `work_mem` globally high and OOMing under concurrency.
- ❌ Treating a replica as a backup.
- ❌ Forgetting partition pruning needs the partition key in the `WHERE` clause.
- ❌ Leaving default `pg_hba.conf`/exposing the port publicly.

## 10. Advanced Notes

* `synchronous_commit = off` boosts throughput at the cost of losing the last few transactions on crash (often acceptable).
* Connection pooling via PgBouncer is essential due to the process-per-connection model.
* Tools: Patroni (HA/failover), pgBackRest (backup/PITR), pg_partman (partitions), pgBadger (log analysis).
* `EXPLAIN (ANALYZE, BUFFERS)` reveals cache hit ratios — central to IO tuning.
