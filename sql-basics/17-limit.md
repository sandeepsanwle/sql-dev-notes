# LIMIT (and OFFSET)

## Difficulty Level

* Beginner

## 1. Basic Definition

`LIMIT` restricts the number of rows returned by a query. Combined with `OFFSET`, it skips a number of rows first — the basis of pagination.

## 2. Simple Explanation

`LIMIT 10` = "just give me 10 rows." `LIMIT 10 OFFSET 20` = "skip the first 20, then give me 10" (page 3 if pages are 10 rows).

## 3. Why It Is Used

* To fetch a manageable chunk instead of millions of rows.
* To implement **pagination** in apps/APIs.
* To get "top N" results with `ORDER BY`.

## 4. Key Points

* Syntax differs by database:
  - MySQL/PostgreSQL: `LIMIT n OFFSET m`
  - SQL Server: `OFFSET m ROWS FETCH NEXT n ROWS ONLY`
  - Oracle: `FETCH FIRST n ROWS ONLY`
* Always pair `LIMIT` with a deterministic `ORDER BY` for stable results.
* Large `OFFSET` is slow (the DB still scans and discards skipped rows).

## 5. Syntax

```sql
SELECT * FROM table ORDER BY id LIMIT 10;          -- top 10
SELECT * FROM table ORDER BY id LIMIT 10 OFFSET 20; -- page 3
```

## 6. Example

```sql
-- Top 5 highest-value orders
SELECT order_id, amount
FROM orders
ORDER BY amount DESC
LIMIT 5;
```

## 7. Real World Use Case

* "Load more"/infinite scroll feeds.
* Paged tables in admin dashboards.
* Top-N leaderboards.

## 8. Interview Questions

1. **Q:** Why must LIMIT be used with ORDER BY?
   **A:** Without ordering, "top N" is non-deterministic — you may get different rows each run.
2. **Q:** Why is large OFFSET slow?
   **A:** The database must read and skip all preceding rows, so cost grows with the offset.
3. **Q:** What's a faster alternative for deep pagination?
   **A:** **Keyset (cursor) pagination**: `WHERE id > :last_id ORDER BY id LIMIT n`.
4. **Q:** How does SQL Server limit rows?
   **A:** `TOP n` or `OFFSET ... FETCH NEXT ... ROWS ONLY`.
5. **Q:** Does LIMIT run before or after ORDER BY?
   **A:** After — sorting happens, then the top rows are taken.

## 9. Common Mistakes

* ❌ Paginating without `ORDER BY`, causing rows to repeat/skip across pages.
* ❌ Using huge `OFFSET` for deep pages (use keyset pagination).
* ❌ Assuming `LIMIT` makes a query cheap — it still must sort/scan first.

## 10. Advanced Notes

* Keyset pagination scales to millions of pages because it seeks via index instead of counting offsets.
* `LIMIT` can let the optimizer stop early (top-N heapsort) if a matching index exists, turning O(N log N) sorts into near O(N).
* For "total count + page" UIs, counting all matching rows is the expensive part; consider approximate counts or cached totals.
