# $arrayElemAt
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$arrayElemAt`** returns **one element** of an array by its **index** (position).

Key points:
- Returns the element at a given position.
- Handy for the **first**, the **last**, or any element.
- Works in aggregation stages for data transformation.
- Gets a single element without extra logic.

## Syntax
```javascript
// no-run
{ $arrayElemAt: [ <array>, <index> ] }
```

| Part | Meaning |
|---|---|
| `<array>` | an array, or an expression that gives an array |
| `<index>` | a whole number; positive or negative |

## Features
- **Positive index** — counts from the start; the first element is index **0**.
- **Negative index** — counts from the end; **-1** is the last element.
- **Out of range** — the result is **missing** (no field), shown as `null` if you test it (my addition: in `$project` the field just does not appear).

## Examples: first and last, embedded array, out of range
```javascript
db.arrays.drop();
db.arrays.insertMany([
  { _id: 1, name: "Asha", fruits: ["mango", "banana", "guava", "apple"] },
  { _id: 2, name: "Ravi", games: { outdoor: ["kabaddi", "cricket", "hockey"] } }
]);

// 1) first and last item
printjson(db.arrays.aggregate([
  { $match: { name: "Asha" } },
  { $project: { _id: 0, firstItem: { $arrayElemAt: ["$fruits", 0] }, lastItem: { $arrayElemAt: ["$fruits", -1] } } }
]).toArray());
// result: [ { firstItem: 'mango', lastItem: 'apple' } ]

// 2) array inside an embedded document: positions 0 and 2
printjson(db.arrays.aggregate([
  { $match: { name: "Ravi" } },
  { $project: { _id: 0, first: { $arrayElemAt: ["$games.outdoor", 0] }, third: { $arrayElemAt: ["$games.outdoor", 2] } } }
]).toArray());
// result: [ { first: 'kabaddi', third: 'hockey' } ]

// 3) (my addition) out-of-range index + a default with $ifNull
printjson(db.arrays.aggregate([
  { $match: { name: "Asha" } },
  { $project: { _id: 0, tenth: { $arrayElemAt: ["$fruits", 10] },
                tenthOrNone: { $ifNull: [{ $arrayElemAt: ["$fruits", 10] }, "none"] } } }
]).toArray());
// result: [ { tenthOrNone: 'none' } ]     <- "tenth" is missing, so it is not shown
```

## Best practices
- **Check the index** — out-of-range gives no value; use `$size` to know the limits.
- Use it in **`$project`, `$addFields`, `$group`**.
- **Combine** with `$ifNull`, `$cond` and `$size` to handle missing or empty arrays.
- **Performance** — on very big arrays and data sets, use it with care.

## Use cases
- First or last element (`0` / `-1`).
- An element at a fixed position.
- Elements of arrays inside **nested documents**.
- **Derived fields** in results.
- Avoid processing the whole array when you need only one value.

---
← [$size (array length expression)](34-size.md) | [Section overview](README.md) · [Quick view](notes.md) | [$concatArrays](36-concatarrays.md) →
