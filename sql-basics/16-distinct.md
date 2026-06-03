# DISTINCT

## Difficulty Level

* Beginner

## 1. Basic Definition

`DISTINCT` removes duplicate rows from a result set, returning only **unique** combinations of the selected columns.

## 2. Simple Explanation

`DISTINCT` says "don't show me the same thing twice." If 100 orders came from 3 countries, `SELECT DISTINCT country` returns just those 3.

## 3. Why It Is Used

* To list unique values (distinct countries, categories, statuses).
* To deduplicate result sets.
* To count unique values with `COUNT(DISTINCT col)`.

## 4. Key Points

* `DISTINCT` applies to the **entire select list**, not a single column.
* `COUNT(DISTINCT col)` counts unique non-NULL values.
* It can be expensive (requires sorting or hashing to dedupe).
* `DISTINCT` and `GROUP BY` can produce the same unique results; pick based on intent/clarity.

## 5. Syntax

```sql
SELECT DISTINCT column1, column2 FROM table;
SELECT COUNT(DISTINCT column) FROM table;
```

## 6. Example

```sql
-- Unique countries that placed orders
SELECT DISTINCT country FROM orders;

-- Number of unique customers
SELECT COUNT(DISTINCT customer_id) FROM orders;

-- Note: distinct combination of two columns
SELECT DISTINCT country, status FROM orders;
```

## 7. Real World Use Case

* Populate a filter dropdown with unique categories.
* Count unique active users (DAU/MAU metrics).

## 8. Interview Questions

1. **Q:** Does DISTINCT apply to one column or all selected columns?
   **A:** All columns in the select list — it dedupes on the whole row combination.
2. **Q:** DISTINCT vs GROUP BY for uniqueness?
   **A:** Both can return unique rows; `GROUP BY` is needed when you also aggregate. For pure uniqueness, `DISTINCT` is clearer.
3. **Q:** Does COUNT(DISTINCT col) count NULLs?
   **A:** No — NULLs are excluded.
4. **Q:** Why can DISTINCT be slow?
   **A:** It requires sorting or hashing all rows to detect duplicates.
5. **Q:** Can you use DISTINCT inside other aggregates?
   **A:** Yes, e.g., `SUM(DISTINCT amount)`, though it's uncommon.

## 9. Common Mistakes

* ❌ Thinking `SELECT DISTINCT col1, col2` dedupes only `col1`.
* ❌ Adding `DISTINCT` to "fix" duplicates caused by a bad join (fix the join instead).
* ❌ Overusing `DISTINCT` on large result sets, causing unnecessary sorts.

## 10. Advanced Notes

* `DISTINCT ON (col)` in PostgreSQL returns the first row per distinct value of `col` (great for "latest per group" with `ORDER BY`).
* For approximate distinct counts on huge data, use HyperLogLog-based functions (`approx_count_distinct`, PostgreSQL extensions) to trade accuracy for speed.
* A duplicate-row symptom after joining usually means a one-to-many join multiplied rows; `DISTINCT` masks it but aggregation or proper join keys is the real fix.
