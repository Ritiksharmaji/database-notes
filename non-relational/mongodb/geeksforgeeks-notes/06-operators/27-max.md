# $max (update operator)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$max`** updates a field **only if the new value is greater** than the current value. It keeps a "highest value so far" (a high-water mark).

Key points:
- **Comparison logic** — update only when the given value is bigger.
- **BSON comparison order** — values of different types are compared by the BSON type order.
- **Dot notation** — works on nested fields.
- **Field creation** — if the field does not exist, it is **created** with the given value.
- **Methods** — works with `updateOne()`, `updateMany()` (and `findOneAndUpdate()`, `bulkWrite()`).

## Syntax
```javascript
// no-run
{ $max: { field1: value1, field2: value2, ... } }
```

## Examples: top-level and nested, with "no change" cases
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", salary: 3000, personal: { rank: 12 } },
  { _id: 2, name: "Ravi", salary: 4500, personal: { rank: 25 } }
]);

// 1a) 5000 > 3000, so salary becomes 5000
let r = db.contributors.updateOne({ name: "Asha" }, { $max: { salary: 5000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Asha" }).salary);   // result: 1 5000
// 1b) 4000 < 5000, so nothing changes
r = db.contributors.updateOne({ name: "Asha" }, { $max: { salary: 4000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Asha" }).salary);   // result: 0 5000

// 2a) nested: 30 > 25, so rank becomes 30
r = db.contributors.updateOne({ name: "Ravi" }, { $max: { "personal.rank": 30 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Ravi" }).personal.rank);   // result: 1 30
// 2b) nested: 13 < 30, so nothing changes
r = db.contributors.updateOne({ name: "Ravi" }, { $max: { "personal.rank": 13 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Ravi" }).personal.rank);   // result: 0 30

// (my addition) field does not exist -> it is created
db.contributors.updateOne({ name: "Asha" }, { $max: { bestScore: 88 } });
print(db.contributors.findOne({ name: "Asha" }).bestScore);   // result: 88
```

Old tutorials use `db.collection.update()`. It is **deprecated** — mongosh still accepts it but prints a warning. Use `updateOne()` or `updateMany()` instead.
```javascript
// no-run
db.contributors.update({ name: "Asha" }, { $max: { salary: 5000 } })   // old form
// DeprecationWarning: Collection.update() is deprecated. Use updateOne, updateMany, or bulkWrite.
```

## Important points
- `$max` is for **updates**: it changes a field only when the new value is greater.
- It does **not filter** documents. To *find* documents at or above a threshold, use the query operator `$gte` (or `$max` as an aggregation expression to compute a value). (my addition: correction)
- Comparing different BSON types follows the **type order** (sometimes called **type bracketing**): e.g. any string is "greater" than any number. So `$max: { salary: "high" }` would replace a numeric salary with a string. Keep types consistent.

---
← [$setOnInsert (detail)](26-setoninsert.md) | [Section overview](README.md) · [Quick view](notes.md) | [$min (update operator)](28-min.md) →
