# MongoDB Queries Cheat Sheet

## CRUD

```javascript
// Create
db.users.insertOne({ name: "Asha", age: 25 });
db.users.insertMany([{ name: "Ravi" }, { name: "Maya" }]);

// Read
db.users.find({ age: { $gte: 18 } }, { name: 1, _id: 0 }).sort({ name: 1 }).limit(10);
db.users.findOne({ email: "a@x.com" });

// Update
db.users.updateOne({ _id: 1 }, { $set: { active: true }, $inc: { logins: 1 } });
db.users.updateMany({ active: false }, { $set: { archived: true } });
db.users.updateOne({ _id: 2 }, { $set: { x: 1 } }, { upsert: true });

// Delete
db.users.deleteOne({ _id: 1 });
db.users.deleteMany({ active: false });
```

## Query operators

```javascript
{ age: { $gt: 18, $lte: 65 } }            // > >= < <=
{ status: { $in: ["paid","shipped"] } }   // IN
{ $or: [{ a: 1 }, { b: 2 }] }             // OR
{ name: { $regex: /^A/, $options: "i" } } // LIKE 'A%'
{ phone: { $exists: true, $ne: null } }   // IS NOT NULL
{ tags: "vip" }                            // array contains
```

## Update operators

```javascript
$set $unset $inc $mul
$push $pull $addToSet $pop      // arrays
```

## Aggregation pipeline

```javascript
db.orders.aggregate([
  { $match:  { status: "paid" } },                                   // WHERE
  { $group:  { _id: "$country", revenue: { $sum: "$amount" },
               orders: { $sum: 1 } } },                              // GROUP BY
  { $sort:   { revenue: -1 } },                                      // ORDER BY
  { $limit:  10 },
  { $project:{ country: "$_id", revenue: 1, _id: 0 } }               // SELECT
]);

// Join + flatten
db.customers.aggregate([
  { $lookup: { from:"orders", localField:"_id", foreignField:"customer_id", as:"orders" } },
  { $unwind: "$orders" }
]);
```

## Indexes

```javascript
db.users.createIndex({ email: 1 }, { unique: true });
db.orders.createIndex({ customer_id: 1, order_date: -1 });
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }); // TTL
db.orders.find({ customer_id: 1 }).explain("executionStats");
```

## SQL → MongoDB

| SQL | MongoDB |
|-----|---------|
| `WHERE a=1` | `{ a: 1 }` |
| `GROUP BY` | `$group` |
| `ORDER BY` | `.sort()` / `$sort` |
| `JOIN` | `$lookup` |
| `LIMIT/OFFSET` | `.limit()/.skip()` |
| `COUNT(*)` | `.countDocuments()` |
