# Pagination Optimization

## Difficulty Level

* Advanced

## 1. Basic Definition

**Pagination optimization** is the practice of efficiently returning data in pages. **Keyset (cursor) pagination** uses a `WHERE` filter on the last-seen key instead of `OFFSET`, avoiding the cost of skipping rows.

## 2. Simple Explanation

`LIMIT 20 OFFSET 100000` forces the database to read and throw away 100,000 rows before returning 20 — slow. Keyset pagination remembers the last row you saw and jumps straight past it using an index — fast and constant-time per page.

## 3. Why It Is Used

* To keep page loads **fast even at deep pages**.
* To avoid OFFSET's growing cost.
* To provide stable results when data changes between page loads.

## 4. Key Points

| Approach | How | Pros | Cons |
|----------|-----|------|------|
| **OFFSET/LIMIT** | Skip N, take M | Simple, jump to any page | Slow for large offsets; rows shift |
| **Keyset/Cursor** | `WHERE key > last ORDER BY key LIMIT M` | Fast, stable | Can't jump to arbitrary page number |

* Keyset needs a **unique, indexed, ordered** key (e.g., `id` or `(created_at, id)`).
* Always pair pagination with a deterministic `ORDER BY`.

## 5. Syntax

```sql
-- OFFSET (slow at depth)
SELECT * FROM orders ORDER BY order_id LIMIT 20 OFFSET 100000;

-- Keyset (fast): pass the last seen id from the previous page
SELECT * FROM orders
WHERE order_id > :last_order_id
ORDER BY order_id
LIMIT 20;

-- Keyset on a non-unique sort key: use a tiebreaker
SELECT * FROM orders
WHERE (order_date, order_id) > (:last_date, :last_id)
ORDER BY order_date, order_id
LIMIT 20;
```

## 6. Example

```sql
-- Page 1
SELECT id, title FROM posts ORDER BY id LIMIT 20;          -- last id = 20
-- Page 2 (no offset!)
SELECT id, title FROM posts WHERE id > 20 ORDER BY id LIMIT 20;
```

## 7. Real World Use Case

* Infinite-scroll feeds (Twitter/Instagram-style) using cursors.
* "Load more" buttons.
* Exporting millions of rows in stable chunks.

## 8. Interview Questions

1. **Q:** Why is large OFFSET slow?
   **A:** The DB must scan and discard all skipped rows before returning the page.
2. **Q:** How does keyset pagination work?
   **A:** It filters `WHERE key > last_seen_key` and uses the index to seek directly, giving constant cost per page.
3. **Q:** Downside of keyset pagination?
   **A:** You can't jump directly to an arbitrary page number; it's sequential (next/prev).
4. **Q:** How do you handle non-unique sort columns in keyset?
   **A:** Add a unique tiebreaker (e.g., `(created_at, id)`) and compare as a tuple.
5. **Q:** Why can OFFSET pagination show duplicate/missing rows?
   **A:** If rows are inserted/deleted between requests, offsets shift; keyset is stable against this.

## 9. Common Mistakes

* ❌ Deep OFFSET on huge tables.
* ❌ Pagination without a deterministic, unique `ORDER BY`.
* ❌ Forgetting the tiebreaker on non-unique sort keys.

## 10. Advanced Notes

* For total counts, avoid `COUNT(*)` on every page; cache or approximate (`reltuples`, `EXPLAIN` estimate) since exact counts are expensive.
* Composite-key keyset uses **row-value comparison** `(a,b) > (x,y)`, which a matching composite index serves efficiently.
* GraphQL/REST cursor APIs encode the last key (often base64) as an opaque cursor token.
