# Events / Scheduled Jobs

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **database event** (a.k.a. scheduled event or job) is a task the database executes **automatically on a time schedule** (once or recurring), without external triggering. MySQL calls these "Events"; PostgreSQL uses `pg_cron`; SQL Server uses SQL Agent Jobs.

## 2. Simple Explanation

It's a built-in alarm clock for your database. "Every night at 2 AM, archive old orders." You define the schedule and the SQL to run, and the database handles it.

## 3. Why It Is Used

* **Maintenance**: purge/archive old data, rebuild indexes, refresh materialized views.
* **Periodic aggregation**: nightly rollups, daily reports.
* **Cleanup**: delete expired sessions/tokens.

## 4. Key Points

* MySQL requires the **event scheduler** to be ON (`SET GLOBAL event_scheduler = ON`).
* Can run `ONE TIME` or on a recurring `EVERY` interval.
* PostgreSQL has no native scheduler — use `pg_cron` extension or external cron.
* Prefer idempotent jobs and add logging/alerting.

## 5. Syntax

```sql
-- MySQL recurring event
CREATE EVENT ev_purge_sessions
ON SCHEDULE EVERY 1 DAY STARTS '2026-06-02 02:00:00'
DO
    DELETE FROM sessions WHERE expires_at < NOW();
```

## 6. Example

```sql
-- pg_cron (PostgreSQL): refresh a materialized view every hour
SELECT cron.schedule('refresh_sales', '0 * * * *',
    $$REFRESH MATERIALIZED VIEW CONCURRENTLY sales_summary$$);
```

## 7. Real World Use Case

* Nightly archival of completed orders to a history table.
* Hourly refresh of dashboard materialized views.
* Delete expired password-reset tokens every 15 minutes.

## 8. Interview Questions

1. **Q:** What is a scheduled event?
   **A:** A database task that runs automatically on a defined schedule.
2. **Q:** Does PostgreSQL have built-in scheduling?
   **A:** Not natively; use the `pg_cron` extension or OS cron / an external scheduler.
3. **Q:** How do you enable events in MySQL?
   **A:** Turn on the event scheduler: `SET GLOBAL event_scheduler = ON`.
4. **Q:** DB events vs OS cron — trade-offs?
   **A:** DB events keep logic with the data but are tied to one server; OS/external schedulers (Airflow, cron) centralize orchestration and are easier to monitor/scale.
5. **Q:** Why make scheduled jobs idempotent?
   **A:** So retries or double-runs don't corrupt data.

## 9. Common Mistakes

* ❌ Forgetting to enable the MySQL event scheduler (events silently don't run).
* ❌ Long-running jobs locking tables during peak hours.
* ❌ No logging/alerting, so failures go unnoticed.

## 10. Advanced Notes

* In replicated/HA setups, ensure jobs run on only **one** node (events may be disabled on replicas) to avoid duplicate execution.
* For complex pipelines, external orchestrators (Airflow, Dagster, cron + scripts) offer retries, dependencies, and observability beyond DB-native events.
* Combine events with materialized views and partition maintenance (creating next month's partition automatically).
