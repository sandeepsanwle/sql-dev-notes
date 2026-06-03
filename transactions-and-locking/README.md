# 🔒 Transactions & Locking

> How databases keep data correct when many operations and users happen at once.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [ACID Properties](./01-acid.md) | The four guarantees of reliable transactions |
| 2 | [Transactions (COMMIT, ROLLBACK, SAVEPOINT)](./02-transactions.md) | Grouping operations atomically |
| 3 | [Locks (Row & Table)](./03-locks.md) | How concurrency is controlled |
| 4 | [Deadlocks](./04-deadlocks.md) | Causes, detection, prevention |
| 5 | [Isolation Levels](./05-isolation-levels.md) | Read phenomena & the 4 levels |

## 🧩 The Big Picture

```mermaid
flowchart TD
    A[Multiple users<br/>read & write at once] --> B[Transactions<br/>group operations]
    B --> C[ACID<br/>guarantees correctness]
    C --> D[Isolation Levels<br/>tune consistency vs concurrency]
    D --> E[Locks / MVCC<br/>enforce isolation]
    E --> F[Deadlocks<br/>handled by detection/retry]
```

➡️ Start with [ACID](./01-acid.md).
