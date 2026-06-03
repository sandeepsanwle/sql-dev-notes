# HAVING

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

`HAVING` filters **groups** produced by `GROUP BY`, based on aggregate conditions. It is like `WHERE`, but applied **after** aggregation.

## 2. Simple Explanation

`WHERE` filters individual rows; `HAVING` filters the *summary buckets*. "Only show countries whose total revenue exceeds 10,000" → that's a `HAVING` on `SUM(amount)`.

## 3. Why It Is Used

* To keep only groups meeting an aggregate threshold (e.g., `COUNT(*) > 1`).
* To find duplicates, high-value segments, or outliers.

## 4. Key Points

* `HAVING` can use aggregate functions; `WHERE` cannot.
* Runs **after** `GROUP BY` and aggregation, **before** `ORDER BY`.
* You can use `HAVING` without `GROUP BY` (treats the whole result as one group).
* Use `WHERE` for row-level filters (faster) and `HAVING` only for aggregate filters.

## 5. Syntax

```sql
SELECT col, AGG(x)
FROM table
GROUP BY col
HAVING aggregate_condition;
```

## 6. Example

```sql
-- Customers who placed more than 5 orders totaling over 1000
SELECT customer_id, COUNT(*) AS orders, SUM(amount) AS total
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5 AND SUM(amount) > 1000;
```

## 7. Real World Use Case

* Find repeat customers (`HAVING COUNT(*) >= 3`).
* Detect duplicate records (`HAVING COUNT(*) > 1`).
* Identify high-volume sellers, busy days, etc.

## 8. Interview Questions

1. **Q:** WHERE vs HAVING?
   **A:** `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation and can reference aggregates.
2. **Q:** Can HAVING be used without GROUP BY?
   **A:** Yes — the entire table is treated as a single group.
3. **Q:** Which is more efficient for row-level filters?
   **A:** `WHERE`, because it reduces rows before the expensive grouping step.
4. **Q:** Can you reference a SELECT alias in HAVING?
   **A:** Database-dependent; MySQL/PostgreSQL often allow aggregate aliases, but repeating the aggregate is safest/portable.
5. **Q:** Can HAVING use non-aggregated columns?
   **A:** Only if they are in the `GROUP BY`.

## 9. Common Mistakes

* ❌ Using `HAVING` for plain row filters that belong in `WHERE` (hurts performance).
* ❌ Expecting `WHERE COUNT(*) > 1` to work (it won't — use `HAVING`).
* ❌ Forgetting `GROUP BY` when intending per-group filtering.

## 10. Advanced Notes

* Push as much filtering as possible into `WHERE` so fewer rows reach aggregation.
* With `GROUPING SETS`/`ROLLUP`, `HAVING` can filter specific aggregation levels using the `GROUPING()` function.
* The optimizer cannot use an index to satisfy a `HAVING` aggregate filter the way it can for `WHERE` equality — aggregates require scanning the group.
