# Window Functions

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

**Window functions** perform calculations across a set of rows (a "window") related to the current row, **without collapsing** them into a single output row, using the `OVER()` clause.

## 2. Simple Explanation

Unlike `GROUP BY` (which merges rows), window functions keep every row but add a computed column based on a "window" of nearby rows — like a running total, a rank, or each row's value compared to its group average.

## 3. Why It Is Used

* **Rankings** (top N per group, leaderboards).
* **Running totals / moving averages**.
* **Row-to-group comparisons** (value vs group average) without losing detail.
* Accessing previous/next rows (`LAG`/`LEAD`).

## 4. Key Points

* Syntax: `function() OVER (PARTITION BY ... ORDER BY ... frame)`.
* `PARTITION BY` divides rows into groups; `ORDER BY` orders within the partition.
* **Categories:**

| Type | Functions |
|------|-----------|
| Ranking | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE` |
| Aggregate | `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` `OVER(...)` |
| Value/offset | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE` |

* `ROW_NUMBER` = unique; `RANK` = gaps after ties; `DENSE_RANK` = no gaps.
* Frame clause (`ROWS BETWEEN ...`) controls running-window scope.

## 5. Syntax

```sql
SELECT
    col,
    ROW_NUMBER() OVER (PARTITION BY group_col ORDER BY sort_col) AS rn,
    SUM(value)   OVER (PARTITION BY group_col ORDER BY sort_col
                       ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM table;
```

## 6. Example

```sql
-- Rank orders by amount within each customer, plus running total
SELECT
    customer_id,
    order_id,
    amount,
    RANK()     OVER (PARTITION BY customer_id ORDER BY amount DESC) AS amount_rank,
    SUM(amount) OVER (PARTITION BY customer_id ORDER BY order_date)  AS running_total,
    LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_date)  AS prev_amount
FROM orders;
```

## 7. Real World Use Case

* "Top 3 products per category" using `ROW_NUMBER`.
* Running revenue totals on a dashboard.
* Month-over-month change using `LAG`.
* Percentiles/quartiles with `NTILE`.

## 8. Interview Questions

1. **Q:** Window function vs GROUP BY?
   **A:** GROUP BY collapses rows into one per group; window functions add a computed value while keeping all rows.
2. **Q:** ROW_NUMBER vs RANK vs DENSE_RANK?
   **A:** `ROW_NUMBER` is always unique; `RANK` leaves gaps after ties (1,1,3); `DENSE_RANK` has no gaps (1,1,2).
3. **Q:** What does PARTITION BY do?
   **A:** Splits rows into independent groups for the window calculation (like GROUP BY but without collapsing).
4. **Q:** How to get top N per group?
   **A:** `ROW_NUMBER() OVER (PARTITION BY g ORDER BY x DESC)` then filter `WHERE rn <= N` (in a subquery/CTE).
5. **Q:** What do LAG/LEAD do?
   **A:** Access a previous/next row's value within the partition — great for deltas.

## 9. Common Mistakes

* ❌ Trying to filter on a window function alias in `WHERE` (window runs after `WHERE`; wrap in a CTE/subquery).
* ❌ Forgetting `ORDER BY` inside `OVER` for running totals (undefined order).
* ❌ Confusing `RANK` and `DENSE_RANK` behavior with ties.

## 10. Advanced Notes

* The **frame clause** (`ROWS` vs `RANGE`) changes results: `RANGE` groups peers with equal `ORDER BY` values; `ROWS` is strictly positional.
* `LAST_VALUE` needs an explicit frame (`ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`) to behave intuitively.
* Window functions are computed after `WHERE/GROUP BY/HAVING` and before `ORDER BY`; chain them in CTEs for multi-stage logic.
* They often replace slow correlated subqueries with a single-pass computation.
