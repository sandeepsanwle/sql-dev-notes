# Composite Index

## Difficulty Level

* Advanced

## 1. Basic Definition

A **composite (multi-column) index** indexes two or more columns together in a defined order. It can serve queries filtering on a **leftmost prefix** of those columns.

## 2. Simple Explanation

Think of a phone book sorted by (last name, first name). You can find everyone with last name "Patel" quickly, and "Patel, Asha" even faster — but you *can't* efficiently find everyone named "Asha" regardless of last name. Column order matters.

## 3. Why It Is Used

* To optimize queries that **filter/sort on multiple columns**.
* To create a **covering** index for common queries.
* To support `WHERE a = ? AND b = ?` efficiently with one index.

## 4. Key Points

* **Leftmost prefix rule**: an index on `(a, b, c)` helps queries on `a`, `(a,b)`, `(a,b,c)` — but **not** `b` alone or `(b,c)`.
* Column **order matters** — put the most selective / most-often-filtered (equality) columns first, range columns last.
* One well-designed composite index can replace several single-column indexes.
* Equality columns before range columns (the "ESR" rule: Equality, Sort, Range).

## 5. Syntax

```sql
CREATE INDEX idx_orders_cust_status_date
ON orders (customer_id, status, order_date);
```

## 6. Example

```sql
-- Uses the index (leftmost prefix: customer_id, then status):
SELECT * FROM orders WHERE customer_id = 1 AND status = 'paid';

-- Uses it for customer_id + range on order_date:
SELECT * FROM orders WHERE customer_id = 1 AND order_date >= '2026-01-01';

-- Cannot use it efficiently (skips the leading column):
SELECT * FROM orders WHERE status = 'paid';
```

## 7. Real World Use Case

* `(user_id, created_at)` for "a user's posts, newest first."
* `(tenant_id, status)` in multi-tenant apps.
* Composite unique constraint `(order_id, product_id)` in a junction table.

## 8. Interview Questions

1. **Q:** What is the leftmost prefix rule?
   **A:** A composite index can be used only for queries that filter on a left-to-right prefix of its columns.
2. **Q:** Does column order matter?
   **A:** Yes — it determines which prefixes are usable and overall effectiveness.
3. **Q:** Equality vs range column ordering?
   **A:** Put equality-filtered columns first and range/sort columns last (ESR: Equality, Sort, Range).
4. **Q:** Can one composite index replace multiple single-column indexes?
   **A:** Often yes, reducing write overhead — if its leftmost prefixes match your queries.
5. **Q:** Will an index on `(a,b)` help `WHERE b = ?`?
   **A:** No (not as a normal seek) — `b` isn't a leftmost prefix.

## 9. Common Mistakes

* ❌ Wrong column order so common queries can't use the index.
* ❌ Putting a range column before equality columns (limits the index's reach).
* ❌ Creating redundant indexes whose prefixes overlap.

## 10. Advanced Notes

* **Index skip scan** (Oracle, MySQL 8+, partially PostgreSQL) can sometimes use non-leading columns when the leading column has few distinct values — but don't rely on it.
* A composite index on the selected + filtered columns can become a **covering index** (index-only scan).
* Adding a column to the *end* of a composite index can make it covering without changing which queries can seek on it.
