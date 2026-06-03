# Why Indexing

## Difficulty Level

* Intermediate

## 1. Basic Definition

An **index** is an auxiliary data structure that stores a sorted/organized copy of selected column values plus pointers to the corresponding rows, allowing the database to locate data **without scanning the entire table**.

## 2. Simple Explanation

A table without indexes is like a book with no index or table of contents — to find something, you read every page. An index lets the database jump straight to the rows you want, turning a slow full scan into a fast lookup.

## 3. Why It Is Used

* To **speed up reads**: `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`.
* To **enforce uniqueness** (unique indexes).
* To make lookups go from **O(n)** (scan) to **O(log n)** (B-tree seek).

## 4. Key Points

* Indexes trade **extra storage + slower writes** for **faster reads**.
* The primary key automatically gets an index.
* Index the columns used in `WHERE`, join conditions, and `ORDER BY`.
* High-**selectivity** columns (many distinct values) benefit most.
* Too many indexes hurt write performance.

## 5. Syntax

```sql
CREATE INDEX idx_customers_email ON customers(email);
CREATE UNIQUE INDEX idx_users_email ON users(email);
DROP INDEX idx_customers_email;          -- PostgreSQL
-- MySQL: DROP INDEX idx_customers_email ON customers;
```

## 6. Example

```sql
-- Without an index, this scans the whole table:
SELECT * FROM customers WHERE email = 'asha@mail.com';

-- Add an index so it becomes a fast lookup:
CREATE INDEX idx_customers_email ON customers(email);

-- Verify with the planner:
EXPLAIN SELECT * FROM customers WHERE email = 'asha@mail.com';
```

## 7. Real World Use Case

* Login by email/username (indexed for instant lookup).
* Foreign key columns indexed to speed up joins.
* `created_at` indexed for time-range reports.

## 8. Interview Questions

1. **Q:** What does an index do?
   **A:** Stores an organized structure that lets the DB find rows quickly without a full scan.
2. **Q:** What's the downside of indexes?
   **A:** They consume storage and slow down writes (each INSERT/UPDATE/DELETE must maintain them).
3. **Q:** What is selectivity?
   **A:** The fraction of distinct values; high selectivity (e.g., email) makes an index very effective; low (e.g., boolean) often not.
4. **Q:** Does a primary key have an index?
   **A:** Yes — it's automatically indexed (and is the clustered index in InnoDB).
5. **Q:** How do you know if an index is used?
   **A:** Inspect the execution plan with `EXPLAIN`/`EXPLAIN ANALYZE`.

## 9. Common Mistakes

* ❌ Indexing every column "just in case," crippling write performance.
* ❌ Not indexing foreign key/join columns.
* ❌ Indexing low-selectivity columns (like a `gender` boolean) expecting big gains.

## 10. Advanced Notes

* Index maintenance causes **write amplification**; balance read vs write needs.
* **Statistics** (data distribution) drive whether the optimizer chooses an index or a scan; keep them fresh (`ANALYZE`).
* Specialized indexes: **partial** (`WHERE` predicate), **expression/functional** (`lower(email)`), **GIN/GiST** (full-text, JSON, geo), **BRIN** (huge, naturally ordered tables).
