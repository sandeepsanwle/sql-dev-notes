# ORDER BY

## Difficulty Level

* Beginner

## 1. Basic Definition

`ORDER BY` **sorts** the result set by one or more columns or expressions, in ascending (`ASC`, default) or descending (`DESC`) order.

## 2. Simple Explanation

`ORDER BY` arranges your results. "Show orders, newest first" → `ORDER BY order_date DESC`. Without it, row order is not guaranteed.

## 3. Why It Is Used

* To present data in a meaningful order (newest, highest, alphabetical).
* Required for deterministic pagination.
* Often paired with `LIMIT` to get "top N" results.

## 4. Key Points

* Default is `ASC`. Use `DESC` for descending.
* Sort by multiple columns: `ORDER BY country ASC, amount DESC`.
* Can sort by column position (`ORDER BY 2`) or alias — discouraged for position, fine for alias.
* `NULL` ordering differs: MySQL puts NULLs first in ASC; PostgreSQL last. Control with `NULLS FIRST/LAST`.
* Runs **after** `SELECT`, so select aliases are usable here.

## 5. Syntax

```sql
SELECT columns FROM table
ORDER BY col1 [ASC|DESC], col2 [ASC|DESC] [NULLS FIRST|LAST];
```

## 6. Example

```sql
SELECT name, country, amount
FROM orders
ORDER BY country ASC, amount DESC;
```

## 7. Real World Use Case

* Leaderboards: `ORDER BY score DESC`.
* Activity feeds: `ORDER BY created_at DESC`.
* Alphabetical directories: `ORDER BY last_name, first_name`.

## 8. Interview Questions

1. **Q:** Is there a default order without ORDER BY?
   **A:** No — the database may return rows in any order; never rely on it.
2. **Q:** How do you sort by multiple columns?
   **A:** List them comma-separated; sorting is applied left to right.
3. **Q:** Where do NULLs sort?
   **A:** Database-dependent; use `NULLS FIRST`/`NULLS LAST` (PostgreSQL) to control explicitly.
4. **Q:** Can ORDER BY use an index?
   **A:** Yes — if an index matches the sort order, the DB can avoid a separate sort step.
5. **Q:** Can you ORDER BY a column not in SELECT?
   **A:** Yes (in standard queries), as long as it's available from the FROM/JOIN sources.

## 9. Common Mistakes

* ❌ Assuming insertion order = sort order.
* ❌ Paginating without a deterministic `ORDER BY` (rows shift between pages).
* ❌ Sorting by column position numbers, which break when the select list changes.

## 10. Advanced Notes

* Large sorts that exceed memory spill to disk (slow); a matching index avoids the sort entirely.
* For pagination at scale, prefer **keyset pagination** (`WHERE id > last_id ORDER BY id LIMIT n`) over `OFFSET` — see [query-optimization](../query-optimization).
* A composite index supports `ORDER BY` only if its column order and sort directions align with the query.
