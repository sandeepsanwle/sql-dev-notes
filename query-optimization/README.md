# ⚡ Query Optimization

> Make slow queries fast. Read execution plans, use indexes, and refactor queries for performance.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Slow Queries & Diagnosis](./01-slow-queries.md) | Find and measure what's slow |
| 2 | [Execution Plans](./02-execution-plans.md) | Read `EXPLAIN` / `EXPLAIN ANALYZE` |
| 3 | [Optimization Techniques](./03-optimization-techniques.md) | Indexing, avoiding scans, refactoring |
| 4 | [Pagination Optimization](./04-pagination-optimization.md) | Keyset vs OFFSET |

## 🔍 The Optimization Loop

```mermaid
flowchart LR
    A[Identify slow query] --> B[EXPLAIN ANALYZE]
    B --> C{Bottleneck?}
    C -->|Full scan| D[Add/adjust index]
    C -->|Bad join order| E[Refactor / hints / stats]
    C -->|Too much data| F[Filter earlier / paginate]
    D --> G[Re-measure]
    E --> G
    F --> G
    G --> A
```

## 🏆 Top Wins (in order)

1. **Add the right index** (cover WHERE/JOIN/ORDER BY).
2. **Avoid `SELECT *`** — fetch only needed columns.
3. **Make predicates sargable** (no functions on indexed columns).
4. **Filter before joining/aggregating**.
5. **Use keyset pagination** instead of large OFFSET.
6. **Keep statistics fresh** (`ANALYZE`).

➡️ Start with [Slow Queries](./01-slow-queries.md).
