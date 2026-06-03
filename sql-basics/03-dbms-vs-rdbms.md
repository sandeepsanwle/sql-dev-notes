# DBMS vs RDBMS

## Difficulty Level

* Beginner

## 1. Basic Definition

A **DBMS (Database Management System)** is software to store and manage data. An **RDBMS (Relational DBMS)** is a specialized DBMS that stores data in **related tables** and enforces relationships using keys, following the relational model defined by E.F. Codd.

## 2. Simple Explanation

All RDBMS are DBMS, but not all DBMS are RDBMS. A plain DBMS just stores data (sometimes as files or unrelated collections). An RDBMS stores data in tables that can be **linked together** with keys, so you can ask questions that span multiple tables.

## 3. Why It Is Used

* RDBMS is used when data is **structured and related** (customers → orders → products).
* It guarantees **data integrity** and supports powerful **JOINs** across tables.
* Plain/file DBMS may be used for simple, flat, single-file storage.

## 4. Key Points

| Feature | DBMS | RDBMS |
|---------|------|-------|
| Data storage | Files or unstructured | Tables (rows & columns) |
| Relationships | Not supported / manual | Supported via keys |
| Normalization | No | Yes |
| Multiple users | Limited | Strong concurrency support |
| Constraints | Minimal | PK, FK, UNIQUE, CHECK |
| ACID | Often not full | Full ACID support |
| Examples | File systems, early dBASE | MySQL, PostgreSQL, Oracle, SQL Server |

* RDBMS uses **SQL** as its standard language.
* Relationships are enforced with **primary** and **foreign keys**.

## 5. Syntax

```sql
-- RDBMS lets you relate tables with foreign keys
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id)  -- the relationship
);
```

## 6. Example

```sql
-- Because tables are related, we can JOIN them (only possible in RDBMS)
SELECT c.name, o.order_id, o.amount
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id;
```

## 7. Real World Use Case

* **Banking, ERP, CRM, e-commerce** systems use RDBMS because data is highly relational and integrity is critical.
* Simple embedded config storage might use a lightweight DBMS without relationships.

## 8. Interview Questions

1. **Q:** Is every DBMS an RDBMS?
   **A:** No. Every RDBMS is a DBMS, but a DBMS may not support the relational model, keys, or JOINs.
2. **Q:** What makes a database "relational"?
   **A:** Data is stored in tables (relations), rows are uniquely identified, and tables are linked via keys following the relational model.
3. **Q:** Does RDBMS support ACID?
   **A:** Yes, full ACID compliance is a defining feature.
4. **Q:** Give two RDBMS examples and one non-relational example.
   **A:** RDBMS: MySQL, PostgreSQL. Non-relational: MongoDB (document store).
5. **Q:** Who proposed the relational model?
   **A:** Edgar F. Codd (IBM, 1970).

## 9. Common Mistakes

* ❌ Calling MongoDB an RDBMS — it's a document NoSQL database.
* ❌ Believing DBMS and RDBMS are interchangeable terms.
* ❌ Thinking relationships are automatic — you must define foreign keys.

## 10. Advanced Notes

* "NewSQL" systems (CockroachDB, Google Spanner) provide relational + horizontal scaling, blurring old boundaries.
* The relational model is grounded in **set theory and relational algebra**; operations like selection, projection, and join map directly to SQL.
* Some "multi-model" databases (e.g., PostgreSQL with JSONB) act as both relational and document stores.
