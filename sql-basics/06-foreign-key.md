# Foreign Key

## Difficulty Level

* Beginner

## 1. Basic Definition

A **foreign key** is a column (or set of columns) in one table that **references the primary key** of another table, enforcing **referential integrity** — i.e., the referenced row must exist.

## 2. Simple Explanation

A foreign key is a link between two tables. If an `orders` table has a `customer_id` foreign key pointing to `customers`, the database refuses to let you create an order for a customer who doesn't exist. It keeps your data honest.

## 3. Why It Is Used

* To model **relationships** between tables (a customer *has* orders).
* To **prevent orphan records** (an order with no valid customer).
* To define **what happens** when a parent row is deleted/updated (cascade, restrict, set null).

## 4. Key Points

* The referenced column must be a **primary key** or **unique**.
* A foreign key value must either **match an existing parent** or be **NULL**.
* **Referential actions** control behavior on delete/update:

| Action | Effect on delete/update of parent |
|--------|-----------------------------------|
| `RESTRICT` / `NO ACTION` | Block if children exist (default) |
| `CASCADE` | Delete/update children too |
| `SET NULL` | Set child FK to NULL |
| `SET DEFAULT` | Set child FK to its default |

* A table can have **many** foreign keys.

## 5. Syntax

```sql
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
        ON DELETE CASCADE
        ON UPDATE RESTRICT
);
```

## 6. Example

```sql
-- This succeeds only if customer 1 exists
INSERT INTO orders (order_id, customer_id) VALUES (101, 1);

-- This fails: customer 999 doesn't exist
INSERT INTO orders (order_id, customer_id) VALUES (102, 999);
-- ERROR: foreign key constraint violation
```

## 7. Real World Use Case

* `order_items.order_id` → `orders.order_id`: deleting an order cascades to remove its items.
* `posts.user_id` → `users.user_id`: prevents posts attributed to non-existent users.

## 8. Interview Questions

1. **Q:** What is referential integrity?
   **A:** The guarantee that a foreign key value always points to an existing parent row (or is NULL).
2. **Q:** What does ON DELETE CASCADE do?
   **A:** Automatically deletes child rows when the referenced parent row is deleted.
3. **Q:** Can a foreign key be NULL?
   **A:** Yes, unless declared NOT NULL — a NULL means "no relationship yet."
4. **Q:** Can a foreign key reference a non-unique column?
   **A:** No — it must reference a primary key or a unique column.
5. **Q:** What is an orphan record?
   **A:** A child row whose foreign key points to a parent that no longer exists; FKs prevent this.

## 9. Common Mistakes

* ❌ Forgetting to index foreign key columns — many databases don't auto-index them (MySQL/InnoDB does, others may not), causing slow joins and lock contention.
* ❌ Using `ON DELETE CASCADE` carelessly and wiping out large data trees.
* ❌ Data type mismatch between FK and referenced PK (must match exactly).

## 10. Advanced Notes

* Foreign keys add a **write-time cost** (the DB checks the parent on every insert/update); some high-scale systems enforce integrity in the application layer instead and drop FKs for performance.
* In sharded/distributed databases, cross-shard foreign keys are often impossible, pushing integrity into application logic.
* Deferred constraints (PostgreSQL `DEFERRABLE INITIALLY DEFERRED`) let you violate FKs temporarily within a transaction and check at commit — useful for circular references.
