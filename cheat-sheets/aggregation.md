# Aggregation Cheat Sheet

## Functions

```sql
COUNT(*)            -- all rows (incl. NULLs)
COUNT(col)          -- non-NULL values
COUNT(DISTINCT col) -- unique non-NULL
SUM(col) / AVG(col) / MIN(col) / MAX(col)
STRING_AGG(col, ',')      -- PostgreSQL
GROUP_CONCAT(col)         -- MySQL
```

> Aggregates ignore NULLs (except `COUNT(*)`).

## GROUP BY / HAVING

```sql
SELECT country, COUNT(*) AS orders, SUM(amount) AS revenue
FROM orders
WHERE status = 'paid'         -- filter rows (before grouping)
GROUP BY country
HAVING SUM(amount) > 10000    -- filter groups (after aggregation)
ORDER BY revenue DESC;
```

| | Filters | Can use aggregates? |
|--|---------|---------------------|
| `WHERE` | rows (pre-group) | ❌ |
| `HAVING` | groups (post-group) | ✅ |

## Conditional aggregation (pivot)

```sql
SELECT
  COUNT(*) FILTER (WHERE status='paid')    AS paid,     -- PostgreSQL/standard
  COUNT(CASE WHEN status='pending' THEN 1 END) AS pending,  -- portable
  SUM(CASE WHEN region='US' THEN amount ELSE 0 END) AS us_rev
FROM orders;
```

## Multi-level totals

```sql
SELECT country, city, SUM(amount)
FROM orders
GROUP BY ROLLUP (country, city);   -- subtotals + grand total
-- also: CUBE, GROUPING SETS
```

## Recipes

```sql
-- Duplicates
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;
-- Avg order value per customer
SELECT customer_id, AVG(amount) FROM orders GROUP BY customer_id;
-- Distinct count per group
SELECT dept, COUNT(DISTINCT user_id) FROM logs GROUP BY dept;
```

## Gotchas

- Every selected non-aggregated column must be in `GROUP BY`.
- `AVG` ignores NULLs (divides by non-NULL count); use `COALESCE` to treat as 0.
- Use `WHERE` (not `HAVING`) for row filters → faster.
