# Database System Design Interview (with Answers)

> See also the [system-design](../system-design) section for deeper notes.

## Core Concepts

1. **SQL vs NoSQL — how do you choose?**
   SQL for structured, relational data needing strong consistency/transactions; NoSQL for flexible schemas, massive scale, or specialized models. Decide by data shape, consistency needs, query patterns, and scale.

2. **Explain the CAP theorem.**
   In a network partition, a distributed system must choose between Consistency and Availability (Partition tolerance is mandatory). CP vs AP systems.

3. **ACID vs BASE?**
   ACID = strong consistency (relational); BASE = Basically Available, Soft state, Eventual consistency (many NoSQL).

4. **How do you scale reads?**
   Caching (Redis), read replicas, materialized views, denormalization.

5. **How do you scale writes?**
   Vertical scaling, then partitioning, then sharding (horizontal). Writes are the hard part.

## Scaling Patterns

6. **Walk through scaling a database from startup to large scale.**
   Indexes/query tuning → caching → vertical scale → read replicas → partitioning → sharding (and/or NewSQL).

7. **What is a read replica and a caveat?**
   A copy serving reads to offload the primary; caveat: replication lag → stale reads.

8. **How do you handle "read your own writes" with replicas?**
   Route the user's reads to the primary briefly, sticky sessions, or wait for replica catch-up (track LSN/oplog position).

9. **Caching strategies?**
   Cache-aside (lazy), read-through, write-through, write-behind; plus TTL/eventual invalidation. Hardest part is invalidation.

10. **Partitioning vs sharding?**
    Partitioning splits a table within one server; sharding distributes data across servers.

11. **How do you pick a shard key?**
    High cardinality, even load distribution, query alignment; avoid monotonic keys (hotspots).

12. **Why are cross-shard joins/transactions hard?**
    Data spans servers; requires scatter-gather or 2PC — slow and complex. Use sagas/eventual consistency instead.

## Reliability

13. **Replication vs backup?**
    Replication = live redundancy (mistakes replicate); backups = point-in-time recovery from logical errors/corruption.

14. **What are RPO and RTO?**
    RPO = max acceptable data loss; RTO = max acceptable downtime.

15. **How do you achieve high availability?**
    Replica sets/clusters with automatic failover, multi-AZ, health checks, and fencing to avoid split-brain.

16. **What is consistent hashing and why does it matter?**
    A hashing scheme minimizing key remapping when nodes are added/removed — key for resharding/caching clusters.

## Worked Example: "Design the database for a URL shortener"

- **Entities:** `urls(short_code PK, long_url, created_at, user_id, click_count)`.
- **Reads ≫ writes:** cache `short_code → long_url` in Redis; DB as source of truth.
- **Key generation:** base62 of an auto-increment id, or hash with collision check.
- **Scale:** reads via cache + replicas; if writes huge, shard by `short_code` (hashed).
- **Analytics:** append click events to a separate store / time-series; aggregate offline.
- **Consistency:** redirect can tolerate slight staleness → AP-leaning, eventual consistency fine.

## Worked Example: "Design a newsfeed database"

- **Fan-out on write** (precompute each user's feed) vs **fan-out on read** (assemble at query time).
- Hybrid: precompute for most users, compute on read for celebrities (avoid write storms).
- Store posts normalized; feed entries denormalized for fast reads; cache hot feeds.

## What Interviewers Reward

- Clarifying requirements (read/write ratio, scale, consistency) before designing. ✅
- Justifying trade-offs (CAP, normalization, sharding) with reasoning. ✅
- Starting simple and scaling only when needed. ✅
- Knowing replication ≠ backup. ✅
