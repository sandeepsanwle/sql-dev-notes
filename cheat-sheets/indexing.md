# Indexing Cheat Sheet

## Create / drop

```sql
CREATE INDEX idx_name ON t (col);
CREATE UNIQUE INDEX uq ON t (email);
CREATE INDEX idx_multi ON t (a, b, c);          -- composite
CREATE INDEX idx_lower ON t (LOWER(email));     -- expression
CREATE INDEX idx_active ON t (created_at) WHERE status='active';  -- partial (PG)
CREATE INDEX CONCURRENTLY idx ON big (col);     -- no lock (PG)
DROP INDEX idx_name;                            -- (MySQL: DROP INDEX idx ON t)
```

## Index types

| Type | Best for |
|------|----------|
| B-Tree | equality, range, sort (default) |
| Hash | equality only |
| GIN | JSONB, arrays, full-text (PG) |
| GiST | geo, ranges, fuzzy (PG) |
| BRIN | huge ordered tables (PG) |

## Rules of thumb

- Index `WHERE`, `JOIN`, `ORDER BY` columns; index foreign keys.
- **Leftmost prefix:** `(a,b,c)` serves `a`, `(a,b)`, `(a,b,c)` — not `b` alone.
- **ESR order:** Equality cols → Sort cols → Range cols.
- **Covering index** → index-only scan (add needed cols / `INCLUDE`).
- High selectivity helps; low selectivity (booleans) often doesn't.
- More indexes = slower writes + more storage.

## Sargable vs not

```sql
-- ❌ non-sargable (no index use)
WHERE YEAR(d) = 2026
WHERE LOWER(email) = 'a@b.com'      -- unless expression index
WHERE name LIKE '%term%'

-- ✅ sargable
WHERE d >= '2026-01-01' AND d < '2027-01-01'
WHERE name LIKE 'term%'
```

## Verify usage

```sql
EXPLAIN ANALYZE SELECT ...;          -- PG / MySQL 8
-- Look for: Index Scan / Index Only Scan (good) vs Seq Scan / COLLSCAN (check)
```

## Find unused indexes (PostgreSQL)

```sql
SELECT relname, indexrelname, idx_scan
FROM pg_stat_user_indexes WHERE idx_scan = 0;
```
