# Database Design Interview Questions (with Answers)

## Modeling Fundamentals

1. **Walk me through your database design process.**
   Requirements → identify entities/relationships (conceptual ER) → tables/keys/normalize to ~3NF (logical) → types/indexes/partitions (physical) → iterate against query patterns.

2. **Surrogate vs natural key — which do you prefer?**
   Usually surrogate (stable, compact, no business meaning), keeping natural keys as UNIQUE constraints.

3. **How do you model one-to-many?**
   Foreign key on the "many" side referencing the "one" side's primary key.

4. **How do you model many-to-many?**
   A junction table with FKs to both entities (often a composite PK), plus any relationship attributes.

5. **When would you use a one-to-one relationship?**
   To split optional/large/sensitive columns, for access control, or performance.

## Normalization

6. **Explain 1NF, 2NF, 3NF.**
   1NF: atomic values, unique rows. 2NF: no partial dependency on a composite key. 3NF: no transitive dependency (non-key→non-key).

7. **What normal form do most OLTP apps target and why?**
   3NF — a practical balance of integrity and simplicity.

8. **When and why denormalize?**
   Read-heavy workloads where joins are the bottleneck; trade redundancy + sync cost for read speed.

9. **What anomalies does normalization prevent?**
   Insertion, update, and deletion anomalies caused by redundant data.

## Practical Scenarios

10. **Design a schema for an e-commerce site.**
    `customers`, `products`, `orders`, `order_items` (junction), `categories`, `payments`. FKs link them; index FK and lookup columns; store price snapshot in `order_items`.

11. **How do you store money?**
    `DECIMAL/NUMERIC` (exact), never `FLOAT`.

12. **How do you handle soft deletes?**
    A `deleted_at` timestamp (or `is_deleted` flag); filter it in queries; consider partial indexes.

13. **How would you design multi-tenancy?**
    Shared schema with `tenant_id` + row-level security (simple, cost-efficient), schema-per-tenant, or database-per-tenant (stronger isolation, more ops). Trade-offs in isolation vs overhead.

14. **How do you handle schema changes safely in production?**
    Expand/contract pattern: add new nullable columns, backfill, switch reads/writes, then remove old — keep migrations backward-compatible during rolling deploys.

15. **How do you store a hierarchy (categories with subcategories)?**
    Adjacency list (`parent_id`) with recursive CTEs, materialized path, nested sets, or closure table — choose based on read/write patterns.

16. **How do you design for an audit trail?**
    History/audit tables populated by triggers or CDC; or temporal tables; store who/what/when/old/new.

17. **EAV (entity-attribute-value) — pros/cons?**
    Flexible for sparse/dynamic attributes but hard to query, index, and validate; prefer JSONB or proper columns when possible.

18. **How do you decide what to index during design?**
    Index primary/foreign keys, columns in frequent `WHERE`/`JOIN`/`ORDER BY`, and unique business keys — guided by expected query patterns.

19. **Star vs snowflake schema for analytics?**
    Star = denormalized dimensions (fewer joins, faster); snowflake = normalized dimensions (less redundancy, more joins).

20. **What is a slowly changing dimension (SCD)?**
    A dimension whose attributes change over time; Type 1 overwrites, Type 2 versions rows (history), Type 3 keeps previous value.

## Red Flags Interviewers Listen For

- Using `FLOAT` for money. ❌
- No primary keys / relying on app for uniqueness. ❌
- Storing CSV lists in a column (violates 1NF). ❌
- Designing without knowing query patterns. ❌
- Over-normalizing or over-denormalizing without justification. ❌
