# SELECT

## Difficulty Level

* Beginner

## 1. Basic Definition

`SELECT` is the **DQL** statement used to **retrieve (query) data** from one or more tables, returning a result set of rows and columns.

## 2. Simple Explanation

`SELECT` is how you *ask questions* of your data: "Show me these columns from this table that match these conditions." It's the most-used SQL statement by far.

## 3. Why It Is Used

* To read and display data (reports, dashboards, API responses).
* To compute values (sums, averages, derived columns).
* To feed other statements (subqueries, CTAS, inserts).

## 4. Key Points

* `SELECT *` returns all columns; naming columns explicitly is preferred in production.
* You can compute **expressions** and **aliases** in the select list.
* Combine with `WHERE`, `GROUP BY`, `ORDER BY`, `LIMIT` to shape results.
* Logical execution order: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`.

## 5. Syntax

```sql
SELECT [DISTINCT] column1, column2, expression AS alias
FROM table_name
[WHERE condition]
[GROUP BY ...]
[HAVING ...]
[ORDER BY ...]
[LIMIT n];
```

## 6. Example

```sql
SELECT name, email, amount * 1.18 AS amount_with_tax
FROM orders
WHERE status = 'paid'
ORDER BY amount DESC
LIMIT 10;
```

## 7. Real World Use Case

* Power an API endpoint `/orders` returning recent paid orders.
* Build a "top 10 customers" dashboard widget.

## 8. Interview Questions

1. **Q:** Why avoid `SELECT *` in production?
   **A:** It fetches unnecessary columns (more IO/network), breaks when schema changes, and can't use covering indexes effectively.
2. **Q:** Can you use a SELECT alias in the WHERE clause?
   **A:** No — `WHERE` runs before `SELECT`. Use it in `ORDER BY` (runs after) or repeat the expression / use a subquery.
3. **Q:** What is a result set?
   **A:** The rows and columns returned by a query.
4. **Q:** How do you return a constant or computed value?
   **A:** Put an expression in the select list, e.g., `SELECT 1`, `SELECT price * qty AS total`.
5. **Q:** Does SELECT modify data?
   **A:** No, it only reads (unless combined with `INSERT ... SELECT` or `SELECT ... FOR UPDATE` locking).

## 9. Common Mistakes

* ❌ Using `SELECT *` then complaining about performance.
* ❌ Expecting a default sort order (there is none without `ORDER BY`).
* ❌ Referencing a select alias in `WHERE`.

## 10. Advanced Notes

* `SELECT ... FOR UPDATE` / `FOR SHARE` locks rows for pessimistic concurrency control.
* The optimizer may reorder operations internally; the *logical* order defines semantics, not physical execution.
* Covering indexes can satisfy a `SELECT` entirely from the index without touching the table (index-only scan).
