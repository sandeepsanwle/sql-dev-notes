# MySQL Performance Tuning & Security

## Difficulty Level

* Advanced

## 1. Basic Definition

**Performance tuning** optimizes MySQL configuration, schema, and queries for speed; **security** hardens access, encryption, and privileges to protect data.

## 2. Simple Explanation

This is how you make MySQL fast (right memory settings, indexes, good queries) and safe (least-privilege users, TLS, no injection).

## 3. Why It Is Used

* To meet latency/throughput targets.
* To protect against breaches and meet compliance.

## 4. Key Points

### Performance
* **`innodb_buffer_pool_size`** ≈ 70–80% of RAM (dedicated server) — the #1 setting.
* Index `WHERE`/`JOIN`/`ORDER BY` columns; avoid `SELECT *`.
* Use `EXPLAIN` / slow query log to find issues.
* `innodb_flush_log_at_trx_commit` (1=safe, 2/0=faster, less durable).
* Connection pooling (ProxySQL); avoid too many threads.

### Security
* Least privilege via `GRANT`; never run apps as root.
* **Parameterized queries** to stop SQL injection.
* TLS for connections; encryption at rest (TDE / encrypted tablespaces).
* `mysql_secure_installation`; remove anonymous users/test DB.

## 5. Syntax

```sql
-- Find slow queries
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;

-- Least-privilege app user
CREATE USER 'app'@'%' IDENTIFIED BY '***' REQUIRE SSL;
GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'app'@'%';

-- Inspect a plan
EXPLAIN SELECT * FROM orders WHERE customer_id = 1 AND status = 'paid';
```

## 6. Example

```sql
-- Add a composite index to fix a slow filter+sort query
CREATE INDEX idx_orders_cust_date ON orders(customer_id, order_date);
-- Re-check: EXPLAIN should show 'Using index' / key = idx_orders_cust_date
```

## 7. Real World Use Case

* Cutting p99 latency by right-sizing the buffer pool and adding covering indexes.
* Enforcing TLS + least-privilege users to pass a security audit.

## 8. Interview Questions

1. **Q:** Most important InnoDB performance setting?
   **A:** `innodb_buffer_pool_size` — keep the working set in memory.
2. **Q:** How do you find and fix a slow query?
   **A:** Identify via slow query log/`performance_schema`, run `EXPLAIN`, then add indexes / rewrite to be sargable / avoid `SELECT *`.
3. **Q:** How do you prevent SQL injection in MySQL apps?
   **A:** Use prepared/parameterized statements and least privilege; never concatenate user input.
4. **Q:** What does `innodb_flush_log_at_trx_commit=1` mean?
   **A:** Flush+fsync the redo log on every commit (full ACID durability); 2/0 trade durability for speed.
5. **Q:** How do you secure a fresh MySQL install?
   **A:** Run `mysql_secure_installation`, remove anonymous users/test DB, set strong root password, enforce TLS, and create least-privilege users.

## 9. Common Mistakes

* ❌ Default tiny buffer pool on a big server.
* ❌ Granting `ALL PRIVILEGES` to app users.
* ❌ Over-indexing, slowing writes.
* ❌ Exposing port 3306 publicly.

## 10. Advanced Notes

* Use `performance_schema` and `sys` schema views (`sys.statements_with_full_table_scans`) for deep diagnostics.
* Consider partitioning, read replicas, and ProxySQL query routing for scale.
* MySQL 8 supports roles, caching_sha2_password auth, resource groups, and invisible indexes (test before dropping).
* Audit logging (Enterprise/MariaDB audit plugin) for compliance.
