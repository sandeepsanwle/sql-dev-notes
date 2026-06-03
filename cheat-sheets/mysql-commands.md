# MySQL Commands Cheat Sheet

## CLI / admin

```bash
mysql -u user -p -h host -P 3306 db
mysqldump --single-transaction --routines --triggers db > db.sql   # backup
mysql db < db.sql                                                  # restore
```

```sql
SHOW DATABASES;            USE db;
SHOW TABLES;               DESCRIBE t;        SHOW CREATE TABLE t\G
SHOW INDEX FROM t;         SHOW PROCESSLIST;
SHOW ENGINE INNODB STATUS\G   -- deadlocks/internals
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW STATUS LIKE 'Threads%';
```

## MySQL-specific SQL

```sql
-- Auto-increment PK
id INT AUTO_INCREMENT PRIMARY KEY;

-- Upsert
INSERT INTO t (id, v) VALUES (1,'a')
ON DUPLICATE KEY UPDATE v = VALUES(v);

-- Limit / offset
SELECT * FROM t ORDER BY id LIMIT 20 OFFSET 40;

-- Backticks for identifiers, NOW()/CURDATE()
SELECT `order`, NOW(), CURDATE() FROM `orders`;

-- String funcs
SELECT CONCAT(first,' ',last), GROUP_CONCAT(tag) FROM t GROUP BY id;
```

## Engines & charset

```sql
CREATE TABLE t (...) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
ALTER TABLE legacy ENGINE=InnoDB;     -- migrate from MyISAM
SHOW ENGINES;
```

## Performance

```sql
EXPLAIN SELECT ...;          EXPLAIN ANALYZE SELECT ...;   -- 8.0.18+
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
-- Diagnostics via sys schema
SELECT * FROM sys.statements_with_full_table_scans LIMIT 10;
```

## Replication

```sql
CHANGE REPLICATION SOURCE TO SOURCE_HOST='primary', SOURCE_AUTO_POSITION=1;
START REPLICA;   SHOW REPLICA STATUS\G   -- Seconds_Behind_Source
```

## Security

```sql
CREATE USER 'app'@'%' IDENTIFIED BY '***' REQUIRE SSL;
GRANT SELECT, INSERT, UPDATE, DELETE ON db.* TO 'app'@'%';
FLUSH PRIVILEGES;
```

## Key types

`INT/BIGINT`, `DECIMAL(p,s)`, `VARCHAR(n)`, `TEXT`, `DATETIME/TIMESTAMP`, `JSON`, `BOOLEAN` (TINYINT(1)), `ENUM`.
