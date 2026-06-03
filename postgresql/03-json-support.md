# PostgreSQL JSON / JSONB Support

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

PostgreSQL natively stores and queries JSON via two types: **`json`** (stores exact text) and **`jsonb`** (stores a decomposed binary form that is faster to query and indexable). This lets Postgres act as a relational + document database.

## 2. Simple Explanation

You can store flexible, schema-less JSON documents in a column and still query inside them with SQL. `jsonb` is the one you almost always want — it's faster and supports indexing.

## 3. Why It Is Used

* To store **semi-structured/flexible** data (settings, metadata, event payloads).
* To get NoSQL-style flexibility **with** relational guarantees and SQL.
* To avoid rigid schemas for rapidly evolving fields.

## 4. Key Points

| | `json` | `jsonb` |
|--|-------|---------|
| Storage | Raw text | Binary (parsed) |
| Preserves key order/whitespace | Yes | No |
| Query speed | Slower | Faster |
| Indexable (GIN) | No | Yes |

**Operators:** `->` (get JSON), `->>` (get text), `#>`/`#>>` (path), `@>` (contains), `?` (key exists).

## 5. Syntax

```sql
CREATE TABLE events (
    id     BIGSERIAL PRIMARY KEY,
    payload JSONB
);

-- Query inside JSON
SELECT payload->>'type' AS type
FROM events
WHERE payload->>'status' = 'active'
  AND payload @> '{"premium": true}';      -- containment

-- GIN index for fast containment/key queries
CREATE INDEX idx_events_payload ON events USING GIN (payload);
```

## 6. Example

```sql
INSERT INTO events (payload) VALUES
('{"type":"click","user":42,"premium":true,"tags":["a","b"]}');

-- Extract nested + filter
SELECT payload->'user' AS user_id, payload#>>'{tags,0}' AS first_tag
FROM events
WHERE payload @> '{"type":"click"}';
```

## 7. Real World Use Case

* Storing per-user/app settings without schema migrations.
* Event/audit payloads with varying shapes.
* Product catalogs with category-specific attributes.

## 8. Interview Questions

1. **Q:** `json` vs `jsonb`?
   **A:** `json` stores raw text (preserves formatting, slower); `jsonb` stores parsed binary (faster, deduped keys, indexable) — prefer `jsonb`.
2. **Q:** `->` vs `->>`?
   **A:** `->` returns a JSON value; `->>` returns text.
3. **Q:** How do you index JSONB for containment queries?
   **A:** A GIN index: `CREATE INDEX ... USING GIN (col)`; optionally `jsonb_path_ops` for smaller, faster containment-only indexes.
4. **Q:** What does the `@>` operator do?
   **A:** Containment — checks whether the left JSONB contains the right JSONB.
5. **Q:** When should you NOT use JSONB?
   **A:** When data is well-structured and relational — columns give better constraints, types, and query clarity than burying everything in JSON.

## 9. Common Mistakes

* ❌ Using `json` instead of `jsonb` and losing indexing/speed.
* ❌ Storing everything in JSONB, abandoning relational integrity/constraints.
* ❌ Forgetting GIN indexes, causing full scans on JSON filters.

## 10. Advanced Notes

* `jsonb_path_ops` GIN indexes are smaller and faster for `@>` but support fewer operators.
* SQL/JSON path queries (`jsonb_path_query`, `@?`, `@@`) arrived in PG12+ for powerful filtering.
* You can enforce structure with `CHECK` constraints on JSONB or generated columns extracting JSON fields into typed/indexed columns.
* `pgvector`, `hstore`, and arrays complement JSONB for specific semi-structured needs.
