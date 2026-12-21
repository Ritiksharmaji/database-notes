# $reverseArray
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$reverseArray`** returns a **new array** with the elements in **reverse order**.

Key points:
- Useful for **display** (e.g. newest first) and for processing from the end.
- Used in stages like **`$project`** and **`$addFields`**.

## Syntax
```javascript
// no-run
{ $reverseArray: <array expression> }
```
The argument can be an array field, an inline array, or any expression that gives an array.

## Features
- **Non-destructive** — the stored array is **not** changed.
- **Null / missing** — the result is **null**.
- **Empty array** — the result is an empty array.
- **Top level only** — nested arrays inside are **not** reversed.
- **Display order** — e.g. show the latest entries first.
- **Composable** — combine with `$slice`, `$arrayElemAt`, `$cond`.

## Examples: numbers, strings, embedded array, edge cases
```javascript
db.arrays.drop();
db.arrays.insertMany([
  { _id: 1, name: "Asha", marks: [2, 4, 5, 6] },
  { _id: 2, name: "Ravi", fruits: ["mango", "banana", "guava", "apple"] },
  { _id: 3, name: "Neha", games: { outdoor: ["kabaddi", "cricket", "hockey"] }, grid: [[1, 2], [3, 4]], empty: [] }
]);

// 1) numbers
printjson(db.arrays.aggregate([{ $match: { name: "Asha" } },
  { $project: { _id: 0, rev: { $reverseArray: "$marks" } } }]).toArray());
// result: [ { rev: [ 6, 5, 4, 2 ] } ]

// 2) strings
printjson(db.arrays.aggregate([{ $match: { name: "Ravi" } },
  { $project: { _id: 0, rev: { $reverseArray: "$fruits" } } }]).toArray());
// result: [ { rev: [ 'apple', 'guava', 'banana', 'mango' ] } ]

// 3) embedded array, plus (my addition) nested arrays, empty array, missing field
printjson(db.arrays.aggregate([{ $match: { name: "Neha" } },
  { $project: { _id: 0,
      games: { $reverseArray: "$games.outdoor" },
      grid:  { $reverseArray: "$grid" },
      empty: { $reverseArray: "$empty" },
      none:  { $reverseArray: "$nothing" } } }]).toArray());
// result: [ { games: [ 'hockey', 'cricket', 'kabaddi' ], grid: [ [ 3, 4 ], [ 1, 2 ] ], empty: [], none: null } ]
// The inner arrays [1,2] and [3,4] keep their own order.
```

## Use cases
- **Display** in reverse — comments, timestamps, latest first.
- **Process last-to-first** when the logic needs it.
- **Custom order** when normal sorting does not fit.
- **Missing / null** → null (handle with `$cond` / `$ifNull`).
- **Empty** → empty array.
- Only the **top-level** array is reversed.

One line to remember: **array expressions read arrays without changing them — check `$isArray` before `$size`, index 0 is first and -1 is last.**

---

# Part 6 — Array query operators (my addition)

The pages of this section use arrays in filters (`$in`, `$elemMatch` in the positional example). Two more query operators are needed to work with arrays well. This whole part is (my addition).

---
← [$concatArrays](36-concatarrays.md) | [Section overview](README.md) · [Quick view](notes.md) | [$elemMatch (my addition)](38-elemmatch.md) →
