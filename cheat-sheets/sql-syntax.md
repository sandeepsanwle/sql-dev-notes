# SQL Syntax Cheat Sheet

## Query skeleton (logical execution order in comments)

```sql
SELECT   col, AGG(col) AS a          -- 5
FROM     table t                     -- 1
JOIN     other o ON o.id = t.id      -- 1
WHERE    condition                   -- 2
GROUP BY col                         -- 3
HAVING   AGG(col) > x                -- 4
ORDER BY col DESC                    -- 6
LIMIT    10 OFFSET 20;               -- 7
```

## DDL

```sql
CREATE DATABASE db;
CREATE TABLE t (
  id    INT PRIMARY KEY,
  name  VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE,
  age   INT CHECK (age >= 0),
  status VARCHAR(20) DEFAULT 'active',
  ref_id INT REFERENCES other(id) ON DELETE CASCADE
);
ALTER TABLE t ADD COLUMN created_at TIMESTAMP;
ALTER TABLE t DROP COLUMN age;
ALTER TABLE t ADD CONSTRAINT uq_email UNIQUE (email);
DROP TABLE t;
TRUNCATE TABLE t;
```

## DML

```sql
INSERT INTO t (name, email) VALUES ('A','a@x.com'), ('B','b@x.com');
UPDATE t SET status = 'inactive' WHERE id = 1;
DELETE FROM t WHERE id = 1;

-- UPSERT
-- PostgreSQL
INSERT INTO t (id, name) VALUES (1,'A')
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name;
-- MySQL
INSERT INTO t (id, name) VALUES (1,'A')
ON DUPLICATE KEY UPDATE name = VALUES(name);
```

## Filtering operators

```sql
WHERE age BETWEEN 18 AND 65
  AND country IN ('IN','US')
  AND name LIKE 'A%'           -- % any, _ one char
  AND phone IS NOT NULL
  AND (a = 1 OR b = 2);
```

## NULL handling

```sql
COALESCE(col, 'default')      -- first non-null
NULLIF(a, b)                  -- null if a=b
col IS NULL / col IS NOT NULL
```

## Set operators

```sql
SELECT a FROM x UNION ALL SELECT a FROM y;   -- keep dups (fast)
SELECT a FROM x UNION SELECT a FROM y;        -- dedupe
INTERSECT / EXCEPT                            -- PostgreSQL
```

## CASE

```sql
SELECT CASE WHEN amt >= 1000 THEN 'High' WHEN amt >= 100 THEN 'Med' ELSE 'Low' END AS tier
FROM orders;
```

## Quick recipes

```sql
-- Duplicates
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;
-- 2nd highest
SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp);
-- Pagination (keyset)
SELECT * FROM t WHERE id > :last ORDER BY id LIMIT 20;
```
