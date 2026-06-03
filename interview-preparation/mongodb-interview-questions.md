# MongoDB Interview Questions (with Answers)

## NoSQL & Data Model

1. **What is MongoDB?**
   A document-oriented NoSQL database storing BSON documents in collections with flexible schemas.

2. **SQL vs MongoDB terminology?**
   Table→Collection, Row→Document, Column→Field, JOIN→`$lookup`/embedding, PK→`_id`.

3. **Embedding vs referencing — when each?**
   Embed data accessed together and bounded in size; reference large/shared/unbounded data. Model around query patterns.

4. **What is BSON?**
   Binary JSON — MongoDB's storage/transport format, supporting extra types (ObjectId, Date, Decimal128).

5. **When is NoSQL a better fit than SQL?**
   Flexible/evolving schemas, huge horizontal scale, document/hierarchical data, or specialized models.

## CRUD & Aggregation

6. **How do you write WHERE amount > 100?**
   `db.coll.find({ amount: { $gt: 100 } })`.

7. **`$set` vs document replacement?**
   `$set` updates specific fields; passing a plain object without operators replaces the whole document.

8. **What is the aggregation pipeline?**
   A staged data-processing framework (`$match`, `$group`, `$sort`, `$lookup`, ...) where each stage feeds the next.

9. **SQL GROUP BY equivalent?**
   The `$group` stage with accumulators (`$sum`, `$avg`, ...).

10. **What does `$lookup` do?**
    Performs a left-outer join to another collection.

11. **Why put `$match` early in a pipeline?**
    To use indexes and reduce documents flowing through later (expensive) stages.

12. **What does `$unwind` do?**
    Flattens an array field into one document per element.

## Indexing, Replication, Sharding

13. **What does COLLSCAN mean in explain?**
    A full collection scan — usually a missing index.

14. **What is a replica set?**
    Primary + secondaries replicating via the oplog, with automatic failover/election.

15. **What is the oplog?**
    A capped collection of write operations on the primary that secondaries replay.

16. **Hashed vs ranged shard key?**
    Hashed = even distribution (no range scans); ranged = supports ranges but risks hotspots with monotonic keys.

17. **What makes a good shard key?**
    High cardinality, even write distribution, and alignment with query patterns.

18. **What is a TTL index?**
    Auto-expires documents after a time — ideal for sessions/logs/caches.

19. **Does the leftmost-prefix rule apply to compound indexes?**
    Yes — a compound index serves queries on its leading prefix fields.

## Transactions & Consistency

20. **Are MongoDB transactions ACID?**
    Yes — multi-document transactions on replica sets/sharded clusters; single-document writes are always atomic.

21. **When can you avoid multi-document transactions?**
    With good embedding, related data lives in one document, so single-document atomicity suffices.

22. **What is write concern?**
    Acknowledgment level for writes (`w:1`, `w:"majority"`, `j:true`) — durability vs latency.

23. **What is read concern?**
    The consistency/recency guarantee for reads (`local`, `majority`, `linearizable`).

24. **What are Change Streams?**
    A way to subscribe to real-time data changes (CDC) on collections.

## Atlas & Mongoose

25. **What is MongoDB Atlas?**
    Fully managed MongoDB cloud (provisioning, backups, scaling, monitoring, Atlas Search & Vector Search).

26. **What is Mongoose?**
    A Node.js ODM adding schemas, validation, middleware, and `populate()` over the native driver.

27. **Is Mongoose required?**
    No — it's optional; the native driver works directly. Still use DB-level unique indexes regardless of Mongoose validation.
