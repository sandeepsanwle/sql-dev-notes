# Covering Index

## Difficulty Level

* Advanced

## 1. Basic Definition

A **covering index** is an index that includes **all the columns a query needs** (both for filtering and in the select list), so the query can be answered entirely from the index — an **index-only scan** — without touching the table.

## 2. Simple Explanation

Normally the database uses an index to find a row's location, then fetches the full row from the table. If the index already contains every column the query asks for, that second step is skipped — much faster.

## 3. Why It Is Used

* To **eliminate table lookups** (the costly "bookmark lookup").
* To dramatically speed up hot, repeated queries.
* To reduce IO by reading only the (smaller) index.

## 4. Key Points

* "Covers" a query when index columns ⊇ all columns referenced (WHERE + SELECT + ORDER BY).
* PostgreSQL/SQL Server support `INCLUDE` columns — stored in the leaf only (not used for seeking, but available for covering).
* MySQL InnoDB secondary indexes implicitly include the primary key.
* Best for frequent, performance-critical queries.

## 5. Syntax

```sql
-- PostgreSQL / SQL Server: INCLUDE non-key columns
CREATE INDEX idx_orders_cover
ON orders (customer_id) INCLUDE (amount, status);

-- MySQL: just add columns to the composite index
CREATE INDEX idx_orders_cover ON orders (customer_id, amount, status);
```

## 6. Example

```sql
-- This query is fully covered by idx_orders_cover (no table access needed):
SELECT amount, status
FROM orders
WHERE customer_id = 1;
-- EXPLAIN shows "Index Only Scan" (PG) / "Using index" (MySQL).
```

## 7. Real World Use Case

* High-traffic API endpoint returning a few columns filtered by a key.
* Lookup tables where reads vastly outnumber writes.
* Dashboard queries reading `(date, metric)` covered by an index.

## 8. Interview Questions

1. **Q:** What is a covering index?
   **A:** An index containing all columns a query needs, allowing an index-only scan without reading the table.
2. **Q:** What does MySQL `Using index` in EXPLAIN mean?
   **A:** The query was satisfied entirely from the index (covered).
3. **Q:** What are INCLUDE columns?
   **A:** Non-key columns stored in index leaves to make an index covering without affecting its sort/seek key.
4. **Q:** Trade-off of covering indexes?
   **A:** Larger index size and more write overhead in exchange for faster reads.
5. **Q:** Why does InnoDB secondary index implicitly cover the PK?
   **A:** Secondary indexes store the primary key as the row pointer, so PK columns are always available.

## 9. Common Mistakes

* ❌ `SELECT *` defeating covering (you'd need every column in the index).
* ❌ Over-stuffing indexes with INCLUDE columns, bloating them.
* ❌ Forgetting that ORDER BY columns also need to be in the index to stay index-only.

## 10. Advanced Notes

* Index-only scans in PostgreSQL also need the **visibility map** to confirm rows are visible without heap access; vacuuming keeps this efficient.
* Covering indexes are a key technique for keyset pagination performance.
* Balance: each covering index increases write cost and storage; reserve them for proven hot paths identified via query stats.
