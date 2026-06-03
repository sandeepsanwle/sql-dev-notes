# Slow Queries & Diagnosis

## Difficulty Level

* Advanced

## 1. Basic Definition

A **slow query** is one whose execution time exceeds acceptable thresholds. **Diagnosis** is the process of identifying which queries are slow and why, using slow query logs, monitoring, and execution plans.

## 2. Simple Explanation

Before fixing performance, you must find what's actually slow. Databases can log slow queries and track statistics so you tackle the biggest offenders instead of guessing.

## 3. Why It Is Used

* To find the **real bottlenecks** (often a few queries cause most load).
* To measure before/after so optimizations are data-driven.
* To prevent outages from runaway queries.

## 4. Key Points

* **Find slow queries** via:
  - MySQL: slow query log + `performance_schema`, `EXPLAIN`.
  - PostgreSQL: `pg_stat_statements`, `log_min_duration_statement`, `auto_explain`.
* Look at **total time = frequency × per-call time**, not just per-call.
* Common causes: missing indexes, full scans, bad join order, N+1 queries, large sorts, lock waits.
* Always **measure** with realistic data volumes.

## 5. Syntax

```sql
-- MySQL: enable slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- seconds

-- PostgreSQL: top queries by total time
SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

## 6. Example

```sql
-- A query flagged as slow; inspect its plan:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 42 ORDER BY order_date DESC;
-- If you see a Seq Scan + Sort on a large table, add an index on (customer_id, order_date).
```

## 7. Real World Use Case

* Production latency spike → check `pg_stat_statements` → find one unindexed query dominating time → add index.
* N+1 problem from an ORM → batch into a single join.

## 8. Interview Questions

1. **Q:** How do you find slow queries?
   **A:** Slow query logs, `pg_stat_statements` / `performance_schema`, APM tools, and `EXPLAIN ANALYZE`.
2. **Q:** Why prioritize by total time, not per-call time?
   **A:** A fast query called millions of times can cost more overall than a rare slow one.
3. **Q:** What's the N+1 query problem?
   **A:** Running one query per row of a result (often via ORMs) instead of a single set-based join — fix by eager-loading/joining.
4. **Q:** First step when a query is slow?
   **A:** Run `EXPLAIN ANALYZE` to see the actual plan and where time/rows are spent.
5. **Q:** Why test with realistic data volumes?
   **A:** Plans change with data size; a query fast on 100 rows may scan badly on 100M.

## 9. Common Mistakes

* ❌ Optimizing queries that aren't actually the bottleneck.
* ❌ Testing on tiny datasets and missing scan problems.
* ❌ Ignoring lock waits/contention as a latency source.

## 10. Advanced Notes

* `auto_explain` (PostgreSQL) logs plans of slow queries automatically in production.
* Watch for **plan regressions** after data growth or statistics changes; pin/monitor critical query plans.
* Latency may come from **outside** the query: connection pool exhaustion, network, lock contention, or replication lag — profile the whole path.
