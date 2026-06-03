# 🐘 PostgreSQL Track

> A dedicated roadmap to mastering PostgreSQL — the world's most advanced open-source relational database.

## 📚 Roadmap

| # | Topic | File |
|---|-------|------|
| 1 | PostgreSQL Basics & Installation | This README (below) |
| 2 | PostgreSQL Architecture & MVCC | [02-architecture.md](./02-architecture.md) |
| 3 | JSON / JSONB Support | [03-json-support.md](./03-json-support.md) |
| 4 | Indexing (B-Tree, GIN, GiST, BRIN) | [04-indexing.md](./04-indexing.md) |
| 5 | Extensions | [05-extensions.md](./05-extensions.md) |
| 6 | Partitioning, Replication, Tuning, Security | [06-partitioning-replication-tuning-security.md](./06-partitioning-replication-tuning-security.md) |
| 7 | PostgreSQL Interview Questions | [../interview-preparation/postgresql-interview-questions.md](../interview-preparation/postgresql-interview-questions.md) |

---

## 1. PostgreSQL Basics & Installation

### What is PostgreSQL?
PostgreSQL ("Postgres") is an open-source, standards-compliant, object-relational database famous for correctness, extensibility, advanced SQL features (window functions, CTEs, rich types), and strong JSON support.

### Installation

```bash
# Docker
docker run --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:16

# Ubuntu
sudo apt install postgresql

# macOS
brew install postgresql@16 && brew services start postgresql@16

# Connect
psql -U postgres
```

### Essential psql meta-commands

| Command | Action |
|---------|--------|
| `\l` | List databases |
| `\c dbname` | Connect to a database |
| `\dt` | List tables |
| `\d table` | Describe table |
| `\di` | List indexes |
| `\du` | List roles |
| `\x` | Toggle expanded output |
| `\timing` | Toggle query timing |

### PostgreSQL-specific syntax to know

| Feature | Postgres syntax |
|---------|-----------------|
| Auto-increment PK | `id SERIAL` or `GENERATED ALWAYS AS IDENTITY` |
| Upsert | `INSERT ... ON CONFLICT (col) DO UPDATE` |
| Return rows | `INSERT/UPDATE/DELETE ... RETURNING *` |
| Case-insensitive LIKE | `ILIKE` |
| Rich types | `UUID`, `JSONB`, arrays, `tsvector`, ranges, `inet` |
| String concat | `||` |

### Why developers love Postgres
- Transactional DDL (rollback `CREATE TABLE`!).
- `JSONB`, full-text search, arrays, and custom types built in.
- Extensible (PostGIS, pg_trgm, pgvector, TimescaleDB).
- Strict standards compliance and a powerful, honest query planner.

➡️ Continue with [Architecture & MVCC](./02-architecture.md).
