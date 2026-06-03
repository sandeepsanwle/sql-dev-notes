# PostgreSQL Interview Questions (with Answers)

## Architecture & MVCC

1. **What is MVCC and why does Postgres use it?**
   Multi-Version Concurrency Control keeps multiple row versions so readers see a consistent snapshot without blocking writers.

2. **Why does PostgreSQL need VACUUM?**
   MVCC leaves dead tuples; VACUUM reclaims space, updates the visibility map, and prevents transaction ID wraparound.

3. **What is transaction ID wraparound?**
   32-bit XIDs can wrap around; autovacuum "freezes" old rows to prevent data loss — neglect can force emergency shutdown.

4. **Process vs thread model?**
   Postgres forks a backend process per connection — making connection pooling (PgBouncer) important.

5. **What is the WAL?**
   Write-ahead log; records changes before data files — basis of durability, crash recovery, and replication.

6. **What is a HOT update?**
   Heap-Only Tuple update — when no indexed column changes, the new version avoids index updates, reducing bloat.

## Types & Indexing

7. **json vs jsonb?**
   `json` = raw text (preserves formatting, slower); `jsonb` = parsed binary (faster, indexable). Prefer `jsonb`.

8. **When use GIN vs B-Tree?**
   GIN for multi-value columns (arrays, JSONB, full-text); B-Tree for scalar equality/range/sort.

9. **What is BRIN good for?**
   Very large, naturally ordered tables (time-series) — tiny index storing per-block min/max.

10. **Why use CREATE INDEX CONCURRENTLY?**
    Builds an index without a long write lock (no downtime); slower and can't run in a transaction.

11. **What is a partial index?**
    An index with a `WHERE` clause covering a subset of rows — small and ideal for skewed data.

12. **How do you index `LIKE '%term%'`?**
    A `pg_trgm` trigram GIN/GiST index.

13. **What's special about Postgres SERIAL vs IDENTITY?**
    `SERIAL` is a legacy shortcut using a sequence; `GENERATED ALWAYS AS IDENTITY` is the SQL-standard, preferred form.

## SQL Features

14. **Does Postgres support transactional DDL?**
    Yes — you can `BEGIN`, run DDL, and `ROLLBACK` it (unlike MySQL).

15. **What is RETURNING?**
    Lets INSERT/UPDATE/DELETE return affected rows in one round trip.

16. **What is DISTINCT ON?**
    Returns the first row per distinct value of given columns (great for "latest per group" with ORDER BY).

17. **Repeatable Read in Postgres — what does it really give?**
    Snapshot isolation; it also prevents phantoms via MVCC snapshots (stricter than the SQL standard's minimum).

18. **What is SSI?**
    Serializable Snapshot Isolation — Postgres's optimistic Serializable implementation that may abort with serialization errors (retry).

## Operations & Tuning

19. **Key memory settings?**
    `shared_buffers` (~25% RAM), `effective_cache_size` (~50–75%), `work_mem` (per-operation), `maintenance_work_mem`.

20. **Risk of high work_mem?**
    Multiplied across many concurrent sorts/hashes, it can exhaust RAM.

21. **Physical vs logical replication?**
    Physical streams the whole WAL (identical standby); logical replicates selected tables via decoded changes (flexible, CDC, cross-version).

22. **What tool is essential for query tuning?**
    `pg_stat_statements` (+ `EXPLAIN (ANALYZE, BUFFERS)` and `auto_explain`).

23. **How does Postgres handle multi-tenancy securely?**
    Row-Level Security policies filtering rows by a session-set tenant key.

24. **What controls client connections/auth?**
    `pg_hba.conf` (host-based auth) plus roles and TLS.

25. **Name three powerful extensions.**
    `pg_stat_statements`, PostGIS, `pg_trgm` (also pgvector, pg_partman, TimescaleDB).
