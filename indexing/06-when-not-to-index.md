# When NOT to Use Indexes

## Difficulty Level

* Advanced

## 1. Basic Definition

While indexes accelerate reads, they impose costs on writes, storage, and maintenance. Knowing **when not to index** is as important as knowing when to — indexes that aren't used are pure overhead.

## 2. Simple Explanation

Every index must be updated on every insert/update/delete and takes disk space. If an index is rarely used or the table is tiny or write-heavy, it can hurt more than it helps.

## 3. Why It Is Used

This topic helps you **avoid over-indexing**, which silently degrades write performance and wastes storage.

## 4. Key Points — Avoid/Reconsider Indexes When:

* The table is **very small** (a full scan is already fast).
* The column has **low selectivity** (e.g., boolean, status with 2 values).
* The table is **write-heavy** and the index is rarely used for reads.
* The query uses **non-sargable** predicates (functions on the column, leading wildcards) that can't use the index anyway.
* The index is **redundant** (its prefix is covered by another composite index).

## 5. Syntax

```sql
-- Find unused indexes (PostgreSQL)
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;

-- Drop the dead weight
DROP INDEX idx_unused;
```

## 6. Example

```sql
-- Low selectivity: indexing is_active (only TRUE/FALSE) rarely helps
-- because each value matches ~half the table -> scan is chosen anyway.
CREATE INDEX idx_users_active ON users(is_active);  -- often useless

-- Non-sargable: this can't use an index on email regardless
SELECT * FROM users WHERE LOWER(email) = 'a@b.com';
-- Fix: index the expression instead -> CREATE INDEX ... ON users(LOWER(email));
```

## 7. Real World Use Case

* Periodic audits to drop unused indexes on write-heavy OLTP tables.
* Choosing **not** to index a boolean flag, instead using a partial index for the rare value.

## 8. Interview Questions

1. **Q:** Why can too many indexes hurt?
   **A:** Every write must maintain all indexes, increasing latency, locking, and storage.
2. **Q:** Why might indexing a boolean be pointless?
   **A:** Low selectivity — the optimizer prefers a scan when an index matches a large fraction of rows.
3. **Q:** What is a non-sargable query?
   **A:** One where a predicate (function on column, leading wildcard) prevents index usage.
4. **Q:** How do you find unused indexes?
   **A:** Query usage stats (`pg_stat_user_indexes`, `sys.dm_db_index_usage_stats`) for zero scans.
5. **Q:** Alternative to indexing a rarely-true flag?
   **A:** A **partial index** (`WHERE flag = TRUE`) — small and only covers the useful subset.

## 9. Common Mistakes

* ❌ Indexing every column proactively.
* ❌ Leaving duplicate/overlapping indexes after schema evolution.
* ❌ Indexing low-selectivity columns and expecting speedups.

## 10. Advanced Notes

* **Partial indexes** are the right tool for skewed data (e.g., index only `status = 'pending'`).
* Write-heavy systems may use **LSM-tree** storage (RocksDB, Cassandra) to amortize index write costs differently than B-Trees.
* Monitor index bloat and rebuild/reindex periodically; unused indexes still consume buffer cache and slow backups.
