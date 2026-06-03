# Correlated Subqueries

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

A **correlated subquery** is a subquery that **references columns from the outer query**, so it must be (logically) re-evaluated **once per outer row**.

## 2. Simple Explanation

A normal subquery runs once. A correlated subquery depends on each outer row — like asking, for *every* employee, "is this person's salary above their own department's average?" The inner query changes based on the current outer row.

## 3. Why It Is Used

* To compare each row against a **row-specific** aggregate or condition.
* To express "for each X, check related Y" logic.
* Common with `EXISTS` for existence checks.

## 4. Key Points

* References an outer table alias inside the subquery.
* Logically executes per outer row (optimizers may rewrite it).
* Frequently paired with `EXISTS` / `NOT EXISTS`.
* Can often be rewritten as a JOIN or window function for performance.

## 5. Syntax

```sql
SELECT *
FROM outer_table o
WHERE column > (
    SELECT AVG(i.column)
    FROM inner_table i
    WHERE i.group_id = o.group_id   -- references outer row
);
```

## 6. Example

```sql
-- Employees earning more than their department's average
SELECT e.name, e.salary, e.dept_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id    -- correlation
);
```

## 7. Real World Use Case

* "Orders larger than the customer's own average order."
* "Products priced above their category's average."
* `WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` — customers with at least one order.

## 8. Interview Questions

1. **Q:** What makes a subquery "correlated"?
   **A:** It references a column from the outer query, so it depends on each outer row.
2. **Q:** Performance concern with correlated subqueries?
   **A:** Logically runs per outer row; can be slow on large datasets unless the optimizer rewrites it or indexes exist.
3. **Q:** How can you often optimize one?
   **A:** Rewrite as a JOIN with aggregation, or use a window function.
4. **Q:** Why is EXISTS efficient with correlation?
   **A:** It stops at the first matching row instead of computing a full result.
5. **Q:** Correlated vs non-correlated subquery execution?
   **A:** Non-correlated runs once; correlated is evaluated per outer row.

## 9. Common Mistakes

* ❌ Forgetting the correlation condition (turns it into a constant subquery).
* ❌ Using correlated subqueries where a window function is far faster.
* ❌ Not indexing the correlated column, causing repeated full scans.

## 10. Advanced Notes

* Window functions (`AVG(salary) OVER (PARTITION BY dept_id)`) usually outperform correlated subqueries because they compute the aggregate once in a single pass.
* Optimizers may **decorrelate** the subquery into a join/group-by; check `EXPLAIN` to see what actually runs.
* `EXISTS` correlated subqueries become **semi-joins** internally — efficient existence checks.
