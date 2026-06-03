# Relationships (1:1, 1:N, M:N)

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **relationship** defines how rows in one table associate with rows in another. The three cardinalities are **one-to-one (1:1)**, **one-to-many (1:N)**, and **many-to-many (M:N)**, implemented using primary and foreign keys.

## 2. Simple Explanation

* **1:1** — each A has exactly one B (a user ↔ one profile).
* **1:N** — one A has many B (a customer has many orders).
* **M:N** — many A relate to many B (students ↔ courses), needing a bridge table.

## 3. Why It Is Used

* To accurately model real-world associations.
* To enforce integrity and avoid duplication.
* To enable correct joins.

## 4. Key Points

| Type | How to implement |
|------|------------------|
| **1:1** | FK with a UNIQUE constraint (or shared PK) on one side |
| **1:N** | FK on the "many" side pointing to the "one" side |
| **M:N** | A junction table with FKs to both, often a composite PK |

* The FK always lives on the **"many"** side in 1:N.
* M:N **always** needs a junction/associative table.
* 1:1 is often used to split rarely used columns or for security separation.

## 5. Syntax

```sql
-- 1:N — orders belong to one customer
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id)  -- FK on "many" side
);

-- M:N — students and courses via enrollments
CREATE TABLE enrollments (
    student_id INT REFERENCES students(student_id),
    course_id  INT REFERENCES courses(course_id),
    PRIMARY KEY (student_id, course_id)
);

-- 1:1 — user and profile
CREATE TABLE profiles (
    user_id INT PRIMARY KEY REFERENCES users(user_id),  -- unique by PK
    bio     TEXT
);
```

## 6. Example

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : has
    COURSE  ||--o{ ENROLLMENT : has
    USER    ||--|| PROFILE    : owns
    CUSTOMER ||--o{ ORDER     : places
```

## 7. Real World Use Case

* 1:1 — `users` ↔ `user_settings`.
* 1:N — `authors` → `books`.
* M:N — `movies` ↔ `actors` via `movie_cast`.

## 8. Interview Questions

1. **Q:** Where does the foreign key go in a 1:N relationship?
   **A:** On the "many" side, referencing the "one" side's primary key.
2. **Q:** How do you implement many-to-many?
   **A:** With a junction table containing foreign keys to both tables.
3. **Q:** Why use a 1:1 relationship instead of one big table?
   **A:** To separate optional/large/sensitive columns, improve performance, or enforce access control.
4. **Q:** How do you enforce 1:1?
   **A:** Put a UNIQUE (or PRIMARY KEY) constraint on the foreign key.
5. **Q:** Can a junction table have extra columns?
   **A:** Yes — e.g., `enrollments.grade` or `order_items.quantity`.

## 9. Common Mistakes

* ❌ Putting the FK on the "one" side in a 1:N.
* ❌ Trying to model M:N without a junction table (duplicates/array columns).
* ❌ Forgetting the UNIQUE constraint that makes a relationship 1:1.

## 10. Advanced Notes

* Junction tables frequently carry attributes (quantity, role, timestamp), becoming first-class entities ("associative entities").
* Self-referencing relationships (employee → manager) model hierarchies (1:N to the same table).
* In NoSQL, 1:N is often modeled by **embedding** (child docs inside parent) vs **referencing** — a key MongoDB design decision.
