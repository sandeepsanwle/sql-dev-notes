# PostgreSQL Commands Cheat Sheet

## psql meta-commands

```text
\l            list databases        \dt          list tables
\c db         connect               \d table     describe table
\du           list roles            \di          list indexes
\dn           list schemas          \df          list functions
\x            expanded output       \timing      toggle timing
\e            edit in editor        \q           quit
\copy         client-side copy      \conninfo    connection info
```

## Connection / admin

```bash
psql -U user -d db -h host -p 5432
pg_dump -Fc db > db.dump          # backup
pg_restore -d db db.dump          # restore
```

## PG-specific SQL

```sql
-- Identity / serial
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY;   -- preferred
id SERIAL PRIMARY KEY;                                 -- legacy

-- Upsert
INSERT INTO t (id, v) VALUES (1,'a')
ON CONFLICT (id) DO UPDATE SET v = EXCLUDED.v;

-- RETURNING
INSERT INTO t (v) VALUES ('x') RETURNING id;
UPDATE t SET v='y' WHERE id=1 RETURNING *;

-- DISTINCT ON (latest per group)
SELECT DISTINCT ON (user_id) * FROM events ORDER BY user_id, created_at DESC;

-- ILIKE (case-insensitive), string concat
WHERE name ILIKE '%asha%';
SELECT first || ' ' || last;
```

## JSONB

```sql
payload->>'key'           -- text
payload->'key'            -- json
payload @> '{"a":1}'      -- contains
CREATE INDEX ON t USING GIN (payload);
```

## Performance / introspection

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
SELECT * FROM pg_stat_activity;
SELECT query, calls, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 5;
VACUUM (ANALYZE) t;
ANALYZE t;
REINDEX INDEX CONCURRENTLY idx;
```

## Roles & security

```sql
CREATE ROLE app LOGIN PASSWORD '***';
GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO app;
ALTER TABLE t ENABLE ROW LEVEL SECURITY;
```

## Key types

`UUID`, `JSONB`, `TIMESTAMPTZ`, `NUMERIC`, arrays `int[]`, `TEXT`, `BOOLEAN`, ranges, `inet`.
