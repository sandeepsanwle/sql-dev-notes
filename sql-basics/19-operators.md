# Operators

## Difficulty Level

* Beginner

## 1. Basic Definition

**Operators** are symbols/keywords used in expressions to compare values, combine conditions, and perform arithmetic. Categories include arithmetic, comparison, logical, and special operators.

## 2. Simple Explanation

Operators are the verbs of conditions: equals, greater than, and, or, like, between, in. They let you build the rules that `WHERE` checks against.

## 3. Why It Is Used

* To filter data precisely.
* To compute values.
* To combine multiple conditions.

## 4. Key Points

| Type | Operators |
|------|-----------|
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Comparison | `=`, `<>` / `!=`, `<`, `>`, `<=`, `>=` |
| Logical | `AND`, `OR`, `NOT` |
| Range | `BETWEEN a AND b` |
| Set membership | `IN (...)`, `NOT IN (...)` |
| Pattern | `LIKE`, `ILIKE` (PG), `%` (any chars), `_` (one char) |
| NULL test | `IS NULL`, `IS NOT NULL` |
| Existence | `EXISTS`, `ANY`, `ALL` |

* `AND` has higher precedence than `OR` — use parentheses to be explicit.
* `LIKE '%term%'` can't use a normal index (leading wildcard).

## 5. Syntax

```sql
WHERE price BETWEEN 100 AND 500
  AND category IN ('books', 'toys')
  AND name LIKE 'A%'
  AND (discount IS NULL OR discount = 0);
```

## 6. Example

```sql
SELECT * FROM products
WHERE (price > 1000 OR rating >= 4.5)
  AND name LIKE '%pro%'
  AND stock <> 0;
```

## 7. Real World Use Case

* Search filters combining price range, category, and keyword.
* Promotions: items with no discount yet (`discount IS NULL`).

## 8. Interview Questions

1. **Q:** Difference between `LIKE` and `=`?
   **A:** `=` is exact match; `LIKE` supports pattern matching with wildcards `%` and `_`.
2. **Q:** What's the trap with `NOT IN` and NULLs?
   **A:** If the subquery/list contains a NULL, `NOT IN` can return no rows (unknown comparisons). Prefer `NOT EXISTS`.
3. **Q:** Precedence of AND vs OR?
   **A:** `AND` binds tighter than `OR`; use parentheses to make intent clear.
4. **Q:** Why is `LIKE '%abc'` slow?
   **A:** A leading wildcard prevents B-Tree index usage, forcing a scan.
5. **Q:** What does `%` do in arithmetic vs LIKE?
   **A:** In arithmetic it's modulo; in `LIKE` it's the "any characters" wildcard.

## 9. Common Mistakes

* ❌ `col = NULL` instead of `col IS NULL`.
* ❌ Forgetting parentheses around mixed `AND`/`OR`.
* ❌ `NOT IN (subquery with NULLs)` silently returning nothing.

## 10. Advanced Notes

* `ILIKE` (PostgreSQL) is case-insensitive matching; MySQL `LIKE` is case-insensitive by default depending on collation.
* For full-text search, use dedicated features (`MATCH ... AGAINST` in MySQL, `tsvector`/`to_tsquery` in PostgreSQL) instead of `LIKE`.
* Trigram indexes (`pg_trgm`) can accelerate `LIKE '%term%'` substring searches in PostgreSQL.
