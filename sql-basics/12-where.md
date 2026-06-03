# WHERE

## Difficulty Level

* Beginner

## 1. Basic Definition

The `WHERE` clause **filters rows** by specifying a condition; only rows for which the condition evaluates to **TRUE** are included in the result (or affected by UPDATE/DELETE).

## 2. Simple Explanation

`WHERE` is the filter. "Give me customers *where* country = 'India'." Rows that don't match are skipped.

## 3. Why It Is Used

* To return only the relevant rows.
* To target specific rows in `UPDATE`/`DELETE`.
* To reduce data scanned (especially with indexes).

## 4. Key Points

* Operates **before** `GROUP BY` and `SELECT` (so no aggregate functions or select aliases here — use `HAVING` for aggregates).
* Supports comparison (`=`, `<>`, `<`, `>`), logical (`AND`, `OR`, `NOT`), and special operators (`BETWEEN`, `IN`, `LIKE`, `IS NULL`).
* `NULL` comparisons need `IS NULL` / `IS NOT NULL` (not `= NULL`).
* Conditions on indexed columns can use indexes; wrapping a column in a function often disables the index.

## 5. Syntax

```sql
SELECT * FROM table
WHERE condition1 AND (condition2 OR condition3);
```

## 6. Example

```sql
SELECT * FROM orders
WHERE status = 'paid'
  AND amount BETWEEN 100 AND 1000
  AND order_date >= '2026-01-01'
  AND customer_id IN (1, 2, 3)
  AND notes IS NOT NULL;
```

## 7. Real World Use Case

* Filter active users: `WHERE is_active = TRUE`.
* Date-range reports: `WHERE created_at >= ? AND created_at < ?`.

## 8. Interview Questions

1. **Q:** Why can't you use aggregate functions in WHERE?
   **A:** `WHERE` filters individual rows before grouping; aggregates are computed after `GROUP BY`, so filter them with `HAVING`.
2. **Q:** How do you filter NULLs?
   **A:** Use `IS NULL` / `IS NOT NULL`; `= NULL` always yields unknown (no match).
3. **Q:** BETWEEN — is it inclusive?
   **A:** Yes, `BETWEEN a AND b` includes both endpoints.
4. **Q:** Why might `WHERE YEAR(date) = 2026` be slow?
   **A:** Wrapping the column in a function prevents using an index on `date`; rewrite as a range `date >= '2026-01-01' AND date < '2027-01-01'`.
5. **Q:** Difference between `IN` and `EXISTS`?
   **A:** `IN` compares against a value list/subquery result; `EXISTS` checks for the existence of any matching row and can short-circuit (often better for correlated subqueries).

## 9. Common Mistakes

* ❌ Using `= NULL` instead of `IS NULL`.
* ❌ Mixing `AND`/`OR` without parentheses, changing logic unintentionally.
* ❌ Applying functions to indexed columns and killing index usage (non-sargable predicates).

## 10. Advanced Notes

* **Sargable** ("Search ARGument ABLE") predicates can use indexes; non-sargable ones (functions on columns, leading wildcards `LIKE '%x'`) force scans.
* Three-valued logic (TRUE/FALSE/UNKNOWN) governs `WHERE`; rows evaluating to UNKNOWN are excluded.
* The optimizer uses column **statistics** (selectivity) to choose between index seek and table scan based on the predicate.
