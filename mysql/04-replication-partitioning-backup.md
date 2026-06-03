# MySQL Replication, Partitioning & Backup

## Difficulty Level

* Advanced

## 1. Basic Definition

This covers MySQL's mechanisms for **replication** (copying data to replicas via the binary log), **partitioning** (splitting a table by a key), and **backup** (logical and physical), the operational backbone of production MySQL.

## 2. Simple Explanation

These are the "ops" features: keep copies of your data on other servers (replication), split big tables into chunks (partitioning), and make recoverable copies (backups).

## 3. Why It Is Used

* Replication → HA + read scaling.
* Partitioning → manageability + pruning for big tables.
* Backup → disaster recovery.

## 4. Key Points

### Replication
* Based on the **binary log (binlog)**; replica's IO thread copies it, SQL thread applies it.
* Formats: **ROW** (recommended), STATEMENT, MIXED.
* **GTID** (Global Transaction IDs) simplifies failover.
* Async by default; **semi-sync** plugin reduces data loss.

### Partitioning
* Types: RANGE, LIST, HASH, KEY.
* Partition key must be part of every unique/primary key.

### Backup
* **Logical**: `mysqldump`, `mysqlpump` (portable, slower).
* **Physical**: Percona XtraBackup (hot, fast).
* **PITR**: full backup + binlog replay.

## 5. Syntax

```sql
-- Range partitioning by year
CREATE TABLE sales (
    id INT, sale_date DATE, amount DECIMAL(10,2)
) PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax  VALUES LESS THAN MAXVALUE
);
```

```bash
# Logical backup + restore
mysqldump --single-transaction --routines --triggers app > app.sql
mysql app < app.sql

# Point-in-time: replay binlogs after restoring a full backup
mysqlbinlog --start-datetime="2026-06-01 02:00:00" binlog.000123 | mysql
```

## 6. Example

```sql
-- Enable GTID-based replication (my.cnf)
-- gtid_mode=ON
-- enforce_gtid_consistency=ON
-- log_bin=mysql-bin
CHANGE REPLICATION SOURCE TO SOURCE_HOST='primary', SOURCE_AUTO_POSITION=1;
START REPLICA;
SHOW REPLICA STATUS\G   -- check Seconds_Behind_Source
```

## 7. Real World Use Case

* Primary + read replicas with reads routed via ProxySQL.
* Monthly-partitioned events table with automated partition rotation.
* Nightly XtraBackup + continuous binlog archiving for PITR.

## 8. Interview Questions

1. **Q:** How does MySQL replication work?
   **A:** The primary writes changes to the binlog; replicas copy it (IO thread) and apply it (SQL thread), keeping data in sync.
2. **Q:** ROW vs STATEMENT binlog format?
   **A:** ROW logs actual row changes (deterministic, safe); STATEMENT logs SQL text (compact but risky with non-deterministic functions).
3. **Q:** What problem do GTIDs solve?
   **A:** They uniquely identify transactions cluster-wide, simplifying failover and avoiding manual binlog position tracking.
4. **Q:** What's the partition key constraint?
   **A:** It must be included in every unique/primary key of the partitioned table.
5. **Q:** mysqldump vs XtraBackup?
   **A:** mysqldump is logical (portable, slower, locks unless `--single-transaction`); XtraBackup is physical, hot, and fast for large InnoDB datasets.

## 9. Common Mistakes

* ❌ STATEMENT-based replication with non-deterministic queries (data drift).
* ❌ Ignoring `Seconds_Behind_Source` (replication lag).
* ❌ `mysqldump` without `--single-transaction` locking InnoDB tables.

## 10. Advanced Notes

* **Group Replication** / **InnoDB Cluster** provide multi-primary, fault-tolerant HA with automatic membership.
* Parallel replication (multi-threaded replica) reduces lag.
* Combine partition pruning with `EXPLAIN PARTITIONS` to verify only relevant partitions are read.
