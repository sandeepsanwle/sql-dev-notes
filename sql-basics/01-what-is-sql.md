# What is SQL

## Difficulty Level

* Beginner

## 1. Basic Definition

**SQL (Structured Query Language)** is a standardized, declarative programming language used to store, retrieve, manipulate, and manage data in a **relational database management system (RDBMS)**.

## 2. Simple Explanation

Imagine a database is a huge, organized set of spreadsheets. SQL is the language you use to *talk* to those spreadsheets — to ask questions like "show me all customers from India" or to give commands like "add this new order." You describe **what** you want, and the database figures out **how** to get it (that's what "declarative" means).

## 3. Why It Is Used

* To **read** data (reports, dashboards, APIs).
* To **write** data (insert orders, update profiles, delete records).
* To **define** structure (create tables, set rules).
* To **control** access (grant/revoke permissions).
* It is the universal language across MySQL, PostgreSQL, SQL Server, Oracle, SQLite, and more.

## 4. Key Points

* SQL is **declarative**, not procedural — you say *what*, not *how*.
* SQL is divided into sublanguages:

| Sublanguage | Stands For | Commands | Purpose |
|-------------|-----------|----------|---------|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Define/change structure |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE` | Change data |
| **DQL** | Data Query Language | `SELECT` | Read data |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` | Permissions |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Transactions |

* SQL keywords are **case-insensitive** (`SELECT` = `select`), but data values are case-sensitive.
* Each statement typically ends with a semicolon `;`.
* SQL follows the **ANSI/ISO standard**, but each database adds its own *dialect* extensions.

## 5. Syntax

```sql
-- A basic SQL statement
SELECT column1, column2
FROM table_name
WHERE condition;
```

## 6. Example

```sql
-- Get the names and emails of all customers from India
SELECT name, email
FROM customers
WHERE country = 'India';
```

## 7. Real World Use Case

* A **banking app** uses SQL to fetch your account balance and record every transaction.
* An **e-commerce site** uses SQL to show products, store orders, and track inventory.
* **Analytics teams** write SQL to answer business questions like "what was revenue last quarter?"

## 8. Interview Questions

1. **Q:** Is SQL a programming language?
   **A:** It is a domain-specific, declarative language for managing relational data. It's Turing-complete in some dialects (with procedural extensions like PL/pgSQL), but core SQL is declarative.
2. **Q:** What is the difference between DDL and DML?
   **A:** DDL defines/changes the *structure* (tables, columns) and auto-commits; DML changes the *data* inside tables and can be rolled back within a transaction.
3. **Q:** Is SQL case-sensitive?
   **A:** Keywords and (usually) identifiers are case-insensitive, but string data comparisons depend on the column's collation.
4. **Q:** What does "declarative" mean in SQL?
   **A:** You specify the desired result, and the database's query optimizer decides the execution strategy.
5. **Q:** Name the SQL sublanguages.
   **A:** DDL, DML, DQL, DCL, and TCL.

## 9. Common Mistakes

* ❌ Forgetting the semicolon when running multiple statements.
* ❌ Confusing `DELETE` (DML, row-level, rollback-able) with `TRUNCATE` (DDL, removes all rows fast).
* ❌ Assuming SQL syntax is identical across databases — dialects differ (e.g., `LIMIT` vs `TOP` vs `FETCH FIRST`).

## 10. Advanced Notes

* The SQL standard is maintained by ANSI/ISO; major versions include SQL-92, SQL:1999 (CTEs, triggers), SQL:2003 (window functions), and SQL:2016 (JSON, row pattern matching).
* "Declarative" relies on a **query optimizer** that builds an execution plan; the same query can run in radically different ways depending on indexes and statistics.
* Procedural extensions (T-SQL, PL/pgSQL, PL/SQL) add loops, variables, and control flow on top of standard SQL.
