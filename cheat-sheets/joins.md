# Joins Cheat Sheet

| Join | Returns | Keyword |
|------|---------|---------|
| Inner | Rows matching in both | `INNER JOIN` / `JOIN` |
| Left | All left + matched right (NULLs) | `LEFT JOIN` |
| Right | All right + matched left (NULLs) | `RIGHT JOIN` |
| Full | All from both (NULLs) | `FULL OUTER JOIN` |
| Cross | Cartesian product | `CROSS JOIN` |
| Self | Table to itself | aliases |

```sql
-- Inner
SELECT * FROM a JOIN b ON a.id = b.a_id;

-- Left + anti-join (rows in A with no B)
SELECT a.* FROM a LEFT JOIN b ON a.id = b.a_id WHERE b.a_id IS NULL;

-- Full (MySQL emulation)
SELECT * FROM a LEFT JOIN b ON a.id=b.a_id
UNION
SELECT * FROM a RIGHT JOIN b ON a.id=b.a_id;

-- Self join (employee -> manager)
SELECT e.name, m.name AS manager
FROM employees e LEFT JOIN employees m ON e.manager_id = m.id;

-- Multiple joins
SELECT *
FROM orders o
JOIN customers c ON c.id = o.customer_id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id;
```

## Mental model

```text
INNER:  A ∩ B
LEFT:   A (+ A∩B)
RIGHT:  B (+ A∩B)
FULL:   A ∪ B
```

## Gotchas

- Filtering the optional side in `WHERE` turns LEFT JOIN into INNER → put it in `ON`.
- Missing `ON` → accidental cross join.
- Index the join keys (FK → PK).
- One-to-many joins multiply rows → aggregate or use `DISTINCT` deliberately.

## Semi/anti joins

```sql
-- EXISTS (semi-join): customers with orders
SELECT * FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id);
-- NOT EXISTS (anti-join): customers with no orders  (NULL-safe, prefer over NOT IN)
SELECT * FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.id);
```
