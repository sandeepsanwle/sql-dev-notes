# Caching Strategies

## Difficulty Level

* Advanced

## 1. Basic Definition

**Caching** stores frequently accessed data in a fast layer (memory, e.g., Redis/Memcached) to reduce database load and latency. **Caching strategies** define how the cache and database stay coordinated on reads and writes.

## 2. Simple Explanation

A cache is a fast shortcut. Instead of asking the database every time, you keep hot data in memory. The tricky part is keeping the cache and database in sync — "cache invalidation."

## 3. Why It Is Used

* To **reduce read latency** (memory ≫ disk).
* To **offload the database** (handle more traffic cheaply).
* To absorb read spikes.

## 4. Key Points — Strategies

| Strategy | How | Notes |
|----------|-----|-------|
| **Cache-aside (lazy)** | App checks cache; on miss, reads DB and populates cache | Most common; stale risk until TTL/invalidation |
| **Read-through** | Cache library fetches from DB on miss | Cache abstracts DB |
| **Write-through** | Write to cache + DB synchronously | Cache always fresh; slower writes |
| **Write-behind** | Write to cache, async flush to DB | Fast writes; risk of loss before flush |

* **Invalidation**: TTL expiry, explicit delete on write, or event-based.
* **Eviction**: LRU/LFU when memory is full.
* Watch for **thundering herd** (many misses at once) and **stale data**.

## 5. Syntax

```text
Cache-aside read:
  value = cache.get(key)
  if value is None:
      value = db.query(...)
      cache.set(key, value, ttl=300)
  return value

Write (with invalidation):
  db.update(...)
  cache.delete(key)   # next read repopulates
```

## 6. Example

```text
Product page:
  GET product:42 -> Redis hit? return.
  miss -> SELECT FROM products WHERE id=42 -> cache SET product:42 (TTL 5m)
  On product update -> DELETE product:42 from cache.
```

## 7. Real World Use Case

* Caching product/profile pages, session data, rate-limit counters.
* CDN/edge caching for static and semi-static content.
* Materialized aggregates for dashboards.

## 8. Interview Questions

1. **Q:** Explain cache-aside.
   **A:** The app reads the cache; on a miss it loads from the DB and populates the cache. Writes update the DB and invalidate the cache.
2. **Q:** Write-through vs write-behind?
   **A:** Write-through writes cache+DB synchronously (fresh, slower); write-behind writes cache then flushes to DB asynchronously (fast, risk of loss).
3. **Q:** What is a thundering herd / cache stampede?
   **A:** Many simultaneous misses hammering the DB (e.g., a popular key expires); mitigate with locks, request coalescing, or staggered TTLs.
4. **Q:** How do you keep cache and DB consistent?
   **A:** TTLs, delete-on-write invalidation, or event/CDC-driven updates — accept some staleness window.
5. **Q:** Common eviction policies?
   **A:** LRU (least recently used), LFU (least frequently used), TTL-based.

## 9. Common Mistakes

* ❌ No invalidation strategy → stale data bugs.
* ❌ Caching everything (low hit rate, wasted memory).
* ❌ Ignoring stampede protection on hot keys.
* ❌ Storing the source of truth only in cache (data loss).

## 10. Advanced Notes

* "There are only two hard things in CS: cache invalidation and naming things." Choose invalidation deliberately.
* Use **probabilistic early expiration** or **mutex/lock** to prevent stampedes.
* Multi-layer caching: client → CDN → app cache → DB buffer pool.
* For write-heavy consistency, consider CDC (Debezium) to update caches from the DB change log.
