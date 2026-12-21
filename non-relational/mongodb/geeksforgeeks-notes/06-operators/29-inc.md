# $inc (increment)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$inc`** increases (or decreases) a **numeric** field by a given amount, **atomically**. It is the standard tool for **counters, scores and stock levels**.

Key features:
- **Atomic** — the change happens in place, inside one document, in one step.
- **Increment and decrement** — positive numbers add, **negative numbers subtract**.
- **Auto field creation** — a missing field is created and set to the amount.
- **Numbers only** — using it on a `null` or non-numeric field gives an **error**.
- **Safe under concurrency** — two users incrementing at once do not lose an update (no read-modify-write race).

## Syntax
```javascript
// no-run
{ $inc: { field1: amount1, field2: amount2, ... } }
```

## Examples: two fields at once, an array element, an embedded field
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", articles: 20, salary: 5000 },
  { _id: 2, name: "Ravi", points: [{ _id: "g_1", a: 5, b: 2 }, { _id: "g_2", a: 7, b: 1 }] },
  { _id: 3, name: "Neha", personal: { rank: 4 } }
]);

// 1) +10 articles and -100 salary in one update
db.contributors.updateOne({ name: "Asha" }, { $inc: { articles: 10, salary: -100 } });
printjson(db.contributors.findOne({ name: "Asha" }, { _id: 0, articles: 1, salary: 1 }));
// result: { articles: 30, salary: 4900 }

// 2) array element: find the element with _id "g_1" and add 10 to its "a" (uses positional $)
db.contributors.updateOne({ name: "Ravi", "points._id": "g_1" }, { $inc: { "points.$.a": 10 } });
printjson(db.contributors.findOne({ name: "Ravi" }).points);
// result: [ { _id: 'g_1', a: 15, b: 2 }, { _id: 'g_2', a: 7, b: 1 } ]

// 3) embedded field: rank + 2
db.contributors.updateOne({ name: "Neha" }, { $inc: { "personal.rank": 2 } });
print(db.contributors.findOne({ name: "Neha" }).personal.rank);
// result: 6

// (my addition) a missing field is created with the amount
db.contributors.updateOne({ name: "Neha" }, { $inc: { loginCount: 1 } });
print(db.contributors.findOne({ name: "Neha" }).loginCount);
// result: 1
```

Deliberate error (my addition):
```javascript
// no-run
db.contributors.updateOne({ name: "Neha" }, { $set: { bonus: null } });
db.contributors.updateOne({ name: "Neha" }, { $inc: { bonus: 1 } });
// MongoServerError: Plan executor error during update :: caused by :: Cannot apply $inc to a value
// of non-numeric type. {_id: 3} has the field 'bonus' of non-numeric type null
```

## Important points
- **Field creation** — missing fields start at the increment value.
- **null / non-numeric fields** — the update fails.
- **Atomic** — no concurrency problems between parallel updates.

---
← [$min (update operator)](28-min.md) | [Section overview](README.md) · [Quick view](notes.md) | [$mul (multiply a stored field)](30-mul.md) →
