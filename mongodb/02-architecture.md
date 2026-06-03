# MongoDB Architecture

## Difficulty Level

* Advanced

## 1. Basic Definition

MongoDB stores **BSON documents** in collections, persisted by the **WiredTiger** storage engine. For availability it uses **replica sets**, and for horizontal scale it uses **sharding** coordinated by `mongos` routers and config servers.

## 2. Simple Explanation

Documents live in collections inside a `mongod` server. For safety, you run several copies (a replica set) with one primary and secondaries. For huge data, you split it across many shards, and a router (`mongos`) sends each query to the right place.

## 3. Why It Is Used

Understanding the architecture explains MongoDB's availability model, write/read concerns, and how it scales horizontally.

## 4. Key Points

```mermaid
flowchart TD
    App --> Mongos[mongos router]
    Mongos --> S1[(Shard 1<br/>replica set)]
    Mongos --> S2[(Shard 2<br/>replica set)]
    Mongos --> CFG[(Config servers)]
    subgraph RS[Replica Set]
      P[Primary] --> Sec1[Secondary]
      P --> Sec2[Secondary]
    end
```

* **WiredTiger**: default engine — document-level concurrency, compression, MVCC.
* **Replica set**: 1 primary (writes) + secondaries (replicate via oplog); auto-elect a new primary on failure.
* **Sharding**: data split by **shard key** across shards; `mongos` routes; **config servers** store metadata.
* **Write concern** (`w`) and **read preference** tune durability vs latency.

## 5. Syntax

```javascript
rs.status()          // replica set state
sh.status()          // sharding state
db.serverStatus()    // server metrics
db.stats()           // database stats
```

## 6. Example

```javascript
// Write concern: acknowledge after majority of nodes persist
db.orders.insertOne(
  { item: "book", qty: 1 },
  { writeConcern: { w: "majority", j: true } }
);

// Read from nearest secondary
db.orders.find().readPref("nearest");
```

## 7. Real World Use Case

* 3-node replica set for HA with automatic failover.
* Sharded cluster for multi-terabyte datasets.
* Tuning write concern `majority` for durability-critical writes.

## 8. Interview Questions

1. **Q:** What is a replica set?
   **A:** A group of mongod nodes (one primary, several secondaries) that replicate data via the oplog and auto-elect a new primary on failure.
2. **Q:** What is the oplog?
   **A:** A capped collection recording all write operations on the primary, which secondaries replay to stay in sync.
3. **Q:** Role of mongos and config servers in sharding?
   **A:** `mongos` routes queries to the correct shard(s); config servers store the cluster's metadata/chunk map.
4. **Q:** What is write concern?
   **A:** The level of acknowledgment requested for writes (e.g., `w:1`, `w:"majority"`, `j:true` for journal) — durability vs latency trade-off.
5. **Q:** Default storage engine and a key feature?
   **A:** WiredTiger — document-level concurrency control and compression.

## 9. Common Mistakes

* ❌ Running a single mongod in production (no HA).
* ❌ Using default `w:1` for critical data (can lose writes on failover).
* ❌ Reading from secondaries and being surprised by stale data.

## 10. Advanced Notes

* **Read concern** (`local`, `majority`, `linearizable`) + write concern together define consistency guarantees.
* Elections use a Raft-like protocol; an odd number of voting members (or an arbiter) avoids split votes.
* The oplog window limits how long a secondary can be offline before needing a full resync.
* Causal consistency sessions provide read-your-writes across primary/secondary reads.
