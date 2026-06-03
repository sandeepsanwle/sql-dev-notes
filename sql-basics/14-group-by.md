# GROUP BY

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

`GROUP BY` groups rows that share the same values in specified columns into summary rows, typically used with **aggregate functions** (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) to produce one result row per group.

## 2. Simple Explanation

`GROUP BY` collapses many rows into buckets. "How many orders per country?" groups all rows by `country`, then counts each bucket. You go from raw rows to a summary.

## 3. Why It Is Used

* To compute **per-category** statistics (sales per region, users per plan).
* To build reports and dashboards.
* To deduplicate/summarize large datasets.

## 4. Key Points

* Every column in `SELECT` must be either **in the GROUP BY** or **inside an aggregate** (standard SQL rule).
* Runs **after** `WHERE`, **before** `HAVING`.
* `GROUP BY` multiple columns creates groups for each unique combination.
* MySQL historically allowed non-aggregated columns (now controlled by `ONLY_FULL_GROUP_BY`); standard SQL/PostgreSQL forbid it.

## 5. Syntax

```sql
SELECT col1, AGG(col2)
FROM table
[WHERE row_filter]
GROUP BY col1
[HAVING group_filter];
```

## 6. Example

```sql
SELECT country, COUNT(*) AS order_count, SUM(amount) AS revenue
FROM orders
WHERE status = 'paid'
GROUP BY country
HAVING SUM(amount) > 10000
ORDER BY revenue DESC;
```

## 7. Real World Use Case

* Revenue per region, signups per day, average order value per customer tier.
* Detecting duplicates: `GROUP BY email HAVING COUNT(*) > 1`.

## 8. Interview Questions

1. **Q:** What's the rule for columns in SELECT with GROUP BY?
   **A:** They must appear in `GROUP BY` or be wrapped in an aggregate function.
2. **Q:** Difference between WHERE and HAVING?
   **A:** `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.
3. **Q:** Can you GROUP BY multiple columns?
   **A:** Yes — groups are formed per unique combination of those columns.
4. **Q:** How to find duplicate emails?
   **A:** `SELECT email FROM users GROUP BY email HAVING COUNT(*) > 1`.
5. **Q:** Does GROUP BY sort the output?
   **A:** Not guaranteed in standard SQL — use `ORDER BY` for ordering (older MySQL implicitly sorted, but don't rely on it).

## 9. Common Mistakes

* ❌ Selecting non-aggregated, non-grouped columns (ambiguous; errors in strict mode).
* ❌ Filtering aggregates in `WHERE` instead of `HAVING`.
* ❌ Forgetting that `COUNT(column)` ignores NULLs while `COUNT(*)` counts all rows.

## 10. Advanced Notes

* `GROUPING SETS`, `ROLLUP`, and `CUBE` produce multiple aggregation levels (subtotals/grand totals) in one query.
* `GROUP BY` can use an index to avoid sorting/hashing if the index matches the grouping columns.
* Window functions (`OVER`) can compute per-group aggregates **without collapsing rows** — a powerful alternative when you need both detail and summary.
