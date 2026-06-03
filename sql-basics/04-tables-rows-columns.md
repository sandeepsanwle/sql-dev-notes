# Tables, Rows & Columns

## Difficulty Level

* Beginner

## 1. Basic Definition

A **table** (relation) is a structured set of data organized into **rows** (records/tuples) and **columns** (fields/attributes). Each column has a name and a data type; each row represents a single entity instance.

## 2. Simple Explanation

Think of a table like a spreadsheet:

* **Columns** are the headings (e.g., `name`, `email`, `age`) — they define *what kind* of data.
* **Rows** are the individual entries (e.g., one customer) — they hold *actual* data.
* A single **cell** is the value where a row and column meet.

## 3. Why It Is Used

* Tables give data a **consistent shape** so every record has the same fields.
* They enable **querying, filtering, and joining**.
* Columns enforce **types and rules** (e.g., age must be a number).

## 4. Key Points

* A table has a fixed set of **columns**; rows can grow indefinitely.
* Each column has a **data type** and optional **constraints**.
* Row order is **not guaranteed** unless you use `ORDER BY`.
* A well-designed table represents **one entity** (customers, orders, products).
* The number of columns = **degree**; the number of rows = **cardinality**.

## 5. Syntax

```sql
CREATE TABLE table_name (
    column1  datatype  [constraints],
    column2  datatype  [constraints]
);
```

## 6. Example

```sql
CREATE TABLE students (
    student_id  INT PRIMARY KEY,   -- column
    name        VARCHAR(100),      -- column
    grade       CHAR(1)            -- column
);

INSERT INTO students VALUES (1, 'Asha', 'A');  -- a row
INSERT INTO students VALUES (2, 'Ravi', 'B');  -- a row
```

| student_id | name | grade |
|-----------|------|-------|
| 1 | Asha | A |
| 2 | Ravi | B |

## 7. Real World Use Case

* A `users` table stores every app user (one row each).
* A `transactions` table stores every payment.
* Columns like `created_at` let you analyze data over time.

## 8. Interview Questions

1. **Q:** What is a tuple?
   **A:** A row — a single record in a table.
2. **Q:** What is the degree and cardinality of a table?
   **A:** Degree = number of columns; cardinality = number of rows.
3. **Q:** Is row order guaranteed in SQL?
   **A:** No. You must use `ORDER BY` to guarantee ordering.
4. **Q:** What's the difference between an attribute and a record?
   **A:** Attribute = column (a property); record = row (one instance).
5. **Q:** Can two rows be completely identical?
   **A:** In pure relational theory no (a relation is a set), but in practice tables without a primary key/unique constraint can have duplicate rows.

## 9. Common Mistakes

* ❌ Mixing multiple entities in one table (storing orders inside the customer table).
* ❌ Relying on insertion order instead of `ORDER BY`.
* ❌ Using a generic column like `data` to dump unstructured values.

## 10. Advanced Notes

* Physically, rows are stored in **pages/blocks** (commonly 8KB or 16KB); understanding this is key to indexing and performance.
* Wide tables with many columns can hurt performance due to row size; consider vertical partitioning.
* In columnar databases (e.g., for analytics), data is stored by **column** rather than by **row**, dramatically speeding up aggregations.
