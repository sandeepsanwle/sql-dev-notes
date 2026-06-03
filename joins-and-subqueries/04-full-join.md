# Full Outer Join

## Difficulty Level

* Intermediate

## 1. Basic Definition

A `FULL OUTER JOIN` returns **all rows from both tables**, matching them where possible; where there is no match on either side, the missing columns are `NULL`.

## 2. Simple Explanation

It's the union of LEFT and RIGHT joins: keep everything from both tables. Matches line up; non-matches show NULLs on the side that's missing.

## 3. Why It Is Used

* To compare two datasets and see **what's in both, only-left, and only-right**.
* Data reconciliation (e.g., comparing two systems' records).

## 4. Key Points

* Keeps unmatched rows from **both** tables.
* `FULL JOIN` = `FULL OUTER JOIN`.
* **MySQL does not support** `FULL OUTER JOIN` directly — emulate with `LEFT JOIN UNION RIGHT JOIN`.
* To find rows present in only one side: `WHERE a.key IS NULL OR b.key IS NULL`.

## 5. Syntax

```sql
SELECT a.*, b.*
FROM table_a a
FULL OUTER JOIN table_b b ON a.key = b.key;
```

## 6. Example

```sql
-- PostgreSQL
SELECT c.name, o.order_id
FROM customers c
FULL OUTER JOIN orders o ON o.customer_id = c.customer_id;

-- MySQL emulation
SELECT c.name, o.order_id
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
UNION
SELECT c.name, o.order_id
FROM customers c RIGHT JOIN orders o ON o.customer_id = c.customer_id;
```

## 7. Real World Use Case

* Reconcile records between two databases (find mismatches/missing entries).
* Compare expected vs actual datasets in ETL validation.

## 8. Interview Questions

1. **Q:** What does FULL OUTER JOIN return?
   **A:** All rows from both tables, with NULLs where a side has no match.
2. **Q:** Does MySQL support FULL OUTER JOIN?
   **A:** No — emulate it with `LEFT JOIN UNION RIGHT JOIN`.
3. **Q:** How to find rows that exist in only one table?
   **A:** `WHERE a.key IS NULL OR b.key IS NULL` after the full join.
4. **Q:** FULL JOIN vs UNION?
   **A:** UNION stacks rows vertically (same columns); FULL JOIN combines columns horizontally by matching keys.
5. **Q:** Why use UNION (not UNION ALL) in the MySQL emulation?
   **A:** To remove the duplicate matched rows produced by both halves.

## 9. Common Mistakes

* ❌ Using `FULL JOIN` in MySQL (unsupported).
* ❌ Using `UNION ALL` in the emulation, producing duplicate matched rows.
* ❌ Forgetting that both sides can be NULL.

## 10. Advanced Notes

* Full outer joins can be expensive; ensure join keys are indexed.
* For reconciliation, combine with `COALESCE(a.key, b.key)` to get a unified key column.
* In analytics, full joins help build "presence matrices" across dimensions.
