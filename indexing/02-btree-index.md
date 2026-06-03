# B-Tree Index

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

A **B-Tree (balanced tree) index** is the default index type in most relational databases. It stores keys in a sorted, balanced tree of pages, enabling logarithmic-time lookups, range scans, and ordered retrieval.

## 2. Simple Explanation

A B-Tree keeps keys sorted in a tree where every leaf is the same distance from the root. To find a value, the database walks down a few levels (each level filters the search), reaching the row in just a handful of steps — even in a billion-row table.

## 3. Why It Is Used

* Supports **equality** (`=`), **range** (`<`, `>`, `BETWEEN`), and **sorting** (`ORDER BY`).
* Supports **prefix** matching (`LIKE 'abc%'`).
* The general-purpose default — good for almost everything.

## 4. Key Points

* Balanced: all leaves at the same depth → consistent O(log n) performance.
* Keeps data **sorted**, so it serves `ORDER BY` and range queries without extra sorting.
* B+Tree variant (used by InnoDB/PostgreSQL) stores all values in **leaf nodes**, linked for fast range scans.
* Works with **leftmost prefix** in composite indexes.
* Not helpful for leading-wildcard searches (`LIKE '%abc'`).

## 5. Syntax

```sql
CREATE INDEX idx_orders_date ON orders(order_date);          -- B-Tree by default
CREATE INDEX idx_orders_cust_date ON orders(customer_id, order_date);  -- composite
```

## 6. Example

```sql
-- All of these can use a B-Tree on order_date:
SELECT * FROM orders WHERE order_date = '2026-01-01';
SELECT * FROM orders WHERE order_date BETWEEN '2026-01-01' AND '2026-01-31';
SELECT * FROM orders ORDER BY order_date DESC LIMIT 10;
```

## 7. Real World Use Case

* Date-range reports, paginated sorted lists, primary key lookups.
* Foreign key joins, unique constraints (implemented as B-Tree).

## 8. Interview Questions

1. **Q:** Why is a B-Tree "balanced"?
   **A:** All leaf nodes are at the same depth, guaranteeing consistent O(log n) lookups.
2. **Q:** What query types does a B-Tree support?
   **A:** Equality, ranges, sorting, and prefix matches.
3. **Q:** B-Tree vs B+Tree?
   **A:** B+Tree stores all keys/values in leaves with linked leaf nodes, optimizing range scans; most DBs use B+Trees.
4. **Q:** Why can't a B-Tree help `LIKE '%term'`?
   **A:** A leading wildcard has no known prefix to seek on, so the tree order can't be used.
5. **Q:** Does a B-Tree index help ORDER BY?
   **A:** Yes — its sorted nature can eliminate a separate sort step.

## 9. Common Mistakes

* ❌ Expecting B-Tree to help leading-wildcard or function-wrapped predicates.
* ❌ Wrong column order in composite B-Tree indexes (violating leftmost prefix).
* ❌ Assuming a scan is always bad — for low-selectivity predicates a scan can be cheaper.

## 10. Advanced Notes

* B+Tree leaf nodes are doubly linked, enabling efficient forward/backward range scans.
* Index **fill factor** and page splits affect write performance; sequential keys reduce fragmentation.
* PostgreSQL supports descending and `NULLS FIRST/LAST` ordering in B-Tree definitions to match query `ORDER BY` exactly.
* Index height stays tiny (3–4 levels) even for huge tables because fan-out per node is high (hundreds of keys per page).
