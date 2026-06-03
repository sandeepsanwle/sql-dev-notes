# PostgreSQL Architecture & MVCC

## Difficulty Level

* Advanced

## 1. Basic Definition

PostgreSQL uses a **process-based** architecture (a postmaster + per-connection backend processes) and **MVCC (Multi-Version Concurrency Control)** to let readers and writers operate concurrently without blocking each other.

## 2. Simple Explanation

Each connection gets its own server process. When a row is updated, Postgres doesn't overwrite it — it writes a **new version** and keeps the old one for transactions that still need it (MVCC). This is why readers never block writers. Dead old versions are later cleaned by **VACUUM**.

## 3. Why It Is Used

Understanding MVCC explains Postgres's concurrency behavior, why VACUUM exists, table bloat, and how isolation works.

## 4. Key Points

```mermaid
flowchart TD
    PM[Postmaster] --> B1[Backend process per connection]
    PM --> BG[Background: WAL writer, checkpointer, autovacuum, bgwriter]
    B1 --> SB[Shared Buffers cache]
    SB --> WAL[(WAL / write-ahead log)]
    SB --> HEAP[(Heap data files)]
```

* **Shared buffers**: main cache (commonly ~25% of RAM).
* **WAL**: write-ahead log → durability + replication.
* **MVCC**: each row version has `xmin`/`xmax` (creating/deleting transaction IDs).
* **VACUUM/autovacuum**: reclaims dead tuples, prevents bloat & transaction ID wraparound.
* **Heap-organized** tables (no clustered index maintained).

## 5. Syntax

```sql
SHOW shared_buffers;
SELECT * FROM pg_stat_activity;        -- active processes/queries
SELECT relname, n_dead_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC;
VACUUM (ANALYZE) orders;
```

## 6. Example

```sql
-- MVCC in action: an UPDATE creates a new tuple version
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- Concurrent readers still see the OLD committed version until this commits.
COMMIT;
-- The old version becomes dead and is later cleaned by autovacuum.
```

## 7. Real World Use Case

* Tuning autovacuum on high-update tables to control bloat.
* Diagnosing long-running transactions blocking vacuum (`pg_stat_activity`).
* Sizing shared_buffers + relying on OS cache.

## 8. Interview Questions

1. **Q:** What is MVCC?
   **A:** Multi-Version Concurrency Control — keeps multiple row versions so readers see a consistent snapshot without blocking writers.
2. **Q:** Why does PostgreSQL need VACUUM?
   **A:** MVCC leaves dead tuples; VACUUM reclaims that space and prevents transaction ID wraparound.
3. **Q:** Process vs thread model — what does Postgres use?
   **A:** A process-per-connection model (postmaster forks a backend per connection), which is why connection pooling matters.
4. **Q:** What is the WAL?
   **A:** Write-ahead log recording changes before they hit data files — the basis of durability, crash recovery, and replication.
5. **Q:** What is transaction ID wraparound?
   **A:** XIDs are 32-bit and can wrap; autovacuum "freezes" old rows to prevent data loss — neglecting it can force emergency shutdowns.

## 9. Common Mistakes

* ❌ Disabling/under-tuning autovacuum on busy tables → bloat and wraparound risk.
* ❌ Thousands of direct connections without pooling (PgBouncer).
* ❌ Long idle-in-transaction sessions blocking vacuum.

## 10. Advanced Notes

* `HOT` (Heap-Only Tuple) updates avoid index churn when no indexed column changes.
* `pg_stat_statements` + `auto_explain` are the go-to tuning tools.
* Index-only scans rely on the **visibility map** (kept current by vacuum).
* Use PgBouncer (transaction pooling) to multiplex many clients over few backends.
