# ER Diagrams (Entity-Relationship Diagrams)

## Difficulty Level

* Intermediate

## 1. Basic Definition

An **Entity-Relationship (ER) diagram** is a visual model of a database's structure, depicting **entities** (things/tables), their **attributes** (columns), and the **relationships** (associations) between them, including cardinality.

## 2. Simple Explanation

An ER diagram is a blueprint for your database. Boxes are tables (entities), lines connect related tables, and the line endings show how many of each relate to the other (one-to-one, one-to-many, many-to-many).

## 3. Why It Is Used

* To **plan** a schema before writing any SQL.
* To **communicate** design with the team.
* To spot missing entities/relationships early.

## 4. Key Points

* **Entity** = a table (Customer, Order). **Attribute** = a column. **Relationship** = how entities connect.
* **Cardinality**: 1:1, 1:N, M:N.
* **Primary key** uniquely identifies an entity; **foreign key** implements relationships.
* M:N relationships require a **junction (associative) table**.
* Crow's foot notation is the common visual standard.

## 5. Syntax

ER diagrams are visual, but Mermaid can express them as code:

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    CUSTOMER {
        int customer_id PK
        string name
        string email
    }
    ORDER {
        int order_id PK
        int customer_id FK
        decimal amount
    }
    ORDER_ITEM {
        int order_id FK
        int product_id FK
        int quantity
    }
    PRODUCT {
        int product_id PK
        string name
        decimal price
    }
```

## 6. Example

The diagram above models e-commerce: a customer **places** many orders; each order **contains** many order items; each item references a product. The M:N between orders and products is resolved by `ORDER_ITEM`.

## 7. Real World Use Case

* Designing a new app's database before development.
* Documenting an existing system for onboarding.
* Reviewing schema changes in design discussions.

## 8. Interview Questions

1. **Q:** What are the three components of an ER diagram?
   **A:** Entities, attributes, and relationships (with cardinality).
2. **Q:** How do you model a many-to-many relationship?
   **A:** Introduce a junction table holding foreign keys to both entities.
3. **Q:** What does crow's foot notation show?
   **A:** Cardinality and optionality (one/many, mandatory/optional) at each end of a relationship.
4. **Q:** Conceptual vs logical vs physical model?
   **A:** Conceptual = high-level entities/relationships; logical = tables/keys/normalization; physical = data types, indexes, storage.
5. **Q:** What's a weak entity?
   **A:** An entity that can't be uniquely identified without a parent (e.g., `order_item` depends on `order`).

## 9. Common Mistakes

* ❌ Forgetting the junction table for M:N relationships.
* ❌ Modeling attributes as entities or vice versa.
* ❌ Ignoring cardinality/optionality, leading to wrong FK nullability.

## 10. Advanced Notes

* ER models map to relational schemas via well-defined rules; M:N → junction table, multivalued attributes → separate table.
* Tools: dbdiagram.io, draw.io, MySQL Workbench, pgModeler, and Mermaid (as code, version-controlled).
* For analytical systems, dimensional modeling (star/snowflake) replaces strict ER normalization — see [star & snowflake](./04-star-and-snowflake-schema.md).
