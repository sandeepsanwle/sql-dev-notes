# Partitioning

## Difficulty Level

* Advanced

## 1. Basic Definition

**Partitioning** splits a single large logical table into smaller physical pieces (**partitions**) based on a key, while still being queried as one table. Common types: **range**, **list**, **hash**, and **composite**.

## 2. Simple Explanation

Instead of one giant table with a billion rows, you slice it (e.g., one partition per month). Queries that target a specific slice only read that partition (**partition pruning**), and you can drop old data by dropping a whole partition instantly.

## 3. Why It Is Used

* **Performance**: scan only relevant partitions (pruning).
* **Maintenance**: drop/archive old data by dropping a partition (instant vs slow `DELETE`).
* **Manageability**: smaller indexes per partition, easier vacuum/rebuild.

## 4. Key Points

| Type | Splits by |
|------|-----------|
| **Range** | Value ranges (dates, ids) |
| **List** | Discrete values (region, status) |
| **Hash** | Hash of key (even distribution) |
| **Composite** | Combination (range + hash) |

* Partitioning is **within one server** (vs sharding across servers).
* The **partition key** should match common query filters.
* Each partition can have its own indexes; a global unique constraint must include the partition key.

## 5. Syntax

```sql
-- PostgreSQL declarative range partitioning
CREATE TABLE orders (
    order_id   BIGINT,
    order_date DATE NOT NULL,
    amount     NUMERIC
) PARTITION BY RANGE (order_date);

CREATE TABLE orders_2026_01 PARTITION OF orders
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE orders_2026_02 PARTITION OF orders
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
```

## 6. Example

```sql
-- Only scans the January partition (partition pruning):
SELECT SUM(amount) FROM orders
WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01';

-- Instantly remove old data:
DROP TABLE orders_2026_01;   -- vs a slow DELETE of millions of rows
```

## 7. Real World Use Case

* Time-series/log/event tables partitioned by day/month.
* Multi-region apps partitioned by region (list).
* Retention policies: drop partitions older than N months.

## 8. Interview Questions

1. **Q:** What is partition pruning?
   **A:** The optimizer skips partitions that can't match the query's filter, reading only relevant ones.
2. **Q:** Partitioning vs sharding?
   **A:** Partitioning splits a table within one server; sharding distributes data across multiple servers/nodes.
3. **Q:** Name partitioning strategies.
   **A:** Range, list, hash, and composite.
4. **Q:** Why is dropping a partition better than DELETE for old data?
   **A:** It's a near-instant metadata operation vs a slow, log-heavy row-by-row delete.
5. **Q:** What must a unique index on a partitioned table include?
   **A:** The partition key (so uniqueness can be enforced per partition).

## 9. Common Mistakes

* ❌ Choosing a partition key that doesn't match query filters (no pruning benefit).
* ❌ Too many tiny partitions (planning overhead) or too few huge ones.
* ❌ Forgetting to create future partitions (inserts fail / fall into default).

## 10. Advanced Notes

* Automate partition creation/cleanup (pg_partman, scheduled jobs).
* Local vs global indexes: PostgreSQL uses per-partition (local) indexes; cross-partition uniqueness requires the partition key.
* Partition-wise joins/aggregates can parallelize across partitions for big speedups.
* Partitioning is often the **precursor to sharding** — the same key frequently becomes the shard key.
