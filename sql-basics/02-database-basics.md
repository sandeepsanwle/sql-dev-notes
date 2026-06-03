# Database Basics

## Difficulty Level

* Beginner

## 1. Basic Definition

A **database** is an organized collection of structured data, stored electronically and managed by software (a DBMS) that allows efficient storage, retrieval, and modification of that data.

## 2. Simple Explanation

A database is like a smart digital filing cabinet. Instead of papers in folders, you store data in tables. The "smart" part is that you can instantly search, sort, combine, and update millions of records — something impossible with paper.

## 3. Why It Is Used

* To **persist** data reliably (survives app restarts and crashes).
* To handle **concurrent** access by many users safely.
* To enforce **rules and integrity** (e.g., no two users with the same email).
* To **query** large volumes of data quickly.

## 4. Key Points

* **Types of databases:**

| Type | Model | Examples | Best For |
|------|-------|----------|----------|
| Relational (SQL) | Tables/rows | MySQL, PostgreSQL | Structured data, transactions |
| Document (NoSQL) | JSON-like docs | MongoDB | Flexible/nested data |
| Key-Value | Key → value | Redis, DynamoDB | Caching, sessions |
| Column-family | Wide columns | Cassandra | Big data, time-series |
| Graph | Nodes & edges | Neo4j | Relationships, networks |

* A **DBMS** (Database Management System) is the software that manages the database.
* Data is stored on disk but cached in memory (buffer pool) for speed.

## 5. Syntax

```sql
-- Databases are created and selected with DDL
CREATE DATABASE shop;
USE shop;          -- MySQL
-- \c shop         -- PostgreSQL (psql)
```

## 6. Example

```sql
CREATE DATABASE library;
-- Now you can create tables inside it, e.g., books, members, loans.
```

## 7. Real World Use Case

* **WhatsApp** stores messages and contacts in databases.
* **Banks** store accounts and transactions with strong integrity guarantees.
* **Netflix** stores viewing history, recommendations, and billing across multiple databases.

## 8. Interview Questions

1. **Q:** What is the difference between data and a database?
   **A:** Data is raw facts; a database is the organized, managed system that stores and lets you operate on that data.
2. **Q:** SQL vs NoSQL — when to use each?
   **A:** SQL for structured, relational data needing strong consistency and transactions; NoSQL for flexible schemas, huge scale, or specialized models (documents, graphs, key-value).
3. **Q:** What is persistence?
   **A:** Data remaining stored on durable media so it survives restarts and crashes.
4. **Q:** What is a buffer pool / cache?
   **A:** An in-memory area where the DBMS keeps frequently accessed data pages to avoid slow disk reads.
5. **Q:** Name three NoSQL database categories.
   **A:** Document, key-value, column-family, and graph.

## 9. Common Mistakes

* ❌ Thinking "database" and "table" are the same — a database *contains* many tables.
* ❌ Choosing NoSQL just because it's trendy, when relational integrity is actually needed.
* ❌ Storing files (images/videos) directly in the database instead of object storage + a reference.

## 10. Advanced Notes

* Databases provide **ACID** (relational) or **BASE** (many NoSQL) guarantees — a fundamental trade-off explored in [transactions-and-locking](../transactions-and-locking) and [system-design](../system-design).
* Storage engines (InnoDB, MyISAM, RocksDB) determine on-disk format, locking, and durability behavior.
* Modern systems are often **polyglot**: relational DB for orders, Redis for cache, Elasticsearch for search, all in one product.
