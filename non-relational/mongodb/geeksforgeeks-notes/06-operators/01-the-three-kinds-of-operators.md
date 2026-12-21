# The three kinds of operators (read this first)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

This is the most important idea of the section. The same `$` sign is used in **three different places**, and an operator only works in the place it was made for. (my addition: the pages list the operators by group, but they do not put the three kinds side by side)

| Kind | Where you write it | What it does | Shape |
|---|---|---|---|
| **Query operator** | in the **filter** of `find()`, `updateOne()`, `deleteMany()`, `countDocuments()`, and in the `$match` stage | **selects** which documents match | `{ field: { $op: value } }` — the field comes first |
| **Update operator** | in the **second argument** of `updateOne()`, `updateMany()`, `findOneAndUpdate()`, `bulkWrite()` | **changes** fields of matched documents | `{ $op: { field: value } }` — the operator comes first |
| **Aggregation expression operator** | inside aggregation stages (`$project`, `$addFields`, `$group`, `$set` stage, `$match` with `$expr`) | **computes** a new value from fields; the stored data does not change | `{ $op: [ arg1, arg2 ] }` or `{ $op: arg }` — fields are written as `"$field"` |

Plain-text picture:

```
db.students.updateMany(
    { marks: { $lt: 40 } },        <-- QUERY operator   (which documents?)
    { $inc: { marks: 5 } }         <-- UPDATE operator  (what to change?)
)

db.students.aggregate([
    { $project: {
        total: { $add: ["$marks", "$bonus"] }   <-- AGGREGATION EXPRESSION (compute a value)
    } }
])
```

## Summary table: every operator in this section, by kind
✔ = that is how this operator is used. "same name" = an operator with the same name exists in that kind but means something a bit different.

| Operator | Query operator | Update operator | Aggregation expression | Notes |
|---|---|---|---|---|
| `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte` | ✔ `{f: {$gt: 5}}` | – | ✔ `{$gt: ["$f", 5]}` | two forms, two syntaxes |
| `$in`, `$nin` | ✔ | – | `$in` ✔ (`{$in: [value, array]}`), `$nin` ✘ | (my addition) |
| `$cmp` | – | – | ✔ | returns -1, 0 or 1 |
| `$and`, `$or`, `$nor` | ✔ | – | `$and`, `$or` ✔ (`$nor` ✘) | |
| `$not` | ✔ `{f: {$not: {...}}}` | – | ✔ `{$not: [expr]}` | |
| `$exists`, `$type`, `$regex`, `$elemMatch`, `$all` | ✔ | – | `$type` ✔ (returns the type name) | (my addition) |
| `$add`, `$subtract`, `$multiply`, `$divide`, `$abs`, `$floor` | – | – | ✔ | to *change* stored numbers use `$inc` / `$mul` |
| `$currentDate`, `$inc`, `$mul`, `$rename`, `$setOnInsert` | – | ✔ | – | |
| `$max`, `$min` | – | ✔ (update only if bigger / smaller) | same name: returns the biggest / smallest value | also accumulators in `$group` |
| `$isArray`, `$arrayElemAt`, `$concatArrays`, `$reverseArray` | – | – | ✔ | |
| `$size` | same name: `{f: {$size: 3}}` matches arrays with exactly 3 elements | – | ✔ returns the length | (the query form is my addition) |
| `$push`, `$pop`, `$pull`, `$pullAll`, `$addToSet` | – | ✔ | `$push`, `$addToSet` same name: accumulators in `$group` | `$addToSet` is (my addition) |
| `$each`, `$position`, `$sort`, `$slice` | – | ✔ modifiers of `$push` | `$sort` is also a stage; `$slice` also an expression | |
| `$`, `$[]`, `$[<identifier>]` | – | ✔ positional placeholders in the field path | – | `$[<identifier>]` is (my addition) |
| `$concat`, `$strcasecmp`, `$toUpper`, `$toLower`, `$substrCP` | – | – | ✔ | to *store* the result, use an update with a pipeline (my addition) |

Three quick rules to avoid confusion (my addition):
- **`$add` vs `$inc`** — `$add` only *calculates* in a pipeline. `$inc` *changes* the stored number.
- **`$multiply` vs `$mul`** — the same pair: `$multiply` calculates, `$mul` changes stored data.
- **Query `$size` vs expression `$size`** — `{tags: {$size: 2}}` *filters* arrays of exactly length 2; `{$size: "$tags"}` *returns* the length.

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `WHERE marks > 50` | `find({ marks: { $gt: 50 } })` |
| `WHERE city IN ('Pune','Delhi')` | `find({ city: { $in: ["Pune", "Delhi"] } })` |
| `WHERE a = 1 AND b = 2` | `find({ a: 1, b: 2 })` or `$and` |
| `WHERE a = 1 OR b = 2` | `find({ $or: [ {a: 1}, {b: 2} ] })` |
| `WHERE NOT (a = 1 OR b = 2)` | `find({ $nor: [ {a: 1}, {b: 2} ] })` |
| `WHERE name LIKE 'A%'` | `find({ name: { $regex: "^A" } })` |
| `WHERE email IS NULL` (no column) | `find({ email: { $exists: false } })` |
| `SELECT price * qty AS total` | `aggregate([{ $project: { total: { $multiply: ["$price", "$qty"] } } }])` |
| `SELECT UPPER(name)`, `CONCAT(a, ' ', b)`, `SUBSTRING(s, 1, 3)` | `$toUpper`, `$concat`, `$substrCP` |
| `UPDATE t SET stock = stock - 1` | `updateMany({}, { $inc: { stock: -1 } })` |
| `ALTER TABLE t RENAME COLUMN a TO b` | `updateMany({}, { $rename: { a: "b" } })` (per document, not schema) |
| `INSERT ... ON CONFLICT DO UPDATE` | `updateOne(filter, update, { upsert: true })` + `$setOnInsert` |

One line to remember: **query operators choose documents, update operators change them, expression operators calculate new values without changing anything.**

---

# Part 1 — Comparison operators

---
[Section overview](README.md) · [Quick view](notes.md) | [Comparison query operators (overview)](02-comparison-query-operators.md) →
