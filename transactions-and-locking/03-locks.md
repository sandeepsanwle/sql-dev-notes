# Locks (Row & Table)

## Difficulty Level

* Advanced

## 1. Basic Definition

A **lock** is a mechanism that controls concurrent access to data, preventing conflicting operations from corrupting it. Locks vary by **granularity** (row, page, table) and **mode** (shared/read vs exclusive/write).

## 2. Simple Explanation

When one transaction is changing a row, the database may "lock" it so others must wait, preventing two people from overwriting each other. Locks can be on a single row (fine-grained, high concurrency) or a whole table (coarse, low concurrency).

## 3. Why It Is Used

* To enforce **isolation** between concurrent transactions.
* To prevent **lost updates** and corruption.
* To coordinate readers and writers.

## 4. Key Points

| Lock granularity | Effect |
|------------------|--------|
| **Row lock** | Locks individual rows — high concurrency (InnoDB default) |
| **Page lock** | Locks a data page (group of rows) |
| **Table lock** | Locks the whole table — low concurrency |

| Lock mode | Meaning |
|-----------|---------|
| **Shared (S)** | Multiple readers allowed; blocks writers |
| **Exclusive (X)** | One writer; blocks everyone else |

* **Pessimistic** locking: lock up front (`SELECT ... FOR UPDATE`).
* **Optimistic** locking: don't lock; detect conflicts at commit (version/timestamp column).
* **MVCC** (PostgreSQL/InnoDB) lets readers see a snapshot **without blocking** writers.

## 5. Syntax

```sql
-- Pessimistic: lock selected rows for update
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;   -- exclusive row lock
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;

-- Shared lock
SELECT * FROM accounts WHERE id = 1 FOR SHARE;     -- PG / LOCK IN SHARE MODE (MySQL)
```

## 6. Example

```sql
-- Optimistic locking with a version column
UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = 5 AND version = 12;     -- 0 rows updated => someone else changed it; retry
```

## 7. Real World Use Case

* Inventory decrement under high concurrency (`FOR UPDATE` to avoid overselling).
* Optimistic locking in web apps to detect concurrent edits ("record changed since you loaded it").

## 8. Interview Questions

1. **Q:** Row lock vs table lock?
   **A:** Row locks allow high concurrency (only conflicting rows wait); table locks block all access but have less overhead.
2. **Q:** Shared vs exclusive lock?
   **A:** Shared (read) locks coexist; exclusive (write) locks block everything else on that resource.
3. **Q:** Optimistic vs pessimistic locking?
   **A:** Pessimistic locks rows preemptively; optimistic assumes no conflict and checks a version at write time, retrying on conflict.
4. **Q:** How does MVCC reduce locking?
   **A:** Readers see a consistent snapshot of committed data, so they don't block (or get blocked by) writers.
5. **Q:** What does SELECT ... FOR UPDATE do?
   **A:** Acquires exclusive locks on the selected rows so they can't be modified by others until you commit.

## 9. Common Mistakes

* ❌ Holding locks during slow operations (network calls) inside a transaction.
* ❌ Lock escalation surprises (many row locks promoted to a table lock).
* ❌ Forgetting that `FOR UPDATE` without an index may lock far more rows than intended.

## 10. Advanced Notes

* InnoDB uses **next-key locks** (record + gap) under REPEATABLE READ to prevent phantoms — these can lock ranges, surprising developers.
* Lock waits show up in `pg_locks` / `SHOW ENGINE INNODB STATUS`; set `lock_timeout` to fail fast instead of hanging.
* Advisory locks (`pg_advisory_lock`, `GET_LOCK`) provide app-level mutexes for distributed coordination.
