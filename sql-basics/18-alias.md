# ALIAS

## Difficulty Level

* Beginner

## 1. Basic Definition

An **alias** is a temporary, alternative name given to a column or table within a query using the `AS` keyword (optional), improving readability and enabling self-joins and derived tables.

## 2. Simple Explanation

An alias is a nickname for a column or table that lasts only for that query. `SELECT amount AS price` shows the column header as "price." `FROM customers c` lets you write `c.name` instead of `customers.name`.

## 3. Why It Is Used

* To give computed columns readable names.
* To shorten long table names in joins.
* To allow **self-joins** (the same table referenced twice with different aliases).

## 4. Key Points

* `AS` is optional for both columns and tables (`amount AS price` = `amount price`).
* Column aliases can be used in `ORDER BY` but **not** in `WHERE`/`GROUP BY`/`HAVING` in most databases (because of execution order).
* Use quotes for aliases with spaces: `AS "Total Price"`.
* Table aliases are mandatory in self-joins.

## 5. Syntax

```sql
SELECT column AS col_alias
FROM table AS tbl_alias;
```

## 6. Example

```sql
SELECT c.name AS customer_name,
       o.amount * 1.18 AS amount_with_tax
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.customer_id
ORDER BY amount_with_tax DESC;
```

## 7. Real World Use Case

* Friendly column names for API/report output.
* Concise multi-table joins.
* Comparing rows within one table (self-join) via two aliases.

## 8. Interview Questions

1. **Q:** Can you use a column alias in WHERE?
   **A:** Usually no — `WHERE` executes before `SELECT`, so the alias doesn't exist yet. Use it in `ORDER BY`, or repeat the expression.
2. **Q:** Is AS required?
   **A:** No, it's optional, but it improves clarity.
3. **Q:** When is a table alias mandatory?
   **A:** In self-joins, and whenever you reference the same table multiple times.
4. **Q:** How do you alias with spaces?
   **A:** Quote it: `AS "Customer Name"` (or backticks in MySQL).
5. **Q:** Can ORDER BY use an alias?
   **A:** Yes, because `ORDER BY` runs after `SELECT`.

## 9. Common Mistakes

* ❌ Using a column alias in `WHERE`/`HAVING` and getting "unknown column."
* ❌ Forgetting the table alias in a self-join.
* ❌ Aliases with spaces but no quotes (syntax error).

## 10. Advanced Notes

* Derived tables (subqueries in `FROM`) **require** an alias in most databases.
* Aliases don't change the stored schema — they exist only during query execution.
* In correlated subqueries, table aliases disambiguate inner vs outer references, which is essential for correctness.
