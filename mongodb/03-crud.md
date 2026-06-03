# MongoDB CRUD Operations

## Difficulty Level

* Beginner → Intermediate

## 1. Basic Definition

**CRUD** in MongoDB = Create, Read, Update, Delete operations on documents within collections, using methods like `insertOne`, `find`, `updateOne`, and `deleteOne`.

## 2. Simple Explanation

Just like SQL has INSERT/SELECT/UPDATE/DELETE, MongoDB has document methods. Queries are written as JSON-like filter objects: `{ status: "active" }` means "where status equals active."

## 3. Why It Is Used

The fundamental operations to store and retrieve application data in MongoDB.

## 4. Key Points

| Operation | SQL | MongoDB |
|-----------|-----|---------|
| Create | INSERT | `insertOne` / `insertMany` |
| Read | SELECT | `find` / `findOne` |
| Update | UPDATE | `updateOne` / `updateMany` |
| Delete | DELETE | `deleteOne` / `deleteMany` |

* Query operators: `$eq`, `$gt`, `$gte`, `$lt`, `$in`, `$and`, `$or`, `$regex`, `$exists`.
* Update operators: `$set`, `$inc`, `$push`, `$pull`, `$unset`, `$addToSet`.
* `upsert: true` inserts if no match. Projection picks fields.

## 5. Syntax

```javascript
db.collection.insertOne({ ... })
db.collection.find({ filter }, { projection })
db.collection.updateOne({ filter }, { $set: { ... } }, { upsert: true })
db.collection.deleteMany({ filter })
```

## 6. Example

```javascript
// Create
db.customers.insertOne({ name: "Asha", country: "India", active: true });
db.customers.insertMany([{ name: "Ravi" }, { name: "Maya" }]);

// Read (filter + projection + sort + limit)
db.customers.find(
  { country: "India", active: true },
  { name: 1, _id: 0 }
).sort({ name: 1 }).limit(10);

// Range + IN
db.orders.find({ amount: { $gte: 100, $lt: 1000 }, status: { $in: ["paid","shipped"] } });

// Update
db.orders.updateOne({ _id: 101 }, { $set: { status: "shipped" }, $inc: { version: 1 } });
db.customers.updateMany({ active: false }, { $set: { archived: true } });

// Delete
db.orders.deleteMany({ status: "cancelled" });
```

## 7. Real World Use Case

* Inserting user/order documents from an app.
* Filtering active records for a dashboard.
* Atomic counters with `$inc` (likes, views).

## 8. Interview Questions

1. **Q:** How do you query "WHERE amount > 100" in MongoDB?
   **A:** `db.coll.find({ amount: { $gt: 100 } })`.
2. **Q:** Difference between `$set` and replacing a document?
   **A:** `$set` updates only specified fields; passing a plain object to `updateOne` without operators replaces the whole document (except `_id`).
3. **Q:** What does `upsert: true` do?
   **A:** Inserts a new document if no document matches the filter; otherwise updates.
4. **Q:** How do projections work?
   **A:** A second argument selects fields: `{ name: 1, _id: 0 }` returns `name` only.
5. **Q:** `updateOne` vs `updateMany`?
   **A:** `updateOne` modifies the first match; `updateMany` modifies all matches.

## 9. Common Mistakes

* ❌ Accidentally replacing a whole document by omitting update operators like `$set`.
* ❌ Forgetting `_id: 0` in projection when excluding the id.
* ❌ Expecting multi-document operations to be atomic without a transaction (single-document ops are atomic).

## 10. Advanced Notes

* Single-document operations are **atomic**; multi-document atomicity needs transactions (replica set/sharded).
* `findOneAndUpdate` returns the document (before/after) — useful for atomic read-modify-write.
* Bulk writes (`bulkWrite`) batch many operations efficiently.
* Use `explain("executionStats")` to verify index usage, just like SQL `EXPLAIN`.
