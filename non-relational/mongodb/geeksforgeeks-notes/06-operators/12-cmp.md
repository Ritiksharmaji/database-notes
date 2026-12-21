# $cmp (compare two values)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$cmp`** compares two values and returns a **number** that tells their order. It is an **aggregation expression**, not a query operator. It is used in pipelines, e.g. for sorting helpers and conditional logic.

Key points:
- It compares **two expressions**.
- It returns **`-1`, `0` or `1`**.
- Useful inside pipelines for comparison-based fields and conditions.
- It works across **different data types** by using the **BSON comparison order**.

## Syntax
```javascript
// no-run
{ $cmp: [ <expression1>, <expression2> ] }
```

| Part | Meaning |
|---|---|
| `<expression1>` | the first value or field |
| `<expression2>` | the second value or field |

## Features
| Result | Meaning |
|---|---|
| `-1` | the first value is **smaller** |
| `0` | the two values are **equal** |
| `1` | the first value is **bigger** |

- It can compare **embedded fields** (`"$size.height"`).
- It looks at both **value and type**.
- When the types differ, it uses the **BSON type order** (my addition: e.g. any number < any string < any object < any array; `null` is near the bottom).
- It is used in stages like `$project`, `$addFields`, `$sort` (on a computed field) and in conditions (`$cond`).

## Examples: field vs constant, embedded field vs embedded field
```javascript
db.rooms.drop();
db.rooms.insertMany([
  { _id: 1, label: "Square room", side: 4 },
  { _id: 2, label: "Long room",   size: { length: 3, breadth: 6 } }
]);

// 1) compare a field with a fixed value
printjson(db.rooms.aggregate([
  { $match: { label: "Square room" } },
  { $project: { _id: 0, label: 1, result: { $cmp: ["$side", 4] } } }
]).toArray());
// result: [ { label: 'Square room', result: 0 } ]    <- 4 equals 4

// 2) compare two fields of an embedded document
printjson(db.rooms.aggregate([
  { $match: { label: "Long room" } },
  { $project: { _id: 0, label: 1, result: { $cmp: ["$size.length", "$size.breadth"] } } }
]).toArray());
// result: [ { label: 'Long room', result: -1 } ]     <- length 3 is smaller than breadth 6

// 3) (my addition) different types: BSON order says number < string
printjson(db.rooms.aggregate([
  { $limit: 1 },
  { $project: { _id: 0, numVsText: { $cmp: [100, "100"] }, textVsText: { $cmp: ["B", "a"] } } }
]).toArray());
// result: [ { numVsText: -1, textVsText: -1 } ]      <- "B" < "a" because capital letters come first
```

## Comparison operators inside aggregation (my addition)
`$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte` also exist as **aggregation expressions**. There they take an **array of two values** and return **`true` / `false`** (where `$cmp` returns -1/0/1). Use them with `$expr` to **compare two fields of the same document**, which a normal query cannot do.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, item: "pen",      stock: 5,  reorderLevel: 10 },
  { _id: 2, item: "notebook", stock: 40, reorderLevel: 20 },
  { _id: 3, item: "eraser",   stock: 20, reorderLevel: 20 }
]);
// query form: field vs constant      expression form: field vs field (needs $expr)
printjson(db.products.find({ $expr: { $lte: ["$stock", "$reorderLevel"] } }).toArray().map(d => d.item));
// result: [ 'pen', 'eraser' ]
printjson(db.products.aggregate([
  { $project: { _id: 0, item: 1, needsOrder: { $lt: ["$stock", "$reorderLevel"] } } }
]).toArray());
// result: [ { item: 'pen', needsOrder: true }, { item: 'notebook', needsOrder: false },
//           { item: 'eraser', needsOrder: false } ]
```

One line to remember: **`$gt` in a filter selects documents; `$gt` or `$cmp` in a pipeline returns true/false or -1/0/1.**

---

# Part 2 — Logical operators

---
← [$regex (my addition)](11-regex.md) | [Section overview](README.md) · [Quick view](notes.md) | [Logical query operators (overview)](13-logical-query-operators.md) →
