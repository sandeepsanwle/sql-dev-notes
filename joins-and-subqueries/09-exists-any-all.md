# EXISTS, ANY, ALL

## Difficulty Level

* Intermediate

## 1. Basic Definition

`EXISTS` tests whether a subquery returns **any rows**. `ANY`/`SOME` and `ALL` compare a value against a set returned by a subquery, requiring the comparison to hold for *at least one* (`ANY`) or *every* (`ALL`) element.

## 2. Simple Explanation

* `EXISTS` = "Does at least one matching row exist?" (true/false).
* `ANY` = "Is it true for **any** of these values?"
* `ALL` = "Is it true for **all** of these values?"

## 3. Why It Is Used

* `EXISTS`: efficient existence checks (customers who have orders).
* `ANY`: "greater than at least one" comparisons.
* `ALL`: "greater than every one" comparisons.

## 4. Key Points

* `EXISTS` short-circuits at the first matching row (fast).
* `x > ANY (subquery)` ≡ `x >` the minimum; `x > ALL (subquery)` ≡ `x >` the maximum.
* `IN` is equivalent to `= ANY`.
* `NOT IN` is risky with NULLs; `NOT EXISTS` is safe.

## 5. Syntax

```sql
WHERE EXISTS (SELECT 1 FROM t WHERE t.fk = outer.id);
WHERE value > ANY (SELECT col FROM t);
WHERE value > ALL (SELECT col FROM t);
```

## 6. Example

```sql
-- Customers who have placed at least one order
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- Products more expensive than ANY product in category 5 (i.e., > the cheapest)
SELECT name FROM products
WHERE price > ANY (SELECT price FROM products WHERE category_id = 5);

-- Products more expensive than ALL products in category 5 (i.e., > the most expensive)
SELECT name FROM products
WHERE price > ALL (SELECT price FROM products WHERE category_id = 5);
```

## 7. Real World Use Case

* `EXISTS`: "users who have made a purchase" without duplicating rows.
* `ALL`: "candidates scoring higher than every applicant from last year."
* `NOT EXISTS`: "products never ordered."

## 8. Interview Questions

1. **Q:** EXISTS vs IN?
   **A:** `EXISTS` checks existence and short-circuits (great for correlated checks); `IN` compares against a materialized list. Performance depends on data and optimizer.
2. **Q:** `> ANY` vs `> ALL` meaning?
   **A:** `> ANY` = greater than the minimum; `> ALL` = greater than the maximum.
3. **Q:** Why prefer NOT EXISTS over NOT IN?
   **A:** `NOT IN` returns no rows if the subquery contains NULL; `NOT EXISTS` handles NULLs correctly.
4. **Q:** What does `= ANY` equal?
   **A:** It's equivalent to `IN`.
5. **Q:** Does EXISTS care what columns the subquery selects?
   **A:** No — only whether rows exist; `SELECT 1` is conventional.

## 9. Common Mistakes

* ❌ Using `NOT IN` with a NULL-containing subquery.
* ❌ Confusing `ANY` and `ALL` semantics.
* ❌ Selecting many columns in `EXISTS` (unnecessary; use `SELECT 1`).

## 10. Advanced Notes

* `EXISTS`/`NOT EXISTS` become **semi-joins/anti-joins** in the execution plan — often the most efficient existence patterns.
* `ANY`/`ALL` can usually be rewritten with `MIN`/`MAX` aggregates for clarity and speed.
* For large anti-join checks, `NOT EXISTS` and `LEFT JOIN ... IS NULL` are typically the top performers; benchmark with `EXPLAIN`.
