# CTE (Common Table Expressions)

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **CTE** is a temporary, named result set defined with the `WITH` keyword that exists only for the duration of a single statement. **Recursive CTEs** can reference themselves to traverse hierarchies.

## 2. Simple Explanation

A CTE is like creating a temporary, named "scratch table" at the top of your query, then using it below. It makes complex queries readable by breaking them into named steps.

## 3. Why It Is Used

* To **improve readability** of complex queries (named building blocks).
* To **reuse** a subquery multiple times in one statement.
* To handle **recursion** (org charts, trees, graph traversal).

## 4. Key Points

* Defined with `WITH name AS (SELECT ...)`.
* Scope is the **single** statement that follows.
* Multiple CTEs separated by commas; later ones can reference earlier ones.
* **Recursive CTE** = anchor member `UNION ALL` recursive member, with a termination condition.
* Cleaner alternative to nested subqueries.

## 5. Syntax

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT * FROM cte_name;

-- Recursive
WITH RECURSIVE cte AS (
    SELECT ... -- anchor (base case)
    UNION ALL
    SELECT ... FROM cte JOIN ... -- recursive step
)
SELECT * FROM cte;
```

## 6. Example

```sql
-- Non-recursive: top spenders
WITH spend AS (
    SELECT customer_id, SUM(amount) AS total
    FROM orders
    GROUP BY customer_id
)
SELECT c.name, s.total
FROM spend s
JOIN customers c ON c.customer_id = s.customer_id
WHERE s.total > 1000;

-- Recursive: full management chain
WITH RECURSIVE chain AS (
    SELECT emp_id, name, manager_id, 1 AS level
    FROM employees WHERE emp_id = 7        -- start
    UNION ALL
    SELECT e.emp_id, e.name, e.manager_id, c.level + 1
    FROM employees e
    JOIN chain c ON e.emp_id = c.manager_id
)
SELECT * FROM chain;
```

## 7. Real World Use Case

* Multi-step analytics broken into readable stages.
* Org charts, category trees, bill-of-materials (recursive).
* Graph/path traversal (who reports to whom, folder hierarchies).

## 8. Interview Questions

1. **Q:** What is a CTE and its scope?
   **A:** A named temporary result set (`WITH`) usable only within the single following statement.
2. **Q:** CTE vs subquery?
   **A:** CTEs are more readable and reusable within the statement; semantically often similar. Recursive logic requires a CTE.
3. **Q:** What are the parts of a recursive CTE?
   **A:** An anchor (base) member, `UNION ALL`, a recursive member referencing the CTE, and a termination condition.
4. **Q:** Can a CTE be referenced multiple times?
   **A:** Yes, within the same statement.
5. **Q:** Is a CTE always materialized?
   **A:** Depends on the engine — modern PostgreSQL inlines non-recursive CTEs by default (use `MATERIALIZED` to force caching); MySQL may materialize.

## 9. Common Mistakes

* ❌ Infinite recursion (missing/incorrect termination) — use `UNION ALL` carefully and cap depth.
* ❌ Expecting a CTE to persist across statements (it doesn't).
* ❌ Assuming CTEs are always faster than subqueries.

## 10. Advanced Notes

* Older PostgreSQL treated CTEs as **optimization fences** (always materialized); v12+ inlines them unless `MATERIALIZED` is specified.
* Add a depth guard in recursion (`WHERE level < 100`) to prevent runaway queries on cyclic data.
* Recursive CTEs can implement graph algorithms (shortest path, transitive closure) directly in SQL.
