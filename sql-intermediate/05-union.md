# UNION & UNION ALL

## Difficulty Level

* Intermediate

## 1. Basic Definition

`UNION` combines the result sets of two or more `SELECT` statements into one, **removing duplicates**. `UNION ALL` does the same but **keeps duplicates** (and is faster).

## 2. Simple Explanation

UNION stacks query results on top of each other (vertically). `UNION` is like merging two lists and deleting duplicates; `UNION ALL` merges without deduplicating.

## 3. Why It Is Used

* To combine **similar data from multiple tables** (e.g., archived + current orders).
* To merge results of different queries into one list.
* `UNION ALL` for performance when duplicates are impossible or acceptable.

## 4. Key Points

* Each `SELECT` must have the **same number of columns** with **compatible types**.
* Column names come from the **first** `SELECT`.
* `UNION` removes duplicates (requires a sort/hash — costlier); `UNION ALL` does not.
* `ORDER BY` applies to the **combined** result and goes at the end.
* Other set operators: `INTERSECT` (common rows), `EXCEPT`/`MINUS` (in A not B).

## 5. Syntax

```sql
SELECT col1, col2 FROM table_a
UNION [ALL]
SELECT col1, col2 FROM table_b
ORDER BY col1;
```

## 6. Example

```sql
-- Combine current and archived orders
SELECT order_id, amount, 'current' AS source FROM orders
UNION ALL
SELECT order_id, amount, 'archive' AS source FROM orders_archive
ORDER BY order_id;
```

## 7. Real World Use Case

* Merge live + archived tables for a unified report.
* Combine multiple region tables into one dataset.
* Build a single activity feed from different event tables.

## 8. Interview Questions

1. **Q:** UNION vs UNION ALL?
   **A:** `UNION` removes duplicates (extra sort/hash cost); `UNION ALL` keeps all rows and is faster.
2. **Q:** What must match between the SELECTs?
   **A:** Same column count and compatible data types, in the same order.
3. **Q:** Where do column names come from?
   **A:** The first `SELECT`.
4. **Q:** How do you sort a UNION result?
   **A:** One `ORDER BY` at the very end, applying to the combined set.
5. **Q:** UNION vs JOIN?
   **A:** UNION stacks rows vertically (same columns); JOIN combines columns horizontally by key.

## 9. Common Mistakes

* ❌ Using `UNION` when `UNION ALL` suffices, paying for unnecessary deduplication.
* ❌ Mismatched column counts/types.
* ❌ Putting `ORDER BY` in each `SELECT` instead of once at the end.

## 10. Advanced Notes

* `UNION` deduplication can be expensive on large sets; prefer `UNION ALL` plus deliberate `DISTINCT` only if needed.
* `INTERSECT`/`EXCEPT` (PostgreSQL) and `MINUS` (Oracle) provide set difference/intersection (MySQL lacks them — emulate with joins/`EXISTS`).
* Combining `UNION ALL` with partitioned tables is a common pattern in manual partitioning and time-series rollups.
