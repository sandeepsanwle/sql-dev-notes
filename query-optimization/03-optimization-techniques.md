# Optimization Techniques (incl. Avoiding Full Scans & Refactoring)

## Difficulty Level

* Advanced

## 1. Basic Definition

**Query optimization techniques** are concrete practices — indexing, sargable predicates, query refactoring, filtering early, and avoiding unnecessary work — that reduce a query's resource usage and latency.

## 2. Simple Explanation

These are the practical "moves" to make queries fast: give the database good indexes, write conditions it can use, fetch less data, and avoid patterns that force it to read everything.

## 3. Why It Is Used

* To turn slow queries into fast ones.
* To reduce database load and cost at scale.
* To improve application responsiveness.

## 4. Key Points — Core Techniques

| Technique | What it does |
|-----------|--------------|
| **Right index** | Cover WHERE/JOIN/ORDER BY columns |
| **Avoid `SELECT *`** | Read only needed columns (enables covering indexes) |
| **Sargable predicates** | No functions/leading wildcards on indexed columns |
| **Filter early** | Apply `WHERE` before joins/aggregation; reduce rows ASAP |
| **Avoid N+1** | Use joins/IN instead of per-row queries |
| **Limit result size** | `LIMIT` + keyset pagination |
| **Replace correlated subqueries** | Use joins or window functions |
| **Batch writes** | Multi-row inserts, chunked deletes |
| **Keep stats fresh** | `ANALYZE` so the optimizer chooses well |

### Avoiding Full Table Scans

* Ensure a **usable index** exists for the predicate.
* Rewrite **non-sargable** predicates:
  - `WHERE YEAR(d)=2026` → `WHERE d >= '2026-01-01' AND d < '2027-01-01'`
  - `WHERE LOWER(email)=?` → index on `LOWER(email)` or store normalized.
* Increase **selectivity**; avoid `OR` across different columns (consider `UNION ALL` or composite indexes).

## 5. Syntax

```sql
-- Non-sargable (scan):
SELECT * FROM orders WHERE YEAR(order_date) = 2026;
-- Sargable (index range):
SELECT * FROM orders WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01';

-- Replace correlated subquery with window function:
SELECT *, AVG(amount) OVER (PARTITION BY customer_id) AS cust_avg FROM orders;
```

## 6. Example

```sql
-- Before: SELECT *, function on column, big OFFSET, correlated subquery
-- After: targeted columns + index + keyset pagination
CREATE INDEX idx_orders_cust_date ON orders(customer_id, order_date);

SELECT order_id, amount, order_date
FROM orders
WHERE customer_id = 42 AND order_date < :last_seen_date
ORDER BY order_date DESC
LIMIT 20;
```

## 7. Real World Use Case

* Cutting an API endpoint from 3s to 30ms by adding a composite covering index and removing `SELECT *`.
* Fixing an ORM N+1 that issued 500 queries per page load.

## 8. Interview Questions

1. **Q:** What makes a predicate sargable?
   **A:** It can use an index — typically a bare indexed column compared to a constant/range, with no wrapping function.
2. **Q:** How do you avoid a full table scan?
   **A:** Provide a usable index and write sargable predicates; reduce selectivity issues.
3. **Q:** Why avoid `SELECT *`?
   **A:** Extra IO/network, breaks covering indexes, and fragile to schema changes.
4. **Q:** How do you fix N+1 queries?
   **A:** Replace per-row queries with a single JOIN or `WHERE id IN (...)` batch.
5. **Q:** When is a window function better than a correlated subquery?
   **A:** When you need per-group aggregates with row detail — windows compute in one pass instead of re-running per row.

## 9. Common Mistakes

* ❌ Wrapping indexed columns in functions.
* ❌ Over-fetching with `SELECT *`.
* ❌ Optimizing without `EXPLAIN ANALYZE` evidence.
* ❌ Adding indexes without checking they're used.

## 10. Advanced Notes

* `OR` conditions across columns often defeat single indexes; rewrite with `UNION ALL` or use multi-column/`bitmap` index combos (PostgreSQL bitmap heap scans).
* Consider **materialized views** / summary tables for expensive repeated aggregations.
* Partition pruning, parallel query, and connection pooling are higher-level levers once query-level tuning is exhausted.
* Cache hot read results in Redis/application layer when the same query repeats heavily.
