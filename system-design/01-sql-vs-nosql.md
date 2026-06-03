# SQL vs NoSQL

## Difficulty Level

* Advanced

## 1. Basic Definition

**SQL (relational)** databases store structured data in tables with fixed schemas and strong consistency; **NoSQL** databases (document, key-value, column-family, graph) offer flexible schemas and horizontal scalability, often trading strict consistency for availability.

## 2. Simple Explanation

SQL is like a strict spreadsheet with rules and relationships — great when data is structured and correctness matters. NoSQL is more flexible — great when data shapes vary, you need huge scale, or you have specialized access patterns.

## 3. Why It Is Used

To pick the right tool: the choice shapes scalability, consistency, development speed, and cost.

## 4. Key Points

| Factor | SQL | NoSQL |
|--------|-----|-------|
| Schema | Fixed, enforced | Flexible/dynamic |
| Scaling | Vertical (then shard) | Horizontal by design |
| Consistency | Strong (ACID) | Often eventual (BASE) |
| Joins | First-class | Limited / app-side |
| Best for | Transactions, relations | Scale, flexible data |
| Examples | PostgreSQL, MySQL | MongoDB, Cassandra, Redis, Neo4j |

* **Use SQL when:** strong consistency, complex queries/joins, transactions (finance, orders).
* **Use NoSQL when:** flexible/evolving schema, massive scale, specialized model (documents, graphs, cache).
* **Polyglot persistence:** use both (e.g., PostgreSQL for orders + Redis for sessions + Elasticsearch for search).

## 5. Syntax

Architectural decision, not syntax. Decision checklist:

```text
- Is data highly relational? -> SQL
- Need ACID transactions across entities? -> SQL
- Schema changes constantly / nested docs? -> Document NoSQL
- Need <1ms key lookups / caching? -> Key-value (Redis)
- Heavy write throughput / time-series? -> Column-family / specialized
- Relationship-heavy traversals? -> Graph
```

## 6. Example

```text
E-commerce platform (polyglot):
  - PostgreSQL: orders, payments, inventory (ACID, relations)
  - Redis: cart, sessions, rate limits (fast key-value)
  - Elasticsearch: product search (full-text)
  - MongoDB: product catalog with varied attributes (flexible docs)
```

## 7. Real World Use Case

* Banking core ledger → SQL (ACID, integrity).
* Real-time analytics / IoT → column-family/time-series.
* Social graph → graph database.
* Caching layer → Redis.

## 8. Interview Questions

1. **Q:** When would you choose NoSQL over SQL?
   **A:** Flexible/evolving schemas, very high scale, or specialized models (documents, key-value, graph) where strict relational consistency isn't required.
2. **Q:** Can NoSQL be ACID?
   **A:** Yes — e.g., MongoDB supports multi-document ACID transactions; many NoSQL stores still favor availability/eventual consistency.
3. **Q:** What is polyglot persistence?
   **A:** Using multiple database types in one system, each suited to its workload.
4. **Q:** Does NoSQL mean "no schema"?
   **A:** No — it means flexible/implicit schema; structure is enforced by the application instead.
5. **Q:** Why is horizontal scaling easier in many NoSQL systems?
   **A:** They're designed around partitioning/sharding and avoid cross-node joins/transactions that complicate scaling SQL.

## 9. Common Mistakes

* ❌ Choosing NoSQL for trendiness when relational integrity is needed.
* ❌ Forcing relational data into a document model and recreating joins painfully.
* ❌ Ignoring that modern SQL (PostgreSQL JSONB) covers many "NoSQL" needs.

## 10. Advanced Notes

* "NewSQL" (CockroachDB, Spanner, YugabyteDB) provides relational semantics with horizontal scale + strong consistency.
* The boundary blurs: PostgreSQL does JSON/documents; some NoSQL adds SQL-like query layers.
* Decide on **access patterns and consistency requirements first**, then pick technology — not the reverse.
