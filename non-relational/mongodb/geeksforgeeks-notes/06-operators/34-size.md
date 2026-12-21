# $size (array length expression)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$size`** (as an expression) returns the **number of elements** in an array.

Key points:
- It returns the **count** of elements. It **errors** if the input is not an array (e.g. missing or a string), so check with `$isArray` first.
- Use it in **`$project`** and **`$addFields`**. In **`$match`** it works only through **`$expr`**.
- Good for filtering by array length, e.g. keep only **non-empty** arrays.

## Syntax
```javascript
// no-run
{ $size: <expression> }
```
The expression must resolve to an array.

## Examples: count, embedded array, filter by size
```javascript
db.arrays.drop();
db.arrays.insertMany([
  { _id: 1, name: "Asha", scores: [70, 82, 91, 64, 88, 77, 95] },
  { _id: 2, name: "Ravi", hobbies: { indoor: ["carrom", "chess"], outdoor: ["cricket"] }, scores: [55] },
  { _id: 3, name: "Neha", scores: "absent" }
]);

// 1) count elements of a top-level array
printjson(db.arrays.aggregate([
  { $match: { name: "Asha" } },
  { $project: { _id: 0, name: 1, scoreCount: { $size: "$scores" } } }
]).toArray());
// result: [ { name: 'Asha', scoreCount: 7 } ]

// 2) count elements of an array inside an embedded document
printjson(db.arrays.aggregate([
  { $match: { name: "Ravi" } },
  { $project: { _id: 0, name: 1, indoorCount: { $size: "$hobbies.indoor" } } }
]).toArray());
// result: [ { name: 'Ravi', indoorCount: 2 } ]

// 3) filter: scores is an array AND has more than 2 elements
printjson(db.arrays.aggregate([
  { $match: { $expr: { $and: [{ $isArray: "$scores" }, { $gt: [{ $size: "$scores" }, 2] }] } } },
  { $project: { _id: 0, name: 1 } }
]).toArray());
// result: [ { name: 'Asha' } ]
```

Deliberate error (my addition):
```javascript
// no-run
db.arrays.aggregate([{ $match: { name: "Neha" } }, { $project: { n: { $size: "$scores" } } }])
// MongoServerError: ... The argument to $size must be an array, but was of type: string
```

## Use cases
- **Count** elements in an array field.
- **Filter** documents by array length (more than, less than, equal to).
- **Add a derived field** with the length for later stages.
- Use in `$project`, `$match` (with `$expr`) and `$addFields`.
- With **flexible schemas**, check `$isArray` first for missing / non-array fields.

## The $size *query* operator (my addition)
There is also a **query** operator called `$size`. It matches arrays with an **exact** length only (no ranges):
```javascript
db.arrays.drop();
db.arrays.insertMany([{ _id: 1, tags: ["a", "b"] }, { _id: 2, tags: ["a"] }, { _id: 3, tags: [] }]);
printjson(db.arrays.find({ tags: { $size: 2 } }).toArray().map(d => d._id));       // result: [ 1 ]
printjson(db.arrays.find({ tags: { $size: 0 } }).toArray().map(d => d._id));       // result: [ 3 ]
// for "more than 1" use the expression form, or check that index 1 exists:
printjson(db.arrays.find({ "tags.1": { $exists: true } }).toArray().map(d => d._id)); // result: [ 1 ]
```

---
← [$isArray](33-isarray.md) | [Section overview](README.md) · [Quick view](notes.md) | [$arrayElemAt](35-arrayelemat.md) →
