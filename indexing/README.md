# 📇 Indexing

> Indexes are the #1 lever for query performance. Master them and slow queries become fast.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Why Indexing](./01-why-indexing.md) | The problem indexes solve |
| 2 | [B-Tree Index](./02-btree-index.md) | The default, all-purpose index |
| 3 | [Hash Index](./03-hash-index.md) | Equality-only, very fast |
| 4 | [Composite Index](./04-composite-index.md) | Multi-column + leftmost prefix rule |
| 5 | [Covering Index](./05-covering-index.md) | Satisfy a query from the index alone |
| 6 | [When NOT to Use Indexes](./06-when-not-to-index.md) | The costs of indexing |

## 🧠 The Core Idea

```mermaid
graph LR
    A[Query: WHERE email = ?] --> B{Index on email?}
    B -->|Yes| C[Index seek: O log n]
    B -->|No| D[Full table scan: O n]
```

An index is like a book's index: instead of reading every page (full table scan), you jump straight to the right location.

## ⚖️ The Trade-off

| Indexes speed up | Indexes slow down / cost |
|------------------|--------------------------|
| `SELECT` with `WHERE`/`JOIN`/`ORDER BY` | `INSERT`/`UPDATE`/`DELETE` (must update indexes) |
| Lookups, range scans, sorting | Disk space |

➡️ Start with [Why Indexing](./01-why-indexing.md). See also [query-optimization](../query-optimization) and [Clustered vs Non-clustered](../sql-advanced/03-clustered-vs-nonclustered-index.md).
