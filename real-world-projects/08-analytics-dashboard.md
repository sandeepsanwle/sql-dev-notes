# 📊 Analytics Dashboard Database

**Level:** Advanced
**Concepts:** Star schema, fact/dimension tables, aggregation, materialized views.

## Star Schema ER Diagram

```mermaid
erDiagram
    DIM_DATE     ||--o{ FACT_SALES : ""
    DIM_PRODUCT  ||--o{ FACT_SALES : ""
    DIM_CUSTOMER ||--o{ FACT_SALES : ""
    DIM_STORE    ||--o{ FACT_SALES : ""

    FACT_SALES { bigint sale_id PK
                 int date_key FK
                 int product_key FK
                 int customer_key FK
                 int store_key FK
                 int quantity
                 decimal amount }
    DIM_PRODUCT { int product_key PK
                  string category }
    DIM_DATE { int date_key PK
               date full_date
               int month
               int year }
```

## Schema (DDL)

```sql
-- Dimensions (denormalized for fast joins)
CREATE TABLE dim_date (
    date_key   INT PRIMARY KEY,        -- e.g., 20260601
    full_date  DATE NOT NULL,
    day        INT, month INT, quarter INT, year INT,
    weekday    VARCHAR(10), is_weekend BOOLEAN
);

CREATE TABLE dim_product (
    product_key INT PRIMARY KEY,
    name        VARCHAR(150),
    category    VARCHAR(60),
    brand       VARCHAR(60)
);

CREATE TABLE dim_customer (
    customer_key INT PRIMARY KEY,
    name         VARCHAR(120),
    country      VARCHAR(60),
    segment      VARCHAR(40)
);

CREATE TABLE dim_store (
    store_key INT PRIMARY KEY,
    name      VARCHAR(100),
    region    VARCHAR(60)
);

-- Fact table (grain: one row per sale line item)
CREATE TABLE fact_sales (
    sale_id      BIGINT PRIMARY KEY,
    date_key     INT REFERENCES dim_date(date_key),
    product_key  INT REFERENCES dim_product(product_key),
    customer_key INT REFERENCES dim_customer(customer_key),
    store_key    INT REFERENCES dim_store(store_key),
    quantity     INT,
    amount       DECIMAL(12,2)
);

CREATE INDEX idx_fs_date ON fact_sales(date_key);
CREATE INDEX idx_fs_product ON fact_sales(product_key);
```

## Sample Analytical Queries

```sql
-- 1. Revenue by month and category
SELECT d.year, d.month, p.category, SUM(f.amount) AS revenue
FROM fact_sales f
JOIN dim_date d ON d.date_key = f.date_key
JOIN dim_product p ON p.product_key = f.product_key
GROUP BY d.year, d.month, p.category
ORDER BY d.year, d.month, revenue DESC;

-- 2. Top regions with running total (window function)
SELECT region, revenue,
       SUM(revenue) OVER (ORDER BY revenue DESC) AS running_total
FROM (
    SELECT s.region, SUM(f.amount) AS revenue
    FROM fact_sales f JOIN dim_store s ON s.store_key = f.store_key
    GROUP BY s.region
) t;

-- 3. Year-over-year growth by quarter
SELECT d.quarter, d.year, SUM(f.amount) AS revenue,
       LAG(SUM(f.amount)) OVER (PARTITION BY d.quarter ORDER BY d.year) AS prev_year
FROM fact_sales f JOIN dim_date d ON d.date_key = f.date_key
GROUP BY d.quarter, d.year;

-- 4. Customer segment performance
SELECT c.segment, COUNT(DISTINCT c.customer_key) AS customers,
       SUM(f.amount) AS revenue, AVG(f.amount) AS avg_sale
FROM fact_sales f JOIN dim_customer c ON c.customer_key = f.customer_key
GROUP BY c.segment;
```

## Materialized View for the Dashboard

```sql
CREATE MATERIALIZED VIEW mv_daily_sales AS
SELECT d.full_date, p.category, s.region,
       SUM(f.amount) AS revenue, SUM(f.quantity) AS units
FROM fact_sales f
JOIN dim_date d ON d.date_key = f.date_key
JOIN dim_product p ON p.product_key = f.product_key
JOIN dim_store s ON s.store_key = f.store_key
GROUP BY d.full_date, p.category, s.region;

CREATE UNIQUE INDEX ON mv_daily_sales(full_date, category, region);
-- Refresh on a schedule (pg_cron / job):
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_sales;
```

## Optimization Tips

- **Star schema** minimizes joins and makes aggregations intuitive.
- Define the **fact grain** first (here: one row per sale line item).
- Use **materialized views / summary tables** for dashboard queries (don't scan billions of fact rows live).
- Partition `fact_sales` by `date_key` (range) for pruning and retention.
- Columnar warehouses (BigQuery/Redshift/ClickHouse) excel here; for OLTP-style PG, BRIN indexes on `date_key` help huge tables.
- Keep analytics **separate** from the OLTP database (ETL/replication into the warehouse).

## Extend It

- Add `dim_promotion`, slowly changing dimensions (SCD Type 2), and an incremental ETL pipeline.
- Add `$facet`-style multi-metric rollups and cohort retention analysis.
