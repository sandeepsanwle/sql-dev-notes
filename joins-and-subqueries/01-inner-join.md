# Inner Join

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

An `INNER JOIN` returns only the rows that have **matching values in both tables** based on the join condition.

## 2. Simple Explanation

Imagine two lists: customers and orders. An inner join gives you only customers who *have* orders, paired with those orders. Customers with no orders and orders with no customer are excluded.

## 3. Why It Is Used

* To combine related data spread across normalized tables.
* To report on entities that have related records (customers *with* orders).

## 4. Key Points

* Returns the **intersection** — rows matching on both sides.
* `JOIN` alone means `INNER JOIN`.
* The `ON` clause defines the match condition (usually FK = PK).
* Order of tables doesn't change the result set (only readability/plan).
* Non-matching rows are dropped.

## 5. Syntax

```sql
SELECT a.col, b.col
FROM table_a a
INNER JOIN table_b b ON a.key = b.key;
```

## 6. Example

```sql
SELECT c.name, o.order_id, o.amount
FROM customers c
INNER JOIN orders o ON o.customer_id = c.customer_id;
```

| name | order_id | amount |
|------|----------|--------|
| Asha | 101 | 250.00 |
| Ravi | 102 | 999.00 |

*(Customers with no orders do not appear.)*

## 7. Real World Use Case

* Show each order with its customer's name (orders page).
* List employees with their department names.

## 8. Interview Questions

1. **Q:** What does INNER JOIN return?
   **A:** Only rows with matches in both tables.
2. **Q:** Is `JOIN` the same as `INNER JOIN`?
   **A:** Yes — `INNER` is the default.
3. **Q:** Does table order matter in an inner join result?
   **A:** No, the result set is the same; only the execution plan/readability may differ.
4. **Q:** What happens to unmatched rows?
   **A:** They are excluded.
5. **Q:** How do you join on multiple columns?
   **A:** `ON a.x = b.x AND a.y = b.y`.

## 9. Common Mistakes

* ❌ Forgetting the `ON` clause (some DBs then produce a cross join).
* ❌ Expecting customers without orders to show up (use `LEFT JOIN` for that).
* ❌ Ambiguous column names without table aliases.

## 10. Advanced Notes

* The optimizer chooses a physical join algorithm: **nested loop** (good with indexes/small sets), **hash join** (large unsorted sets), or **merge join** (sorted inputs).
* Multi-table joins are evaluated pairwise; join *order* chosen by the optimizer dramatically affects performance.
* Always index the join keys; missing indexes turn nested-loop joins into O(N×M) scans.
