# Self Join

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **self join** is a join where a table is joined **to itself**, using table aliases to treat it as two separate tables. It models hierarchical or comparative relationships within one table.

## 2. Simple Explanation

Sometimes a table refers to itself — like an `employees` table where each row has a `manager_id` pointing to another employee. To show each employee *with their manager's name*, you join the table to itself.

## 3. Why It Is Used

* To resolve **hierarchies** (employee → manager, category → parent category).
* To **compare rows within the same table** (e.g., find pairs).
* To find duplicates or sequential relationships.

## 4. Key Points

* Requires **two aliases** for the same table.
* Can be inner or outer (use `LEFT JOIN` to keep top-level rows like CEO with no manager).
* The join condition relates one alias's column to another's.

## 5. Syntax

```sql
SELECT a.col, b.col
FROM table a
JOIN table b ON a.related_id = b.id;
```

## 6. Example

```sql
-- Each employee with their manager's name
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

| employee | manager |
|----------|---------|
| Asha | Ravi |
| Ravi | (NULL — CEO) |

## 7. Real World Use Case

* Org charts (employee/manager).
* Category trees (subcategory → parent).
* Find customers in the same city as another customer.

## 8. Interview Questions

1. **Q:** What is a self join?
   **A:** Joining a table to itself using aliases to model intra-table relationships.
2. **Q:** Why use LEFT JOIN in an employee/manager self join?
   **A:** To include top-level rows (e.g., CEO) whose `manager_id` is NULL.
3. **Q:** Can you self join more than twice?
   **A:** Yes, but deep hierarchies are better handled with recursive CTEs.
4. **Q:** How do you find duplicate emails with a self join?
   **A:** `JOIN ON a.email = b.email AND a.id < b.id`.
5. **Q:** Are aliases mandatory in a self join?
   **A:** Yes — to distinguish the two instances of the table.

## 9. Common Mistakes

* ❌ Forgetting aliases (ambiguous columns / errors).
* ❌ Using inner join and losing top-of-hierarchy rows.
* ❌ Self-joining repeatedly for deep trees instead of using a recursive CTE.

## 10. Advanced Notes

* For arbitrary-depth hierarchies (full org tree, bill of materials), use **recursive CTEs** (`WITH RECURSIVE`) instead of repeated self joins.
* Comparative self joins (`a.id < b.id`) avoid duplicate/mirror pairs and self-matches.
* Self joins on large tables need indexes on both the join columns to stay performant.
