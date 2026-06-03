# 🟢 SQL Basics

> The foundation. Master this section and you can read and write everyday SQL with confidence.

## 📚 Topics in This Section

| # | Topic | What You'll Learn |
|---|-------|-------------------|
| 1 | [What is SQL](./01-what-is-sql.md) | The language, sublanguages (DDL/DML/DCL/TCL) |
| 2 | [Database Basics](./02-database-basics.md) | What a database is, types of databases |
| 3 | [DBMS vs RDBMS](./03-dbms-vs-rdbms.md) | Core difference, examples |
| 4 | [Tables, Rows & Columns](./04-tables-rows-columns.md) | The grid model of relational data |
| 5 | [Primary Key](./05-primary-key.md) | Unique row identity |
| 6 | [Foreign Key](./06-foreign-key.md) | Relationships & referential integrity |
| 7 | [Constraints](./07-constraints.md) | NOT NULL, UNIQUE, CHECK, DEFAULT |
| 8 | [Data Types](./08-data-types.md) | Numeric, string, date/time, JSON |
| 9 | [CREATE DATABASE & TABLE](./09-create-database-and-table.md) | DDL to build structures |
| 10 | [INSERT, UPDATE, DELETE](./10-insert-update-delete.md) | Writing & changing data (DML) |
| 11 | [SELECT](./11-select.md) | Reading data |
| 12 | [WHERE](./12-where.md) | Filtering rows |
| 13 | [ORDER BY](./13-order-by.md) | Sorting results |
| 14 | [GROUP BY](./14-group-by.md) | Grouping rows |
| 15 | [HAVING](./15-having.md) | Filtering groups |
| 16 | [DISTINCT](./16-distinct.md) | Removing duplicates |
| 17 | [LIMIT](./17-limit.md) | Restricting result size |
| 18 | [ALIAS](./18-alias.md) | Renaming columns & tables |
| 19 | [Operators](./19-operators.md) | Comparison, logical, arithmetic |
| 20 | [Aggregate Functions](./20-aggregate-functions.md) | COUNT, SUM, AVG, MIN, MAX |
| 21 | [NULL Handling](./21-null-handling.md) | The three-valued logic gotcha |

## 🧠 The Logical Query Processing Order

SQL is **written** in one order but **executed** in another. Memorize this — it explains *why* you can't use a `SELECT` alias in `WHERE`, but you can in `ORDER BY`.

```mermaid
flowchart TD
    A[FROM / JOIN] --> B[WHERE]
    B --> C[GROUP BY]
    C --> D[HAVING]
    D --> E[SELECT]
    E --> F[DISTINCT]
    F --> G[ORDER BY]
    G --> H[LIMIT / OFFSET]
```

| Written Order | Execution Order |
|---------------|-----------------|
| SELECT | 5 |
| FROM | 1 |
| WHERE | 2 |
| GROUP BY | 3 |
| HAVING | 4 |
| ORDER BY | 6 |
| LIMIT | 7 |

## 🗂️ Sample Schema Used in Examples

Most examples in this repo use a small e-commerce schema:

```sql
CREATE TABLE customers (
    customer_id   INT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(255) UNIQUE,
    country       VARCHAR(50),
    created_at    DATE
);

CREATE TABLE orders (
    order_id      INT PRIMARY KEY,
    customer_id   INT REFERENCES customers(customer_id),
    amount        DECIMAL(10,2),
    status        VARCHAR(20),
    order_date    DATE
);
```

➡️ **Next:** start with [What is SQL](./01-what-is-sql.md), then continue in order.
