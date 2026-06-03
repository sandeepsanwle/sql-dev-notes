# Views

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **view** is a named, stored `SELECT` query that behaves like a **virtual table**. It contains no data itself; it computes its rows from underlying base tables each time it's queried.

## 2. Simple Explanation

A view is a saved query you can use like a table. Instead of rewriting a complex join every time, you create a view once and then `SELECT * FROM that_view`.

## 3. Why It Is Used

* To **simplify** complex queries (hide joins/logic).
* To **restrict access** (expose only certain columns/rows — security).
* To provide a **stable interface** even if base tables change.

## 4. Key Points

* A standard view stores no data — it's re-evaluated on each query.
* **Updatable views** allow `INSERT/UPDATE/DELETE` if simple (single table, no aggregates).
* **Materialized views** store results physically and must be refreshed (see Advanced).
* Views can be built on other views.
* `WITH CHECK OPTION` prevents updates that would make rows fall out of the view.

## 5. Syntax

```sql
CREATE VIEW view_name AS
SELECT columns FROM table WHERE condition;

-- Use it
SELECT * FROM view_name;

DROP VIEW view_name;
```

## 6. Example

```sql
CREATE VIEW paid_orders_summary AS
SELECT c.country,
       COUNT(*)     AS order_count,
       SUM(o.amount) AS revenue
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'paid'
GROUP BY c.country;

SELECT * FROM paid_orders_summary WHERE revenue > 10000;
```

## 7. Real World Use Case

* Expose a "safe" view of `users` without password/SSN columns to analysts.
* Provide a reusable "active subscriptions" view consumed by many reports.

## 8. Interview Questions

1. **Q:** Does a view store data?
   **A:** A standard view does not; it runs its query each time. A materialized view does store data.
2. **Q:** Can you update data through a view?
   **A:** Yes, if it's a simple updatable view (single table, no aggregates/DISTINCT/GROUP BY).
3. **Q:** View vs materialized view?
   **A:** View = always fresh, computed on read; materialized view = stored snapshot, fast reads but needs refreshing.
4. **Q:** What is WITH CHECK OPTION?
   **A:** Ensures rows modified through the view still satisfy the view's `WHERE` condition.
5. **Q:** Do views improve performance?
   **A:** Not inherently — they're query shortcuts. Materialized views do, by caching results.

## 9. Common Mistakes

* ❌ Expecting a plain view to cache results (it doesn't).
* ❌ Stacking many views deeply, hurting performance and debuggability.
* ❌ Forgetting to refresh materialized views (stale data).

## 10. Advanced Notes

* **Materialized views**: `CREATE MATERIALIZED VIEW ...; REFRESH MATERIALIZED VIEW [CONCURRENTLY] ...;` (PostgreSQL). MySQL has no native MV — emulate with summary tables + scheduled jobs.
* Views can introduce **predicate pushdown** opportunities; the optimizer often inlines a view's definition into the outer query.
* Security: views are a classic way to implement **column/row-level access control**; combine with `GRANT` on the view, not the base table.
