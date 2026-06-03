# Left Join (LEFT OUTER JOIN)

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

A `LEFT JOIN` returns **all rows from the left table** plus matching rows from the right table; where there is no match, right-side columns are `NULL`.

## 2. Simple Explanation

"Keep everyone on the left, even if they have no match on the right." All customers appear; those without orders just show NULL for order columns.

## 3. Why It Is Used

* To find records **with or without** related data.
* To detect **missing** relationships (customers with no orders).
* To preserve the complete left dataset in reports.

## 4. Key Points

* All left rows are kept; unmatched right columns become `NULL`.
* `LEFT JOIN` = `LEFT OUTER JOIN`.
* To find "left rows with NO match," filter `WHERE right.key IS NULL` (anti-join).
* Putting right-table filters in `WHERE` (not `ON`) can convert it into an inner join.

## 5. Syntax

```sql
SELECT a.*, b.*
FROM left_table a
LEFT JOIN right_table b ON a.key = b.key;
```

## 6. Example

```sql
-- All customers, with their orders if any
SELECT c.name, o.order_id, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;

-- Customers who have NEVER ordered (anti-join)
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

## 7. Real World Use Case

* "Customers who haven't purchased" for re-engagement campaigns.
* Show all products including those with zero sales.

## 8. Interview Questions

1. **Q:** What does LEFT JOIN return for unmatched rows?
   **A:** All left rows; right columns are NULL where no match exists.
2. **Q:** How do you find rows in A with no match in B?
   **A:** `LEFT JOIN B ... WHERE B.key IS NULL` (anti-join).
3. **Q:** Why might a LEFT JOIN behave like an INNER JOIN?
   **A:** A condition on the right table in `WHERE` filters out the NULL rows; move it into the `ON` clause.
4. **Q:** Is LEFT JOIN the same as LEFT OUTER JOIN?
   **A:** Yes.
5. **Q:** Can you LEFT JOIN multiple tables?
   **A:** Yes, chaining preserves left rows through each join (mind the conditions).

## 9. Common Mistakes

* ❌ Filtering the right table in `WHERE` and accidentally dropping unmatched rows.
* ❌ Using `COUNT(*)` instead of `COUNT(right.col)` — `*` counts NULL rows too.
* ❌ Confusing which table is "left."

## 10. Advanced Notes

* `LEFT JOIN ... IS NULL` (anti-join) vs `NOT EXISTS` vs `NOT IN` — `NOT EXISTS` is usually the safest and often fastest for "missing" checks (no NULL pitfalls).
* Aggregations after a LEFT JOIN often need `COALESCE(SUM(x), 0)` to turn NULL totals into 0.
* The optimizer cannot always reorder outer joins freely (unlike inner joins), which can limit plan choices.
