# Hash Index

## Difficulty Level

* Advanced

## 1. Basic Definition

A **hash index** stores a hash of the indexed column's value mapping to row locations. It provides very fast **equality** lookups (`=`) but **cannot** support range queries or ordering.

## 2. Simple Explanation

A hash index is like a hash map/dictionary: it computes a hash of your search value and jumps straight to the bucket. Great for "find exactly this," useless for "find everything greater than this."

## 3. Why It Is Used

* For **exact-match** lookups where ranges/sorting aren't needed.
* Can be O(1) average lookup vs B-Tree's O(log n).

## 4. Key Points

* **Equality only** (`=`, `IN`) — no `<`, `>`, `BETWEEN`, `ORDER BY`, or prefix matching.
* PostgreSQL supports `USING hash`; MySQL InnoDB has an **adaptive hash index** built automatically (you don't create it manually); MEMORY engine uses hash by default.
* No sorted order, so can't help range scans or sorts.
* Hash collisions handled internally.

## 5. Syntax

```sql
-- PostgreSQL
CREATE INDEX idx_users_email_hash ON users USING hash (email);
```

## 6. Example

```sql
-- Benefits from a hash index (equality):
SELECT * FROM users WHERE email = 'asha@mail.com';

-- Does NOT benefit (range) — needs a B-Tree:
SELECT * FROM users WHERE created_at > '2026-01-01';
```

## 7. Real World Use Case

* Session token / API key exact lookups.
* Key-value style equality access patterns.
* In-memory tables (MEMORY engine) for fast cache-like lookups.

## 8. Interview Questions

1. **Q:** Hash index vs B-Tree?
   **A:** Hash is equality-only and ~O(1); B-Tree supports ranges/sorting/prefix at O(log n) and is more versatile.
2. **Q:** Can a hash index serve `ORDER BY` or `BETWEEN`?
   **A:** No — it stores no order.
3. **Q:** What is InnoDB's adaptive hash index?
   **A:** An automatic in-memory hash MySQL builds on frequently accessed B-Tree pages to speed equality lookups; you don't manage it directly.
4. **Q:** When would you choose a hash index?
   **A:** Pure equality workloads with no need for ranges/sorting, where the speed difference matters.
5. **Q:** Were PostgreSQL hash indexes always safe?
   **A:** Before v10 they weren't WAL-logged (not crash-safe); since v10 they're durable and usable in production.

## 9. Common Mistakes

* ❌ Creating a hash index then needing range/sort queries.
* ❌ Trying to manually create InnoDB's adaptive hash index (it's automatic).
* ❌ Assuming hash always beats B-Tree — B-Tree's versatility usually wins.

## 10. Advanced Notes

* Hash indexes don't support multi-column indexing or partial-key matches.
* For most workloads, B-Tree is the safe default; reach for hash only with a clear equality-only pattern and measured benefit.
* Distributed databases use hashing for **partitioning/sharding** (hash partitioning), a related but separate concept from hash indexes.
