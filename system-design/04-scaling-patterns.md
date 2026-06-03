# Scaling & Replication Patterns

## Difficulty Level

* Advanced

## 1. Basic Definition

**Scaling patterns** are proven architectures for increasing a database's capacity and reliability: read replicas, partitioning, sharding, replication topologies, and multi-tier caching — applied progressively as load grows.

## 2. Simple Explanation

You rarely jump straight to sharding. You climb a ladder: tune queries, add caching, scale up, add read replicas, partition big tables, and only then shard. Each step buys capacity with increasing complexity.

## 3. Why It Is Used

To grow a system reliably and cost-effectively without prematurely adopting complex architectures.

## 4. Key Points — The Scaling Ladder

```mermaid
flowchart TD
    A[1. Query + index optimization] --> B[2. Caching: Redis/CDN]
    B --> C[3. Vertical scaling]
    C --> D[4. Read replicas + read/write split]
    D --> E[5. Partitioning]
    E --> F[6. Sharding / NewSQL]
    F --> G[7. CQRS / specialized stores]
```

* **Reads** scale with caching + replicas; **writes** scale with sharding.
* **Replication topologies:** primary-replica, multi-primary, cascading, delayed.
* **Connection pooling** (PgBouncer/ProxySQL) is essential at scale.
* Measure with metrics (QPS, p99 latency, cache hit ratio, replication lag).

## 5. Syntax

Architectural. Read/write split (conceptual):

```text
route(query):
  if query.is_write: -> primary
  else:              -> replica (load-balanced), or primary if read-your-writes needed
```

## 6. Example

```text
Growth story:
  10 QPS:     single DB + good indexes
  1k QPS:     + Redis cache (90% read hit)
  10k QPS:    + 3 read replicas, reads load-balanced
  100k QPS:   + partition events table by month
  1M QPS:     + shard by tenant_id across clusters; CQRS read models
```

## 7. Real World Use Case

* SaaS app sharded by tenant.
* Analytics offloaded to replicas / a warehouse.
* Global apps using geo-distributed replicas for low-latency reads.

## 8. Interview Questions

1. **Q:** In what order would you scale a database?
   **A:** Optimize queries/indexes → cache → vertical scale → read replicas → partition → shard/NewSQL.
2. **Q:** Why scale reads before writes?
   **A:** Reads are easily replicated/cached; writes need consistency across copies, which requires complex sharding.
3. **Q:** What are replication topologies?
   **A:** Primary-replica (single writer), multi-primary (multiple writers + conflict resolution), cascading, and delayed replicas.
4. **Q:** Why is connection pooling important?
   **A:** It reuses connections, avoiding the overhead/limits of per-request connections (critical for process-per-connection DBs like Postgres).
5. **Q:** What is CQRS?
   **A:** Command Query Responsibility Segregation — separate optimized write and read models, synced via events.

## 9. Common Mistakes

* ❌ Sharding before exhausting cheaper options.
* ❌ Treating replicas as backups.
* ❌ Sending writes to replicas; ignoring replication lag for read-your-writes.
* ❌ No connection pooling → connection storms.

## 10. Advanced Notes

* Multi-primary needs conflict resolution (LWW, CRDTs) — avoid unless truly required.
* Delayed replicas guard against fat-finger deletes (intentional lag window for recovery).
* NewSQL (CockroachDB/Spanner/Yugabyte) offers horizontal write scaling with strong consistency, reducing manual sharding pain.
* Capacity planning is data-driven: load test and watch p99 latency, IO, lock waits, and cache hit ratios.
