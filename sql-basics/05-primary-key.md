# Primary Key

## Difficulty Level

* Beginner

## 1. Basic Definition

A **primary key** is a column (or set of columns) that **uniquely identifies** each row in a table. It must be **unique** and **NOT NULL**, and each table can have only **one** primary key.

## 2. Simple Explanation

A primary key is like a person's unique ID number. No two people share it, and everyone must have one. In a table, it lets the database (and you) point to exactly one row with no ambiguity.

## 3. Why It Is Used

* To **uniquely identify** every record.
* To enable **relationships** — other tables reference it via foreign keys.
* To allow **fast lookups** (the DB automatically indexes the primary key).

## 4. Key Points

* Must be **unique** and **NOT NULL**.
* Only **one** primary key per table (but it can span multiple columns = **composite key**).
* Automatically creates a **unique index** (usually clustered).
* A **natural key** comes from real data (e.g., email); a **surrogate key** is artificial (e.g., auto-increment `id`).
* Surrogate keys are usually preferred (stable, compact, no business meaning).

## 5. Syntax

```sql
-- Single-column primary key
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email   VARCHAR(255)
);

-- Composite primary key
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT,
    PRIMARY KEY (order_id, product_id)
);
```

## 6. Example

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,  -- MySQL
    name        VARCHAR(100)
);
-- PostgreSQL: customer_id SERIAL PRIMARY KEY  (or GENERATED ALWAYS AS IDENTITY)
```

## 7. Real World Use Case

* `user_id` identifies each account; everything (orders, posts, payments) references it.
* In a `order_items` join table, the composite key `(order_id, product_id)` prevents the same product appearing twice in one order.

## 8. Interview Questions

1. **Q:** Can a primary key be NULL?
   **A:** No — primary keys must be NOT NULL.
2. **Q:** Difference between primary key and unique key?
   **A:** A table has one primary key (NOT NULL); it can have many unique keys, and unique keys may allow a single NULL (DB-dependent).
3. **Q:** Natural vs surrogate key?
   **A:** Natural keys derive from real attributes (email); surrogate keys are system-generated (auto-increment id). Surrogates are usually preferred.
4. **Q:** Can a primary key span multiple columns?
   **A:** Yes — that's a composite primary key.
5. **Q:** Does a primary key create an index?
   **A:** Yes, automatically — typically a clustered/unique index.

## 9. Common Mistakes

* ❌ Using a changeable value (like email or phone) as the primary key.
* ❌ Forgetting a primary key entirely, allowing duplicate rows.
* ❌ Making a composite key unnecessarily complex when a surrogate id is cleaner.

## 10. Advanced Notes

* In InnoDB (MySQL), the primary key **is** the clustered index — rows are physically stored in PK order, so a monotonically increasing key (auto-increment) reduces page splits.
* Random UUID primary keys can hurt insert performance due to page fragmentation; consider UUIDv7 or ULID for time-ordered uniqueness.
* The choice of primary key affects every secondary index size (they store the PK as the row pointer in InnoDB).
