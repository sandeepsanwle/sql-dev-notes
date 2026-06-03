# ⚙️ Stored Procedures & Functions

> Reusable, server-side logic stored in the database.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Stored Procedures](./01-stored-procedures.md) | Reusable routines, can modify data, support OUT params |
| 2 | [Functions](./02-functions.md) | Return a value, usable inside queries |

## Procedure vs Function — Quick Compare

| Aspect | Stored Procedure | Function |
|--------|------------------|----------|
| Returns | Optional (via OUT params/result sets) | Must return a value |
| Call from SQL `SELECT` | No (called via `CALL`/`EXEC`) | Yes |
| Can modify data (DML) | Yes | Limited (engine-dependent) |
| Transactions | Can manage | Usually cannot |
| Use case | Batch logic, workflows | Computations, reusable expressions |

➡️ Start with [Stored Procedures](./01-stored-procedures.md).
