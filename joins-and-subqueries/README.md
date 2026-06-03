# 🔗 Joins & Subqueries

> Joins combine rows from multiple tables; subqueries nest one query inside another. Together they unlock the full power of relational data.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Inner Join](./01-inner-join.md) | Only matching rows from both tables |
| 2 | [Left Join](./02-left-join.md) | All left rows + matches |
| 3 | [Right Join](./03-right-join.md) | All right rows + matches |
| 4 | [Full Outer Join](./04-full-join.md) | All rows from both sides |
| 5 | [Cross Join](./05-cross-join.md) | Cartesian product |
| 6 | [Self Join](./06-self-join.md) | A table joined to itself |
| 7 | [Subqueries](./07-subqueries.md) | Query inside a query |
| 8 | [Correlated Subqueries](./08-correlated-subqueries.md) | Subquery referencing the outer query |
| 9 | [EXISTS, ANY, ALL](./09-exists-any-all.md) | Existence & quantified comparisons |

## 🧩 Join Types at a Glance

```mermaid
graph LR
    subgraph A[Table A]
      a1((A only))
    end
    subgraph B[Table B]
      b1((B only))
    end
    a1 --- m((Match))
    m --- b1
```

| Join | Returns |
|------|---------|
| `INNER JOIN` | Rows with a match in **both** tables |
| `LEFT JOIN` | **All** left rows + matched right (NULLs where none) |
| `RIGHT JOIN` | **All** right rows + matched left |
| `FULL JOIN` | **All** rows from both (NULLs where none) |
| `CROSS JOIN` | Every left row × every right row |
| `SELF JOIN` | Table joined to itself |

## 🖼️ Venn-Style Mental Model

```text
INNER:    A ∩ B            (intersection)
LEFT:     A   (+ A∩B)      (everything in A)
RIGHT:    B   (+ A∩B)      (everything in B)
FULL:     A ∪ B            (union)
```

## 💡 Golden Rules

1. Always specify the join condition (`ON`) — a missing one becomes an accidental cross join.
2. Filtering the "outer" table in `WHERE` after a `LEFT JOIN` can silently turn it into an inner join — put such conditions in the `ON` clause instead.
3. Index the join columns (usually FK → PK) for performance.

➡️ Start with [Inner Join](./01-inner-join.md).
