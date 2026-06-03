# 🔴 Advanced SQL & Database Architecture

> Scaling, reliability, and security — the topics that separate senior engineers from the rest.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Query Optimization & Execution Plans](../query-optimization) | (see dedicated section) |
| 2 | [Indexing](../indexing) | (see dedicated section) |
| 3 | [Clustered vs Non-clustered Index](./03-clustered-vs-nonclustered-index.md) | Physical row order vs pointers |
| 4 | [Transactions, ACID, Locking, Deadlocks, Isolation](../transactions-and-locking) | (see dedicated section) |
| 5 | [Partitioning](./05-partitioning.md) | Splitting one table into pieces |
| 6 | [Sharding](./06-sharding.md) | Splitting data across servers |
| 7 | [Replication](./07-replication.md) | Copying data for HA & read scaling |
| 8 | [Materialized Views](./08-materialized-views.md) | Cached query results |
| 9 | [Database Scaling](./09-database-scaling.md) | Vertical vs horizontal, read/write scaling |
| 10 | [Database Security](./10-database-security.md) | AuthZ, encryption, SQL injection |
| 11 | [Backup & Recovery](./11-backup-and-recovery.md) | Protecting against data loss |

## 🏛️ Scaling Decision Map

```mermaid
flowchart TD
    A[App is slow / hitting limits] --> B{Read or write bound?}
    B -->|Reads| C[Add caching + read replicas]
    B -->|Writes| D{Single server maxed?}
    D -->|No| E[Vertical scale + tuning + indexing]
    D -->|Yes| F[Partition then Shard]
    C --> G[Materialized views / denormalization]
```

➡️ Explore [Partitioning](./05-partitioning.md), [Sharding](./06-sharding.md), and [Replication](./07-replication.md) for scaling.
