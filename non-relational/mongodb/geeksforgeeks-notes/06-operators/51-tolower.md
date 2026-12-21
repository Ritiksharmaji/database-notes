# $toLower
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$toLower`** turns a string into **lowercase**. It helps **normalise** text for search and comparisons.

Key points:
- All letters become lowercase.
- Accepts any expression that gives a string.
- **null or missing** input → **empty string `""`**.
- Works on simple letters; for **language-specific** rules use **collation**.
- Used in aggregation stages (`$project`, `$addFields`, `$match` with `$expr`), not as an update operator.

## Syntax
```javascript
// no-run
{ $toLower: <expression> }
```

## Examples: one document's field, embedded field of a group
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha" },  department: "Development" },
  { _id: 2, name: { first: "RAVI" },  department: "Development" },
  { _id: 3, name: { first: "Neha" },  department: "HR" }
]);

// 1) one employee's department in lowercase
printjson(db.employees.aggregate([
  { $match: { "name.first": "Asha" } },
  { $project: { _id: 0, dept: { $toLower: "$department" } } }
]).toArray());
// result: [ { dept: 'development' } ]

// 2) first names of all Development staff in lowercase (dot notation)
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: { $toLower: "$name.first" } } }
]).toArray());
// result: [ { name: 'asha' }, { name: 'ravi' } ]

// (my addition) case-insensitive search with $expr
printjson(db.employees.find({ $expr: { $eq: [{ $toLower: "$name.first" }, "ravi"] } }, { _id: 0, "name.first": 1 }).toArray());
// result: [ { name: { first: 'RAVI' } } ]
```

Tip (my addition): `$expr` + `$toLower` cannot use a normal index. For big collections, store a lowercase copy of the field, or use a **case-insensitive collation index**.

---
← [$toUpper](50-toupper.md) | [Section overview](README.md) · [Quick view](notes.md) | [$substrCP](52-substrcp.md) →
