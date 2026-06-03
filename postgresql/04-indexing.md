# PostgreSQL Indexing (B-Tree, GIN, GiST, BRIN, Hash)

## Difficulty Level

* Advanced

## 1. Basic Definition

PostgreSQL offers multiple **index types**, each optimized for different data and query patterns: **B-Tree** (default), **GIN** (multi-value/JSONB/full-text), **GiST** (geometric/ranges/fuzzy), **BRIN** (huge ordered tables), and **Hash** (equality).

## 2. Simple Explanation

Postgres lets you pick the right index "shape" for your data. B-Tree handles normal columns; GIN handles "many values per row" (arrays, JSONB, text search); GiST handles spatial/range overlaps; BRIN is tiny and great for naturally ordered big tables.

## 3. Why It Is Used

* To accelerate the **specific** query patterns each type targets.
* To support advanced features (full-text, geospatial, JSON) efficiently.

## 4. Key Points

| Index | Best for |
|-------|----------|
| **B-Tree** | Equality, ranges, sorting (default) |
| **GIN** | Arrays, JSONB containment, full-text (`tsvector`), `pg_trgm` |
| **GiST** | Geometric (PostGIS), range overlaps, nearest-neighbor, fuzzy |
| **BRIN** | Very large tables with natural ordering (time-series) — tiny size |
| **Hash** | Equality-only (crash-safe since PG10) |
| **SP-GiST** | Non-balanced/space-partitioned data (quadtrees, IP) |

**Index features:** partial (`WHERE`), expression (`lower(col)`), covering (`INCLUDE`), multicolumn, concurrent build.

## 5. Syntax

```sql
CREATE INDEX idx_b ON orders (customer_id, order_date);          -- B-Tree
CREATE INDEX idx_gin ON events USING GIN (payload);              -- JSONB
CREATE INDEX idx_fts ON docs USING GIN (to_tsvector('english', body));
CREATE INDEX idx_brin ON logs USING BRIN (created_at);           -- huge ordered table
CREATE INDEX idx_lower ON users (lower(email));                  -- expression
CREATE INDEX idx_active ON orders (created_at) WHERE status = 'active';  -- partial
CREATE INDEX CONCURRENTLY idx_x ON big (col);                    -- no write lock
```

## 6. Example

```sql
-- Full-text search with a GIN index
CREATE INDEX idx_articles_fts ON articles USING GIN (to_tsvector('english', body));
SELECT id FROM articles
WHERE to_tsvector('english', body) @@ to_tsquery('postgres & index');
```

## 7. Real World Use Case

* GIN on JSONB for flexible attribute filtering.
* GiST/PostGIS for "find restaurants within 5km."
* BRIN on a billion-row append-only log table for cheap time-range scans.
* `pg_trgm` GIN to accelerate `LIKE '%term%'`.

## 8. Interview Questions

1. **Q:** When use GIN vs B-Tree?
   **A:** GIN for columns with multiple values per row (arrays, JSONB, full-text); B-Tree for scalar equality/range/sort.
2. **Q:** What is BRIN good for?
   **A:** Very large, naturally ordered tables (e.g., time-series) — it stores min/max per block range, tiny and fast for range scans.
3. **Q:** Why `CREATE INDEX CONCURRENTLY`?
   **A:** It builds an index without taking a long write lock, avoiding downtime on busy tables (slower, can't run in a transaction).
4. **Q:** What's a partial index?
   **A:** An index with a `WHERE` clause covering only a subset of rows — smaller and ideal for skewed data.
5. **Q:** How do you index `LIKE '%term%'`?
   **A:** A `pg_trgm` GIN/GiST trigram index.

## 9. Common Mistakes

* ❌ Using B-Tree for JSONB/array containment (use GIN).
* ❌ Forgetting `CONCURRENTLY` and locking a production table during index build.
* ❌ Expression index not matching the query expression exactly (so it's unused).

## 10. Advanced Notes

* `jsonb_path_ops` GIN variant is smaller/faster for containment-only.
* Covering indexes via `INCLUDE` enable index-only scans (kept efficient by VACUUM/visibility map).
* `pgvector` adds approximate-nearest-neighbor indexes (IVFFlat/HNSW) for embeddings/AI search.
* Monitor unused indexes with `pg_stat_user_indexes` and rebuild bloated ones with `REINDEX CONCURRENTLY`.
