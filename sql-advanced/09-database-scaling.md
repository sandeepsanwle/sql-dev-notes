# Database Scaling

## Difficulty Level

* Advanced

## 1. Basic Definition

**Database scaling** is increasing a database's capacity to handle more data, queries, and concurrent users — through **vertical scaling** (bigger server) or **horizontal scaling** (more servers via replication/partitioning/sharding).

## 2. Simple Explanation

When your database can't keep up, you either make the single server more powerful (scale up) or add more servers and spread the work (scale out). Each approach has limits and trade-offs.

## 3. Why It Is Used

* To support **growth** in users, data, and traffic.
* To maintain **low latency** under load.
* To improve **availability**.

## 4. Key Points

| Approach | What | Pros | Cons |
|----------|------|------|------|
| **Vertical (scale up)** | Bigger CPU/RAM/disk | Simple, no app changes | Hardware ceiling, single point of failure, costly |
| **Horizontal (scale out)** | More servers | Near-limitless, resilient | Complex (sharding, consistency) |

**Scaling toolkit (apply roughly in this order):**

```mermaid
flowchart TD
    A[Optimize queries + indexes] --> B[Add caching: Redis/app]
    B --> C[Vertical scale]
    C --> D[Read replicas: scale reads]
    D --> E[Partitioning]
    E --> F[Sharding: scale writes]
```

* **Reads** scale easily (caching + replicas); **writes** are the hard part (sharding).
* Caching often gives the biggest win for the least effort.

## 5. Syntax

Architectural, not a single command. Patterns:

```text
- Connection pooling (PgBouncer, ProxySQL)
- Read/write splitting at the app or proxy layer
- Cache-aside: check Redis -> miss -> DB -> populate cache
```

## 6. Example

```text
Stage 1: 1 DB + indexes
Stage 2: + Redis cache for hot reads
Stage 3: + 2 read replicas (route SELECTs)
Stage 4: + partition the biggest table by month
Stage 5: + shard by tenant_id across 4 clusters
```

## 7. Real World Use Case

* A startup grows from a single Postgres to cache + replicas, then partitions its events table, then shards by tenant as it reaches enterprise scale.

## 8. Interview Questions

1. **Q:** Vertical vs horizontal scaling?
   **A:** Vertical = a more powerful single server (simple, limited); horizontal = more servers (scalable, complex).
2. **Q:** Why are reads easier to scale than writes?
   **A:** Reads can be served by replicas/caches; writes must maintain consistency across copies, requiring sharding/coordination.
3. **Q:** First thing to try before scaling out?
   **A:** Query optimization, indexing, and caching — often cheaper and sufficient.
4. **Q:** What is connection pooling and why does it matter?
   **A:** Reusing DB connections via a pool (PgBouncer/ProxySQL) avoids the high cost of per-request connections and protects the DB from connection storms.
5. **Q:** How does caching help scaling?
   **A:** It serves repeated reads from fast memory (Redis), drastically reducing DB load.

## 9. Common Mistakes

* ❌ Jumping to sharding before trying indexing, caching, and replicas.
* ❌ Ignoring connection limits (apps exhausting DB connections).
* ❌ Caching without an invalidation strategy (stale data bugs).

## 10. Advanced Notes

* CQRS separates a normalized write store from denormalized read stores synced via events.
* Cache invalidation is "one of the two hard problems" — choose TTLs, write-through, or event-based invalidation deliberately.
* "NewSQL" (CockroachDB, Spanner, YugabyteDB) offers horizontal write scaling with strong consistency, reducing manual sharding pain.
* Always measure: capacity planning should be driven by metrics (QPS, p99 latency, IO, cache hit ratio), not guesses.
