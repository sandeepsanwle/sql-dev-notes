# 🏗️ Database Design

> Turning real-world requirements into well-structured tables and relationships.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [ER Diagrams](./01-er-diagrams.md) | Visual modeling of entities & relationships |
| 2 | [Relationships (1:1, 1:N, M:N)](./02-relationships.md) | The three cardinalities |
| 3 | [Schema Design & Data Modeling](./03-schema-design-and-modeling.md) | From requirements to schema |
| 4 | [Star & Snowflake Schema](./04-star-and-snowflake-schema.md) | Analytical/warehouse modeling |

> See also: [Normalization](../normalization) for reducing redundancy.

## 🔄 The Design Process

```mermaid
flowchart LR
    R[Requirements] --> C[Conceptual Model<br/>ER diagram]
    C --> L[Logical Model<br/>tables, keys, normalization]
    L --> P[Physical Model<br/>types, indexes, partitions]
    P --> DB[(Database)]
```

➡️ Start with [ER Diagrams](./01-er-diagrams.md).
