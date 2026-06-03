# Subqueries

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **subquery** (inner/nested query) is a query embedded inside another SQL statement. It can appear in `SELECT`, `FROM`, `WHERE`, or `HAVING`, and returns a scalar, a row, a column, or a table.

## 2. Simple Explanation

A subquery is a question inside a question. "Show customers who spent more than the *average*" needs two steps: first compute the average (subquery), then compare each customer to it (outer query).

## 3. Why It Is Used

* To use the result of one query as input to another.
* To filter based on aggregates or other tables.
* To build derived tables for further querying.

## 4. Key Points

* **Types by result shape:**
  - **Scalar** — returns one value (`= (SELECT ...)`).
  - **Column/list** — returns one column (`IN (SELECT ...)`).
  - **Row** — returns one row.
  - **Table (derived)** — used in `FROM` (must be aliased).
* **Placement:** `SELECT`, `FROM`, `WHERE`, `HAVING`.
* **Correlated** subqueries reference the outer query (covered separately).
* Often interchangeable with **JOINs** or **CTEs** — choose for clarity/performance.

## 5. Syntax

```sql
-- Scalar in WHERE
SELECT * FROM orders WHERE amount > (SELECT AVG(amount) FROM orders);

-- List with IN
SELECT * FROM customers WHERE customer_id IN (SELECT customer_id FROM orders);

-- Derived table in FROM
SELECT t.country, t.total
FROM (SELECT country, SUM(amount) AS total FROM orders GROUP BY country) t
WHERE t.total > 1000;
```

## 6. Example

```sql
-- Customers who spent above the overall average order amount
SELECT name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    GROUP BY customer_id
    HAVING SUM(amount) > (SELECT AVG(amount) FROM orders)
);
```

## 7. Real World Use Case

* "Products priced above category average."
* "Users who placed an order last month" via `IN (subquery)`.
* Pre-aggregating in a derived table before joining.

## 8. Interview Questions

1. **Q:** Where can subqueries appear?
   **A:** In `SELECT`, `FROM` (derived table), `WHERE`, and `HAVING`.
2. **Q:** Scalar vs correlated subquery?
   **A:** Scalar returns one value and runs once; correlated references the outer row and runs per outer row.
3. **Q:** Subquery vs JOIN — which is faster?
   **A:** Depends on the optimizer; many subqueries are rewritten internally as joins. Test with `EXPLAIN`.
4. **Q:** Why must a derived table have an alias?
   **A:** The SQL standard requires it to reference its columns.
5. **Q:** What's the NOT IN + NULL danger in subqueries?
   **A:** If the subquery returns any NULL, `NOT IN` yields no rows; use `NOT EXISTS`.

## 9. Common Mistakes

* ❌ Scalar subquery returning more than one row (error).
* ❌ `NOT IN` with NULLs in the subquery result.
* ❌ Deeply nested subqueries that a CTE would make far more readable.

## 10. Advanced Notes

* Modern optimizers **unnest/decorrelate** many subqueries into joins or semi-joins automatically.
* Derived tables vs CTEs: CTEs improve readability and can be referenced multiple times; in some engines CTEs were an optimization fence (older PostgreSQL) — modern versions inline them.
* `IN` vs `EXISTS`: `EXISTS` can short-circuit and is often preferable for large/correlated checks.
