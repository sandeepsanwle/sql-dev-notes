# MySQL Storage Engines (InnoDB vs MyISAM)

## Difficulty Level

* Advanced

## 1. Basic Definition

A **storage engine** is the component that handles how MySQL stores, indexes, locks, and retrieves data on disk. MySQL supports multiple pluggable engines; **InnoDB** is the default and recommended one, while **MyISAM** is a legacy engine.

## 2. Simple Explanation

The storage engine is the part of MySQL that actually manages the files and indexes. InnoDB supports transactions and row locking (safe and concurrent); MyISAM is older, faster for some read-only cases but lacks transactions and uses table locks.

## 3. Why It Is Used

* To choose the right trade-offs (transactions, locking, durability) per table.
* InnoDB for almost everything; specialized engines for niche needs.

## 4. Key Points

| Feature | InnoDB | MyISAM | MEMORY |
|---------|--------|--------|--------|
| Transactions (ACID) | ✅ | ❌ | ❌ |
| Locking | Row-level | Table-level | Table-level |
| Foreign keys | ✅ | ❌ | ❌ |
| Crash recovery | ✅ (redo log) | ❌ (repair needed) | Data lost on restart |
| Full-text index | ✅ (5.6+) | ✅ | ❌ |
| Storage | Clustered (PK) | Non-clustered | In-RAM |
| Best for | OLTP, general use | Legacy/read-only | Temp/cache tables |

* **InnoDB is the default** since MySQL 5.5 and the right choice for nearly all workloads.
* MyISAM's table-level locking kills write concurrency.

## 5. Syntax

```sql
CREATE TABLE t (id INT PRIMARY KEY) ENGINE=InnoDB;
ALTER TABLE legacy ENGINE=InnoDB;     -- migrate from MyISAM
SHOW TABLE STATUS LIKE 't';            -- see engine per table
```

## 6. Example

```sql
-- Convert a legacy MyISAM table to InnoDB for transactions + row locking
ALTER TABLE old_logs ENGINE=InnoDB;
```

## 7. Real World Use Case

* InnoDB for orders/payments (need transactions + FKs).
* MEMORY engine for a fast, ephemeral lookup/cache table.
* Migrating old MyISAM tables to InnoDB for concurrency and crash safety.

## 8. Interview Questions

1. **Q:** InnoDB vs MyISAM — key differences?
   **A:** InnoDB has transactions, row-level locking, FKs, and crash recovery; MyISAM has none of these and uses table-level locking.
2. **Q:** Which is the default and why?
   **A:** InnoDB — it's ACID-compliant, concurrent, and crash-safe.
3. **Q:** When might MEMORY engine be used?
   **A:** For temporary/cache tables needing very fast access, accepting data loss on restart.
4. **Q:** Why does MyISAM hurt write-heavy workloads?
   **A:** Table-level locks serialize writes, blocking concurrent modifications.
5. **Q:** Does InnoDB support full-text search?
   **A:** Yes, since MySQL 5.6.

## 9. Common Mistakes

* ❌ Using MyISAM for new tables (no transactions, poor concurrency).
* ❌ Mixing engines and expecting transactions to cover MyISAM tables.
* ❌ Storing critical data in MEMORY tables.

## 10. Advanced Notes

* InnoDB's MVCC uses undo logs for consistent reads without blocking writers.
* `innodb_file_per_table` stores each table in its own `.ibd` file (easier space reclamation).
* MyISAM can corrupt on crash and require `REPAIR TABLE`; it has no redo log.
* Other engines: ARCHIVE (compressed write-once), CSV, FEDERATED, NDB (MySQL Cluster).
