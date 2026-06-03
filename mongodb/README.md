# 🍃 MongoDB Track

> A dedicated roadmap to MongoDB — the leading document-oriented NoSQL database.

## 📚 Roadmap

| # | Topic | File |
|---|-------|------|
| 1 | NoSQL Basics + Documents & Collections | This README (below) |
| 2 | MongoDB Architecture | [02-architecture.md](./02-architecture.md) |
| 3 | CRUD Operations | [03-crud.md](./03-crud.md) |
| 4 | Aggregation Pipeline | [04-aggregation.md](./04-aggregation.md) |
| 5 | Indexing, Replication & Sharding | [05-indexing-replication-sharding.md](./05-indexing-replication-sharding.md) |
| 6 | Transactions, Atlas & Mongoose | [06-transactions-atlas-mongoose.md](./06-transactions-atlas-mongoose.md) |
| 7 | MongoDB Interview Questions | [../interview-preparation/mongodb-interview-questions.md](../interview-preparation/mongodb-interview-questions.md) |

---

## 1. NoSQL Basics

**NoSQL** ("Not Only SQL") databases store data in non-relational models for flexibility and horizontal scale. Categories:

| Type | Example | Model |
|------|---------|-------|
| Document | MongoDB | JSON-like documents |
| Key-Value | Redis | key → value |
| Column-family | Cassandra | wide rows |
| Graph | Neo4j | nodes & edges |

### SQL vs MongoDB terminology

| SQL | MongoDB |
|-----|---------|
| Database | Database |
| Table | **Collection** |
| Row | **Document** (BSON) |
| Column | **Field** |
| Primary key | `_id` (auto `ObjectId`) |
| JOIN | `$lookup` (aggregation) or embedding |
| Schema (rigid) | Flexible schema (per-document) |

## Documents & Collections

A **document** is a BSON (binary JSON) object; a **collection** is a group of documents (no enforced schema by default):

```json
{
  "_id": ObjectId("..."),
  "name": "Asha",
  "email": "asha@mail.com",
  "addresses": [
    { "type": "home", "city": "Pune" }
  ],
  "orders": [ { "id": 101, "amount": 250 } ]
}
```

### Embedding vs Referencing (the key design decision)

| | Embedding (nested) | Referencing (normalized) |
|--|-------------------|--------------------------|
| Use when | Data accessed together, bounded size | Large/shared/unbounded data |
| Reads | Fast (one query) | Needs `$lookup`/multiple queries |
| Example | Order with its line items | User ↔ thousands of posts |

> **Rule of thumb:** "Data that is accessed together should be stored together." Model around your **query patterns**, not entities.

### Installation / connect

```bash
docker run --name mongo -p 27017:27017 -d mongo:7
mongosh                       # shell
use shop                      # switch/create database
db.customers.insertOne({ name: "Asha" })
```

➡️ Continue with [Architecture](./02-architecture.md).
