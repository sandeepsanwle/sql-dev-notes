# Transactions (COMMIT, ROLLBACK, SAVEPOINT)

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **transaction** is a logical unit of work containing one or more SQL statements that execute as a single atomic operation. `COMMIT` makes changes permanent, `ROLLBACK` undoes them, and `SAVEPOINT` marks an intermediate point to roll back to partially.

## 2. Simple Explanation

A transaction wraps several steps into one. You `BEGIN`, do your work, then either `COMMIT` (save everything) or `ROLLBACK` (cancel everything). Savepoints let you undo just part of the work.

## 3. Why It Is Used

* To ensure **all-or-nothing** execution of related changes.
* To **recover** cleanly from errors mid-operation.
* To group operations that must stay consistent.

## 4. Key Points

* `BEGIN`/`START TRANSACTION` opens; `COMMIT` saves; `ROLLBACK` undoes.
* `SAVEPOINT name` + `ROLLBACK TO SAVEPOINT name` for partial rollback.
* **Autocommit** is on by default in many clients — each statement is its own transaction unless you start one explicitly.
* Keep transactions **short** to minimize lock contention.

## 5. Syntax

```sql
BEGIN;
  INSERT INTO orders (...) VALUES (...);
  SAVEPOINT after_order;
  UPDATE inventory SET qty = qty - 1 WHERE product_id = 5;
  -- if inventory update is wrong:
  ROLLBACK TO SAVEPOINT after_order;
COMMIT;
```

## 6. Example

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;

-- Check business rule
-- (in app code) if balance < 0 then ROLLBACK; else:
COMMIT;
```

## 7. Real World Use Case

* Checkout flow: create order, reserve stock, charge payment — commit only if all succeed.
* Bulk data import with a savepoint per batch so one bad batch doesn't kill the whole load.

## 8. Interview Questions

1. **Q:** What does COMMIT do?
   **A:** Permanently saves all changes made in the transaction and releases its locks.
2. **Q:** ROLLBACK vs ROLLBACK TO SAVEPOINT?
   **A:** `ROLLBACK` undoes the whole transaction; `ROLLBACK TO SAVEPOINT` undoes only work after that savepoint, keeping the transaction open.
3. **Q:** What is autocommit?
   **A:** A mode where each statement is automatically committed as its own transaction unless you explicitly begin one.
4. **Q:** Why keep transactions short?
   **A:** Long transactions hold locks and (in MVCC) old row versions, hurting concurrency and bloating the DB.
5. **Q:** Are DDL statements transactional?
   **A:** In PostgreSQL yes; in MySQL most DDL auto-commits and can't be rolled back.

## 9. Common Mistakes

* ❌ Forgetting to commit (leaving locks held) or to handle errors with rollback.
* ❌ Wrapping huge batch jobs in one giant transaction.
* ❌ Doing slow external calls (API/network) inside an open transaction.

## 10. Advanced Notes

* Nested transactions are usually emulated with **savepoints** (true nesting is rare).
* **Distributed transactions** use two-phase commit (2PC) or saga patterns; 2PC adds latency and a coordinator failure risk.
* In MVCC systems, an idle-in-transaction connection blocks vacuum/cleanup — monitor and time-out such sessions.
