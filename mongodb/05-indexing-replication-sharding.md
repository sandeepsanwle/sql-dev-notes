# MongoDB Indexing, Replication & Sharding

## Difficulty Level

* Advanced

## 1. Basic Definition

This covers MongoDB **indexes** (speed up queries), **replication** (replica sets for HA), and **sharding** (horizontal scaling by a shard key).

## 2. Simple Explanation

Indexes make queries fast (like SQL). Replication keeps synced copies for safety. Sharding splits data across servers so MongoDB can scale beyond one machine.

## 3. Why It Is Used

* Indexes → query performance.
* Replication → availability + read scaling.
* Sharding → scale storage/writes horizontally.

## 4. Key Points

### Indexing
* Default index on `_id`. Create single-field, compound, multikey (arrays), text, geospatial (`2dsphere`), hashed, TTL, partial indexes.
* **Compound index leftmost prefix rule** (like SQL composite indexes).
* `explain("executionStats")` to verify usage; watch for `COLLSCAN` (full scan).

### Replication
* Replica set: primary + secondaries replicate via **oplog**; automatic failover/election.

### Sharding
* Distributes data by **shard key** across shards; `mongos` routes; config servers hold metadata.
* Shard key strategies: **hashed** (even distribution) vs **ranged** (range queries, hotspot risk).

## 5. Syntax

```javascript
// Indexes
db.customers.createIndex({ email: 1 }, { unique: true });
db.orders.createIndex({ customer_id: 1, order_date: -1 });   // compound
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }); // TTL
db.orders.find({ customer_id: 1 }).explain("executionStats");

// Sharding
sh.enableSharding("shop");
sh.shardCollection("shop.orders", { customer_id: "hashed" });
```

## 6. Example

```javascript
// TTL index auto-deletes expired sessions (great for caches/tokens)
db.sessions.createIndex({ lastSeen: 1 }, { expireAfterSeconds: 1800 });

// Verify an index is used (no COLLSCAN):
db.orders.find({ customer_id: 42 }).sort({ order_date: -1 }).explain("queryPlanner");
```

## 7. Real World Use Case

* Unique index on email to prevent duplicate accounts.
* TTL index for ephemeral sessions/OTPs.
* Hashed shard key on user_id for even write distribution.
* Geospatial index for "nearby" queries.

## 8. Interview Questions

1. **Q:** What does `COLLSCAN` in explain mean?
   **A:** A full collection scan — usually a missing/unused index; add an appropriate index.
2. **Q:** Hashed vs ranged shard key?
   **A:** Hashed distributes writes evenly (no hotspots) but can't do range scans efficiently; ranged supports range queries but risks hotspots with monotonic keys.
3. **Q:** What is a TTL index?
   **A:** An index that auto-expires documents after a set time — ideal for sessions, logs, caches.
4. **Q:** Does the compound index leftmost prefix rule apply in MongoDB?
   **A:** Yes — a compound index serves queries on its leading prefix fields.
5. **Q:** What is a multikey index?
   **A:** An index on an array field; MongoDB indexes each array element.

## 9. Common Mistakes

* ❌ No index → `COLLSCAN` on large collections.
* ❌ Monotonically increasing ranged shard key → all writes hit one shard (hotspot).
* ❌ Over-indexing, slowing writes and consuming RAM (indexes should fit in memory).

## 10. Advanced Notes

* Indexes should fit in RAM for best performance; monitor with `db.collection.totalIndexSize()`.
* Choosing a shard key is **irreversible-ish** and critical — aim for high cardinality, even distribution, and query alignment.
* Zone sharding pins data ranges to specific shards (e.g., by region for data residency).
* `$text` indexes provide basic full-text search; Atlas Search (Lucene) is far more capable.
