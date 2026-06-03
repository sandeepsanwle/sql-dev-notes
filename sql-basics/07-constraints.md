# Constraints

## Difficulty Level

* Beginner

## 1. Basic Definition

**Constraints** are rules enforced on table columns to guarantee the **accuracy, validity, and integrity** of the data. They are checked automatically by the database on every insert/update.

## 2. Simple Explanation

Constraints are the "rules of the table." For example: "email must be unique," "age can't be empty," "salary must be positive." The database rejects any data that breaks these rules, so bad data never gets in.

## 3. Why It Is Used

* To **prevent invalid data** at the source.
* To **enforce business rules** (e.g., quantity ≥ 0).
* To maintain **relationships and uniqueness**.

## 4. Key Points

| Constraint | Meaning |
|------------|---------|
| `NOT NULL` | Column must have a value |
| `UNIQUE` | No duplicate values allowed |
| `PRIMARY KEY` | Unique + NOT NULL (row identity) |
| `FOREIGN KEY` | Must match a parent row |
| `CHECK` | Value must satisfy a condition |
| `DEFAULT` | Value used when none is supplied |

* Constraints can be **column-level** or **table-level**.
* You can **name** constraints for clearer error messages and easier dropping.

## 5. Syntax

```sql
CREATE TABLE employees (
    emp_id    INT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    email     VARCHAR(255) UNIQUE,
    age       INT CHECK (age >= 18),
    status    VARCHAR(20) DEFAULT 'active',
    dept_id   INT,
    CONSTRAINT fk_dept FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);
```

## 6. Example

```sql
INSERT INTO employees (emp_id, name, age) VALUES (1, 'Maya', 25);   -- OK, status defaults to 'active'
INSERT INTO employees (emp_id, name, age) VALUES (2, NULL, 30);     -- FAILS: name NOT NULL
INSERT INTO employees (emp_id, name, age) VALUES (3, 'Sam', 16);    -- FAILS: CHECK age >= 18
```

## 7. Real World Use Case

* `UNIQUE` on email prevents duplicate signups.
* `CHECK (price >= 0)` prevents negative prices.
* `DEFAULT CURRENT_TIMESTAMP` auto-fills `created_at`.

## 8. Interview Questions

1. **Q:** Difference between PRIMARY KEY and UNIQUE constraint?
   **A:** PRIMARY KEY is one per table and NOT NULL; UNIQUE can be many and may allow a NULL.
2. **Q:** What does a CHECK constraint do?
   **A:** Validates that a column value meets a boolean condition before allowing the write.
3. **Q:** Can you add a constraint to an existing table?
   **A:** Yes, with `ALTER TABLE ... ADD CONSTRAINT ...`.
4. **Q:** What's the benefit of naming constraints?
   **A:** Clear error messages and the ability to drop/alter them by name later.
5. **Q:** Does DEFAULT apply on UPDATE?
   **A:** No — DEFAULT only applies on INSERT when the column is omitted.

## 9. Common Mistakes

* ❌ Relying only on application validation and skipping DB constraints.
* ❌ Forgetting that `UNIQUE` may allow multiple NULLs (DB-dependent).
* ❌ Adding a NOT NULL column without a default to a populated table (fails).

## 10. Advanced Notes

* `CHECK` constraints can reference multiple columns (e.g., `CHECK (end_date >= start_date)`).
* PostgreSQL supports **exclusion constraints** (e.g., no overlapping time ranges) via `EXCLUDE USING gist`.
* Constraints are part of the schema's **declarative integrity**, which the optimizer can also use (e.g., a `CHECK` may enable constraint exclusion in partitioning).
