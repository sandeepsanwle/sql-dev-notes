# 🧮 Normalization

> Organizing tables to reduce redundancy and prevent anomalies — then knowing when to denormalize for speed.

## 📚 Topics

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Normal Forms (1NF → BCNF)](./01-normal-forms.md) | The step-by-step normalization process |
| 2 | [Denormalization](./02-denormalization.md) | Trading redundancy for read performance |

## 🎯 Why Normalize?

```mermaid
graph TD
    A[Unnormalized Table] -->|Remove repeating groups| B[1NF]
    B -->|Remove partial dependencies| C[2NF]
    C -->|Remove transitive dependencies| D[3NF]
    D -->|Every determinant is a candidate key| E[BCNF]
```

| Anomaly | Problem | Fixed by Normalization |
|---------|---------|------------------------|
| Insertion | Can't add data without unrelated data | ✅ |
| Update | Same fact stored many places → inconsistency | ✅ |
| Deletion | Deleting one fact loses another | ✅ |

➡️ Start with [Normal Forms](./01-normal-forms.md).
