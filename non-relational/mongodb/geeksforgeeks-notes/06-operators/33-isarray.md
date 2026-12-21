# $isArray
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$isArray`** checks whether a value **is an array**. It returns **`true` or `false`**. It helps when a field may hold different types in different documents.

Key features:
- **Type check** — `true` for arrays, `false` for anything else (string, number, missing…).
- **Mixed data** — useful when a field is sometimes an array and sometimes a single value.
- **Expression-based** — use it in aggregation expressions, and in queries **only through `$expr`**.
- **Validation** — check before running array-only operators, to avoid errors.

## Syntax
```javascript
// no-run
{ $isArray: <expression> }
```

## When to use it
- A field may contain **either an array or a single value**.
- To run array operations like **`$size`** or **`$concatArrays`** only when it is safe.
- To **validate** field types before processing.
- For **dynamic queries** that adapt to mixed data types.
- For **type-safe transformations** in pipelines.

## Examples: basic check, conditional append, safe count, filter
```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "laptop", categories: ["electronics", "computers"] },
  { _id: 2, name: "pen",    categories: "stationery" },          // a string, not an array
  { _id: 3, name: "chair" }                                       // no categories at all
]);

// 1) basic: is "categories" an array?
printjson(db.products.aggregate([
  { $project: { _id: 0, name: 1, isCategoriesArray: { $isArray: "$categories" } } }
]).toArray());
// result: [ { name: 'laptop', isCategoriesArray: true }, { name: 'pen', isCategoriesArray: false },
//           { name: 'chair', isCategoriesArray: false } ]

// 2) conditional: append "discounted" only if it is an array
printjson(db.products.aggregate([
  { $project: { _id: 0, name: 1, categories: {
      $cond: [{ $isArray: "$categories" },
              { $concatArrays: ["$categories", ["discounted"]] },
              "not an array"] } } }
]).toArray());
// result: [ { name: 'laptop', categories: [ 'electronics', 'computers', 'discounted' ] },
//           { name: 'pen', categories: 'not an array' }, { name: 'chair', categories: 'not an array' } ]

// 3) count safely: $size only when it is an array, else 0
printjson(db.products.aggregate([
  { $project: { _id: 0, name: 1, count: { $cond: [{ $isArray: "$categories" }, { $size: "$categories" }, 0] } } }
]).toArray());
// result: [ { name: 'laptop', count: 2 }, { name: 'pen', count: 0 }, { name: 'chair', count: 0 } ]

// 4) filter: keep only documents where categories is an array ($match needs $expr)
printjson(db.products.aggregate([
  { $match: { $expr: { $isArray: "$categories" } } },
  { $project: { _id: 0, name: 1 } }
]).toArray());
// result: [ { name: 'laptop' } ]
```

## Best practices
- Use `$isArray` with **`$cond`** or **`$switch`** so array logic runs only on real arrays.
- **Guard** `$size` and `$concatArrays` with `$isArray` — they fail or return null on non-arrays.
- Very useful with **flexible schemas**, where a field is a string in some documents and an array in others.
- Pair it with array operators (`$size`, `$concatArrays`, `$push`) for **type-safe** work.

(my addition) In a normal query you can also write `{ categories: { $type: "array" } }`.

---
← [$set and $unset (my addition)](32-set-and-unset.md) | [Section overview](README.md) · [Quick view](notes.md) | [$size (array length expression)](34-size.md) →
