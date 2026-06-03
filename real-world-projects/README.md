# 🏗️ Real-World Database Projects

> Learn by building. Each project includes a schema (DDL), an ER diagram, sample queries, and optimization tips — from beginner to advanced.

## 📚 Projects

| # | Project | Level | Key Concepts |
|---|---------|-------|--------------|
| 1 | [E-commerce Database](./01-ecommerce.md) | 🟢→🟡 | Orders, junction tables, inventory |
| 2 | [Banking System](./02-banking.md) | 🟡→🔴 | Transactions, ACID, double-entry |
| 3 | [Hospital Management](./03-hospital.md) | 🟡 | Scheduling, M:N, history |
| 4 | [School Management](./04-school.md) | 🟢→🟡 | Enrollments, grades |
| 5 | [Inventory Management](./05-inventory.md) | 🟡 | Stock movements, suppliers |
| 6 | [Social Media Database](./06-social-media.md) | 🟡→🔴 | Followers, feeds, self-joins |
| 7 | [Chat Application](./07-chat-app.md) | 🟡→🔴 | Messages, partitioning |
| 8 | [Analytics Dashboard](./08-analytics-dashboard.md) | 🔴 | Star schema, aggregation |

## 🎯 How to Use

1. Read the schema and recreate it in your local database.
2. Insert sample data.
3. Run the provided queries and try writing your own.
4. Apply the optimization tips and inspect plans with `EXPLAIN`.
5. Extend the schema with a new feature.

## 🧩 Suggested Learning Path

```mermaid
flowchart LR
    E[E-commerce] --> S[School]
    S --> I[Inventory]
    I --> H[Hospital]
    H --> B[Banking]
    B --> SM[Social Media]
    SM --> C[Chat App]
    C --> A[Analytics Dashboard]
```

> All schemas use ANSI SQL with notes where MySQL/PostgreSQL differ.
