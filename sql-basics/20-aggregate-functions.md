# Aggregate Functions

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

**Aggregate functions** compute a single summary value from a set of rows: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` (and others like `STDDEV`, `STRING_AGG`/`GROUP_CONCAT`).

## 2. Simple Explanation

Aggregate functions take many rows and squeeze them into one number (or value). "How many?" → `COUNT`. "Total?" → `SUM`. "Average?" → `AVG`. "Biggest/smallest?" → `MAX`/`MIN`.

## 3. Why It Is Used

* To summarize data for reports and metrics.
* To compute KPIs (revenue, averages, counts).
* Combined with `GROUP BY` for per-category summaries.

## 4. Key Points

| Function | Returns | NULL behavior |
|----------|---------|---------------|
| `COUNT(*)` | Count of all rows | counts NULLs |
| `COUNT(col)` | Count of non-NULL values | ignores NULLs |
| `SUM(col)` | Total | ignores NULLs |
| `AVG(col)` | Average | ignores NULLs (denominator excludes them) |
| `MIN/MAX(col)` | Smallest/largest | ignores NULLs |

* Aggregates **ignore NULLs** (except `COUNT(*)`).
* Can't be used in `WHERE` (use `HAVING`).
* Without `GROUP BY`, they aggregate the entire table into one row.

## 5. Syntax

```sql
SELECT COUNT(*), SUM(amount), AVG(amount), MIN(amount), MAX(amount)
FROM orders;
```

## 6. Example

```sql
SELECT customer_id,
       COUNT(*)        AS num_orders,
       SUM(amount)     AS total_spent,
       AVG(amount)     AS avg_order,
       MAX(order_date) AS last_order
FROM orders
GROUP BY customer_id;
```

## 7. Real World Use Case

* Customer lifetime value (`SUM(amount)`), order frequency (`COUNT`).
* Dashboard metrics: total revenue, average ticket size.
* `STRING_AGG`/`GROUP_CONCAT` to list all order IDs per customer.

## 8. Interview Questions

1. **Q:** Difference between COUNT(*) and COUNT(column)?
   **A:** `COUNT(*)` counts all rows; `COUNT(column)` counts only non-NULL values in that column.
2. **Q:** Do aggregates include NULLs?
   **A:** No (except `COUNT(*)`); NULLs are ignored, which affects `AVG` denominators.
3. **Q:** Why can't you use SUM() in WHERE?
   **A:** Aggregates are computed after row filtering/grouping; filter them with `HAVING`.
4. **Q:** How do you average only non-zero values?
   **A:** Filter first: `AVG(CASE WHEN x <> 0 THEN x END)` or `WHERE x <> 0`.
5. **Q:** What does AVG do with NULLs that you must watch for?
   **A:** It divides by the count of non-NULL values, so NULLs don't drag the average toward zero — sometimes you want `COALESCE` to treat them as 0.

## 9. Common Mistakes

* ❌ Expecting `COUNT(col)` to include NULL rows.
* ❌ Mixing aggregated and non-aggregated columns without `GROUP BY`.
* ❌ Assuming `AVG` treats NULL as 0 (it doesn't).

## 10. Advanced Notes

* `FILTER (WHERE ...)` (PostgreSQL/standard) computes conditional aggregates cleanly: `COUNT(*) FILTER (WHERE status='paid')`.
* Aggregates can be used as **window functions** with `OVER()` to keep row detail.
* `COUNT(DISTINCT col)` and large `GROUP BY` aggregations are memory-intensive; indexes and pre-aggregated summary tables (or materialized views) help at scale.
