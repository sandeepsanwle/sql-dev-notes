# CREATE DATABASE & CREATE TABLE

## Difficulty Level

* Beginner

## 1. Basic Definition

`CREATE DATABASE` and `CREATE TABLE` are **DDL (Data Definition Language)** statements used to define database structures: a database container and the tables (with columns, types, and constraints) inside it.

## 2. Simple Explanation

First you create a database (the filing cabinet), then you create tables inside it (the drawers), each with named columns (the labels) describing what data goes where.

## 3. Why It Is Used

* To **set up** the structure before storing any data.
* To define **columns, types, keys, and constraints** up front.
* To organize related tables under one database.

## 4. Key Points

* `CREATE DATABASE` makes a new, empty database.
* `CREATE TABLE` defines columns, data types, and constraints.
* Use `IF NOT EXISTS` to avoid errors if it already exists.
* DDL statements usually **auto-commit** (can't be rolled back in many systems).
* `CREATE TABLE ... AS SELECT` (CTAS) creates a table from a query.

## 5. Syntax

```sql
CREATE DATABASE [IF NOT EXISTS] db_name;

CREATE TABLE [IF NOT EXISTS] table_name (
    column1 datatype [constraints],
    column2 datatype [constraints],
    [table_constraints]
);
```

## 6. Example

```sql
CREATE DATABASE IF NOT EXISTS shop;
USE shop;  -- MySQL (PostgreSQL: connect with \c shop)

CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) UNIQUE,
    country     VARCHAR(50),
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create a table from a query (CTAS)
CREATE TABLE vip_customers AS
SELECT * FROM customers WHERE country = 'India';
```

## 7. Real World Use Case

* Setting up the schema during initial app development or migrations.
* Creating staging/reporting tables derived from production data via CTAS.

## 8. Interview Questions

1. **Q:** Can you roll back a CREATE TABLE?
   **A:** In most databases DDL auto-commits and can't be rolled back; PostgreSQL is an exception (DDL is transactional).
2. **Q:** What does IF NOT EXISTS do?
   **A:** Prevents an error if the object already exists, making scripts idempotent.
3. **Q:** What is CTAS?
   **A:** `CREATE TABLE AS SELECT` — creates and populates a table from a query result.
4. **Q:** Difference between CREATE TABLE and CREATE TEMPORARY TABLE?
   **A:** A temporary table exists only for the session/connection and is dropped automatically.
5. **Q:** How do you copy only the structure, not data?
   **A:** MySQL: `CREATE TABLE new LIKE old;` PostgreSQL: `CREATE TABLE new (LIKE old INCLUDING ALL);`.

## 9. Common Mistakes

* ❌ Forgetting to select/connect to the database before creating tables.
* ❌ Omitting primary keys and constraints, then retrofitting them later.
* ❌ Assuming DDL can be rolled back (it can't in MySQL).

## 10. Advanced Notes

* In MySQL, table options like `ENGINE=InnoDB`, `CHARSET=utf8mb4`, and `COLLATE` matter for behavior and performance.
* PostgreSQL DDL is fully transactional — you can wrap migrations in `BEGIN ... COMMIT` and roll back on error.
* For production, manage schema changes with **migration tools** (Flyway, Liquibase, Alembic, Prisma) rather than ad-hoc DDL, and beware locking impact of `ALTER TABLE` on large tables.
