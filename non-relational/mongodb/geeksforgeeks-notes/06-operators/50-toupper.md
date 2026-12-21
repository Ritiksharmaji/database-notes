# $toUpper
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$toUpper`** turns a string into **UPPERCASE**.

Key points:
- Only **letters** change; **digits and symbols** stay the same.
- Accepts any string expression, including **embedded fields**.
- **Non-string** values should first be converted with **`$toString`**.
- Used in `$project`, `$addFields`, and `$match` with `$expr`.

## Syntax
```javascript
// no-run
{ $toUpper: <expression> }
```
- `<expression>` — any value or field that gives a string.
- **null or missing** input → an **empty string `""`**. (I tested this on MongoDB 9: the result is `""`, not `null`. Some tutorials say `null`; the real answer is `""`.)

## Use cases
- **Normalise case** — make a text field all uppercase.
- **Case-insensitive comparison** — compare `"apple"` and `"APPLE"` after converting both.
- **Formatting** — show codes, names or addresses in uppercase.
- **Non-string fields** — use `$toString` first, then `$toUpper`.

## Examples: top-level field, embedded field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha" }, department: "Development", empCode: 501 },
  { _id: 2, name: { first: "Ravi" }, department: "hr-ops 2" },
  { _id: 3, name: { first: "Neha" } }                               // no department
]);

// 1) top-level field -> new field "dept"
printjson(db.employees.aggregate([{ $project: { _id: 0, dept: { $toUpper: "$department" } } }]).toArray());
// result: [ { dept: 'DEVELOPMENT' }, { dept: 'HR-OPS 2' }, { dept: '' } ]   <- missing gives ""

// 2) embedded field -> new field "firstName"
printjson(db.employees.aggregate([{ $project: { _id: 0, firstName: { $toUpper: "$name.first" } } }]).toArray());
// result: [ { firstName: 'ASHA' }, { firstName: 'RAVI' }, { firstName: 'NEHA' } ]

// (my addition) a number: convert with $toString first
printjson(db.employees.aggregate([{ $match: { _id: 1 } },
  { $project: { _id: 0, code: { $concat: [{ $toUpper: "emp-" }, { $toString: "$empCode" }] } } }]).toArray());
// result: [ { code: 'EMP-501' } ]
```

## Summary
- Converts strings inside aggregation stages.
- Works on any expression that resolves to a string (convert non-strings first).
- Good for normalisation, case-insensitive comparison and consistent formatting.
- It belongs to the **aggregation framework**. It is not an update operator — but you **can** store its result with an **update that uses a pipeline** (my addition):

```javascript
db.employees.drop();
db.employees.insertMany([{ _id: 1, code: "abc-1" }, { _id: 2, code: "xyz-2" }]);
db.employees.updateMany({}, [{ $set: { code: { $toUpper: "$code" } } }]);   // note the [ ] - a pipeline
printjson(db.employees.find({}, { _id: 0 }).toArray());
// result: [ { code: 'ABC-1' }, { code: 'XYZ-2' } ]
```

---
← [$strcasecmp](49-strcasecmp.md) | [Section overview](README.md) · [Quick view](notes.md) | [$toLower](51-tolower.md) →
