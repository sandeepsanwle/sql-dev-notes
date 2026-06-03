# MongoDB Aggregation Pipeline

## Difficulty Level

* Intermediate → Advanced

## 1. Basic Definition

The **aggregation pipeline** processes documents through a sequence of **stages** (`$match`, `$group`, `$sort`, `$project`, `$lookup`, etc.), where each stage transforms the stream and passes results to the next — MongoDB's equivalent of complex SQL with GROUP BY/JOIN.

## 2. Simple Explanation

It's an assembly line for data: filter documents, group them, reshape them, join others, and sort — each step feeding the next. It's how you do analytics and reporting in MongoDB.

## 3. Why It Is Used

* To **aggregate** (sum, count, average) and group data.
* To **join** collections (`$lookup`) and reshape documents.
* To build reports/analytics server-side.

## 4. Key Points — Common Stages

| Stage | SQL analogy | Purpose |
|-------|-------------|---------|
| `$match` | WHERE | Filter documents |
| `$group` | GROUP BY | Aggregate by key |
| `$project` | SELECT | Reshape/select fields |
| `$sort` | ORDER BY | Sort |
| `$limit`/`$skip` | LIMIT/OFFSET | Paginate |
| `$lookup` | JOIN | Join another collection |
| `$unwind` | — | Flatten an array into rows |
| `$count` | COUNT | Count documents |

* Put `$match` and `$sort` **early** (use indexes, reduce data).
* Accumulators in `$group`: `$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`.

## 5. Syntax

```javascript
db.collection.aggregate([
  { $match: { ... } },
  { $group: { _id: "$field", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } }
]);
```

## 6. Example

```javascript
// Revenue per country for paid orders (SQL: GROUP BY + SUM + ORDER BY)
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$country", revenue: { $sum: "$amount" }, orders: { $sum: 1 } } },
  { $sort: { revenue: -1 } },
  { $limit: 10 }
]);

// Join customers with their orders ($lookup) and flatten
db.customers.aggregate([
  { $lookup: { from: "orders", localField: "_id", foreignField: "customer_id", as: "orders" } },
  { $unwind: "$orders" },
  { $group: { _id: "$name", total: { $sum: "$orders.amount" } } }
]);
```

## 7. Real World Use Case

* Sales/revenue dashboards and KPIs.
* Funnel/cohort analysis.
* Denormalizing related data for API responses via `$lookup`.

## 8. Interview Questions

1. **Q:** What is the aggregation pipeline?
   **A:** A multi-stage data processing framework where each stage transforms documents and passes them to the next.
2. **Q:** SQL GROUP BY equivalent in MongoDB?
   **A:** The `$group` stage with accumulators like `$sum`/`$avg`.
3. **Q:** What does `$lookup` do?
   **A:** A left-outer join to another collection.
4. **Q:** Why place `$match` early?
   **A:** To filter using indexes and reduce the documents flowing through later stages (performance).
5. **Q:** What does `$unwind` do?
   **A:** Deconstructs an array field, outputting one document per array element.

## 9. Common Mistakes

* ❌ Putting `$match` after expensive stages, processing more data than needed.
* ❌ Forgetting `$lookup` can be slow without an index on the foreign field.
* ❌ Huge `$group` results exceeding memory (use `allowDiskUse`).

## 10. Advanced Notes

* The pipeline can use indexes only for leading `$match`/`$sort` stages; verify with `explain`.
* `$facet` runs multiple sub-pipelines in one pass (e.g., results + total count for pagination).
* `$merge`/`$out` write pipeline results to a collection (materialized aggregations).
* Window functions arrived via `$setWindowFields` (running totals, rankings) — like SQL `OVER()`.
