# Right Join (RIGHT OUTER JOIN)

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

A `RIGHT JOIN` returns **all rows from the right table** plus matching rows from the left; unmatched left columns are `NULL`. It is the mirror image of a `LEFT JOIN`.

## 2. Simple Explanation

"Keep everything on the right, matched or not." It's a left join with the tables flipped. In practice, most developers just rewrite it as a `LEFT JOIN` for readability.

## 3. Why It Is Used

* Same purpose as `LEFT JOIN`, but when you prefer the right table as the "primary" set.
* Rare in practice — typically swapped to a `LEFT JOIN`.

## 4. Key Points

* All right rows kept; unmatched left columns become `NULL`.
* `RIGHT JOIN` = `RIGHT OUTER JOIN`.
* `A RIGHT JOIN B` ≡ `B LEFT JOIN A` (with table order swapped).
* MySQL supports it; SQLite historically did not (added later).

## 5. Syntax

```sql
SELECT a.*, b.*
FROM left_table a
RIGHT JOIN right_table b ON a.key = b.key;
```

## 6. Example

```sql
-- All orders, plus customer info if present
SELECT c.name, o.order_id
FROM customers c
RIGHT JOIN orders o ON o.customer_id = c.customer_id;

-- Equivalent, clearer LEFT JOIN form:
SELECT c.name, o.order_id
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id;
```

## 7. Real World Use Case

* Ensure every order appears even if its customer record was deleted (data-quality audit).

## 8. Interview Questions

1. **Q:** RIGHT JOIN vs LEFT JOIN?
   **A:** They keep all rows from the right vs left table respectively; each can be rewritten as the other by swapping table order.
2. **Q:** Why is RIGHT JOIN uncommon?
   **A:** It's less intuitive to read; developers standardize on LEFT JOIN.
3. **Q:** `A RIGHT JOIN B` equals which LEFT JOIN?
   **A:** `B LEFT JOIN A`.
4. **Q:** Do all databases support RIGHT JOIN?
   **A:** Most do; some lightweight engines historically didn't.
5. **Q:** What are unmatched left columns filled with?
   **A:** NULL.

## 9. Common Mistakes

* ❌ Mixing LEFT and RIGHT joins in one query, making logic hard to follow.
* ❌ Same `WHERE`-filter pitfall as LEFT JOIN (filtering the optional side turns it inner).

## 10. Advanced Notes

* Stylistically, standardizing on `LEFT JOIN` improves maintainability across a codebase.
* In multi-join chains, mixing outer-join directions complicates the optimizer's join reordering.
