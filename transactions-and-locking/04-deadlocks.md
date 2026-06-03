# Deadlocks

## Difficulty Level

* Advanced

## 1. Basic Definition

A **deadlock** occurs when two or more transactions each hold a lock the other needs, creating a cycle where none can proceed. The database detects this and aborts one transaction (the "victim") to break the cycle.

## 2. Simple Explanation

Transaction A locks row 1 and wants row 2; transaction B locks row 2 and wants row 1. Each waits for the other forever. The database notices the standoff and kills one so the other can continue.

## 3. Why It Is Used

This is a *problem to manage*, not a feature. Understanding deadlocks helps you **prevent** them and **handle** the inevitable ones gracefully.

## 4. Key Points

* Caused by transactions acquiring locks in **different orders**.
* Databases run **deadlock detection** and roll back a victim (you get a deadlock error).
* **Prevention:**
  - Acquire locks in a **consistent order** across the app.
  - Keep transactions **short**.
  - Use proper **indexes** (reduces rows/gaps locked).
  - Use lower isolation where safe; use `lock_timeout`/`NOWAIT`.
  - **Retry** the victim transaction in application code.

## 5. Syntax

```sql
-- Fail fast instead of waiting indefinitely
SELECT * FROM accounts WHERE id = 1 FOR UPDATE NOWAIT;     -- error if locked
-- or
SET lock_timeout = '3s';                                   -- PostgreSQL
```

## 6. Example

```text
T1: BEGIN; UPDATE accounts SET ... WHERE id = 1;   -- locks row 1
T2: BEGIN; UPDATE accounts SET ... WHERE id = 2;   -- locks row 2
T1: UPDATE accounts SET ... WHERE id = 2;          -- waits for T2
T2: UPDATE accounts SET ... WHERE id = 1;          -- waits for T1  => DEADLOCK
-- DB aborts one; application catches the error and retries.
```

**Fix:** always update accounts in ascending `id` order so both transactions queue instead of cycling.

## 7. Real World Use Case

* Banking transfers between two accounts (classic deadlock source) — order locks by account id.
* Batch jobs updating overlapping rows — serialize or order consistently.

## 8. Interview Questions

1. **Q:** What is a deadlock?
   **A:** A cycle where transactions each hold a lock the other needs, so none can proceed.
2. **Q:** How do databases resolve deadlocks?
   **A:** A detector finds the cycle and aborts one transaction (the victim), which the app should retry.
3. **Q:** How do you prevent deadlocks?
   **A:** Consistent lock ordering, short transactions, proper indexing, lower isolation when safe, and retry logic.
4. **Q:** Deadlock vs livelock vs lock wait?
   **A:** Deadlock = permanent cyclic wait (resolved by abort); livelock = transactions keep retrying without progress; lock wait = simply waiting for a held lock (no cycle).
5. **Q:** Why does consistent lock ordering help?
   **A:** If everyone locks resources in the same order, no cycle can form.

## 9. Common Mistakes

* ❌ Not handling/retrying deadlock errors in application code.
* ❌ Acquiring locks in inconsistent orders across code paths.
* ❌ Long transactions touching many rows, widening the deadlock window.

## 10. Advanced Notes

* InnoDB **next-key/gap locks** under REPEATABLE READ can cause deadlocks even on inserts; analyze with `SHOW ENGINE INNODB STATUS` (LATEST DETECTED DEADLOCK).
* PostgreSQL logs deadlocks with the conflicting statements; tune `deadlock_timeout`.
* Idempotent, retry-safe transactions (with exponential backoff) are the pragmatic production answer — deadlocks can't be fully eliminated under high concurrency.
