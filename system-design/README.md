# 🏛️ Database System Design

> The architecture-level thinking that powers scalable, reliable systems — and senior/staff interviews.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [SQL vs NoSQL](./01-sql-vs-nosql.md) | Choosing the right database |
| 2 | [CAP Theorem & Consistency](./02-cap-theorem.md) | Consistency, Availability, Partition tolerance |
| 3 | [Caching Strategies](./03-caching-strategies.md) | Speed up reads, reduce load |
| 4 | [Scaling & Replication Patterns](./04-scaling-patterns.md) | Read/write scaling end-to-end |

> For Q&A, see [interview-preparation/system-design-database.md](../interview-preparation/system-design-database.md).

## 🧠 The Mental Model

```mermaid
flowchart TD
    R[Requirements: scale, consistency, latency] --> C{Choose data store}
    C --> SQL[SQL: relational, transactional]
    C --> NoSQL[NoSQL: flexible, scalable]
    SQL --> Scale[Scale: cache → replicas → partition → shard]
    NoSQL --> Scale
    Scale --> Reliability[Replication, backups, HA, failover]
```

## 🎯 Interview Framework

1. **Clarify**: read/write ratio, scale (QPS, data size), consistency needs, latency targets.
2. **Choose** the store(s) with justification.
3. **Design** schema + access patterns.
4. **Scale** only as needed (start simple).
5. **Address reliability**: replication, backups, failover, monitoring.

➡️ Start with [SQL vs NoSQL](./01-sql-vs-nosql.md).
