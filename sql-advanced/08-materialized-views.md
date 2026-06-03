# Materialized Views

## Difficulty Level

* Advanced

## 1. Basic Definition

A **materialized view** is a database object that **stores the physical result** of a query on disk, unlike a regular view which recomputes on every access. It must be **refreshed** to reflect changes in the underlying data.

## 2. Simple Explanation

A regular view runs its query every time you read it. A materialized view runs the query once, saves the result like a table, and serves that cached result instantly — at the cost of the data being as fresh as the last refresh.

## 3. Why It Is Used

* To **cache expensive aggregations/joins** for fast reads.
* To power dashboards/reports without re-scanning huge tables.
* To pre-compute analytics.

## 4. Key Points

* Stores results physically → fast reads, but **stale** until refreshed.
* **Refresh** can be full or (in some engines) incremental.
* PostgreSQL: `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`.
* MySQL has **no native** materialized views — emulate with summary tables + triggers/jobs.
* Trade-off: read speed & freshness vs storage & refresh cost.

## 5. Syntax

```sql
-- PostgreSQL
CREATE MATERIALIZED VIEW sales_by_day AS
SELECT order_date, COUNT(*) AS orders, SUM(amount) AS revenue
FROM orders GROUP BY order_date;

-- Refresh (CONCURRENTLY avoids locking reads; needs a unique index)
CREATE UNIQUE INDEX ON sales_by_day(order_date);
REFRESH MATERIALIZED VIEW CONCURRENTLY sales_by_day;
```

## 6. Example

```sql
-- Dashboard reads are now instant:
SELECT * FROM sales_by_day WHERE order_date >= CURRENT_DATE - 30;
-- A scheduled job runs REFRESH every hour to keep it reasonably fresh.
```

## 7. Real World Use Case

* Hourly-refreshed revenue/KPI dashboards.
* Pre-aggregated leaderboards or trending content.
* Heavy reporting joins precomputed overnight.

## 8. Interview Questions

1. **Q:** View vs materialized view?
   **A:** A view recomputes each query (always fresh, no storage); a materialized view stores results (fast reads, but needs refreshing and can be stale).
2. **Q:** How do you refresh a materialized view without blocking reads (PostgreSQL)?
   **A:** `REFRESH MATERIALIZED VIEW CONCURRENTLY` (requires a unique index).
3. **Q:** Does MySQL support materialized views?
   **A:** Not natively — emulate with summary tables maintained by triggers or scheduled jobs.
4. **Q:** Trade-offs of materialized views?
   **A:** Faster reads and lower load vs extra storage, refresh overhead, and potential staleness.
5. **Q:** When would you choose one?
   **A:** When an expensive query is read frequently and slight staleness is acceptable.

## 9. Common Mistakes

* ❌ Forgetting to refresh → stale data.
* ❌ Non-concurrent refresh locking the view during long rebuilds.
* ❌ Using a materialized view where real-time accuracy is required.

## 10. Advanced Notes

* Incremental/continuous refresh: PostgreSQL lacks native incremental MVs (extensions like `pg_ivm` exist); Oracle supports fast refresh; some warehouses auto-maintain MVs.
* Materialized views are a managed form of **denormalization**; combine with scheduled events ([events](../triggers-and-events/02-events.md)) for refresh automation.
* For near-real-time, consider CDC-driven streaming aggregations (Materialize, ksqlDB) instead of periodic refresh.
