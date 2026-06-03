# MySQL Architecture

## Difficulty Level

* Advanced

## 1. Basic Definition

MySQL uses a **layered architecture**: a connection/SQL layer (parser, optimizer, caches) sitting on top of a **pluggable storage engine layer** that handles the actual data storage, indexing, and locking.

## 2. Simple Explanation

Think of MySQL in two big parts: the "brain" (which understands SQL, plans queries, manages connections) and the "muscle" (storage engines like InnoDB that actually read/write data on disk). You can swap the muscle (engine) without changing the SQL you write.

## 3. Why It Is Used

Understanding the architecture explains performance behavior, why InnoDB is the default, how transactions and crash recovery work, and how to tune the server.

## 4. Key Points

**Layers (top to bottom):**

```mermaid
flowchart TD
    C[Clients / Connectors] --> CP[Connection Pool & Thread Handling]
    CP --> SQL[SQL Layer: Parser → Optimizer → Executor]
    SQL --> SE[Storage Engine API]
    SE --> INNO[InnoDB]
    SE --> MYI[MyISAM]
    SE --> MEM[MEMORY]
    INNO --> DISK[(Data + Redo/Undo Logs)]
```

* **Connection layer**: authentication, thread per connection.
* **SQL layer**: parser, query optimizer (cost-based), executor.
* **Storage engine layer**: pluggable; InnoDB is default.
* **InnoDB internals**: Buffer Pool (cache), Redo log (durability), Undo log (MVCC/rollback), doublewrite buffer, change buffer.

## 5. Syntax

```sql
SHOW ENGINES;                         -- list available storage engines
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW ENGINE INNODB STATUS;            -- internal state, deadlocks
```

## 6. Example

```sql
-- Inspect buffer pool usage (the most important InnoDB memory area)
SELECT * FROM information_schema.INNODB_BUFFER_POOL_STATS\G
```

## 7. Real World Use Case

* Sizing `innodb_buffer_pool_size` (~70–80% of RAM on a dedicated DB) to keep the working set in memory.
* Diagnosing deadlocks via `SHOW ENGINE INNODB STATUS`.

## 8. Interview Questions

1. **Q:** Describe MySQL's architecture.
   **A:** A connection layer, a SQL layer (parser/optimizer/executor), and a pluggable storage engine layer (InnoDB, MyISAM, etc.).
2. **Q:** What is the InnoDB buffer pool?
   **A:** The in-memory cache for data and index pages — the single most important performance tuning parameter.
3. **Q:** Redo vs undo log?
   **A:** Redo log ensures durability/crash recovery (replays committed changes); undo log supports rollback and MVCC (provides old row versions).
4. **Q:** Why is MySQL's engine layer "pluggable"?
   **A:** Different engines offer different trade-offs (transactions, locking, full-text) under the same SQL interface.
5. **Q:** What happened to the query cache?
   **A:** It was removed in MySQL 8.0 due to contention/scalability issues; use application-level caching instead.

## 9. Common Mistakes

* ❌ Leaving the buffer pool at the tiny default on a large server.
* ❌ Mixing engines without understanding transaction implications.
* ❌ Expecting a query cache in MySQL 8+.

## 10. Advanced Notes

* InnoDB uses a **clustered index** on the primary key; secondary indexes store the PK as the row pointer.
* The **redo log** + **doublewrite buffer** protect against torn pages on crash.
* MySQL 8 introduced the transactional **data dictionary**, atomic DDL, and the InnoDB-backed system tables.
* Tuning levers: buffer pool size/instances, redo log size, `innodb_flush_log_at_trx_commit`, and `sync_binlog` for the durability/throughput trade-off.
