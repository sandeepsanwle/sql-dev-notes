# INSERT, UPDATE, DELETE

## Difficulty Level

* Beginner

## 1. Basic Definition

`INSERT`, `UPDATE`, and `DELETE` are **DML (Data Manipulation Language)** statements that add new rows, modify existing rows, and remove rows from a table, respectively.

## 2. Simple Explanation

* **INSERT** = add new records.
* **UPDATE** = change existing records.
* **DELETE** = remove records.

These are three of the four "CRUD" operations (Create, Read, Update, Delete) — `SELECT` is the Read.

## 3. Why It Is Used

* `INSERT`: register a user, place an order, log an event.
* `UPDATE`: change a status, edit a profile, adjust stock.
* `DELETE`: remove a cancelled order, clean up old data.

## 4. Key Points

* **Always** use a `WHERE` clause with `UPDATE`/`DELETE` unless you truly mean *all rows*.
* `INSERT` can add one or many rows at once.
* These run inside transactions and can be **rolled back** (DML, unlike DDL).
* `DELETE` removes rows one-by-one (logged); `TRUNCATE` (DDL) wipes the whole table fast but can't be filtered or easily rolled back.
* `UPSERT` (`INSERT ... ON CONFLICT/DUPLICATE KEY`) inserts or updates if the row exists.

## 5. Syntax

```sql
INSERT INTO table (col1, col2) VALUES (v1, v2);
INSERT INTO table (col1, col2) VALUES (a1, a2), (b1, b2);  -- multi-row

UPDATE table SET col1 = v1, col2 = v2 WHERE condition;

DELETE FROM table WHERE condition;
```

## 6. Example

```sql
INSERT INTO customers (name, email, country)
VALUES ('Asha', 'asha@mail.com', 'India');

UPDATE customers
SET country = 'USA'
WHERE customer_id = 1;

DELETE FROM customers
WHERE customer_id = 1;

-- UPSERT (PostgreSQL)
INSERT INTO customers (customer_id, name) VALUES (1, 'Asha')
ON CONFLICT (customer_id) DO UPDATE SET name = EXCLUDED.name;
```

## 7. Real World Use Case

* New signup → `INSERT` into `users`.
* Order shipped → `UPDATE orders SET status = 'shipped'`.
* GDPR deletion request → `DELETE FROM users WHERE id = ?`.

## 8. Interview Questions

1. **Q:** What happens if you run `UPDATE`/`DELETE` without `WHERE`?
   **A:** Every row in the table is updated/deleted — a common catastrophic mistake.
2. **Q:** DELETE vs TRUNCATE?
   **A:** `DELETE` is DML, row-by-row, filterable, rollback-able, fires triggers; `TRUNCATE` is DDL, very fast, resets identity, can't filter, minimal logging.
3. **Q:** Can DML be rolled back?
   **A:** Yes, within a transaction before `COMMIT`.
4. **Q:** What is an UPSERT?
   **A:** Insert a row, or update it if a conflict (duplicate key) occurs — `ON CONFLICT` (PG) / `ON DUPLICATE KEY UPDATE` (MySQL).
5. **Q:** How do you insert multiple rows efficiently?
   **A:** Use a single multi-row `INSERT` (or bulk load tools) instead of many single-row inserts.

## 9. Common Mistakes

* ❌ Running `UPDATE`/`DELETE` without `WHERE` (use a transaction + `SELECT` first to preview!).
* ❌ Forgetting that `DELETE` can be slow on huge tables (consider batching).
* ❌ Not handling unique-constraint violations on `INSERT`.

## 10. Advanced Notes

* For large deletes, **batch** in chunks (`DELETE ... LIMIT 10000` in a loop) to avoid long locks and replication lag.
* `RETURNING` (PostgreSQL) lets `INSERT/UPDATE/DELETE` return affected rows in one round trip.
* Bulk loading is far faster with `COPY` (PostgreSQL) or `LOAD DATA INFILE` (MySQL) than individual inserts.
* Soft deletes (`is_deleted` flag / `deleted_at`) are often preferred over hard `DELETE` for auditability and recovery.
