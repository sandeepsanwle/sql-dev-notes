# Transactions Cheat Sheet

## Basic

```sql
BEGIN;                       -- or START TRANSACTION
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;                      -- or ROLLBACK;

-- Savepoints
SAVEPOINT sp1;
ROLLBACK TO SAVEPOINT sp1;
```

## ACID

| | Meaning |
|--|---------|
| Atomicity | all-or-nothing |
| Consistency | valid states only (constraints hold) |
| Isolation | concurrent txns don't interfere |
| Durability | committed survives crash |

## Isolation levels & anomalies

| Level | Dirty | Non-repeatable | Phantom |
|-------|:-----:|:--------------:|:-------:|
| Read Uncommitted | ✓ | ✓ | ✓ |
| Read Committed | ✗ | ✓ | ✓ |
| Repeatable Read | ✗ | ✗ | ✓* |
| Serializable | ✗ | ✗ | ✗ |

`✓ = can occur`, `✗ = prevented`. *InnoDB RR prevents phantoms via next-key locks; PG RR = snapshot.

- Defaults: **PostgreSQL** Read Committed, **MySQL InnoDB** Repeatable Read.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## Locking

```sql
SELECT * FROM t WHERE id=1 FOR UPDATE;        -- exclusive (pessimistic)
SELECT * FROM t WHERE id=1 FOR SHARE;         -- shared
SELECT * FROM t WHERE id=1 FOR UPDATE NOWAIT; -- fail if locked
SET lock_timeout = '3s';                      -- PG
```

```sql
-- Optimistic locking
UPDATE t SET val=?, version=version+1 WHERE id=? AND version=?;  -- 0 rows => retry
```

## Deadlocks

- Cause: locks acquired in different orders.
- Prevent: consistent lock order, short txns, indexes, retry logic.
- Inspect: `SHOW ENGINE INNODB STATUS` (MySQL); PG logs deadlocks.

## Best practices

- Keep transactions short; no network/API calls inside.
- Always handle/retry serialization & deadlock errors.
- Batch large deletes/updates in chunks.
