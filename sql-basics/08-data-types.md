# Data Types

## Difficulty Level

* Beginner

## 1. Basic Definition

A **data type** defines the kind of value a column can store (numbers, text, dates, booleans, JSON, etc.), including its storage size and the operations allowed on it.

## 2. Simple Explanation

Each column has a "type" that tells the database what kind of data lives there. A `price` column is a number, a `name` column is text, a `birthday` column is a date. Picking the right type saves space and prevents mistakes.

## 3. Why It Is Used

* To **validate** input (you can't put text in a number column).
* To **optimize storage** (a small int uses fewer bytes than text).
* To enable type-specific **operations** (date math, string functions).

## 4. Key Points

**Common categories (names vary by database):**

| Category | MySQL | PostgreSQL | Notes |
|----------|-------|------------|-------|
| Integer | `INT`, `BIGINT`, `TINYINT` | `INT`, `BIGINT`, `SMALLINT` | Whole numbers |
| Decimal | `DECIMAL(p,s)` | `NUMERIC(p,s)` | Exact money values |
| Float | `FLOAT`, `DOUBLE` | `REAL`, `DOUBLE PRECISION` | Approximate |
| String | `VARCHAR(n)`, `TEXT`, `CHAR(n)` | `VARCHAR(n)`, `TEXT`, `CHAR(n)` | `CHAR` is fixed-length |
| Date/Time | `DATE`, `DATETIME`, `TIMESTAMP` | `DATE`, `TIMESTAMP`, `TIMESTAMPTZ` | Use TZ-aware where possible |
| Boolean | `TINYINT(1)` / `BOOLEAN` | `BOOLEAN` | True/false |
| JSON | `JSON` | `JSON`, `JSONB` | Semi-structured |
| UUID | `CHAR(36)`/`BINARY(16)` | `UUID` | Unique identifiers |

* Use `DECIMAL`/`NUMERIC` for **money** — never `FLOAT` (rounding errors).
* `VARCHAR(n)` is variable length; `CHAR(n)` is padded fixed length.

## 5. Syntax

```sql
CREATE TABLE products (
    product_id  INT,
    name        VARCHAR(150),
    price       DECIMAL(10,2),   -- up to 99,999,999.99
    in_stock    BOOLEAN,
    created_at  TIMESTAMP,
    metadata    JSON
);
```

## 6. Example

```sql
INSERT INTO products VALUES
(1, 'Keyboard', 1299.99, TRUE, NOW(), '{"color":"black"}');
```

## 7. Real World Use Case

* `DECIMAL(10,2)` for prices and account balances.
* `TIMESTAMPTZ` for event times across time zones.
* `JSONB` (PostgreSQL) to store flexible product attributes.

## 8. Interview Questions

1. **Q:** Why not use FLOAT for money?
   **A:** Floating-point types are approximate and cause rounding errors; use exact `DECIMAL`/`NUMERIC`.
2. **Q:** CHAR vs VARCHAR?
   **A:** `CHAR(n)` is fixed length (padded with spaces); `VARCHAR(n)` stores only the actual length. Use VARCHAR unless values are truly fixed-size.
3. **Q:** JSON vs JSONB in PostgreSQL?
   **A:** `JSON` stores raw text (preserves formatting); `JSONB` stores a parsed binary form that's faster to query and can be indexed.
4. **Q:** What's the risk of choosing an oversized type?
   **A:** Wasted storage, larger indexes, and more memory/IO.
5. **Q:** TIMESTAMP vs TIMESTAMPTZ?
   **A:** `TIMESTAMPTZ` is timezone-aware (stored as UTC); prefer it to avoid timezone bugs.

## 9. Common Mistakes

* ❌ Storing money as `FLOAT`.
* ❌ Using `VARCHAR(255)` for everything by habit instead of sizing appropriately.
* ❌ Storing dates as strings (loses date math and sorting correctness).

## 10. Advanced Notes

* `DECIMAL(p,s)`: `p` = total digits, `s` = digits after the decimal. Storage and precision depend on these.
* `JSONB` supports **GIN indexes** for fast key/containment lookups.
* Integer width affects index size and the maximum value (e.g., signed `INT` max ≈ 2.1 billion — a classic overflow bug for high-volume ID columns; use `BIGINT`).
* PostgreSQL has rich native types: `inet`, `cidr`, `tsvector` (full-text), arrays, ranges, and custom `ENUM`/composite types.
