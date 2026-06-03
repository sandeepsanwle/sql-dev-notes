# Schema Design & Data Modeling

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

**Data modeling** is the process of defining the structure of data — entities, attributes, relationships, keys, and constraints — and **schema design** is the concrete arrangement of tables/columns/types that implements that model in a database.

## 2. Simple Explanation

It's the art of turning "what the business needs" into "tables and columns." You decide what to store, how pieces relate, what types to use, and what rules to enforce — before writing application code.

## 3. Why It Is Used

* To build a **scalable, maintainable, correct** foundation.
* To prevent costly redesigns later.
* To balance integrity (normalization) with performance (indexes/denormalization).

## 4. Key Points

* Three levels: **conceptual** (entities), **logical** (tables/keys/normal forms), **physical** (types/indexes/partitions).
* Choose **surrogate keys** (auto-increment/UUID) for stability.
* Apply **normalization** (usually to 3NF), then selectively denormalize.
* Define **constraints** (PK, FK, UNIQUE, CHECK, NOT NULL) to protect data.
* Plan **indexes** for known query patterns; add `created_at`/`updated_at` for auditing.
* Naming conventions: consistent, lowercase, singular/plural agreed across the team.

## 5. Syntax

```sql
CREATE TABLE orders (
    order_id    BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,  -- surrogate key
    customer_id BIGINT NOT NULL REFERENCES customers(customer_id),
    status      VARCHAR(20) NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending','paid','shipped','cancelled')),
    amount      DECIMAL(12,2) NOT NULL CHECK (amount >= 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ
);
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
```

## 6. Example

A blog schema: `users (1:N) posts (1:N) comments`, plus `tags` M:N `posts` via `post_tags`. Add indexes on `posts.user_id`, `comments.post_id`, and a unique `users.email`.

## 7. Real World Use Case

* Designing the database for a new SaaS product.
* Modeling a multi-tenant schema (tenant_id everywhere vs schema-per-tenant).
* Evolving a schema with migrations as features grow.

## 8. Interview Questions

1. **Q:** Walk through your schema design process.
   **A:** Gather requirements → identify entities/relationships (conceptual) → define tables/keys/normalize (logical) → choose types/indexes/partitions (physical) → iterate with query patterns.
2. **Q:** Surrogate vs natural key — which and why?
   **A:** Usually surrogate (stable, compact, no business meaning), keeping natural keys as UNIQUE constraints.
3. **Q:** How do query patterns influence schema?
   **A:** They drive indexing, denormalization, and partitioning decisions — design for how data is read/written.
4. **Q:** How do you handle multi-tenancy?
   **A:** Shared schema with `tenant_id` + row-level security, separate schemas, or separate databases — trade-offs in isolation vs operational overhead.
5. **Q:** What columns do you add for maintainability?
   **A:** `created_at`, `updated_at`, soft-delete (`deleted_at`), and audit fields.

## 9. Common Mistakes

* ❌ Designing tables without knowing the read/write patterns.
* ❌ Using natural keys that later change.
* ❌ Skipping constraints and relying on app validation only.
* ❌ EAV (entity-attribute-value) overuse, killing query-ability.

## 10. Advanced Notes

* **Schema migrations** must be backward-compatible during rolling deploys (expand/contract pattern).
* Consider **partitioning** for very large tables and **read replicas** for read scaling early in design.
* For analytics, design a separate **dimensional model** (star schema) rather than overloading the OLTP schema.
* Document the model (ER diagrams in repo) and enforce conventions with linters/migration reviews.
