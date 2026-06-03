# Denormalization

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

**Denormalization** is the deliberate introduction of redundancy into a database (combining tables or duplicating data) to **improve read performance** at the cost of some write complexity and integrity overhead.

## 2. Simple Explanation

Sometimes joining many normalized tables for every read is too slow. Denormalization stores some data redundantly (e.g., a precomputed `total` or a copied `customer_name`) so reads are fast — accepting that you must keep the copies in sync.

## 3. Why It Is Used

* To **reduce expensive joins** on read-heavy workloads.
* To **precompute aggregates** (counts, totals) for dashboards.
* To speed up reporting/analytics (star schema).

## 4. Key Points

* Trades **read speed** for **write cost + redundancy + consistency risk**.
* Common techniques: precomputed columns, summary/rollup tables, materialized views, duplicated columns, storing JSON blobs.
* Requires a strategy to **keep redundant data in sync** (triggers, app logic, batch jobs).
* Used heavily in **data warehouses** and high-scale read paths.

## 5. Syntax

```sql
-- Add a denormalized counter maintained by app/trigger
ALTER TABLE posts ADD COLUMN comment_count INT DEFAULT 0;

-- Summary table refreshed periodically
CREATE TABLE daily_sales AS
SELECT order_date, SUM(amount) AS revenue, COUNT(*) AS orders
FROM orders GROUP BY order_date;
```

## 6. Example

```sql
-- Instead of COUNT(*) join on every page load:
SELECT title, comment_count FROM posts WHERE id = 42;
-- comment_count is kept current by a trigger on the comments table.
```

## 7. Real World Use Case

* Social media: store `like_count`/`comment_count` on the post row.
* Analytics dashboards: nightly rollup tables instead of scanning billions of raw rows.
* E-commerce: store `order_total` rather than summing `order_items` each time.

## 8. Interview Questions

1. **Q:** When would you denormalize?
   **A:** When read performance/joins are the bottleneck and the workload is read-heavy, accepting extra write complexity.
2. **Q:** Main risk of denormalization?
   **A:** Data inconsistency — the same fact stored in multiple places can diverge.
3. **Q:** How do you keep denormalized data consistent?
   **A:** Triggers, application logic, transactions, or scheduled recomputation/materialized views.
4. **Q:** Normalization vs denormalization trade-off?
   **A:** Normalization favors write integrity and storage; denormalization favors read speed.
5. **Q:** Example of denormalization in a warehouse?
   **A:** Star schema with a wide fact table and dimension tables to minimize joins.

## 9. Common Mistakes

* ❌ Denormalizing prematurely without measuring that joins are actually the bottleneck.
* ❌ Forgetting to keep duplicated data in sync (stale counters).
* ❌ Over-denormalizing OLTP systems, creating update anomalies.

## 10. Advanced Notes

* **Materialized views** are a managed form of denormalization (refresh on schedule or incrementally).
* CQRS patterns split a normalized **write model** from a denormalized **read model** synced via events.
* In distributed/NoSQL systems, denormalization (embedding) is often the default because cross-document joins are expensive or unsupported.
