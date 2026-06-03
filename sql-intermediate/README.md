# 🟡 Intermediate SQL

> Beyond CRUD: reusable views, readable CTEs, powerful window functions, conditional logic, and set operations.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Views](./01-views.md) | Saved queries as virtual tables |
| 2 | [CTE (Common Table Expressions)](./02-cte.md) | Named, readable inline subqueries (incl. recursive) |
| 3 | [Window Functions](./03-window-functions.md) | Per-row calculations over a window |
| 4 | [CASE Statements](./04-case.md) | Conditional logic inside SQL |
| 5 | [UNION & UNION ALL](./05-union.md) | Stacking result sets |

> **Related sections (own folders):**
> - Joins & Subqueries → [`../joins-and-subqueries`](../joins-and-subqueries)
> - Stored Procedures & Functions → [`../stored-procedures-and-functions`](../stored-procedures-and-functions)
> - Triggers & Events → [`../triggers-and-events`](../triggers-and-events)

## 🪟 Window Functions vs GROUP BY

```mermaid
graph TD
    A[Need a summary value?] --> B{Keep individual rows?}
    B -->|No, collapse rows| C[GROUP BY + aggregate]
    B -->|Yes, keep detail| D[Window function OVER]
```

`GROUP BY` reduces rows; window functions add a computed column **while keeping every row** — perfect for running totals, rankings, and "compare row to its group."

➡️ Start with [Views](./01-views.md).
