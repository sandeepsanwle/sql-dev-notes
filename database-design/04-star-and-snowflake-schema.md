# Star & Snowflake Schema

## Difficulty Level

* Advanced

## 1. Basic Definition

**Star** and **snowflake** schemas are **dimensional modeling** patterns used in data warehouses. A **star schema** has a central **fact table** linked to denormalized **dimension tables**. A **snowflake schema** normalizes those dimensions into sub-dimensions, forming a snowflake shape.

## 2. Simple Explanation

For analytics, you store measurable events (sales, clicks) in a big **fact table** in the center, surrounded by **dimension tables** describing context (date, product, customer). Star = flat dimensions (fast). Snowflake = dimensions split into related tables (less redundancy, more joins).

## 3. Why It Is Used

* To make **analytical queries fast and intuitive** (slicing/dicing by dimensions).
* To support **BI tools**, OLAP cubes, and dashboards.
* To separate analytics from the transactional (OLTP) system.

## 4. Key Points

| Aspect | Star Schema | Snowflake Schema |
|--------|-------------|------------------|
| Dimensions | Denormalized (one table each) | Normalized into sub-tables |
| Joins | Fewer | More |
| Query speed | Faster | Slightly slower |
| Storage | More redundancy | Less redundancy |
| Complexity | Simpler | More complex |

* **Fact table** = measures (numeric, additive) + foreign keys to dimensions.
* **Dimension table** = descriptive attributes (who/what/when/where).
* **Grain** = the level of detail of one fact row (define it first!).

## 5. Syntax

```sql
-- Fact table
CREATE TABLE fact_sales (
    sale_id     BIGINT PRIMARY KEY,
    date_key    INT REFERENCES dim_date(date_key),
    product_key INT REFERENCES dim_product(product_key),
    customer_key INT REFERENCES dim_customer(customer_key),
    quantity    INT,
    amount      DECIMAL(12,2)   -- measure
);

-- Dimension (star: denormalized)
CREATE TABLE dim_product (
    product_key INT PRIMARY KEY,
    name        VARCHAR(150),
    category    VARCHAR(50),     -- in snowflake, this would link to dim_category
    brand       VARCHAR(50)
);
```

## 6. Example

```mermaid
erDiagram
    DIM_DATE     ||--o{ FACT_SALES : ""
    DIM_PRODUCT  ||--o{ FACT_SALES : ""
    DIM_CUSTOMER ||--o{ FACT_SALES : ""
    DIM_STORE    ||--o{ FACT_SALES : ""
```

A query: "total revenue by product category per month" joins `fact_sales` to `dim_product` and `dim_date`, then groups.

## 7. Real World Use Case

* Retail sales analytics (revenue by region/product/time).
* Web analytics (events fact + user/page/time dimensions).
* Financial reporting cubes.

## 8. Interview Questions

1. **Q:** Star vs snowflake schema?
   **A:** Star uses denormalized dimensions (fewer joins, faster); snowflake normalizes dimensions (less redundancy, more joins).
2. **Q:** What is a fact table?
   **A:** The central table holding measurable, numeric events plus foreign keys to dimensions.
3. **Q:** What is "grain"?
   **A:** The level of detail represented by one fact row (e.g., one line item per transaction); it must be defined first.
4. **Q:** Why not just query the OLTP database for analytics?
   **A:** OLTP schemas are normalized for writes; heavy analytical scans hurt transactional performance — separate the workloads.
5. **Q:** What is a slowly changing dimension (SCD)?
   **A:** A dimension whose attributes change over time; SCD types (1=overwrite, 2=add new row/version, 3=track previous) define how history is kept.

## 9. Common Mistakes

* ❌ Not defining the fact grain first, leading to inconsistent aggregations.
* ❌ Over-snowflaking, adding joins that hurt query performance for marginal storage savings.
* ❌ Mixing OLTP and OLAP in one schema/database.

## 10. Advanced Notes

* **Fact types**: transactional, periodic snapshot, accumulating snapshot.
* **SCD Type 2** is the workhorse for historical analysis (effective_from/effective_to + surrogate keys).
* Modern columnar warehouses (BigQuery, Snowflake, Redshift, ClickHouse) often favor **wide denormalized tables** over strict star schemas because columnar storage makes wide scans cheap.
* Star schemas pair with OLAP operations: roll-up, drill-down, slice, dice, pivot.
