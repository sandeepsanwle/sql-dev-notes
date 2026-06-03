# Sharding

## Difficulty Level

* Advanced

## 1. Basic Definition

**Sharding** is horizontal partitioning of data **across multiple database servers (shards)**, where each shard holds a subset of the data based on a **shard key**, enabling a system to scale beyond a single machine's capacity.

## 2. Simple Explanation

When one database server can't handle the data/traffic, you split the data across many servers. For example, users A–M on server 1, N–Z on server 2. Each server (shard) handles only its slice, so the system scales out.

## 3. Why It Is Used

* To scale **writes and storage** horizontally beyond one server.
* To handle massive datasets and high throughput.
* To isolate load (and sometimes data residency by region).

## 4. Key Points

| Strategy | How shard is chosen |
|----------|---------------------|
| **Range** | By key ranges (A–M / N–Z) — risk of hotspots |
| **Hash** | `hash(key) % N` — even distribution, hard to range-scan |
| **Directory/Lookup** | A mapping service routes keys to shards (flexible) |
| **Geo** | By region/location |

* The **shard key** choice is critical — it should distribute load evenly and keep related data together.
* **Cross-shard queries/joins/transactions are hard** (often pushed to the app or avoided).
* **Resharding** (adding shards) is operationally complex; **consistent hashing** reduces data movement.

## 5. Syntax

Sharding is an architecture, not a single SQL command. Conceptually:

```text
shard_id = hash(user_id) % num_shards
-> route the query to the connection for that shard
```

```sql
-- Within a shard, queries look normal:
SELECT * FROM orders WHERE user_id = 12345;   -- routed to the right shard
```

## 6. Example

```text
3 shards by hash(user_id):
  user 1001 -> shard 2
  user 1002 -> shard 0
  user 1003 -> shard 1
Each shard is a full, independent database holding only its users' data.
```

## 7. Real World Use Case

* Large social networks/SaaS sharding users by user_id or tenant_id.
* Instagram, Slack, and many large platforms shard by an entity key.
* Multi-tenant systems sharding by tenant.

## 8. Interview Questions

1. **Q:** Partitioning vs sharding?
   **A:** Partitioning splits a table within one server; sharding splits data across multiple servers/databases.
2. **Q:** What makes a good shard key?
   **A:** Even data/load distribution, high cardinality, and alignment with common access patterns to avoid cross-shard queries and hotspots.
3. **Q:** Why are cross-shard joins/transactions hard?
   **A:** Data lives on different servers; joins/atomic commits require network coordination (scatter-gather, 2PC), which is slow and complex.
4. **Q:** What is a hotspot?
   **A:** A shard receiving disproportionate load (e.g., a celebrity user or a monotonic key), undermining the benefits of sharding.
5. **Q:** How does consistent hashing help resharding?
   **A:** It minimizes the fraction of keys that move when shards are added/removed.

## 9. Common Mistakes

* ❌ Picking a low-cardinality or skewed shard key → hotspots.
* ❌ Sharding prematurely before exhausting vertical scaling, caching, and read replicas.
* ❌ Designing features needing cross-shard transactions/joins.

## 10. Advanced Notes

* Tools/systems: Vitess (MySQL), Citus (PostgreSQL), MongoDB sharding, and "NewSQL" auto-sharding DBs (CockroachDB, Spanner, YugabyteDB).
* Global secondary indexes and unique constraints across shards are notoriously hard — often handled with a separate index service.
* Sagas / eventual consistency replace cross-shard ACID transactions in most sharded architectures.
* Keep a clear **routing layer** and avoid leaking shard logic throughout the codebase.
