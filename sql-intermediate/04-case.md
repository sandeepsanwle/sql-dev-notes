# CASE Statements

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

`CASE` is SQL's conditional expression (if/then/else). It evaluates conditions and returns a value for the first one that's TRUE, optionally falling back to an `ELSE`.

## 2. Simple Explanation

`CASE` is the SQL version of if/else. "If amount > 1000 then 'big', else 'small'." It lets you transform or label values inline.

## 3. Why It Is Used

* To **categorize/label** rows (tiers, buckets, statuses).
* For **conditional aggregation** (pivot-like counts).
* To compute derived columns based on conditions.

## 4. Key Points

* Two forms: **simple** (`CASE x WHEN v THEN ...`) and **searched** (`CASE WHEN condition THEN ...`).
* Returns on the **first** matching `WHEN`.
* `ELSE` is optional; if omitted and nothing matches, returns `NULL`.
* Can be used in `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, and aggregates.

## 5. Syntax

```sql
-- Searched CASE
CASE WHEN condition1 THEN result1
     WHEN condition2 THEN result2
     ELSE default_result
END

-- Simple CASE
CASE column WHEN value1 THEN result1
            WHEN value2 THEN result2
            ELSE default END
```

## 6. Example

```sql
SELECT order_id, amount,
    CASE
        WHEN amount >= 1000 THEN 'High'
        WHEN amount >= 100  THEN 'Medium'
        ELSE 'Low'
    END AS value_tier
FROM orders;

-- Conditional aggregation (pivot)
SELECT
    COUNT(CASE WHEN status = 'paid'    THEN 1 END) AS paid,
    COUNT(CASE WHEN status = 'pending' THEN 1 END) AS pending
FROM orders;
```

## 7. Real World Use Case

* Bucket customers into tiers (Gold/Silver/Bronze).
* Pivot rows into columns (counts per status in one row).
* Custom sort order via `ORDER BY CASE ...`.

## 8. Interview Questions

1. **Q:** Simple vs searched CASE?
   **A:** Simple compares one expression to values; searched evaluates arbitrary boolean conditions.
2. **Q:** What if no WHEN matches and there's no ELSE?
   **A:** It returns NULL.
3. **Q:** How do you pivot with CASE?
   **A:** Use conditional aggregation: `SUM/COUNT(CASE WHEN ... THEN ... END)`.
4. **Q:** Can CASE be used in ORDER BY?
   **A:** Yes — for custom ordering, e.g., ordering statuses in a business-defined sequence.
5. **Q:** Does CASE stop at the first match?
   **A:** Yes — it short-circuits at the first TRUE condition.

## 9. Common Mistakes

* ❌ Forgetting `END`.
* ❌ Ordering conditions wrong so a broad condition shadows a narrower one.
* ❌ Expecting multiple branches to apply (only the first match wins).

## 10. Advanced Notes

* Conditional aggregation with `CASE` is the portable way to pivot; PostgreSQL also has `crosstab` (tablefunc) and `FILTER (WHERE ...)`.
* `CASE` can guard division by zero: `value / CASE WHEN d = 0 THEN NULL ELSE d END`.
* Be aware that some engines evaluate all branch expressions; avoid side-effecting or error-prone expressions in unreached branches where possible.
