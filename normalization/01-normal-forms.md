# Normal Forms (1NF, 2NF, 3NF, BCNF)

## Difficulty Level

* Intermediate

## 1. Basic Definition

**Normalization** is the process of structuring relational tables to minimize redundancy and dependency by organizing columns into well-defined relations that satisfy progressively stricter rules called **normal forms** (1NF → 2NF → 3NF → BCNF).

## 2. Simple Explanation

Normalization means "store each fact once, in the right place." Instead of repeating a customer's name in every order row, you store it once in a `customers` table and link orders to it. This prevents inconsistencies and saves space.

## 3. Why It Is Used

* To eliminate **insertion, update, and deletion anomalies**.
* To reduce **redundant data**.
* To improve **data integrity** and consistency.

## 4. Key Points

| Normal Form | Rule (plain English) |
|-------------|----------------------|
| **1NF** | Atomic values only — no repeating groups or arrays in a cell; each row unique. |
| **2NF** | 1NF **+** no partial dependency — non-key columns depend on the *whole* composite key. |
| **3NF** | 2NF **+** no transitive dependency — non-key columns depend only on the key, not other non-key columns. |
| **BCNF** | Stronger 3NF — every determinant must be a candidate key. |

* Key concepts: **functional dependency**, **candidate key**, **partial** vs **transitive** dependency.
* Most OLTP systems aim for **3NF** (a good practical default).

## 5. Syntax

Normalization is a *design* technique, not a command. Example transformation:

```sql
-- Unnormalized (bad): repeating product columns + redundant customer name
-- orders(order_id, customer_name, product1, product2, product3)

-- Normalized (3NF)
CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE orders     (order_id INT PRIMARY KEY, customer_id INT REFERENCES customers);
CREATE TABLE order_items(order_id INT, product_id INT, qty INT,
                         PRIMARY KEY (order_id, product_id));
```

## 6. Example

```text
1NF problem:  phone_numbers = "555-1, 555-2"  → split into rows in a phones table
2NF problem:  order_items(order_id, product_id, product_name)
              product_name depends only on product_id (part of key) → move to products
3NF problem:  employees(emp_id, dept_id, dept_name)
              dept_name depends on dept_id (non-key) → move to departments
```

## 7. Real World Use Case

* E-commerce: separate `customers`, `orders`, `order_items`, `products` so a product's price/name lives in one place.
* HR systems: `employees`, `departments`, `salaries` to avoid duplicating department info.

## 8. Interview Questions

1. **Q:** What is 1NF?
   **A:** Each cell holds a single atomic value (no repeating groups/arrays), and each row is unique.
2. **Q:** Difference between 2NF and 3NF?
   **A:** 2NF removes partial dependencies on a composite key; 3NF removes transitive dependencies (non-key → non-key).
3. **Q:** What is a functional dependency?
   **A:** When one column's value determines another's (A → B). Normalization removes "bad" dependencies.
4. **Q:** BCNF vs 3NF?
   **A:** BCNF is stricter: every determinant must be a candidate key; it handles certain edge cases 3NF allows.
5. **Q:** Which normal form do most apps target?
   **A:** 3NF — a practical balance of integrity and simplicity.

## 9. Common Mistakes

* ❌ Storing comma-separated values in one column (violates 1NF).
* ❌ Over-normalizing to the point of excessive joins for simple reads.
* ❌ Confusing partial (2NF) and transitive (3NF) dependencies.

## 10. Advanced Notes

* Higher forms exist: **4NF** (multi-valued dependencies), **5NF** (join dependencies), and **6NF** (temporal/data-warehouse niche).
* Normalization optimizes **writes/integrity**; analytics/reporting often **denormalize** (star schema) for read speed — see [denormalization](./02-denormalization.md).
* BCNF decomposition can sometimes lose dependency preservation; 3NF guarantees both lossless join and dependency preservation.
