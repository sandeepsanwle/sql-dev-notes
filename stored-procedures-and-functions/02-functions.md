# Functions (User-Defined Functions)

## Difficulty Level

* Intermediate

## 1. Basic Definition

A **user-defined function (UDF)** is a stored routine that **returns a value** (scalar or table) and can be used **directly within SQL expressions** like a built-in function.

## 2. Simple Explanation

A function takes inputs and returns an output, and you can use it right inside a query: `SELECT full_name(first, last) FROM users`. Functions are about *computing and returning*, not performing side-effecting actions.

## 3. Why It Is Used

* To **reuse calculations** across many queries.
* To **encapsulate logic** (tax calculation, formatting).
* **Table-valued functions** return result sets usable in `FROM`.

## 4. Key Points

* Must `RETURN` a value (scalar) or table.
* **Usable inside `SELECT`/`WHERE`** (unlike procedures).
* Often **deterministic** (same input → same output); some engines require declaring this.
* Generally should avoid side effects (DML) — engine-dependent.
* Scalar UDFs called per-row can be slow at scale.

## 5. Syntax

```sql
-- PostgreSQL scalar function
CREATE FUNCTION order_total_with_tax(amount NUMERIC, rate NUMERIC)
RETURNS NUMERIC
LANGUAGE sql IMMUTABLE AS $$
    SELECT amount * (1 + rate);
$$;

SELECT order_id, order_total_with_tax(amount, 0.18) AS total FROM orders;
```

## 6. Example

```sql
-- MySQL function
DELIMITER //
CREATE FUNCTION full_name(first VARCHAR(50), last VARCHAR(50))
RETURNS VARCHAR(101)
DETERMINISTIC
BEGIN
    RETURN CONCAT(first, ' ', last);
END //
DELIMITER ;

SELECT full_name(first_name, last_name) FROM customers;
```

## 7. Real World Use Case

* Format phone numbers/names consistently.
* Compute tax, discounts, or distance.
* Table-valued function returning "orders in date range" reused across reports.

## 8. Interview Questions

1. **Q:** Function vs procedure?
   **A:** Functions return a value and are used inside queries; procedures perform actions and are called separately.
2. **Q:** What is a deterministic function?
   **A:** One that always returns the same output for the same input (no randomness/time/DB state) — enables optimizations/indexing.
3. **Q:** Scalar vs table-valued function?
   **A:** Scalar returns one value; table-valued returns a result set usable in `FROM`.
4. **Q:** Performance risk of scalar UDFs?
   **A:** Called once per row, they can be slow and block parallelism; inline expressions or set-based logic is faster.
5. **Q:** Can functions modify data?
   **A:** Generally discouraged/limited; behavior varies (PostgreSQL `VOLATILE` functions can, SQL Server scalar UDFs cannot).

## 9. Common Mistakes

* ❌ Heavy scalar UDFs in `WHERE` killing index usage and performance.
* ❌ Marking a non-deterministic function as deterministic (wrong results/caching).
* ❌ Trying to do transaction control inside a function.

## 10. Advanced Notes

* PostgreSQL volatility categories — `IMMUTABLE`, `STABLE`, `VOLATILE` — tell the planner how aggressively it can cache/reorder calls; correct labeling matters for performance and index use (e.g., expression indexes need `IMMUTABLE`).
* SQL Server 2019+ can **inline** scalar UDFs to remove their per-row penalty.
* Function-based/expression indexes (`CREATE INDEX ON t (lower(email))`) let you index a function's output for fast lookups.
