# 🐬 MySQL Track

> A dedicated roadmap to mastering MySQL — the world's most popular open-source relational database.

## 📚 Roadmap

| # | Topic | File |
|---|-------|------|
| 1 | MySQL Basics & Installation | This README (below) |
| 2 | MySQL Architecture | [02-architecture.md](./02-architecture.md) |
| 3 | Storage Engines (InnoDB, MyISAM) | [03-storage-engines.md](./03-storage-engines.md) |
| 4 | Replication, Partitioning, Backup | [04-replication-partitioning-backup.md](./04-replication-partitioning-backup.md) |
| 5 | Performance Tuning & Security | [05-performance-and-security.md](./05-performance-and-security.md) |
| 6 | MySQL Interview Questions | [../interview-preparation/mysql-interview-questions.md](../interview-preparation/mysql-interview-questions.md) |

---

## 1. MySQL Basics & Installation

### What is MySQL?
MySQL is an open-source RDBMS owned by Oracle, widely used in the LAMP stack and by major web platforms. It is known for speed, reliability, and ease of use.

### Installation (quick reference)

```bash
# Docker (recommended for learning)
docker run --name mysql -e MYSQL_ROOT_PASSWORD=secret -p 3306:3306 -d mysql:8

# Ubuntu
sudo apt install mysql-server && sudo mysql_secure_installation

# macOS
brew install mysql && brew services start mysql

# Connect
mysql -u root -p
```

### First commands

```sql
CREATE DATABASE shop;
USE shop;
SHOW DATABASES;
SHOW TABLES;
DESCRIBE customers;     -- table structure
SHOW CREATE TABLE customers;
```

### MySQL-specific syntax to know

| Feature | MySQL syntax |
|---------|--------------|
| Auto-increment PK | `id INT AUTO_INCREMENT PRIMARY KEY` |
| Limit rows | `LIMIT 10 OFFSET 20` |
| String quote | single quotes `'...'`; backticks for identifiers `` `col` `` |
| Current time | `NOW()`, `CURDATE()` |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE` |
| Case-insensitive LIKE | default (depends on collation) |

### Useful admin

```sql
SHOW PROCESSLIST;          -- active connections/queries
SHOW VARIABLES LIKE '%buffer%';
SHOW STATUS LIKE 'Threads%';
SHOW ENGINE INNODB STATUS; -- deadlocks, internals
```

➡️ Continue with [Architecture](./02-architecture.md).

## Interview-style key points

- Default storage engine since 5.5 is **InnoDB** (ACID, row locking, FKs).
- Default isolation level is **REPEATABLE READ**.
- `utf8mb4` is the correct charset for full Unicode (including emoji); legacy `utf8` is only 3-byte.
- Use `EXPLAIN`/`EXPLAIN ANALYZE` to inspect plans.
