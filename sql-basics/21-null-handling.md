# NULL Handling

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

`NULL` represents a **missing, unknown, or inapplicable** value — *not* zero and *not* an empty string. SQL uses **three-valued logic** (TRUE, FALSE, UNKNOWN) when NULL is involved.

## 2. Simple Explanation

`NULL` means "we don't know." Comparing anything to an unknown gives "unknown," not true or false. So `NULL = NULL` is **not** true. You must use `IS NULL` / `IS NOT NULL` to test for it.

## 3. Why It Is Used

* To represent absent data (no middle name, no end date yet).
* To distinguish "zero" from "no value."

## 4. Key Points

* `NULL = NULL` → UNKNOWN (not TRUE). Use `IS NULL`.
* Most operations with NULL yield NULL (`NULL + 5 = NULL`).
* Aggregates ignore NULL (except `COUNT(*)`).
* `WHERE` keeps only rows evaluating to TRUE (UNKNOWN rows are excluded).
* Functions to handle NULL: `COALESCE`, `IFNULL`/`NVL`, `NULLIF`, `ISNULL`.

| Function | Purpose |
|----------|---------|
| `COALESCE(a, b, c)` | First non-NULL value |
| `IFNULL(a, b)` (MySQL) | `b` if `a` is NULL |
| `NULLIF(a, b)` | NULL if `a = b`, else `a` |

## 5. Syntax

```sql
WHERE column IS NULL;
WHERE column IS NOT NULL;
SELECT COALESCE(discount, 0) AS discount FROM orders;
```

## 6. Example

```sql
SELECT name,
       COALESCE(phone, 'N/A')          AS phone,
       COALESCE(discount, 0) * amount  AS discount_value
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.deleted_at IS NULL;
```

## 7. Real World Use Case

* Show "N/A" for missing phone numbers in a UI.
* Treat missing discount as 0 in calculations.
* Filter out soft-deleted rows (`deleted_at IS NULL`).

## 8. Interview Questions

1. **Q:** Is NULL equal to 0 or ''?
   **A:** No — NULL is "unknown/missing," distinct from zero or empty string.
2. **Q:** Why does `WHERE col = NULL` return nothing?
   **A:** Comparison with NULL yields UNKNOWN; `WHERE` only keeps TRUE rows. Use `IS NULL`.
3. **Q:** What does COALESCE do?
   **A:** Returns the first non-NULL argument from a list.
4. **Q:** What's the NOT IN + NULL pitfall?
   **A:** If the list contains NULL, `NOT IN` returns no rows because comparisons become UNKNOWN; use `NOT EXISTS`.
5. **Q:** Do aggregates count NULLs?
   **A:** No, except `COUNT(*)`; `AVG` divides by non-NULL count.

## 9. Common Mistakes

* ❌ `col = NULL` / `col <> NULL` (always use `IS [NOT] NULL`).
* ❌ Assuming `NULL + number` gives the number (it gives NULL).
* ❌ Forgetting NULLs break `NOT IN`.

## 10. Advanced Notes

* In `UNIQUE` constraints, multiple NULLs are usually allowed (NULLs are considered distinct) — DB-dependent.
* Three-valued logic affects `CHECK` constraints: a constraint passes unless it evaluates to FALSE (UNKNOWN passes).
* Sorting: NULLs group together; control placement with `NULLS FIRST/LAST` (PostgreSQL) or tricks in MySQL.
* `NULLIF(a, b)` is handy to avoid division-by-zero: `x / NULLIF(y, 0)` returns NULL instead of erroring.
