# Execution Plans (EXPLAIN)

## Difficulty Level

* Advanced

## 1. Basic Definition

An **execution plan** is the step-by-step strategy the database's query optimizer chooses to execute a query — which indexes/scans to use, join algorithms, and the order of operations. `EXPLAIN` shows the estimated plan; `EXPLAIN ANALYZE` runs the query and shows actual timings/rows.

## 2. Simple Explanation

The execution plan is the database's "recipe" for running your query. Reading it tells you whether it's scanning the whole table, using an index, how it's joining tables, and where the time goes.

## 3. Why It Is Used

* To **understand why** a query is slow.
* To verify an index is actually used.
* To compare alternative query formulations.

## 4. Key Points

* `EXPLAIN` = estimated plan (no execution). `EXPLAIN ANALYZE` = actual execution + real numbers.
* **Access methods**: Seq/Full Scan (read all), Index Scan/Seek, Index-Only Scan.
* **Join algorithms**: Nested Loop, Hash Join, Merge Join.
* Watch for: unexpected **full scans**, big **row estimate vs actual** mismatches (stale stats), expensive **sorts**, and **nested loops over large sets**.
* **Cost** is the optimizer's relative estimate; **actual time/rows** (with ANALYZE) is the truth.

## 5. Syntax

```sql
-- PostgreSQL
EXPLAIN ANALYZE SELECT ...;
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;

-- MySQL
EXPLAIN SELECT ...;
EXPLAIN ANALYZE SELECT ...;   -- MySQL 8.0.18+
```

## 6. Example

```sql
EXPLAIN ANALYZE
SELECT c.name, COUNT(*)
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'paid'
GROUP BY c.name;
```

```text
Read the plan bottom-up / inside-out:
  - Seq Scan on orders  (rows=1,000,000)   <-- red flag if filtering status
  - Hash Join                              <-- join method
  - HashAggregate                          <-- the GROUP BY
Fix: index orders(status, customer_id); re-check for an Index Scan.
```

## 7. Real World Use Case

* Confirming a new index changed a Seq Scan into an Index Scan.
* Diagnosing why a join blew up (nested loop over millions of rows).

## 8. Interview Questions

1. **Q:** EXPLAIN vs EXPLAIN ANALYZE?
   **A:** `EXPLAIN` shows the estimated plan without running; `EXPLAIN ANALYZE` executes and reports actual time and row counts.
2. **Q:** Name the three join algorithms and when each is good.
   **A:** Nested loop (small/indexed), hash join (large unsorted equality joins), merge join (pre-sorted inputs).
3. **Q:** What does a big gap between estimated and actual rows indicate?
   **A:** Stale/inaccurate statistics — run `ANALYZE`; it can cause bad plan choices.
4. **Q:** What's the difference between Index Scan and Index-Only Scan?
   **A:** Index-only reads everything from the index (covered); index scan still fetches rows from the table.
5. **Q:** Is a sequential scan always bad?
   **A:** No — for low-selectivity predicates or small tables, scanning can be cheaper than random index lookups.

## 9. Common Mistakes

* ❌ Reading "cost" as milliseconds (it's a relative estimate).
* ❌ Trusting `EXPLAIN` estimates without `ANALYZE` actuals.
* ❌ Optimizing the wrong node instead of the most expensive one.

## 10. Advanced Notes

* `BUFFERS` shows cache vs disk reads — crucial for IO-bound queries.
* The optimizer is **cost-based**, relying on statistics and histograms; keep them fresh and increase statistics targets for skewed columns.
* Plan **hints** (MySQL) and settings (`enable_seqscan=off` for testing in PG) help diagnose, but fix root causes (indexes, stats, query shape) rather than forcing plans in production.
