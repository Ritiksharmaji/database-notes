# $concatArrays
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$concatArrays`** joins **two or more arrays** into **one** array.

Key points:
- Keeps the elements in their **original order** (array 1 first, then array 2, …).
- Used in aggregation stages to **transform** data.
- Can join **array fields** with **fixed (static) arrays** or other expressions.

## Syntax
```javascript
// no-run
{ $concatArrays: [ <array1>, <array2>, ... <arrayN> ] }
```
- Each argument must resolve to an **array**.
- Returns one array with all elements, in the given order.
- If **any** argument is **null or missing**, the result is **null**.

## Features
- **Many arrays** — any number, any size, any element types.
- **Order kept** — elements stay in source order.
- **Null / missing** — the result is null, so add conditional logic (`$ifNull`) when needed.
- **Versatile** — works with fields from the same document and with inline arrays.

## Examples: two number fields, two string fields, embedded + static
```javascript
db.arrays.drop();
db.arrays.insertMany([
  { _id: 1, name: "Asha",  oddMarks: [1, 3, 5], evenMarks: [2, 4] },
  { _id: 2, name: "Ravi",  fruits: ["mango", "banana"], veggies: ["okra", "tomato"] },
  { _id: 3, name: "Neha",  games: { indoor: ["carrom", "chess"] } },
  { _id: 4, name: "Karan", oddMarks: [7] }                       // no evenMarks
]);

// 1) join two number arrays
printjson(db.arrays.aggregate([
  { $match: { name: "Asha" } },
  { $project: { _id: 0, all: { $concatArrays: ["$oddMarks", "$evenMarks"] } } }
]).toArray());
// result: [ { all: [ 1, 3, 5, 2, 4 ] } ]

// 2) join two string arrays
printjson(db.arrays.aggregate([
  { $match: { name: "Ravi" } },
  { $project: { _id: 0, basket: { $concatArrays: ["$fruits", "$veggies"] } } }
]).toArray());
// result: [ { basket: [ 'mango', 'banana', 'okra', 'tomato' ] } ]

// 3) embedded array + a fixed array
printjson(db.arrays.aggregate([
  { $match: { name: "Neha" } },
  { $project: { _id: 0, games: { $concatArrays: ["$games.indoor", ["ludo", "snooker"]] } } }
]).toArray());
// result: [ { games: [ 'carrom', 'chess', 'ludo', 'snooker' ] } ]

// 4) (my addition) missing field -> null; fix it with $ifNull
printjson(db.arrays.aggregate([
  { $match: { name: "Karan" } },
  { $project: { _id: 0, raw: { $concatArrays: ["$oddMarks", "$evenMarks"] },
                safe: { $concatArrays: ["$oddMarks", { $ifNull: ["$evenMarks", []] }] } } }
]).toArray());
// result: [ { raw: null, safe: [ 7 ] } ]
```

## Use cases
- **Combine** data from several array fields of one document.
- **Collect** arrays from different documents (together with `$group` + `$push`, then `$reduce`) into one array.
- **Append** a fixed list to a document's array.
- Note: it only **joins** arrays. It does **not flatten** nested arrays — for that use `$reduce` or `$unwind`.

---
← [$arrayElemAt](35-arrayelemat.md) | [Section overview](README.md) · [Quick view](notes.md) | [$reverseArray](37-reversearray.md) →
