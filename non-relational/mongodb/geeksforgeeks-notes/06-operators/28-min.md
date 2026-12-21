# $min (update operator)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$min`** updates a field **only if the new value is smaller** than the current value. It keeps a "lowest value so far".

Key features:
- **Conditional update** — changes the value only when the new one is smaller.
- **Minimum thresholds** — enforces lower bounds, e.g. best (lowest) rank or lowest price seen.
- **Nested fields** — dot notation.
- **Auto field creation** — creates the field if it is missing.
- **BSON comparison** — type-aware comparison by BSON order.

## Syntax
```javascript
// no-run
{ $min: { field1: value1, field2: value2, ... } }
```

| Part | Meaning |
|---|---|
| `$min` | the conditional "keep the smaller" update |
| `field1`, `field2` | the fields to check and maybe update |
| `value1`, `value2` | the new values to compare with the current values |

## Examples
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Neha",  salary: 3500, personal: { rank: 20 } },
  { _id: 2, name: "Karan", salary: 2800, personal: { rank: 9 } }
]);

// 1) 2000 < 3500, so salary becomes 2000
let r = db.contributors.updateOne({ name: "Neha" }, { $min: { salary: 2000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Neha" }).salary);   // result: 1 2000

// 2) 4000 > 2000, so nothing changes
r = db.contributors.updateOne({ name: "Neha" }, { $min: { salary: 4000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Neha" }).salary);   // result: 0 2000

// 3) nested: 13 < 20, so rank becomes 13
r = db.contributors.updateOne({ name: "Neha" }, { $min: { "personal.rank": 13 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Neha" }).personal.rank);   // result: 1 13

// 4) nested: 30 > 9, so Karan's rank stays 9
r = db.contributors.updateOne({ name: "Karan" }, { $min: { "personal.rank": 30 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Karan" }).personal.rank);  // result: 0 9
```

## Important points
- Updates only if the given value is **less** than the current value.
- Works on **nested** fields via dot notation.
- **Creates** the field if it does not exist.
- Use with `updateOne()` and `updateMany()`.
- Good for **minimum thresholds** on fields like rank or price.

Real-life pair (my addition): a product document can keep `lowestPrice` with `$min` and `highestPrice` with `$max` in the **same** update every time the price changes.

---
← [$max (update operator)](27-max.md) | [Section overview](README.md) · [Quick view](notes.md) | [$inc (increment)](29-inc.md) →
