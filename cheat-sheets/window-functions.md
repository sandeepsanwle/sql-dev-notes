# Window Functions Cheat Sheet

## Syntax

```sql
function() OVER (
  PARTITION BY group_col
  ORDER BY sort_col
  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW   -- frame (optional)
)
```

## Ranking

```sql
ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC)  -- 1,2,3,4 (unique)
RANK()       OVER (ORDER BY salary DESC)                    -- 1,1,3 (gaps)
DENSE_RANK() OVER (ORDER BY salary DESC)                    -- 1,1,2 (no gaps)
NTILE(4)     OVER (ORDER BY salary)                         -- quartiles
```

## Aggregates as windows (keep all rows)

```sql
SUM(amount)   OVER (PARTITION BY customer_id)                       -- group total
AVG(amount)   OVER (PARTITION BY dept)                              -- group avg
SUM(amount)   OVER (ORDER BY date ROWS UNBOUNDED PRECEDING)         -- running total
COUNT(*)      OVER (PARTITION BY status)
```

## Offset / value

```sql
LAG(amount)   OVER (ORDER BY date)        -- previous row
LEAD(amount)  OVER (ORDER BY date)        -- next row
FIRST_VALUE(x) OVER (PARTITION BY g ORDER BY d)
LAST_VALUE(x)  OVER (PARTITION BY g ORDER BY d
                     ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

## Recipes

```sql
-- Top N per group
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) rn
  FROM emp
) t WHERE rn <= 3;

-- Month-over-month change
SELECT month, revenue,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change
FROM monthly;
```

## Notes

- Can't filter window aliases in `WHERE` → wrap in subquery/CTE.
- `RANK` leaves gaps after ties; `DENSE_RANK` doesn't.
- `ROWS` = positional frame; `RANGE` = value-peer frame.
- Window functions run after WHERE/GROUP BY, before ORDER BY.
