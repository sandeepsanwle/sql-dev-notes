# MySQL Interview Questions (with Answers)

## Architecture & Engines

1. **Describe MySQL's architecture.**
   Connection layer → SQL layer (parser/optimizer/executor) → pluggable storage engine layer (InnoDB default).

2. **InnoDB vs MyISAM?**
   InnoDB: transactions, row-level locking, FKs, crash recovery, clustered index. MyISAM: no transactions, table-level locking, faster for some read-only cases, no crash recovery.

3. **What is the InnoDB buffer pool?**
   The in-memory cache for data/index pages; the #1 performance setting (~70–80% of RAM on a dedicated server).

4. **Redo log vs undo log?**
   Redo = durability/crash recovery (replays committed changes); undo = rollback + MVCC (old row versions).

5. **Default storage engine and isolation level?**
   Engine: InnoDB. Isolation: REPEATABLE READ.

6. **What happened to the query cache?**
   Removed in MySQL 8.0 due to contention; use application caching.

## Keys, Indexes & Performance

7. **In InnoDB, what is the clustered index?**
   The primary key — rows are physically stored in PK order; secondary indexes store the PK as the row pointer.

8. **Why keep the InnoDB primary key narrow?**
   Every secondary index stores the PK; a wide/random PK bloats all indexes and fragments pages.

9. **AUTO_INCREMENT vs UUID PK — performance?**
   Sequential auto-increment appends cleanly; random UUIDv4 causes page splits/fragmentation (consider UUIDv7/ULID).

10. **How do you find slow queries?**
    Enable the slow query log (`long_query_time`), use `performance_schema`/`sys`, and `EXPLAIN`.

11. **What is an invisible index?**
    An index the optimizer ignores (MySQL 8) — test the impact of dropping an index without actually dropping it.

12. **utf8 vs utf8mb4?**
    `utf8` is 3-byte (incomplete); `utf8mb4` is full 4-byte Unicode (supports emoji) — always use `utf8mb4`.

## Transactions & Locking

13. **What lock types does InnoDB use?**
    Row locks (shared/exclusive), gap locks, and next-key locks (record + gap) under REPEATABLE READ.

14. **How do you diagnose deadlocks?**
    `SHOW ENGINE INNODB STATUS` (LATEST DETECTED DEADLOCK section); fix with consistent lock ordering + retries.

15. **What does `innodb_flush_log_at_trx_commit` control?**
    Redo log flush behavior: 1 = full durability (fsync each commit); 2/0 = faster but can lose recent commits on crash.

## Replication & Scaling

16. **How does MySQL replication work?**
    Primary writes to the binlog; replica IO thread copies it, SQL thread applies it.

17. **ROW vs STATEMENT binlog format?**
    ROW logs actual row changes (safe/deterministic); STATEMENT logs SQL text (compact but risky with non-deterministic functions). Use ROW.

18. **What problem do GTIDs solve?**
    Cluster-wide transaction identity, simplifying failover (no manual binlog positions).

19. **What is InnoDB Cluster / Group Replication?**
    A built-in HA solution providing fault tolerance and (multi-)primary with automatic membership management.

20. **How do you check replication lag?**
    `SHOW REPLICA STATUS` → `Seconds_Behind_Source`.

## Backup & Misc

21. **mysqldump vs Percona XtraBackup?**
    mysqldump = logical (portable, slower, use `--single-transaction`); XtraBackup = physical, hot, fast for large InnoDB data.

22. **How do you do point-in-time recovery?**
    Restore a full backup, then replay binlogs (`mysqlbinlog`) up to the target time.

23. **Partition key constraint in MySQL?**
    It must be part of every unique/primary key on the partitioned table.

24. **How to secure a fresh MySQL install?**
    `mysql_secure_installation`, remove anonymous users/test DB, strong root password, least-privilege users, enforce TLS.

25. **What is the `sys` schema?**
    A set of views over `performance_schema` for easy diagnostics (e.g., full table scans, unused indexes).
