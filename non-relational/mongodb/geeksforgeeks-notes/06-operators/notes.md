# MongoDB Operators
> Source topics: GeeksforGeeks MongoDB tutorial, section 6. Notes are in my own words.

An **operator** in MongoDB is a special key that starts with a **`$`** sign, like `$gt`, `$inc` or `$concat`. It tells MongoDB to *do something* instead of matching a plain value.

This section covers seven groups of operators:

1. **Comparison** operators: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$cmp`
2. **Logical** operators: `$and`, `$or`, `$not`, `$nor`
3. **Arithmetic** operators: `$add`, `$subtract`, `$multiply`, `$divide`, `$abs`, `$floor`
4. **Field update** operators: `$currentDate`, `$inc`, `$max`, `$min`, `$mul`, `$rename`, `$setOnInsert`
5. **Array expression** operators: `$isArray`, `$size`, `$arrayElemAt`, `$concatArrays`, `$reverseArray`
6. **Array update** operators: `$push` (with `$each`, `$position`, `$sort`, `$slice`), `$pop`, `$pull`, `$pullAll`, `$`, `$[]`
7. **String expression** operators: `$concat`, `$strcasecmp`, `$toUpper`, `$toLower`, `$substrCP`

## ===== The three kinds of operators (read this first) =====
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

### Summary table: every operator in this section, by kind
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

### SQL ↔ MongoDB (my addition)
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

## ===== Comparison query operators (overview) =====
**Comparison query operators** filter documents by comparing a field with a value. They can match an **exact value** or a **range** of values. They work with **numbers, strings and dates**.

Main ideas:
1. **Exact match** — `$eq` keeps equal values; `$ne` keeps values that are *not* equal.
2. **Many values** — `$in` keeps values that are in a list; `$nin` keeps values that are *not* in the list.
3. **Range** — `$gt`, `$gte`, `$lt`, `$lte` keep values above or below a limit.
4. **Many types** — the same operators work on numbers, strings (alphabetical order) and dates (time order).
5. **Better filtering** — the more exactly you filter, the fewer documents come back, and the query is faster and more accurate.

| Operator | Meaning | Math sign |
|---|---|---|
| `$eq` | equal to | `=` |
| `$ne` | not equal to | `≠` |
| `$gt` | greater than | `>` |
| `$gte` | greater than or equal to | `≥` |
| `$lt` | less than | `<` |
| `$lte` | less than or equal to | `≤` |
| `$in` | equal to **any** value in a list | `∈` |
| `$nin` | equal to **none** of the values in a list | `∉` |

All eight have the same shape: `{ <field>: { <$operator>: <value> } }`.

### All eight on one small collection
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", stipend: 60000, joiningYear: 2022 },
  { _id: 2, name: "Ravi",  branch: "ECE", stipend: 48000, joiningYear: 2023 },
  { _id: 3, name: "Neha",  branch: "CSE", stipend: 52000, joiningYear: 2024 },
  { _id: 4, name: "Karan", branch: "ME",  stipend: 45000, joiningYear: 2023 }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

printjson(names({ name: { $nin: ["Asha", "Karan"] } }));   // name is NOT Asha or Karan
// result: [ 'Ravi', 'Neha' ]
printjson(names({ name: { $in: ["Asha", "Karan"] } }));    // name is Asha OR Karan
// result: [ 'Asha', 'Karan' ]
printjson(names({ stipend: { $lt: 50000 } }));             // stipend below 50000
// result: [ 'Ravi', 'Karan' ]
printjson(names({ branch: { $eq: "CSE" } }));              // branch is CSE
// result: [ 'Asha', 'Neha' ]
printjson(names({ branch: { $ne: "CSE" } }));              // branch is not CSE
// result: [ 'Ravi', 'Karan' ]
printjson(names({ stipend: { $gt: 50000 } }));             // stipend above 50000
// result: [ 'Asha', 'Neha' ]
printjson(names({ joiningYear: { $gte: 2023 } }));         // joined in 2023 or later
// result: [ 'Ravi', 'Neha', 'Karan' ]
printjson(names({ joiningYear: { $lte: 2023 } }));         // joined in 2023 or earlier
// result: [ 'Asha', 'Ravi', 'Karan' ]
```

## ===== $eq (equal to) =====
**`$eq`** matches documents where the field value is **exactly equal** to the given value. You can use it in queries, in update filters and in aggregation.

Key points:
- It needs an **exact** match.
- It works with **numbers, strings, dates, arrays and embedded documents**.
- It supports **dot notation** for fields inside embedded documents (`"name.first"`).
- It can be **implicit**: `{ field: value }` means the same as `{ field: { $eq: value } }`.
- It can use an **index** on the field, if one exists and the query planner chooses it.

### Syntax
```javascript
// no-run
{ field: { $eq: value } }   // explicit form
{ field: value }            // implicit (short) form - same meaning
```

| Part | Meaning |
|---|---|
| `field` | the field to compare |
| `$eq` | the "equal to" condition |
| `value` | the exact value to match |

### Examples: number, embedded field, array element, whole array
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha",  last: "Rao"   }, salary: 30000, languages: ["Java", "C++"] },
  { _id: 2, name: { first: "Ravi",  last: "Menon" }, salary: 45000, languages: ["Python"] },
  { _id: 3, name: { first: "Neha",  last: "Shah"  }, salary: 30000, languages: ["C#", "Java"] },
  { _id: 4, name: { first: "Karan", last: "Gill"  }, salary: 52000, languages: ["Java", "C#"] }
]);
const ids = (filter) => db.employees.find(filter).sort({ _id: 1 }).toArray().map(d => d._id);

// 1) salary equal to 30000 - explicit and implicit give the same answer
printjson(ids({ salary: { $eq: 30000 } }));                 // result: [ 1, 3 ]
printjson(ids({ salary: 30000 }));                          // result: [ 1, 3 ]

// 2) embedded document field with dot notation
printjson(ids({ "name.first": { $eq: "Ravi" } }));          // result: [ 2 ]
printjson(ids({ "name.first": "Ravi" }));                   // result: [ 2 ]

// 3) array field + single value = "the array CONTAINS this value"
printjson(ids({ languages: { $eq: "C++" } }));              // result: [ 1 ]
printjson(ids({ languages: "Java" }));                      // result: [ 1, 3, 4 ]

// 4) array field + array value = "the WHOLE array is exactly this" (same order!)
printjson(ids({ languages: { $eq: ["C#", "Java"] } }));     // result: [ 3 ]
printjson(ids({ languages: ["C#", "Java"] }));              // result: [ 3 ]
// Karan has ["Java", "C#"] - same items, different order, so no match.
```

What to notice:
1. With a **single value**, an array field matches if **any element** equals the value.
2. With an **array value**, the whole array must match **exactly**, including the **order** of elements.

## ===== $ne (not equal) (my addition) =====
The overview lists `$ne` with one short example. More detail (my addition):
- `$ne` matches documents where the field is **not equal** to the value.
- It **also matches documents where the field is missing**. This surprises many people.
- On an array field, `{ tags: { $ne: "x" } }` matches arrays that do **not contain** `"x"` anywhere.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", city: "Pune",  clubs: ["music", "chess"] },
  { _id: 2, name: "Ravi", city: "Delhi", clubs: ["chess"] },
  { _id: 3, name: "Neha",                clubs: ["dance"] }       // no city field
]);
printjson(db.students.find({ city: { $ne: "Pune" } }).toArray().map(d => d.name));
// result: [ 'Ravi', 'Neha' ]   <- Neha has no city, but still matches
printjson(db.students.find({ city: { $ne: "Pune", $exists: true } }).toArray().map(d => d.name));
// result: [ 'Ravi' ]           <- add $exists: true to skip missing fields
printjson(db.students.find({ clubs: { $ne: "chess" } }).toArray().map(d => d.name));
// result: [ 'Neha' ]           <- arrays that do not contain "chess"
```

## ===== $gt (greater than) =====
**`$gt`** matches documents where the field value is **greater than** (strictly bigger than) the given value. You can use it in `find()`, in update filters and in aggregation.

Key points:
- It filters by a **threshold** (a limit value).
- It works with **numbers, strings and dates**. It can also compare **arrays**, element by element, from left to right, but that is rarely used.
- It can be **combined** with other operators (`$lt`, `$gte`, `$and`, `$or`) to build ranges and complex filters.
- It is good for **range queries**, **threshold checks** and **data analysis**.

### Syntax
```javascript
// no-run
{ field: { $gt: value } }
```

| Part | Meaning |
|---|---|
| `field` | the field to check |
| `$gt` | the "greater than" condition |
| `value` | the limit; the field must be bigger than this |

### Features
- **Many types** — numbers, strings, dates and arrays.
- **Chaining** — works together with `$lt`, `$gte`, `$and`, `$or`.
- **Nested fields** — use dot notation to reach embedded fields.
- **Many methods** — use it in `find()`, `updateOne()/updateMany()`, `deleteOne()/deleteMany()` and the aggregation pipeline.
- **Performance** — uses an index on the field if one exists.

### Examples: top-level field, embedded field, array
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 32000, personal: { age: 22 }, points: [5, 1] },
  { _id: 2, name: "Ravi",  salary: 41000, personal: { age: 27 }, points: [3, 9] },
  { _id: 3, name: "Neha",  salary: 36000, personal: { age: 23 }, points: [4, 5] },
  { _id: 4, name: "Karan", salary: 58000, personal: { age: 30 }, points: [4, 6] }
]);
const names = (filter) => db.employees.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary greater than 35000
printjson(names({ salary: { $gt: 35000 } }));
// result: [ 'Ravi', 'Neha', 'Karan' ]

// 2) embedded field: age greater than 23
printjson(names({ "personal.age": { $gt: 23 } }));
// result: [ 'Ravi', 'Karan' ]

// 3) array compared with an array: element by element, left to right
printjson(names({ points: { $gt: [4, 5] } }));
// result: [ 'Asha', 'Karan' ]
// [5,1] > [4,5] because 5 > 4 at the first position.
// [4,6] > [4,5] because the first elements tie and 6 > 5.
// [3,9] is smaller (3 < 4). [4,5] is equal, so not "greater".
```

### Use cases
- **Threshold analysis** — "all salaries above 50,000".
- **Date filtering** — "all orders after 1 March"; add `$lt` to get a date range.
- **Ranking and scores** — "players with a score above 80".
- **Data validation** — find values that are above an allowed maximum.

Date range example (my addition):
```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", placedAt: ISODate("2026-02-27") },
  { _id: 2, customer: "Ravi", placedAt: ISODate("2026-03-05") },
  { _id: 3, customer: "Neha", placedAt: ISODate("2026-03-15") },
  { _id: 4, customer: "Karan", placedAt: ISODate("2026-04-02") }
]);
// orders placed in March 2026: after 28 Feb and before 1 April
printjson(db.orders.find({
  placedAt: { $gt: ISODate("2026-02-28"), $lt: ISODate("2026-04-01") }
}).toArray().map(d => d.customer));
// result: [ 'Ravi', 'Neha' ]
```

## ===== $gte (greater than or equal) (my addition) =====
The overview shows `$gte` with one example. More detail (my addition):
- `$gte` is like `$gt`, but the **limit value itself also matches**.
- Use `$gte` for "at least" rules: "pass mark is 40 or more".

```javascript
db.results.drop();
db.results.insertMany([
  { _id: 1, name: "Asha", marks: 40 },
  { _id: 2, name: "Ravi", marks: 39 },
  { _id: 3, name: "Neha", marks: 75 }
]);
printjson(db.results.find({ marks: { $gt: 40 } }).toArray().map(d => d.name));   // result: [ 'Neha' ]
printjson(db.results.find({ marks: { $gte: 40 } }).toArray().map(d => d.name));  // result: [ 'Asha', 'Neha' ]
```

## ===== $lt (less than) =====
**`$lt`** matches documents where the field value is **strictly less than** the given value. Use it in `find()`, update filters and aggregation pipelines.

Key points:
- It keeps documents **below a threshold**.
- It works with **numbers and dates** (and strings). It can compare **arrays** element by element (lexicographic order), which is less common.
- Good for **range queries** and for **filtering before sorting**.
- It **may use an index**, depending on the query planner.
- Compare **compatible types** only: a number with a number, a date with a date. A number limit does not match string values. (See type bracketing below.)

### Syntax
```javascript
// no-run
{ field: { $lt: value } }
```

| Part | Meaning |
|---|---|
| `field` | the field to compare |
| `$lt` | the "less than" condition |
| `value` | the limit; the field must be smaller than this |

### Important points
- Strict "less than" — the limit value itself does **not** match.
- Supports numbers, dates and arrays (lexicographic).
- Use it in `find()`, `updateMany()` and the `$match` stage.
- Faster when the field has an **index**.
- Needs compatible data types for correct results.

### Examples: top-level, embedded, array, and inside an update
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 52000, experienceYear: 1, personal: { age: 22 }, points: [40, 80, 95] },
  { _id: 2, name: "Ravi",  salary: 61000, experienceYear: 5, personal: { age: 29 }, points: [50, 60, 99] },
  { _id: 3, name: "Neha",  salary: 38000, experienceYear: 0, personal: { age: 23 }, points: [50, 70, 95] },
  { _id: 4, name: "Karan", salary: 70000, experienceYear: 8, personal: { age: 34 }, points: [60, 10, 10] }
]);
const names = (filter) => db.employees.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary less than 55000
printjson(names({ salary: { $lt: 55000 } }));                // result: [ 'Asha', 'Neha' ]

// 2) embedded field: younger than 24
printjson(names({ "personal.age": { $lt: 24 } }));           // result: [ 'Asha', 'Neha' ]

// 3) arrays: compared position by position, like words in a dictionary
printjson(names({ points: { $lt: [50, 70, 90] } }));         // result: [ 'Asha', 'Ravi' ]
// [40,...] < [50,...] (40 < 50); [50,60,...] < [50,70,...] (60 < 70);
// [50,70,95] is bigger at the last place (95 > 90); [60,...] is bigger at the first place.

// 4) $lt inside an update filter: give a fixed salary to people with under 2 years
const r = db.employees.updateMany({ experienceYear: { $lt: 2 } }, { $set: { salary: 40000 } });
print(r.modifiedCount);                                      // result: 2
printjson(db.employees.find({}, { _id: 0, name: 1, salary: 1 }).sort({ name: 1 }).toArray());
// result: [ { name: 'Asha', salary: 40000 }, { name: 'Karan', salary: 70000 },
//           { name: 'Neha', salary: 40000 }, { name: 'Ravi', salary: 61000 } ]
```

### Performance tips
1. **Use an index** on fields you filter often, e.g. `db.employees.createIndex({ salary: 1 })`.
2. **Avoid scanning the whole collection** — without an index, a `$lt` query must read every document (a **COLLSCAN**).
3. **Use projection** — return only the fields you need, e.g. `find({ salary: { $lt: 35000 } }, { name: 1, salary: 1 })`.
4. **Use the right data types** — if some salaries are stored as strings (`"38000"`), a number limit will not match them.

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", salary: 30000 },
  { _id: 2, name: "Ravi", salary: "31000" },      // stored as a string by mistake
  { _id: 3, name: "Neha", salary: 45000 }
]);
db.employees.createIndex({ salary: 1 });
// tip 1 + 3: indexed field, projection returns only what we need
printjson(db.employees.find({ salary: { $lt: 35000 } }, { _id: 0, name: 1, salary: 1 }).toArray());
// result: [ { name: 'Asha', salary: 30000 } ]   <- Ravi is missed: "31000" is a string (tip 4)
// tip 2: check that the index is used
print(db.employees.find({ salary: { $lt: 35000 } }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN
```

**Type bracketing** (my addition): a comparison query operator only matches values of the **same type group** as the value you give. `{ salary: { $lt: 35000 } }` compares with numbers only; strings, dates and booleans are skipped. That is why Ravi was missed.

## ===== $lte (less than or equal) (my addition) =====
The overview shows `$lte` with one example. More detail (my addition): `$lte` is `$lt` **plus** the limit value. `$gte` + `$lte` together make an **inclusive range**, like SQL `BETWEEN`.

```javascript
db.results.drop();
db.results.insertMany([
  { _id: 1, name: "Asha", marks: 60 },
  { _id: 2, name: "Ravi", marks: 75 },
  { _id: 3, name: "Neha", marks: 76 },
  { _id: 4, name: "Karan", marks: 59 }
]);
// like SQL: WHERE marks BETWEEN 60 AND 75
printjson(db.results.find({ marks: { $gte: 60, $lte: 75 } }).toArray().map(d => d.name));
// result: [ 'Asha', 'Ravi' ]
```

## ===== $in and $nin (my addition) =====
The overview shows one example of each. More detail (my addition):
- **`$in`** — the field equals **any one** of the values in the list. It is a short way to write many `$or` conditions on **the same field**.
- **`$nin`** — the field equals **none** of the values. Like `$ne`, it **also matches documents where the field is missing**.
- On an **array field**, `$in` matches if **any element** is in the list.
- The list can contain **regular expressions**: `{ name: { $in: [/^A/, /^K/] } }`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   clubs: ["music"] },
  { _id: 2, name: "Ravi",  city: "Delhi",  clubs: ["chess", "music"] },
  { _id: 3, name: "Neha",  city: "Mumbai", clubs: ["dance"] },
  { _id: 4, name: "Karan",                 clubs: [] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ city: { $in: ["Pune", "Delhi"] } }));     // result: [ 'Asha', 'Ravi' ]
printjson(names({ city: { $nin: ["Pune", "Delhi"] } }));    // result: [ 'Neha', 'Karan' ]  (Karan has no city)
printjson(names({ clubs: { $in: ["chess", "dance"] } }));   // result: [ 'Ravi', 'Neha' ]
printjson(names({ name: { $in: [/^A/, /^K/] } }));          // result: [ 'Asha', 'Karan' ]
```

## ===== $exists and $type (my addition) =====
These two are **element query operators**. They are not on the pages of this section, but they are needed often next to comparison operators (my addition).

- **`$exists: true`** — the field is present (even if its value is `null`).
- **`$exists: false`** — the field is not present at all.
- **`$type`** — the field has a given BSON type, e.g. `"string"`, `"int"`, `"double"`, `"number"` (any numeric type), `"array"`, `"null"`, `"date"`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  phone: "98200 11111" },
  { _id: 2, name: "Ravi",  phone: null },
  { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan", phone: 9820022222 }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ phone: { $exists: true } }));     // result: [ 'Asha', 'Ravi', 'Karan' ]
printjson(names({ phone: { $exists: false } }));    // result: [ 'Neha' ]
printjson(names({ phone: null }));                  // result: [ 'Ravi', 'Neha' ]  <- null OR missing
printjson(names({ phone: { $type: "string" } }));   // result: [ 'Asha' ]
printjson(names({ phone: { $type: "number" } }));   // result: [ 'Karan' ]
printjson(names({ phone: { $type: "null" } }));     // result: [ 'Ravi' ]
```

## ===== $regex (my addition) =====
**`$regex`** matches **string** fields against a **regular expression** (a text pattern). It is like SQL `LIKE`, but more powerful. It is used later in this section with `$not` and `$pull`, so here is the basic idea (my addition).

| Pattern | Meaning | SQL `LIKE` |
|---|---|---|
| `^A` | starts with A | `'A%'` |
| `a$` | ends with a | `'%a'` |
| `ar` | contains "ar" | `'%ar%'` |
| `$options: "i"` | ignore upper/lower case | `ILIKE` (PostgreSQL) |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" },
  { _id: 3, name: "Karan" }, { _id: 4, name: "arjun" }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ name: { $regex: "^A" } }));                    // result: [ 'Asha' ]
printjson(names({ name: { $regex: "^a", $options: "i" } }));     // result: [ 'Asha', 'arjun' ]
printjson(names({ name: /ar/ }));                                // result: [ 'Karan', 'arjun' ]  (short form)
```

A pattern that starts with `^` and is case-sensitive can use an index. Other patterns usually have to scan. (my addition)

## ===== $cmp (compare two values) =====
**`$cmp`** compares two values and returns a **number** that tells their order. It is an **aggregation expression**, not a query operator. It is used in pipelines, e.g. for sorting helpers and conditional logic.

Key points:
- It compares **two expressions**.
- It returns **`-1`, `0` or `1`**.
- Useful inside pipelines for comparison-based fields and conditions.
- It works across **different data types** by using the **BSON comparison order**.

### Syntax
```javascript
// no-run
{ $cmp: [ <expression1>, <expression2> ] }
```

| Part | Meaning |
|---|---|
| `<expression1>` | the first value or field |
| `<expression2>` | the second value or field |

### Features
| Result | Meaning |
|---|---|
| `-1` | the first value is **smaller** |
| `0` | the two values are **equal** |
| `1` | the first value is **bigger** |

- It can compare **embedded fields** (`"$size.height"`).
- It looks at both **value and type**.
- When the types differ, it uses the **BSON type order** (my addition: e.g. any number < any string < any object < any array; `null` is near the bottom).
- It is used in stages like `$project`, `$addFields`, `$sort` (on a computed field) and in conditions (`$cond`).

### Examples: field vs constant, embedded field vs embedded field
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

### Comparison operators inside aggregation (my addition)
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

## ===== Logical query operators (overview) =====
**Logical query operators** join **several conditions** into one filter. With them you can write complex, precise searches.

Key points:
- They **combine** many conditions in one query.
- They allow **complex and conditional** searches ("this AND that", "this OR that", "NOT this").
- They make results more **precise**.
- They are used a lot for **advanced filtering and analysis**.

| Operator | Logic | Returns documents that… | Syntax |
|---|---|---|---|
| `$and` | AND | match **all** conditions | `{ $and: [ {c1}, {c2}, ... ] }` |
| `$or` | OR | match **at least one** condition | `{ $or: [ {c1}, {c2}, ... ] }` |
| `$nor` | NOT OR | match **none** of the conditions | `{ $nor: [ {c1}, {c2}, ... ] }` |
| `$not` | NOT | do **not** match one operator expression | `{ field: { $not: { <operator-expr> } } }` |

Note the shapes: `$and`, `$or`, `$nor` are **top-level** and take an **array**. `$not` sits **inside one field** and takes an **operator expression**.

### All four on one collection
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", joiningYear: 2018, salary: 3000 },
  { _id: 2, name: "Ravi",  branch: "ECE", joiningYear: 2017, salary: 1800 },
  { _id: 3, name: "Neha",  branch: "CSE", joiningYear: 2020, salary: 2500 }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// $and: branch is CSE AND joined in 2018
printjson(names({ $and: [{ branch: "CSE" }, { joiningYear: 2018 }] }));   // result: [ 'Asha' ]
// $nor: salary is NOT 3000 AND branch is NOT ECE
printjson(names({ $nor: [{ salary: 3000 }, { branch: "ECE" }] }));        // result: [ 'Neha' ]
// $or: branch is ECE OR joined in 2017... or 2020
printjson(names({ $or: [{ branch: "ECE" }, { joiningYear: 2020 }] }));    // result: [ 'Ravi', 'Neha' ]
// $not: salary is NOT greater than 2000
printjson(names({ salary: { $not: { $gt: 2000 } } }));                    // result: [ 'Ravi' ]
```

Old tutorials end queries with `.pretty()`. In mongosh, output is already pretty, so `.pretty()` is not needed (my addition).

## ===== $and (AND operator) =====
**`$and`** joins conditions so that a document must match **all** of them.

Key points:
- It returns documents that match **every** condition.
- It is useful for **precise, complex** filters.
- All conditions are checked together; speed depends on **query planning** and **index** use.
- It can be **explicit** (`$and`) or **implicit** (just list the conditions with commas).
- The explicit form is **needed** in some cases: when you repeat the **same field** or the **same operator** (like two `$or`), because a JavaScript object cannot hold the same key twice.

### Syntax
```javascript
// no-run
{ $and: [ { <expression1> }, { <expression2> }, ..., { <expressionN> } ] }   // explicit
{ <expression1>, <expression2>, ..., <expressionN> }                         // implicit
```

### When to use it
- To filter documents that must meet **several criteria at the same time**.
- To build **complex queries** where every condition must be true.
- To combine conditions on the **same field**, or with **different operators**.

### Examples
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", joiningYear: 2018, personal: { state: "Kerala", age: 25 } },
  { _id: 2, name: "Ravi",  branch: "ECE", joiningYear: 2017, personal: { state: "Punjab", age: 31 } },
  { _id: 3, name: "Neha",  branch: "CSE", joiningYear: 2017, personal: { state: "Kerala", age: 28 } },
  { _id: 4, name: "Karan", joiningYear: 2019, personal: { state: "Goa", age: 25 } }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) match values: branch CSE AND joined 2018 (explicit and implicit)
printjson(names({ $and: [{ branch: "CSE" }, { joiningYear: 2018 }] }));   // result: [ 'Asha' ]
printjson(names({ branch: "CSE", joiningYear: 2018 }));                   // result: [ 'Asha' ]

// 2) many conditions on the SAME field: branch equals CSE AND branch exists
printjson(names({ $and: [{ branch: { $eq: "CSE" } }, { branch: { $exists: true } }] }));
// result: [ 'Asha', 'Neha' ]
printjson(names({ branch: { $eq: "CSE", $exists: true } }));             // short form, same result
// result: [ 'Asha', 'Neha' ]

// 3) the SAME operator twice: two $or groups must both be true
printjson(names({
  $and: [
    { $or: [{ branch: "ECE" }, { joiningYear: 2017 }] },
    { $or: [{ "personal.state": "Kerala" }, { "personal.age": 25 }] }
  ]
}));
// result: [ 'Neha' ]
// Ravi passes group 1 but not group 2. Asha/Karan pass group 2 but not group 1.
```

Why example 3 needs `$and` (my addition): `{ $or: [...], $or: [...] }` has the key `$or` twice. JavaScript keeps only the **last** one, so the first group would silently disappear.

### Advantages
- **Precise filtering** — only documents that pass every condition come back.
- **Better performance** — more conditions narrow the result early (especially with indexes).
- **Complex logic** — works with `$or`, `$gt`, `$lt`, `$in` and others.

## ===== $or (OR operator) =====
**`$or`** matches documents that satisfy **at least one** of several conditions.

Key points:
- A document matches if **any one** condition is true.
- Conditions are given as an **array**.
- Works in `find()`, in update filters and in aggregation (`$match`).
- Each condition is checked **separately**.
- It can be **nested** with other logical operators.
- It **may use indexes**, depending on the query planner.

### Syntax
```javascript
// no-run
{ $or: [ { <expression1> }, { <expression2> }, ..., { <expressionN> } ] }
```

### Examples: basic, embedded fields, arrays, combined with $and
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", joiningYear: 2018, language: ["Java", "Python"], personal: { state: "Kerala", age: 24 } },
  { _id: 2, name: "Ravi",  branch: "ECE", joiningYear: 2019, language: ["C"],              personal: { state: "Punjab", age: 25 } },
  { _id: 3, name: "Neha",  branch: "ME",  joiningYear: 2017, language: ["Go"],             personal: { state: "Goa",    age: 30 } }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) basic: branch is ECE OR joined in 2017
printjson(names({ $or: [{ branch: "ECE" }, { joiningYear: 2017 }] }));
// result: [ 'Ravi', 'Neha' ]

// 2) embedded fields: age is 24 OR state is Goa
printjson(names({ $or: [{ "personal.age": 24 }, { "personal.state": "Goa" }] }));
// result: [ 'Asha', 'Neha' ]

// 3) arrays: knows Java OR knows C
printjson(names({ $or: [{ language: { $in: ["Java"] } }, { language: { $in: ["C"] } }] }));
// result: [ 'Asha', 'Ravi' ]
// (my addition) on ONE field this is shorter with a single $in:
printjson(names({ language: { $in: ["Java", "C"] } }));
// result: [ 'Asha', 'Ravi' ]

// 4) combined: (ECE OR joined 2017) AND (state Punjab OR age 25)
printjson(names({
  $and: [
    { $or: [{ branch: "ECE" }, { joiningYear: 2017 }] },
    { $or: [{ "personal.state": "Punjab" }, { "personal.age": 25 }] }
  ]
}));
// result: [ 'Ravi' ]
```

`$or` can also be combined with `$and`, `$nor` and `$not`.

### Performance
- Without indexes, `$or` may need a **full collection scan**.
- **Index every field** used in the `$or` conditions. Then MongoDB can run an **index scan for each condition** and merge the results.
- MongoDB picks the **best plan for each condition** separately.
- If the same fields are often used together, think about a **compound index**.

```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", branch: "CSE", joiningYear: 2018 },
  { _id: 2, name: "Ravi", branch: "ECE", joiningYear: 2019 }
]);
db.contributors.createIndex({ branch: 1 });
db.contributors.createIndex({ joiningYear: 1 });
const plan = db.contributors.find({ $or: [{ branch: "ECE" }, { joiningYear: 2018 }] }).explain().queryPlanner.winningPlan;
print(JSON.stringify(plan).includes("OR") && JSON.stringify(plan).includes("IXSCAN"));
// result: true   <- an OR stage with one IXSCAN per condition (my addition: checked with explain)
```

### When to use $or
- When a document may match **one of several** criteria.
- When you query **nested or embedded** fields with different conditions.
- When an **array field** may hold one of several possible values.

## ===== $not (NOT operator) =====
**`$not`** reverses (negates) **one condition** on **one field**. It returns documents that do **not** match the expression.

Key points:
- It flips the logic of **another operator** — it cannot stand alone.
- Usually paired with `$gt`, `$eq`, `$in`, `$ne`, `$regex` and similar.
- It returns documents where the condition is **not met**, **including documents where the field is missing**.
- With a **regular expression**, it excludes values that match a pattern.

### Syntax
```javascript
// no-run
{ field: { $not: { <operator-expression> } } }
```

| Part | Meaning |
|---|---|
| `field` | the field the condition is on |
| `<operator-expression>` | the condition to reverse, e.g. `{ $gt: 2000 }`, `{ $in: [...] }`, or a regex `/^A/` |

### Examples: value, embedded field, array, regex
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  salary: 3000, personal: { age: 24 }, language: ["Java", "C"] },
  { _id: 2, name: "Ravi",  salary: 1800, personal: { age: 30 }, language: ["Perl"] },
  { _id: 3, name: "Neha",  salary: 2000, personal: { age: 24 }, language: ["Go", "Rust"] },
  { _id: 4, name: "Karan",                                      language: ["Python"] }   // no salary, no personal
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary NOT greater than 2000
printjson(names({ salary: { $not: { $gt: 2000 } } }));
// result: [ 'Ravi', 'Neha', 'Karan' ]    <- Karan has no salary, so he matches too
// (my addition) compare with $lte, which needs the field to exist:
printjson(names({ salary: { $lte: 2000 } }));
// result: [ 'Ravi', 'Neha' ]

// 2) embedded field: age NOT equal to 24
printjson(names({ "personal.age": { $not: { $eq: 24 } } }));
// result: [ 'Ravi', 'Karan' ]

// 3) array: language is neither Java nor Perl (no element is in the list)
printjson(names({ language: { $not: { $in: ["Java", "Perl"] } } }));
// result: [ 'Neha', 'Karan' ]

// 4) regex: name does NOT start with K
printjson(names({ name: { $not: /^K/ } }));
// result: [ 'Asha', 'Ravi', 'Neha' ]
```

Deliberate error (my addition): `$not` needs an operator expression or a regex, not a plain value.
```javascript
// no-run
db.contributors.find({ salary: { $not: 2000 } })
// MongoServerError: $not argument must be a regex or an object
```
Use `$ne` for "not equal to one value".

### Behaviour with different data types
- **Arrays** — the negation is applied to the array as a whole: the document matches only if **no element** satisfies the inner condition.
- **null / missing fields** — a document matches if the field is **missing**, or if its value does not satisfy the condition.
- So results with arrays and missing fields can be **surprising**. Add `$exists: true` if you want to skip missing fields.

### Best practices
- **Always pair** `$not` with another operator (`$gt`, `$lt`, `$eq`, `$in`, `$regex` …) so it is clear what is negated.
- **Test performance**, especially with `$regex` or complex filters — negations often cannot use indexes well.
- **Keep it simple** — avoid deeply nested `$not` conditions.

## ===== $nor (NOR operator) =====
**`$nor`** returns documents that match **none** of the given conditions. It is the **opposite of `$or`**.

Key points:
- **Logical NOR** — a document matches only if it **fails every** condition.
- **Inverse of `$or`** — any document that matches even one condition is excluded.
- Takes an **array of expressions**.
- Great for **exclusion filters** — remove several unwanted cases in one query.
- Works with other operators: `$gt`, `$lt`, `$in`, `$regex` …
- **Missing fields** — a document without the field can still match, because the condition is not true for it.
- **Index use** — speed depends on which fields in the conditions are indexed.

### Syntax
```javascript
// no-run
{ $nor: [ { <expression1> }, { <expression2> }, ..., { <expressionN> } ] }
```
Each expression is a condition the document must **not** satisfy.

### Examples: values, embedded fields, arrays
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  salary: 3000, branch: "CSE", personal: { age: 24, state: "Kerala" }, language: ["Java", "C"] },
  { _id: 2, name: "Ravi",  salary: 2500, branch: "ECE", personal: { age: 29, state: "Goa" },    language: ["Go"] },
  { _id: 3, name: "Neha",  salary: 2800, branch: "ME",  personal: { age: 26, state: "Punjab" }, language: ["C++"] },
  { _id: 4, name: "Karan",               branch: "CSE",                                         language: ["Python"] }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary is not 3000 AND branch is not ECE
printjson(names({ $nor: [{ salary: 3000 }, { branch: "ECE" }] }));
// result: [ 'Neha', 'Karan' ]          <- Karan has no salary: "salary is 3000" is false for him

// 2) embedded: age is not 24 AND state is not Goa
printjson(names({ $nor: [{ "personal.age": 24 }, { "personal.state": "Goa" }] }));
// result: [ 'Neha', 'Karan' ]

// 3) array: knows neither Java nor C++
printjson(names({ $nor: [{ language: { $in: ["Java", "C++"] } }] }));
// result: [ 'Ravi', 'Karan' ]
```

### When to use $nor
- To **exclude** documents that match any of several conditions.
- To apply **NOT** to a whole group of combined expressions.
- To filter out records that fail all the given criteria.
- To exclude **categories or statuses** (e.g. not "cancelled" and not "refunded").
- To ignore certain **flags or values** across different fields.
- For **complex exclusion logic**.

### Advantages
- **Flexible filtering** — handles complex negative conditions, more than a single `$not` can.
- **Exclusion logic** — removes documents that match any condition in the list.
- **Complex queries** — combine with `$eq`, `$gt`, `$lt`, `$in` and others.

### $not vs $nor vs $ne (my addition)
| Operator | Works on | Example | Missing field matches? |
|---|---|---|---|
| `$ne` | one field, one value | `{ city: { $ne: "Pune" } }` | yes |
| `$not` | one field, one operator expression | `{ marks: { $not: { $gt: 50 } } }` | yes |
| `$nor` | many conditions, many fields | `{ $nor: [ {a: 1}, {b: {$gt: 5}} ] }` | yes |

One line to remember: **`$and` = all, `$or` = at least one, `$nor` = none, `$not` = flip one condition — and the negative ones also match missing fields.**

---

# Part 3 — Arithmetic expression operators

All arithmetic operators in this part are **aggregation expressions**. They **calculate** values in stages like `$project`, `$addFields` and `$group`. They do **not** change stored data. (To change stored numbers, see `$inc` and `$mul` in Part 4.)

## ===== $add =====
**`$add`** adds numbers together. It can also add a number to a **date**.

Key points:
- It **adds numeric values**.
- It can combine a **date with a number**. The number is read as **milliseconds**.
- It works with **integers, decimals and dates**.
- Types must be compatible: **number + number**, or **date + number** (only one date is allowed).
- It is useful for **calculated fields** and **data transformation**.

### Syntax
```javascript
// no-run
{ $add: [ <expression1>, <expression2>, ... <expressionN> ] }
```

| Part | Meaning |
|---|---|
| `$add` | the addition operator |
| the array | the values to add — two or more |
| each expression | a field (`"$salary"`), a constant (`500`) or another expression |
| types | all numbers, or one date plus numbers |

### Examples: two fields, embedded fields, a date
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  department: "Development", firstSalary: 30000, secondSalary: 32000 },
  { _id: 2, name: "Ravi",  department: "HR", salary: { month1: 25000, month2: 25000, month3: 26000 } },
  { _id: 3, name: "Neha",  department: "Testing", projectEndDate: ISODate("2026-03-15") }
]);

// 1) add two fields: total salary of Development staff
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, totalSalary: { $add: ["$firstSalary", "$secondSalary"] } } }
]).toArray());
// result: [ { name: 'Asha', totalSalary: 62000 } ]

// 2) add three fields inside an embedded document
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, quarterSalary: { $add: ["$salary.month1", "$salary.month2", "$salary.month3"] } } }
]).toArray());
// result: [ { name: 'Ravi', quarterSalary: 76000 } ]

// 3) add 5 days to a date (5 days written in milliseconds)
printjson(db.employees.aggregate([
  { $match: { department: "Testing" } },
  { $project: { _id: 0, name: 1, extendedEnd: { $add: ["$projectEndDate", 5 * 24 * 60 * 60 * 1000] } } }
]).toArray());
// result: [ { name: 'Neha', extendedEnd: ISODate('2026-03-20T00:00:00.000Z') } ]
```

If any value is `null` or the field is missing, the result is `null` (my addition). For dates, `$dateAdd` with `unit: "day"` is easier to read than milliseconds (my addition).

## ===== $subtract =====
**`$subtract`** subtracts the **second** value from the **first**. It works with numbers and with dates.

Key points:
- It takes **exactly two** expressions.
- The second is subtracted **from** the first (order matters).

| First | Second | Result |
|---|---|---|
| number | number | the difference (a number) |
| date | date | the difference in **milliseconds** |
| date | number | a **new date**, moved back by that many milliseconds |

### Syntax
```javascript
// no-run
{ $subtract: [ <expression1>, <expression2> ] }
```
- `<expression1>` — the starting value (number or date).
- `<expression2>` — the value to take away.
- The array must have **exactly two** items, and the types must fit the table above.

### Examples: numbers, two dates, date minus milliseconds
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", department: "Development", firstSalary: 30000, secondSalary: 34500 },
  { _id: 2, name: "Neha", department: "Testing",
    projectStartDate: ISODate("2026-03-01"), projectEndDate: ISODate("2026-03-15") }
]);

// 1) number - number: the raise between two salaries
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, raise: { $subtract: ["$secondSalary", "$firstSalary"] } } }
]).toArray());
// result: [ { name: 'Asha', raise: 4500 } ]

// 2) date - date: project length in ms, and in days (my addition: divide by ms per day)
printjson(db.employees.aggregate([
  { $match: { department: "Testing" } },
  { $project: { _id: 0, name: 1,
      lengthMs:   { $subtract: ["$projectEndDate", "$projectStartDate"] },
      lengthDays: { $divide: [{ $subtract: ["$projectEndDate", "$projectStartDate"] }, 86400000] } } }
]).toArray());
// result: [ { name: 'Neha', lengthMs: Long('1209600000'), lengthDays: 14 } ]

// 3) date - number: move the end date 5 days earlier
printjson(db.employees.aggregate([
  { $match: { department: "Testing" } },
  { $project: { _id: 0, name: 1, newEnd: { $subtract: ["$projectEndDate", 5 * 24 * 60 * 60000] } } }
]).toArray());
// result: [ { name: 'Neha', newEnd: ISODate('2026-03-10T00:00:00.000Z') } ]
```

Note: date − date returns a **Long** (64-bit integer) number of milliseconds (my addition).

### Use cases
- **Age calculation** — today's date minus the birth date.
- **Time between events** — e.g. delivery time = delivered − ordered.
- **Date changes** — move a date back by some days.
- **Money** — the difference between two amounts (salaries, balances).

## ===== $multiply =====
**`$multiply`** multiplies **two or more** numbers and returns one result.

Key points:
- Used in stages like **`$project`, `$addFields` and `$group`**.
- Common for **totals, discounts, unit conversions and scores**.
- Accepts **fields, constants and computed expressions**.
- Returns **`null`** if an argument is `null` or missing.
- The calculation happens **inside the database**, not in your app.

### Syntax
```javascript
// no-run
{ $multiply: [ <expression1>, <expression2>, ... <expressionN> ] }
```
All arguments must be numbers. A non-number (like a string) gives an **error**; `null`/missing gives `null`.

### Examples: top-level field, embedded field, combined with $add
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  department: "Development", salary: 40000, bonusRate: 0.10 },
  { _id: 2, name: "Ravi",  department: "HR", details: { salary: 25000 }, bonusRate: 0.05 },
  { _id: 3, name: "Karan", department: "Development", salary: 50000, bonusRate: 0.20 }
]);

// 1) double the salary of Development staff
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, doubled: { $multiply: ["$salary", 2] } } }
]).toArray());
// result: [ { name: 'Asha', doubled: 80000 }, { name: 'Karan', doubled: 100000 } ]

// 2) embedded field times 3
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, tripled: { $multiply: ["$details.salary", 3] } } }
]).toArray());
// result: [ { name: 'Ravi', tripled: 75000 } ]

// 3) nesting: totalPay = salary + salary * bonusRate + 1000
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1,
      totalPay: { $add: ["$salary", { $multiply: ["$salary", "$bonusRate"] }, 1000] } } }
]).toArray());
// result: [ { name: 'Asha', totalPay: 45000 }, { name: 'Karan', totalPay: 61000 } ]
```

### Combining with other operators
`$multiply` can be **nested** inside (or contain) `$add`, `$subtract` and `$divide`. That way a multi-step formula fits in **one stage**. It works with field values and constants together.

### Benefits
1. Complex calculations run **in the pipeline**, so the app does not need to post-process.
2. Flexible: works on fields, constants and **embedded** values.
3. Good for **real-time transformations** like salary adjustments and order totals.

## ===== $divide =====
**`$divide`** divides one number by another.

Key points:
- Arguments are an array: **[dividend, divisor]** — the first is divided by the second.
- Works with **fields, constants and computed expressions**.
- Used in **`$project`, `$addFields`, `$group`**.
- Returns a **number** (usually a double).
- **Errors** if an argument is not a number, or if the **divisor is zero**.

### Syntax
```javascript
// no-run
{ $divide: [ <expression1>, <expression2> ] }   // expression1 / expression2
```

### Features
- **Accurate arithmetic** done by the database.
- **Flexible inputs** — fields, constants, expressions.
- **Pipeline support** — fits into any aggregation stage that takes expressions.
- **Server-side** — handles large data sets on the server.

### Examples: top-level field, embedded field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", department: "Development", salary: 45000 },
  { _id: 2, name: "Ravi", department: "HR", details: { salary: 27000 } }
]);

// 1) half of the salary (e.g. to plan a bonus or a tax deduction)
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, halfSalary: { $divide: ["$salary", 2] } } }
]).toArray());
// result: [ { name: 'Asha', halfSalary: 22500 } ]

// 2) half of a salary that sits in an embedded document
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, halfSalary: { $divide: ["$details.salary", 2] } } }
]).toArray());
// result: [ { name: 'Ravi', halfSalary: 13500 } ]
```

Deliberate error and a safe pattern (my addition):
```javascript
// no-run
db.employees.aggregate([{ $project: { x: { $divide: ["$salary", 0] } } }])
// MongoServerError: Executor error during aggregate command on namespace: ... :: caused by :: can't $divide by zero
```
```javascript
db.classes.drop();
db.classes.insertMany([
  { _id: 1, section: "A", totalMarks: 450, students: 5 },
  { _id: 2, section: "B", totalMarks: 0,   students: 0 }
]);
// guard the divisor with $cond so empty sections do not crash the pipeline
printjson(db.classes.aggregate([
  { $project: { _id: 0, section: 1,
      average: { $cond: [{ $eq: ["$students", 0] }, null, { $divide: ["$totalMarks", "$students"] }] } } }
]).toArray());
// result: [ { section: 'A', average: 90 }, { section: 'B', average: null } ]
```

## ===== $abs =====
**`$abs`** returns the **absolute value** of a number: a negative number becomes positive; a positive number stays the same.

Key points:
- Used in **`$project`, `$addFields`, `$group`** and other stages.
- Takes a **number or a numeric field / expression**.
- Helps **standardise values** for comparisons and reports.
- Common in **money** and **time-difference** calculations (where only the size of the difference matters).
- Often wraps other expressions like `$add` and `$subtract`.

### Syntax
```javascript
// no-run
{ $abs: <number> }
```
- `<number>` can be a field, a constant or an expression.
- It returns a **non-negative** value (`null` stays `null` — my addition).

### Features
- **Absolute values** — never negative.
- **Chaining** — works with `$add`, `$subtract`, `$multiply`, `$divide`.
- **Data cleaning** — turns stray negative values into positive ones.
- **Pipeline use** — part of normal aggregation processing.

### Examples: wrap $add, embedded fields, a time difference
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", department: "Development", firstSalary: -30000, secondSalary: 12000 },
  { _id: 2, name: "Ravi", department: "HR", salary: { month1: 20000, month2: -21000, month3: -5000 } },
  { _id: 3, name: "Neha", department: "Testing", planned: 10, actual: 13 }
]);

// 1) absolute value of a sum of two fields
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, total: { $abs: { $add: ["$firstSalary", "$secondSalary"] } } } }
]).toArray());
// result: [ { name: 'Asha', total: 18000 } ]     <- -18000 became 18000

// 2) absolute value of a sum of embedded fields
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, total: { $abs: { $add: ["$salary.month1", "$salary.month2", "$salary.month3"] } } } }
]).toArray());
// result: [ { name: 'Ravi', total: 6000 } ]

// 3) (my addition) how far off was the plan, ignoring early/late direction
printjson(db.employees.aggregate([
  { $match: { department: "Testing" } },
  { $project: { _id: 0, name: 1, daysOff: { $abs: { $subtract: ["$planned", "$actual"] } } } }
]).toArray());
// result: [ { name: 'Neha', daysOff: 3 } ]
```

## ===== $floor =====
**`$floor`** rounds a number **down** to the nearest whole number (the biggest integer that is less than or equal to it).

Key points:
- It always rounds **down**: `7.9 → 7`, `-2.1 → -3`.
- Used in **`$project`, `$addFields`** (and `$group`, etc.).
- Accepts **fields, constants or numeric expressions**.
- Good for **reports, formatting and analytics** — clean whole numbers.

### Syntax
```javascript
// no-run
{ $floor: <number> }
```
- `<number>` is a field, constant or expression.
- Returns the largest integer `≤` the input.
- Works on computed values, not only fixed numbers.

### Use cases
- **Normalisation** — round money or scores down to a standard form.
- **Formatting** — clean integers for dashboards.
- **Transformation** — combine with `$add`, `$subtract`, `$multiply` (e.g. `floor(price * 0.9)`).
- **Consistency** — keep numeric values uniform during aggregation.
- **In-database work** — round on the server, not in the app.

### Examples: top-level field, embedded field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha", department: "Development", perfPoint: 7.8 },
  { _id: 2, name: "Ravi", department: "Development", perfPoint: -2.1 },
  { _id: 3, name: "Neha", department: "HR", details: { perfPoint: 9.99 } }
]);

// 1) round a top-level field down
printjson(db.employees.aggregate([
  { $match: { department: "Development" } },
  { $project: { _id: 0, name: 1, perfPoint: 1, floorPoint: { $floor: "$perfPoint" } } }
]).toArray());
// result: [ { name: 'Asha', perfPoint: 7.8, floorPoint: 7 },
//           { name: 'Ravi', perfPoint: -2.1, floorPoint: -3 } ]   <- down means towards minus infinity

// 2) round an embedded field down
printjson(db.employees.aggregate([
  { $match: { department: "HR" } },
  { $project: { _id: 0, name: 1, "details.perfPoint": 1, floorPoint: { $floor: "$details.perfPoint" } } }
]).toArray());
// result: [ { name: 'Neha', details: { perfPoint: 9.99 }, floorPoint: 9 } ]
```

### Related rounding operators (my addition)
| Operator | Does | `7.5` | `-7.5` |
|---|---|---|---|
| `$floor` | round down | 7 | -8 |
| `$ceil` | round up | 8 | -7 |
| `$round` (with places) | round to nearest (half to even) | 8 | -8 |
| `$trunc` | cut the decimals | 7 | -7 |

```javascript
db.nums.drop();
db.nums.insertMany([{ _id: 1, v: 7.5 }, { _id: 2, v: -7.5 }]);
printjson(db.nums.aggregate([
  { $project: { _id: 0, v: 1, floor: { $floor: "$v" }, ceil: { $ceil: "$v" },
                round: { $round: ["$v", 0] }, trunc: { $trunc: "$v" }, mod3: { $mod: ["$v", 3] } } }
]).toArray());
// result: [ { v: 7.5,  floor: 7,  ceil: 8,  round: 8,  trunc: 7,  mod3: 1.5 },
//           { v: -7.5, floor: -8, ceil: -7, round: -8, trunc: -7, mod3: -1.5 } ]
```

One line to remember: **arithmetic expressions calculate in the pipeline — `$add`/`$subtract` also work with dates in milliseconds, and `$divide` by zero is an error.**

---

# Part 4 — Field update operators

## ===== Field update operators (overview) =====
**Field update operators** change **only some fields** of a document. The rest of the document stays as it is. The alternative is to **replace** the whole document, which is slower and riskier.

Main features:
- **Efficiency** — only the targeted fields are written.
- **Atomicity** — an update on one document is **all or nothing**.
- **Flexibility** — many fields can change in one update, including **nested** fields (dot notation).

| Operator | What it does |
|---|---|
| `$currentDate` | sets a field to the current date (Date or Timestamp) |
| `$inc` | adds a number (or subtracts, with a negative number) |
| `$max` | sets the value only if the new value is **bigger** |
| `$min` | sets the value only if the new value is **smaller** |
| `$mul` | multiplies the field by a number |
| `$rename` | renames a field |
| `$setOnInsert` | sets fields **only when an upsert inserts** a new document |
| `$set` / `$unset` (my addition) | sets a value / removes a field |

### All operators in one run
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },  unit: "Sales", personal: { salary: 20000 } },
  { _id: 2, name: { first: "Ravi", last: "Menon" }, unit: "Ops",   personal: { salary: 30000 } }
]);

// $currentDate: set joiningDate to "now"
db.employees.updateOne({ "name.first": "Asha" }, { $currentDate: { joiningDate: true } });
print(db.employees.findOne({ _id: 1 }).joiningDate instanceof Date);   // result: true

// $inc: add 3000
db.employees.updateOne({ "name.first": "Ravi" }, { $inc: { "personal.salary": 3000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 33000

// $max: 40000 is bigger than 33000, so it is set
db.employees.updateOne({ "name.first": "Ravi" }, { $max: { "personal.salary": 40000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 40000

// $min: 5000 is smaller than 40000, so it is set
db.employees.updateOne({ "name.first": "Ravi" }, { $min: { "personal.salary": 5000 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 5000

// $mul: double it
db.employees.updateOne({ "name.first": "Ravi" }, { $mul: { "personal.salary": 2 } });
print(db.employees.findOne({ _id: 2 }).personal.salary);   // result: 10000

// $rename: unit -> department
db.employees.updateOne({ "name.first": "Asha" }, { $rename: { unit: "department" } });
printjson(Object.keys(db.employees.findOne({ _id: 1 })));
// result: [ '_id', 'name', 'personal', 'joiningDate', 'department' ]   <- renamed field moves to the end

// $setOnInsert with upsert: no Meera exists, so a new document is inserted
db.employees.updateOne(
  { "name.first": "Meera", age: 24, phone: "98200 33333" },
  { $setOnInsert: { department: "HR", "personal.salary": 30000 } },
  { upsert: true }
);
printjson(db.employees.findOne({ "name.first": "Meera" }, { _id: 0 }));
// result: { phone: '98200 33333', age: 24, name: { first: 'Meera' },
//           department: 'HR', personal: { salary: 30000 } }
// The fields from the filter (phone, age, name) are copied into the new document first.
```

## ===== $currentDate (detail) =====
- Sets a field to the **current server time**.
- `{ field: true }` or `{ field: { $type: "date" } }` stores a **Date**.
- `{ field: { $type: "timestamp" } }` stores a **Timestamp** (an internal BSON type).
- If the field does not exist, it is **created**.

```javascript
db.orders.drop();
db.orders.insertOne({ _id: 1, customer: "Asha", status: "new" });
db.orders.updateOne({ _id: 1 }, {
  $set: { status: "shipped" },
  $currentDate: { shippedAt: true, auditTs: { $type: "timestamp" } }
});
const o = db.orders.findOne({ _id: 1 });
print(o.shippedAt instanceof Date, o.auditTs instanceof Timestamp);
// result: true true
```

## ===== $setOnInsert (detail) =====
- Only has an effect when the update has **`upsert: true`** and **no document matched**, so a **new** one is inserted.
- When a document **does** match, `$setOnInsert` does **nothing**.
- Typical use: set **default values** and a **createdAt** date only once, while `$set` / `$inc` update the rest every time. (my addition)

```javascript
db.visits.drop();
const visit = (page) => db.visits.updateOne(
  { page: page },
  { $inc: { count: 1 }, $setOnInsert: { firstSeen: ISODate("2026-03-15"), owner: "Asha" } },
  { upsert: true }
);
visit("/home"); visit("/home"); visit("/about");
printjson(db.visits.find({}, { _id: 0 }).sort({ page: 1 }).toArray());
// result: [ { page: '/about', count: 1, firstSeen: ISODate('2026-03-15T00:00:00.000Z'), owner: 'Asha' },
//           { page: '/home',  count: 2, firstSeen: ISODate('2026-03-15T00:00:00.000Z'), owner: 'Asha' } ]
// The second visit to /home only increased count; $setOnInsert was skipped.
```

## ===== $max (update operator) =====
**`$max`** updates a field **only if the new value is greater** than the current value. It keeps a "highest value so far" (a high-water mark).

Key points:
- **Comparison logic** — update only when the given value is bigger.
- **BSON comparison order** — values of different types are compared by the BSON type order.
- **Dot notation** — works on nested fields.
- **Field creation** — if the field does not exist, it is **created** with the given value.
- **Methods** — works with `updateOne()`, `updateMany()` (and `findOneAndUpdate()`, `bulkWrite()`).

### Syntax
```javascript
// no-run
{ $max: { field1: value1, field2: value2, ... } }
```

### Examples: top-level and nested, with "no change" cases
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", salary: 3000, personal: { rank: 12 } },
  { _id: 2, name: "Ravi", salary: 4500, personal: { rank: 25 } }
]);

// 1a) 5000 > 3000, so salary becomes 5000
let r = db.contributors.updateOne({ name: "Asha" }, { $max: { salary: 5000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Asha" }).salary);   // result: 1 5000
// 1b) 4000 < 5000, so nothing changes
r = db.contributors.updateOne({ name: "Asha" }, { $max: { salary: 4000 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Asha" }).salary);   // result: 0 5000

// 2a) nested: 30 > 25, so rank becomes 30
r = db.contributors.updateOne({ name: "Ravi" }, { $max: { "personal.rank": 30 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Ravi" }).personal.rank);   // result: 1 30
// 2b) nested: 13 < 30, so nothing changes
r = db.contributors.updateOne({ name: "Ravi" }, { $max: { "personal.rank": 13 } });
print(r.modifiedCount, db.contributors.findOne({ name: "Ravi" }).personal.rank);   // result: 0 30

// (my addition) field does not exist -> it is created
db.contributors.updateOne({ name: "Asha" }, { $max: { bestScore: 88 } });
print(db.contributors.findOne({ name: "Asha" }).bestScore);   // result: 88
```

Old tutorials use `db.collection.update()`. It is **deprecated** — mongosh still accepts it but prints a warning. Use `updateOne()` or `updateMany()` instead.
```javascript
// no-run
db.contributors.update({ name: "Asha" }, { $max: { salary: 5000 } })   // old form
// DeprecationWarning: Collection.update() is deprecated. Use updateOne, updateMany, or bulkWrite.
```

### Important points
- `$max` is for **updates**: it changes a field only when the new value is greater.
- It does **not filter** documents. To *find* documents at or above a threshold, use the query operator `$gte` (or `$max` as an aggregation expression to compute a value). (my addition: correction)
- Comparing different BSON types follows the **type order** (sometimes called **type bracketing**): e.g. any string is "greater" than any number. So `$max: { salary: "high" }` would replace a numeric salary with a string. Keep types consistent.

## ===== $min (update operator) =====
**`$min`** updates a field **only if the new value is smaller** than the current value. It keeps a "lowest value so far".

Key features:
- **Conditional update** — changes the value only when the new one is smaller.
- **Minimum thresholds** — enforces lower bounds, e.g. best (lowest) rank or lowest price seen.
- **Nested fields** — dot notation.
- **Auto field creation** — creates the field if it is missing.
- **BSON comparison** — type-aware comparison by BSON order.

### Syntax
```javascript
// no-run
{ $min: { field1: value1, field2: value2, ... } }
```

| Part | Meaning |
|---|---|
| `$min` | the conditional "keep the smaller" update |
| `field1`, `field2` | the fields to check and maybe update |
| `value1`, `value2` | the new values to compare with the current values |

### Examples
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

### Important points
- Updates only if the given value is **less** than the current value.
- Works on **nested** fields via dot notation.
- **Creates** the field if it does not exist.
- Use with `updateOne()` and `updateMany()`.
- Good for **minimum thresholds** on fields like rank or price.

Real-life pair (my addition): a product document can keep `lowestPrice` with `$min` and `highestPrice` with `$max` in the **same** update every time the price changes.

## ===== $inc (increment) =====
**`$inc`** increases (or decreases) a **numeric** field by a given amount, **atomically**. It is the standard tool for **counters, scores and stock levels**.

Key features:
- **Atomic** — the change happens in place, inside one document, in one step.
- **Increment and decrement** — positive numbers add, **negative numbers subtract**.
- **Auto field creation** — a missing field is created and set to the amount.
- **Numbers only** — using it on a `null` or non-numeric field gives an **error**.
- **Safe under concurrency** — two users incrementing at once do not lose an update (no read-modify-write race).

### Syntax
```javascript
// no-run
{ $inc: { field1: amount1, field2: amount2, ... } }
```

### Examples: two fields at once, an array element, an embedded field
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", articles: 20, salary: 5000 },
  { _id: 2, name: "Ravi", points: [{ _id: "g_1", a: 5, b: 2 }, { _id: "g_2", a: 7, b: 1 }] },
  { _id: 3, name: "Neha", personal: { rank: 4 } }
]);

// 1) +10 articles and -100 salary in one update
db.contributors.updateOne({ name: "Asha" }, { $inc: { articles: 10, salary: -100 } });
printjson(db.contributors.findOne({ name: "Asha" }, { _id: 0, articles: 1, salary: 1 }));
// result: { articles: 30, salary: 4900 }

// 2) array element: find the element with _id "g_1" and add 10 to its "a" (uses positional $)
db.contributors.updateOne({ name: "Ravi", "points._id": "g_1" }, { $inc: { "points.$.a": 10 } });
printjson(db.contributors.findOne({ name: "Ravi" }).points);
// result: [ { _id: 'g_1', a: 15, b: 2 }, { _id: 'g_2', a: 7, b: 1 } ]

// 3) embedded field: rank + 2
db.contributors.updateOne({ name: "Neha" }, { $inc: { "personal.rank": 2 } });
print(db.contributors.findOne({ name: "Neha" }).personal.rank);
// result: 6

// (my addition) a missing field is created with the amount
db.contributors.updateOne({ name: "Neha" }, { $inc: { loginCount: 1 } });
print(db.contributors.findOne({ name: "Neha" }).loginCount);
// result: 1
```

Deliberate error (my addition):
```javascript
// no-run
db.contributors.updateOne({ name: "Neha" }, { $set: { bonus: null } });
db.contributors.updateOne({ name: "Neha" }, { $inc: { bonus: 1 } });
// MongoServerError: Plan executor error during update :: caused by :: Cannot apply $inc to a value
// of non-numeric type. {_id: 3} has the field 'bonus' of non-numeric type null
```

### Important points
- **Field creation** — missing fields start at the increment value.
- **null / non-numeric fields** — the update fails.
- **Atomic** — no concurrency problems between parallel updates.

## ===== $mul (multiply a stored field) =====
**`$mul`** multiplies a numeric field by a number, **directly in the database**. You do not need to read the value first.

Key points:
- **Direct arithmetic update** — changes the stored number.
- **Atomic per document**.
- **Numbers only** — works with int, long, double (and decimal). Non-numeric values cause an **error**.
- **Missing field** — the field is **created with the value `0`** (because 0 × anything = 0). I tested this on MongoDB 9: it is 0.
- **Type conversion** — mixed number types follow BSON numeric rules (table below).

### Syntax
```javascript
// no-run
{ $mul: { <field>: <number> } }
```

| Part | Meaning |
|---|---|
| `<field>` | the field to change |
| `<number>` | the number to multiply it by |

### Mixed numeric types
When the two numbers have different types, the result type is:

| field type \ multiplier type | 32-bit int | 64-bit int (Long) | double |
|---|---|---|---|
| **32-bit int** | 32-bit int (or 64-bit if it overflows) | 64-bit int | double |
| **64-bit int** | 64-bit int | 64-bit int | double |
| **double** | double | double | double |

(my addition) If either side is a **Decimal128** (`NumberDecimal`), the result is Decimal128.

### Examples: multiply, embedded field, missing field, mixed types
```javascript
db.items.drop();
db.items.insertMany([
  { _id: 1, name: "rice",  price: NumberDecimal("40.00"), stock: { packs: 10 } },
  { _id: 2, name: "sugar", price: 45.5 }
]);

// 1) multiply a field (Decimal keeps exact money values)
db.items.updateOne({ name: "rice" }, { $mul: { price: NumberDecimal("1.10") } });
print(db.items.findOne({ name: "rice" }).price);
// result: Decimal128('44.0000')

// 2) multiply an embedded field
db.items.updateOne({ name: "rice" }, { $mul: { "stock.packs": 3 } });
print(db.items.findOne({ name: "rice" }).stock.packs);
// result: 30

// 3) field does not exist -> created as 0
db.items.updateOne({ name: "sugar" }, { $mul: { batchNumber: NumberInt(230) } });
print(db.items.findOne({ name: "sugar" }).batchNumber);
// result: 0

// 4) mixed types: double x int stays double
db.items.updateOne({ name: "sugar" }, { $mul: { price: NumberInt(2) } });
const p = db.items.findOne({ name: "sugar" }).price;
print(p, typeof p);
// result: 91 number       <- still a double (mongosh shows 91, the BSON type is double)
// (my addition) double x Decimal128 becomes Decimal128:
db.items.updateOne({ name: "sugar" }, { $mul: { price: NumberDecimal("5") } });
printjson(db.items.findOne({ name: "sugar" }).price);
// result: Decimal128('455.0000000000000')
```

Deliberate error (my addition):
```javascript
// no-run
db.items.updateOne({ name: "sugar" }, { $set: { label: "fresh" } });
db.items.updateOne({ name: "sugar" }, { $mul: { label: 2 } });
// MongoServerError: Plan executor error during update :: caused by :: Cannot apply $mul to a value
// of non-numeric type. {_id: 2} has the field 'label' of non-numeric type string
```

### Important points
- **Numbers only** — non-numeric fields cause errors.
- **Missing field** — treated as 0 before multiplying, so the result is 0.
- **Atomic per document**.
- **Type promotion** — mixed types follow the table above.

## ===== $rename =====
**`$rename`** changes the **name** of a field. The value stays the same.

Key points:
- Renames fields **without changing data**.
- Works with **dot notation** for nested fields.
- Several renames can happen in **one** update.

### Features
- **Schema refactoring** — clean up and standardise field names.
- **Nested fields** — works inside embedded documents. It **cannot** rename fields **inside array elements**.
- **Safe behaviour** — if the old field is **missing**, nothing happens. If the **new name already exists**, that field is **overwritten**.

### Syntax
```javascript
// no-run
{ $rename: { <oldField>: <newField>, <oldField2>: <newField2>, ... } }
```
- `<oldField>` — the current name.
- `<newField>` — the new name; it **must differ** from the old one.
- Use dot notation (`"a.b"`) for embedded fields.

### Examples: one document, all documents, embedded field, missing field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },  experienceYear: 3, department: "Sales",
    personal: { contactInfo: "98200 11111" } },
  { _id: 2, name: { first: "Ravi", middle: "K", last: "Menon" }, experienceYear: 5, department: "Ops",
    personal: { contactInfo: "98200 22222" } }
]);

// 1) rename one field in one document
db.employees.updateOne({ "name.first": "Asha" }, { $rename: { experienceYear: "experience" } });
printjson(db.employees.findOne({ _id: 1 }, { _id: 0, experience: 1, experienceYear: 1 }));
// result: { experience: 3 }

// 2) rename a field in all documents
const r = db.employees.updateMany({}, { $rename: { department: "unit" } });
print(r.modifiedCount);                                         // result: 2

// 3) rename a field inside an embedded document
db.employees.updateOne({ "name.first": "Ravi" },
  { $rename: { "personal.contactInfo": "personal.phoneNumber" } });
printjson(db.employees.findOne({ _id: 2 }).personal);
// result: { phoneNumber: '98200 22222' }

// 4) the field is missing in some documents: create it first, then rename
db.employees.updateMany({ "name.middle": { $exists: false } }, { $set: { "name.middle": "" } });
db.employees.updateMany({}, { $rename: { "name.middle": "name.middleName" } });
printjson(db.employees.find({}, { _id: 0, name: 1 }).sort({ "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha', last: 'Rao', middleName: '' } },
//           { name: { first: 'Ravi', last: 'Menon', middleName: 'K' } } ]
```

Why step 4 has two parts: `$rename` does nothing when the old field is missing. So Asha would get no `middleName` without the first `$set`.

Deliberate error (my addition):
```javascript
// no-run
db.employees.updateOne({ _id: 1 }, { $rename: { experience: "experience" } })
// MongoServerError: The source and target field for $rename must differ: experience: "experience"
```

### When to use $rename
- **Schema evolution** — names change during a migration or when the app changes.
- **Standardisation** — one naming style across the collection (e.g. all camelCase).
- **Refactoring** — restructure data for consistency or easier queries.

## ===== $set and $unset (my addition) =====
Not on these pages, but you need them with every other update operator (my addition):
- **`$set`** — sets a field to a value (creates it if missing).
- **`$unset`** — removes a field completely. The value you give (`""` or `1`) is ignored.

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", city: "Pune", tempFlag: true });
db.students.updateOne({ _id: 1 }, { $set: { city: "Mumbai", "address.pin": "400001" }, $unset: { tempFlag: "" } });
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Asha', city: 'Mumbai', address: { pin: '400001' } }
```

One line to remember: **update operators change only the fields you name — `$inc`/`$mul` do math, `$max`/`$min` change only when bigger/smaller, `$setOnInsert` acts only on an upsert insert.**

---

# Part 5 — Array expression operators

All operators in this part are **aggregation expressions**. They **read** arrays and return a new value; the stored array is **not** changed.

## ===== $isArray =====
**`$isArray`** checks whether a value **is an array**. It returns **`true` or `false`**. It helps when a field may hold different types in different documents.

Key features:
- **Type check** — `true` for arrays, `false` for anything else (string, number, missing…).
- **Mixed data** — useful when a field is sometimes an array and sometimes a single value.
- **Expression-based** — use it in aggregation expressions, and in queries **only through `$expr`**.
- **Validation** — check before running array-only operators, to avoid errors.

### Syntax
```javascript
// no-run
{ $isArray: <expression> }
```

### When to use it
- A field may contain **either an array or a single value**.
- To run array operations like **`$size`** or **`$concatArrays`** only when it is safe.
- To **validate** field types before processing.
- For **dynamic queries** that adapt to mixed data types.
- For **type-safe transformations** in pipelines.

### Examples: basic check, conditional append, safe count, filter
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

### Best practices
- Use `$isArray` with **`$cond`** or **`$switch`** so array logic runs only on real arrays.
- **Guard** `$size` and `$concatArrays` with `$isArray` — they fail or return null on non-arrays.
- Very useful with **flexible schemas**, where a field is a string in some documents and an array in others.
- Pair it with array operators (`$size`, `$concatArrays`, `$push`) for **type-safe** work.

(my addition) In a normal query you can also write `{ categories: { $type: "array" } }`.

## ===== $size (array length expression) =====
**`$size`** (as an expression) returns the **number of elements** in an array.

Key points:
- It returns the **count** of elements. It **errors** if the input is not an array (e.g. missing or a string), so check with `$isArray` first.
- Use it in **`$project`** and **`$addFields`**. In **`$match`** it works only through **`$expr`**.
- Good for filtering by array length, e.g. keep only **non-empty** arrays.

### Syntax
```javascript
// no-run
{ $size: <expression> }
```
The expression must resolve to an array.

### Examples: count, embedded array, filter by size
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

### Use cases
- **Count** elements in an array field.
- **Filter** documents by array length (more than, less than, equal to).
- **Add a derived field** with the length for later stages.
- Use in `$project`, `$match` (with `$expr`) and `$addFields`.
- With **flexible schemas**, check `$isArray` first for missing / non-array fields.

### The $size *query* operator (my addition)
There is also a **query** operator called `$size`. It matches arrays with an **exact** length only (no ranges):
```javascript
db.arrays.drop();
db.arrays.insertMany([{ _id: 1, tags: ["a", "b"] }, { _id: 2, tags: ["a"] }, { _id: 3, tags: [] }]);
printjson(db.arrays.find({ tags: { $size: 2 } }).toArray().map(d => d._id));       // result: [ 1 ]
printjson(db.arrays.find({ tags: { $size: 0 } }).toArray().map(d => d._id));       // result: [ 3 ]
// for "more than 1" use the expression form, or check that index 1 exists:
printjson(db.arrays.find({ "tags.1": { $exists: true } }).toArray().map(d => d._id)); // result: [ 1 ]
```

## ===== $arrayElemAt =====
**`$arrayElemAt`** returns **one element** of an array by its **index** (position).

Key points:
- Returns the element at a given position.
- Handy for the **first**, the **last**, or any element.
- Works in aggregation stages for data transformation.
- Gets a single element without extra logic.

### Syntax
```javascript
// no-run
{ $arrayElemAt: [ <array>, <index> ] }
```

| Part | Meaning |
|---|---|
| `<array>` | an array, or an expression that gives an array |
| `<index>` | a whole number; positive or negative |

### Features
- **Positive index** — counts from the start; the first element is index **0**.
- **Negative index** — counts from the end; **-1** is the last element.
- **Out of range** — the result is **missing** (no field), shown as `null` if you test it (my addition: in `$project` the field just does not appear).

### Examples: first and last, embedded array, out of range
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

### Best practices
- **Check the index** — out-of-range gives no value; use `$size` to know the limits.
- Use it in **`$project`, `$addFields`, `$group`**.
- **Combine** with `$ifNull`, `$cond` and `$size` to handle missing or empty arrays.
- **Performance** — on very big arrays and data sets, use it with care.

### Use cases
- First or last element (`0` / `-1`).
- An element at a fixed position.
- Elements of arrays inside **nested documents**.
- **Derived fields** in results.
- Avoid processing the whole array when you need only one value.

## ===== $concatArrays =====
**`$concatArrays`** joins **two or more arrays** into **one** array.

Key points:
- Keeps the elements in their **original order** (array 1 first, then array 2, …).
- Used in aggregation stages to **transform** data.
- Can join **array fields** with **fixed (static) arrays** or other expressions.

### Syntax
```javascript
// no-run
{ $concatArrays: [ <array1>, <array2>, ... <arrayN> ] }
```
- Each argument must resolve to an **array**.
- Returns one array with all elements, in the given order.
- If **any** argument is **null or missing**, the result is **null**.

### Features
- **Many arrays** — any number, any size, any element types.
- **Order kept** — elements stay in source order.
- **Null / missing** — the result is null, so add conditional logic (`$ifNull`) when needed.
- **Versatile** — works with fields from the same document and with inline arrays.

### Examples: two number fields, two string fields, embedded + static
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

### Use cases
- **Combine** data from several array fields of one document.
- **Collect** arrays from different documents (together with `$group` + `$push`, then `$reduce`) into one array.
- **Append** a fixed list to a document's array.
- Note: it only **joins** arrays. It does **not flatten** nested arrays — for that use `$reduce` or `$unwind`.

## ===== $reverseArray =====
**`$reverseArray`** returns a **new array** with the elements in **reverse order**.

Key points:
- Useful for **display** (e.g. newest first) and for processing from the end.
- Used in stages like **`$project`** and **`$addFields`**.

### Syntax
```javascript
// no-run
{ $reverseArray: <array expression> }
```
The argument can be an array field, an inline array, or any expression that gives an array.

### Features
- **Non-destructive** — the stored array is **not** changed.
- **Null / missing** — the result is **null**.
- **Empty array** — the result is an empty array.
- **Top level only** — nested arrays inside are **not** reversed.
- **Display order** — e.g. show the latest entries first.
- **Composable** — combine with `$slice`, `$arrayElemAt`, `$cond`.

### Examples: numbers, strings, embedded array, edge cases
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

### Use cases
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

## ===== $elemMatch (my addition) =====
**`$elemMatch`** matches a document if **one single array element** satisfies **all** the given conditions together.

Why it is needed: without it, each condition can be satisfied by a **different** element.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", exams: [{ subject: "maths", marks: 92 }, { subject: "art", marks: 40 }] },
  { _id: 2, name: "Ravi", exams: [{ subject: "maths", marks: 55 }, { subject: "art", marks: 95 }] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// WITHOUT $elemMatch: "some exam is maths" AND "some exam has marks > 90" - can be different exams
printjson(names({ "exams.subject": "maths", "exams.marks": { $gt: 90 } }));
// result: [ 'Asha', 'Ravi' ]     <- Ravi matched: maths (55) + art (95)

// WITH $elemMatch: the SAME exam must be maths AND above 90
printjson(names({ exams: { $elemMatch: { subject: "maths", marks: { $gt: 90 } } } }));
// result: [ 'Asha' ]

// on an array of numbers: one element must be between 60 and 70
db.scores.drop();
db.scores.insertMany([{ _id: 1, s: [50, 75] }, { _id: 2, s: [65] }]);
printjson(db.scores.find({ s: { $gt: 60, $lt: 70 } }).toArray().map(d => d._id));              // result: [ 1, 2 ]
printjson(db.scores.find({ s: { $elemMatch: { $gt: 60, $lt: 70 } } }).toArray().map(d => d._id)); // result: [ 2 ]
```

## ===== $all (my addition) =====
**`$all`** matches arrays that contain **all** the listed values, in **any order** (and maybe more values).

| Filter | Matches when the array… |
|---|---|
| `{ tags: "a" }` | contains "a" |
| `{ tags: { $in: ["a", "b"] } }` | contains "a" **or** "b" |
| `{ tags: { $all: ["a", "b"] } }` | contains "a" **and** "b" (any order) |
| `{ tags: ["a", "b"] }` | is **exactly** `["a", "b"]` in this order |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", skills: ["java", "sql", "git"] },
  { _id: 2, name: "Ravi", skills: ["sql", "java"] },
  { _id: 3, name: "Neha", skills: ["java"] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ skills: { $all: ["java", "sql"] } }));   // result: [ 'Asha', 'Ravi' ]
printjson(names({ skills: { $in: ["java", "sql"] } }));    // result: [ 'Asha', 'Ravi', 'Neha' ]
printjson(names({ skills: ["java", "sql"] }));             // result: []   <- exact order does not exist
```

One line to remember: **use `$elemMatch` when several conditions must hold for the same element, and `$all` when the array must contain every listed value.**

---

# Part 7 — Array update operators

These operators **change arrays stored in documents**. They go in the update part of `updateOne()`, `updateMany()`, `findOneAndUpdate()`.

## ===== $push =====
**`$push`** **adds** values to an array field.

Key behaviours:
- By default the value goes to the **end** of the array. With `$position` it can go to a **specific index**.
- If the array field **does not exist**, it is **created**.
- If you push an **array** without `$each`, the whole array is added as **one element** (a nested array).
- With **`$each`**, each value is added as a **separate** element.

### Syntax
```javascript
// no-run
{ $push: { <field>: <value>, ... } }                               // basic
{ $push: { <field>: { <modifier>: <value>, ... }, ... } }          // with modifiers
```
- `<field>` must be an array (or missing). Dot notation works for embedded arrays.
- `<value>` is the element to add.

### Modifiers
| Modifier | What it does | Needs `$each`? |
|---|---|---|
| `$each` | adds **many** values, each as its own element | – |
| `$position` | inserts at this index instead of the end | yes |
| `$sort` | sorts the array after adding | yes |
| `$slice` | keeps only the first N (or last N with a negative number) elements | yes |

### Order of processing
No matter in which order you write the modifiers, MongoDB always does:
1. **Insert** the new items (at `$position`, or at the end).
2. **Sort** the array (if `$sort` is given).
3. **Slice** the array (if `$slice` is given).
4. **Save** the result.

### Examples: one value, many values, embedded array, many modifiers
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "Python"] },
  { _id: 2, name: "Ravi", language: ["JavaScript"], personal: { semesterMarks: [78, 81] } }
]);
const langs = (n) => db.contributors.findOne({ name: n }).language;

// 1) push one value to the end
db.contributors.updateOne({ name: "Asha" }, { $push: { language: "C++" } });
printjson(langs("Asha"));   // result: [ 'Java', 'Python', 'C++' ]

// 2) push many values with $each
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: { $each: ["C", "Ruby", "Go"] } } });
printjson(langs("Ravi"));   // result: [ 'JavaScript', 'C', 'Ruby', 'Go' ]

// 3) push to an array inside an embedded document
db.contributors.updateOne({ name: "Ravi" }, { $push: { "personal.semesterMarks": { $each: [89, 76.4] } } });
printjson(db.contributors.findOne({ name: "Ravi" }).personal.semesterMarks);   // result: [ 78, 81, 89, 76.4 ]

// 4) many modifiers in one atomic update: add C and Go, sort A-Z, keep the first 4
db.contributors.updateOne({ name: "Asha" }, { $push: { language: { $each: ["C", "Go"], $sort: 1, $slice: 4 } } });
printjson(langs("Asha"));   // result: [ 'C', 'C++', 'Go', 'Java' ]   <- 'Python' was cut by $slice

// (my addition) $position: insert at the front
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: { $each: ["Rust"], $position: 0 } } });
printjson(langs("Ravi"));   // result: [ 'Rust', 'JavaScript', 'C', 'Ruby', 'Go' ]

// (my addition) pushing an array WITHOUT $each adds ONE nested element
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: ["X", "Y"] } });
printjson(langs("Ravi"));   // result: [ 'Rust', 'JavaScript', 'C', 'Ruby', 'Go', [ 'X', 'Y' ] ]

// (my addition) the field does not exist yet -> it is created
db.contributors.updateOne({ name: "Asha" }, { $push: { badges: "first-pr" } });
printjson(db.contributors.findOne({ name: "Asha" }).badges);   // result: [ 'first-pr' ]
```

A common pattern (my addition): **keep only the last N items**, e.g. the 3 most recent logins: `{ $push: { logins: { $each: [newDate], $slice: -3 } } }`.

### When to use $push
- Add elements to the **end** of an array without replacing the document.
- **Start** an array automatically if it does not exist.
- Add **many** values with `$each`.
- Control **position and order** with `$position` and `$sort`, and **cap the size** with `$slice`.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` — atomic, in-place updates.

## ===== $addToSet (my addition) =====
**`$addToSet`** adds a value **only if it is not already in the array**. It treats the array like a **set** (no duplicates). It also accepts `$each`. (my addition)

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", clubs: ["music"] });
db.students.updateOne({ _id: 1 }, { $addToSet: { clubs: "music" } });                       // already there: no change
db.students.updateOne({ _id: 1 }, { $addToSet: { clubs: { $each: ["chess", "music", "art"] } } });
printjson(db.students.findOne({ _id: 1 }).clubs);
// result: [ 'music', 'chess', 'art' ]
```

| `$push` | `$addToSet` |
|---|---|
| always adds (duplicates allowed) | adds only if missing |
| supports `$each`, `$position`, `$sort`, `$slice` | supports only `$each` |

## ===== $pop =====
**`$pop`** removes the **first** or the **last** element of an array.

Key points:
- Removes **one** element: either from the **front** or the **back**.
- Changes the array **in place** with `updateOne()`, `updateMany()` or `findOneAndUpdate()` (older: `findAndModify()`).
- It does not keep a fixed size by itself; for a rolling list you need extra logic (or `$push` with `$slice`).
- It is one of the **array update operators**.

### Syntax
```javascript
// no-run
{ $pop: { <field>: <-1 | 1>, ... } }
```

| Value | Removes |
|---|---|
| `-1` | the **first** element |
| `1` | the **last** element |

The field must be an array (dot notation works for nested arrays).

### Examples: first, last, nested
```javascript
db.logs.drop();
db.logs.insertMany([
  { _id: 1, user: "Asha", recentActions: ["login", "view", "edit"] },
  { _id: 2, user: "Ravi", recentActions: ["login", "upload", "logout"] },
  { _id: 3, user: "Neha", activity: { history: ["signup", "login", "comment"] } }
]);

// 1) remove the first item
db.logs.updateOne({ user: "Asha" }, { $pop: { recentActions: -1 } });
printjson(db.logs.findOne({ user: "Asha" }).recentActions);   // result: [ 'view', 'edit' ]

// 2) remove the last item
db.logs.updateOne({ user: "Ravi" }, { $pop: { recentActions: 1 } });
printjson(db.logs.findOne({ user: "Ravi" }).recentActions);   // result: [ 'login', 'upload' ]

// 3) remove the first item of a nested array
db.logs.updateOne({ user: "Neha" }, { $pop: { "activity.history": -1 } });
printjson(db.logs.findOne({ user: "Neha" }).activity.history); // result: [ 'login', 'comment' ]
```

A queue (FIFO) pattern (my addition): `$push` new items at the end, `$pop: -1` the oldest from the front.

## ===== $pull =====
**`$pull`** removes **all** array elements that **match a value or a condition**.

Key points:
- It removes **every** matching element, not just the first.
- It works on arrays inside **embedded documents**.
- If nothing matches, the array stays the same (no error).
- Errors can still happen if the field is not an array or the condition is wrong.

### Syntax
```javascript
// no-run
{ $pull: { <field1>: <value | condition>, <field2>: <value | condition>, ... } }
```
- `<field>` — the array to remove from.
- `<value | condition>` — an exact value, or a query condition like `{ $in: [...] }`, `{ $gte: 6 }`, a regex.

### Examples: one value, many values, a condition (regex), array of documents
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", skills: ["Java", "SQL", "Python", "Go"] },
  { _id: 2, name: "Ravi", skills: ["JavaScript", "Java", "HTML", "React"] },
  { _id: 3, name: "Neha", skills: ["Python", "Excel", "R"] }
]);
const skills = () => db.contributors.find({}, { _id: 0, name: 1, skills: 1 }).sort({ _id: 1 }).toArray();

// 1) remove "Java" from everyone who has it
db.contributors.updateMany({ skills: "Java" }, { $pull: { skills: "Java" } });
// 2) remove "JavaScript" and "Python" with $in
db.contributors.updateMany(
  { skills: { $in: ["JavaScript", "Python"] } },
  { $pull: { skills: { $in: ["JavaScript", "Python"] } } }
);
printjson(skills());
// result: [ { name: 'Asha', skills: [ 'SQL', 'Go' ] },
//           { name: 'Ravi', skills: [ 'HTML', 'React' ] },
//           { name: 'Neha', skills: [ 'Excel', 'R' ] } ]

// 3) condition: remove skills with 1 to 4 characters (regex ^.{1,4}$)
db.contributors.updateMany({}, { $pull: { skills: { $regex: "^.{1,4}$" } } });
printjson(skills());
// result: [ { name: 'Asha', skills: [] }, { name: 'Ravi', skills: [ 'React' ] },
//           { name: 'Neha', skills: [ 'Excel' ] } ]

// 4) (my addition) array of documents: remove every exam with marks below 40
db.students.drop();
db.students.insertOne({ _id: 1, name: "Karan",
  exams: [{ subject: "maths", marks: 35 }, { subject: "art", marks: 80 }, { subject: "music", marks: 20 }] });
db.students.updateOne({ _id: 1 }, { $pull: { exams: { marks: { $lt: 40 } } } });
printjson(db.students.findOne({ _id: 1 }).exams);
// result: [ { subject: 'art', marks: 80 } ]
```

### When to use $pull
- **Clean up** data: remove specific elements.
- Remove elements that match a **condition** (also embedded documents).
- Remove **exact values** or documents with given field values.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` (older: `findAndModify()`).

## ===== $pullAll =====
**`$pullAll`** removes **all occurrences** of the **listed values** from an array.

Key points:
- It matches **exact values** (no conditions). `$pull` takes conditions; `$pullAll` takes a list of values.
- Works only on array fields, in updates.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` (older: `findAndModify()`).

### Syntax
```javascript
// no-run
{ $pullAll: { <field1>: [ <value1>, <value2>, ... ], ... } }
```
The value **must be an array** of the elements to remove.

Note: every matching value is removed; the order of the list does not matter, because matching is by value.

### Examples: top-level array, embedded array
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "C#", "Go", "Python", "Java"] },
  { _id: 2, name: "Ravi", personal: { semesterMarks: [71, 88, 72, 71, 90] } }
]);

// 1) remove Java, C# and Python (both copies of Java go)
db.contributors.updateOne({ name: "Asha" }, { $pullAll: { language: ["Java", "C#", "Python"] } });
printjson(db.contributors.findOne({ name: "Asha" }).language);
// result: [ 'Go' ]

// 2) remove 71 and 72 from an embedded array
db.contributors.updateOne({ name: "Ravi" }, { $pullAll: { "personal.semesterMarks": [71, 72] } });
printjson(db.contributors.findOne({ name: "Ravi" }).personal.semesterMarks);
// result: [ 88, 90 ]
```

| `$pull` | `$pullAll` (my addition) |
|---|---|
| `{ $pull: { a: { $in: [1, 2] } } }` | `{ $pullAll: { a: [1, 2] } }` |
| takes a value **or a condition** | takes a **list of exact values** |

## ===== Positional operator $ =====
The **positional operator `$`** updates the **first array element that matched the query**, without knowing its index.

Key points:
- It targets the **first** element that matched the filter.
- You do **not** need to calculate the index.
- It works with arrays of **embedded documents**.
- The update is **atomic** and **in place**.

### Syntax
```javascript
// no-run
db.collection.updateOne(
  { <array>: <condition>, ... },          // the array MUST be in the filter
  { <update operator>: { "<array>.$": <value> } }
)
```
- The **array field must appear in the filter** — that is how `$` knows which element.
- It changes **only the first** matched element.
- Do **not** use it with **upsert**: if an insert happens, `$` has no match and could be taken as a literal field name.
- Old tutorials show it with `update()` and `findAndModify()`; today use **`updateOne()` / `updateMany()` / `findOneAndUpdate()`**.

### Examples: array of values, array of documents, $elemMatch
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["C", "Java", "Go", "Java"],
    articles: [{ language: "Java", tArticles: 40, pArticles: 20 }, { language: "C#", tArticles: 60, pArticles: 25 }] },
  { _id: 2, name: "Ravi",
    articles: [{ language: "Go", tArticles: 15, pArticles: 10 }, { language: "Rust", tArticles: 70, pArticles: 45 },
               { language: "C", tArticles: 50, pArticles: 35 }] }
]);

// 1) change the FIRST "Java" to "Python" (the second "Java" stays)
db.contributors.updateOne({ name: "Asha", language: "Java" }, { $set: { "language.$": "Python" } });
printjson(db.contributors.findOne({ name: "Asha" }).language);
// result: [ 'C', 'Python', 'Go', 'Java' ]

// 2) update a field of the matched embedded document
db.contributors.updateOne({ name: "Asha", "articles.language": "C#" }, { $set: { "articles.$.tArticles": 100 } });
printjson(db.contributors.findOne({ name: "Asha" }).articles[1]);
// result: { language: 'C#', tArticles: 100, pArticles: 25 }

// 3) $elemMatch picks the element; $ updates the FIRST one where pArticles > 30
db.contributors.updateOne(
  { name: "Ravi", articles: { $elemMatch: { pArticles: { $gt: 30 } } } },
  { $set: { "articles.$.tArticles": 250 } }
);
printjson(db.contributors.findOne({ name: "Ravi" }).articles.map(a => a.tArticles));
// result: [ 15, 250, 50 ]     <- Rust (45) was first; C (35) also matched but was not changed
```

Deliberate error (my addition): the array is not in the filter.
```javascript
// no-run
db.contributors.updateOne({ name: "Asha" }, { $set: { "language.$": "Kotlin" } })
// MongoServerError: Plan executor error during update :: caused by :: The positional operator did not
// find the match needed from the query.
```

## ===== All positional operator $[] =====
The **all positional operator `$[]`** updates **every element** of an array, in every matched document.

Key points:
- It changes **all** elements of the named array.
- Works with arrays of **embedded documents** and with **nested arrays**.
- Changes values **in place**, without replacing the whole array.
- Use it when positions are unknown and **every** element must change.

### Syntax
```javascript
// no-run
{ <update operator>: { "<array>.$[]": <value> } }
```

### Examples: all numbers, a field in every document, with a filter, nested arrays
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", points: [10, 20, 30],
    articles: [{ lang: "Java", tArticles: 40 }, { lang: "Go", tArticles: 25 }],
    marks: [{ firstsemester: [78, 85] }, { firstsemester: [60, 92] }] },
  { _id: 2, name: "Ravi", points: [100, 5],
    articles: [{ lang: "C", tArticles: 30 }],
    marks: [{ firstsemester: [80, 81] }] }
]);
const show = (f) => db.contributors.find({}, { _id: 0, name: 1, [f]: 1 }).sort({ name: 1 }).toArray();

// 1) add 5 to every element of "points"
db.contributors.updateMany({}, { $inc: { "points.$[]": 5 } });
printjson(show("points"));
// result: [ { name: 'Asha', points: [ 15, 25, 35 ] }, { name: 'Ravi', points: [ 105, 10 ] } ]

// 2) subtract 10 from tArticles in every element of "articles"
db.contributors.updateMany({}, { $inc: { "articles.$[].tArticles": -10 } });
printjson(db.contributors.find({}, { _id: 0, "articles.tArticles": 1 }).sort({ name: 1 }).toArray());
// result: [ { articles: [ { tArticles: 30 }, { tArticles: 15 } ] }, { articles: [ { tArticles: 20 } ] } ]

// 3) only in documents whose points do NOT contain 105, add 20 to every point
db.contributors.updateMany({ points: { $nin: [105] } }, { $inc: { "points.$[]": 20 } });
printjson(show("points"));
// result: [ { name: 'Asha', points: [ 35, 45, 55 ] }, { name: 'Ravi', points: [ 105, 10 ] } ]

// 4) nested arrays: $[] for the outer array, $[m] + arrayFilters for the inner one:
//    add 3 to every first-semester mark that is <= 80
db.contributors.updateMany({},
  { $inc: { "marks.$[].firstsemester.$[m]": 3 } },
  { arrayFilters: [{ m: { $lte: 80 } }] }
);
printjson(show("marks"));
// result: [ { name: 'Asha', marks: [ { firstsemester: [ 81, 85 ] }, { firstsemester: [ 63, 92 ] } ] },
//           { name: 'Ravi', marks: [ { firstsemester: [ 83, 81 ] } ] } ]
```

### Usage notes
- Updates **all** elements of an array in one operation, also **nested** arrays.
- Good for bulk changes on **embedded documents** and multi-level arrays.
- **Upsert**: if the update may insert, the filter must have an **exact equality match on the array field**; otherwise the upsert fails.
- Old tutorials use `update()` / `findAndModify()`; today use **`updateOne()` / `updateMany()`**.

## ===== Filtered positional $[<identifier>] with arrayFilters (my addition) =====
The `$[]` page shows one nested example with `$[m]`. This part explains the idea fully (my addition).

**`$[<identifier>]`** updates **only the elements that match a condition**, and it updates **all** of them (not only the first, like `$`).
- `<identifier>` is a name you choose, starting with a **lowercase letter** (`$[low]`, `$[e]`).
- The condition goes in the **third argument**: `{ arrayFilters: [ { <identifier>: <condition> } ] }`.
- For arrays of documents, write the condition with the field: `{ "e.marks": { $lt: 40 } }`.

| Placeholder | Updates |
|---|---|
| `$` | the **first** element that matched the **query** |
| `$[]` | **all** elements |
| `$[x]` + `arrayFilters` | **all** elements that match the **filter for x** |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", exams: [{ subject: "maths", marks: 35 }, { subject: "art", marks: 80 }, { subject: "music", marks: 38 }] },
  { _id: 2, name: "Ravi", exams: [{ subject: "maths", marks: 90 }] }
]);
// grace marks: +5 for every exam below 40, and mark it
db.students.updateMany({},
  { $inc: { "exams.$[low].marks": 5 }, $set: { "exams.$[low].grace": true } },
  { arrayFilters: [{ "low.marks": { $lt: 40 } }] }
);
printjson(db.students.findOne({ _id: 1 }).exams);
// result: [ { subject: 'maths', marks: 40, grace: true }, { subject: 'art', marks: 80 },
//           { subject: 'music', marks: 43, grace: true } ]
printjson(db.students.findOne({ _id: 2 }).exams);
// result: [ { subject: 'maths', marks: 90 } ]
```

One line to remember: **`$push`/`$addToSet` add, `$pop`/`$pull`/`$pullAll` remove; `$` changes the first match, `$[]` all elements, `$[x]` the elements that pass `arrayFilters`.**

---

# Part 8 — String expression operators

All operators in this part are **aggregation expressions**. They return a new string (or number) and do **not** change stored data.

## ===== $concat =====
**`$concat`** joins **several strings** into **one** string.

Key points:
- Typically used in **`$project`** and **`$addFields`**.
- Accepts **string literals**, **field values** and **computed expressions**.
- Useful for **formatting** and **reports**; it runs on the server.

### Syntax
```javascript
// no-run
{ $concat: [ <expression1>, <expression2>, ... ] }
```
Each input is evaluated first, then they are joined into one string.

### Features
- **Inputs** — literals, field references, expressions that give strings.
- **null** — if **any** argument is `null`, the result is `null`.
- **Missing field** — if a referenced field is missing, the result is `null`.
- **Output** — one string.
- **Where** — mostly in `$project`.

### Use cases
- Join first, middle and last names into a **full name**.
- Add a **prefix or suffix** (e.g. "Dear " + name, title + " (draft)").
- Build **messages** for reports or notifications.

### Examples: static text + field, embedded fields, null case
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha", middle: "Kumari", last: "Rao" }, department: "Development" },
  { _id: 2, name: { first: "Ravi", middle: "K", last: "Menon" },    department: "HR" },
  { _id: 3, name: { first: "Neha", last: "Shah" },                  department: "Testing" }   // no middle name
]);

// 1) fixed text + a field
printjson(db.employees.aggregate([
  { $project: { _id: 0, "name.first": 1, dept: { $concat: ["My department is: ", "$department"] } } }
]).toArray());
// result: [ { name: { first: 'Asha' }, dept: 'My department is: Development' },
//           { name: { first: 'Ravi' }, dept: 'My department is: HR' },
//           { name: { first: 'Neha' }, dept: 'My department is: Testing' } ]

// 2) full name from embedded fields - Neha has no middle name, so her result is null
printjson(db.employees.aggregate([
  { $project: { _id: 0, fullName: { $concat: ["$name.first", " ", "$name.middle", " ", "$name.last"] } } }
]).toArray());
// result: [ { fullName: 'Asha Kumari Rao' }, { fullName: 'Ravi K Menon' }, { fullName: null } ]

// 3) (my addition) safe version with $ifNull
printjson(db.employees.aggregate([
  { $match: { _id: 3 } },
  { $project: { _id: 0, fullName: { $concat: ["$name.first", " ", { $ifNull: ["$name.middle", "-"] }, " ", "$name.last"] } } }
]).toArray());
// result: [ { fullName: 'Neha - Shah' } ]
```

Deliberate error (my addition): `$concat` takes **strings only**. A number must be converted with `$toString`.
```javascript
// no-run
db.employees.aggregate([{ $project: { x: { $concat: ["ID-", "$_id"] } } }])
// MongoServerError: Executor error during aggregate command on namespace: ... :: caused by :: $concat only supports strings, not int
```

### Summary
- Used in `$project` to create **computed fields**.
- Takes field references, literals and expressions.
- Returns `null` if any argument is `null` or missing.
- Combine with `$trim`, `$toUpper`, `$toLower`.
- Merges many fields into one string.
- Builds **labels, messages, formatted output** at query time.
- Supports data transformation for **reports and UI display**.

## ===== $strcasecmp =====
**`$strcasecmp`** compares **two strings** while **ignoring upper/lower case**, and returns a number.

| Result | Meaning |
|---|---|
| `0` | the strings are equal (ignoring case) |
| `1` | the first string comes **after** the second (alphabetically greater) |
| `-1` | the first string comes **before** the second |

It is used in `$project`, `$addFields` and in `$expr` filters.

### Syntax
```javascript
// no-run
{ $strcasecmp: [ <expression1>, <expression2> ] }
```
Both expressions are turned into strings before comparing.

### Examples: top-level field, embedded field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha" },  department: "Development" },
  { _id: 2, name: { first: "lucas" }, department: "HR" },
  { _id: 3, name: { first: "Ravi" },  department: "Accounts" }
]);

// 1) compare department with "development", ignoring case
printjson(db.employees.aggregate([
  { $project: { _id: 0, "name.first": 1, result: { $strcasecmp: ["$department", "development"] } } }
]).toArray());
// result: [ { name: { first: 'Asha' }, result: 0 },     <- "Development" = "development"
//           { name: { first: 'lucas' }, result: 1 },    <- "HR" comes after "development"
//           { name: { first: 'Ravi' }, result: -1 } ]   <- "Accounts" comes before

// 2) compare an embedded field with "Lucas"
printjson(db.employees.aggregate([
  { $project: { _id: 0, first: "$name.first", result: { $strcasecmp: ["$name.first", "Lucas"] } } }
]).toArray());
// result: [ { first: 'Asha', result: -1 }, { first: 'lucas', result: 0 }, { first: 'Ravi', result: 1 } ]

// (my addition) as a filter with $expr: case-insensitive equality
printjson(db.employees.find({ $expr: { $eq: [{ $strcasecmp: ["$department", "hr"] }, 0] } }, { _id: 0, department: 1 }).toArray());
// result: [ { department: 'HR' } ]
```

### In aggregation pipelines
- It does a **case-insensitive, alphabetical** comparison inside pipeline stages.
- It returns `1`, `0` or `-1`.
- It suits **simple** comparisons where case does not matter.
- For **language-aware** rules (accents, other alphabets), use a **collation** instead. (my addition: `$strcasecmp` itself does not use collation, and it is only reliable for plain **ASCII** letters.)

### Common use cases
- **Input validation** — match names or emails no matter the case.
- **Case-insensitive sorting helpers** — compare names without caring about case.
- **Filtering** — find records by department etc., ignoring case.
- **Deduplication** — find entries that differ only in case ("asha@x.com" vs "Asha@X.com").
- **Flexible matching** — whenever case should not matter.

## ===== $toUpper =====
**`$toUpper`** turns a string into **UPPERCASE**.

Key points:
- Only **letters** change; **digits and symbols** stay the same.
- Accepts any string expression, including **embedded fields**.
- **Non-string** values should first be converted with **`$toString`**.
- Used in `$project`, `$addFields`, and `$match` with `$expr`.

### Syntax
```javascript
// no-run
{ $toUpper: <expression> }
```
- `<expression>` — any value or field that gives a string.
- **null or missing** input → an **empty string `""`**. (I tested this on MongoDB 9: the result is `""`, not `null`. Some tutorials say `null`; the real answer is `""`.)

### Use cases
- **Normalise case** — make a text field all uppercase.
- **Case-insensitive comparison** — compare `"apple"` and `"APPLE"` after converting both.
- **Formatting** — show codes, names or addresses in uppercase.
- **Non-string fields** — use `$toString` first, then `$toUpper`.

### Examples: top-level field, embedded field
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

### Summary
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

## ===== $toLower =====
**`$toLower`** turns a string into **lowercase**. It helps **normalise** text for search and comparisons.

Key points:
- All letters become lowercase.
- Accepts any expression that gives a string.
- **null or missing** input → **empty string `""`**.
- Works on simple letters; for **language-specific** rules use **collation**.
- Used in aggregation stages (`$project`, `$addFields`, `$match` with `$expr`), not as an update operator.

### Syntax
```javascript
// no-run
{ $toLower: <expression> }
```

### Examples: one document's field, embedded field of a group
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

## ===== $substrCP =====
**`$substrCP`** takes a **part of a string** (a substring), counting by **Unicode code points** (characters), not by **bytes**.

Key points:
- Start and length are counted in **code points**.
- It handles **non-ASCII** text correctly — Hindi, Chinese, Arabic, emoji — where one character can be **several bytes**.
- Used in `$project` and `$addFields`.
- It avoids the problem of **cutting a character in half**, which can happen with byte-based substring functions.

### Syntax
```javascript
// no-run
{ $substrCP: [ <string expression>, <code point index>, <code point count> ] }
```

| Part | Meaning |
|---|---|
| `<string expression>` | the input string (letters, digits, symbols, any language) |
| `<code point index>` | where to start; a **non-negative** whole number (0 = first character) |
| `<code point count>` | how many characters to take; a **non-negative** whole number |

### Why it matters
- Works with **non-ASCII** text (Chinese, Arabic, emoji, Indian scripts).
- Counts **characters, not bytes** — more accurate.
- Supports **multi-byte** character sets.
- Needed in **multilingual** apps.
- Useful for **extracting parts** of text for analysis, filtering and transformation.

### Examples: parts of a date string, short preview, multi-byte text
```javascript
db.articles.drop();
db.articles.insertMany([
  { _id: 1, title: "Learning MongoDB operators step by step", publishedOn: "032026" },
  { _id: 2, title: "डेटाबेस नोट्स हिंदी में",                       publishedOn: "112025" },
  { _id: 3, title: "数据库入门指南",                               publishedOn: "012026" }
]);

// 1) split "MMYYYY" into month and year
printjson(db.articles.aggregate([
  { $project: { _id: 1, month: { $substrCP: ["$publishedOn", 0, 2] }, year: { $substrCP: ["$publishedOn", 2, 4] } } }
]).toArray());
// result: [ { _id: 1, month: '03', year: '2026' }, { _id: 2, month: '11', year: '2025' },
//           { _id: 3, month: '01', year: '2026' } ]

// 2) short preview: the first 10 characters (single-byte English text)
printjson(db.articles.aggregate([
  { $match: { _id: 1 } },
  { $project: { _id: 0, shortTitle: { $substrCP: ["$title", 0, 10] } } }
]).toArray());
// result: [ { shortTitle: 'Learning M' } ]

// 3) multi-byte text: still counted by characters, nothing is broken
printjson(db.articles.aggregate([
  { $match: { _id: { $in: [2, 3] } } },
  { $project: { _id: 0, shortTitle: { $substrCP: ["$title", 0, 4] } } }
]).toArray());
// result: [ { shortTitle: 'डेटा' }, { shortTitle: '数据库入' } ]
```

(Note on the Hindi line: in Unicode, the vowel signs are separate code points, so "डेटा" is 4 code points: ड, े, ट, ा.)

### $substrCP vs $substrBytes (my addition)
| | `$substrCP` | `$substrBytes` |
|---|---|---|
| counts | characters (code points) | bytes (UTF-8) |
| safe for non-English text | yes | only if you never cut inside a character |
| cutting inside a character | not possible | **error** |

```javascript
db.t.drop();
db.t.insertOne({ _id: 1, w: "héllo" });      // é is 2 bytes in UTF-8
printjson(db.t.aggregate([{ $project: { _id: 0,
  cp: { $substrCP: ["$w", 0, 2] }, bytes: { $substrBytes: ["$w", 0, 3] }, len: { $strLenCP: "$w" }, bytesLen: { $strLenBytes: "$w" } } }]).toArray());
// result: [ { cp: 'hé', bytes: 'hé', len: 5, bytesLen: 6 } ]
// $substrBytes: ["$w", 0, 2] would fail: "ending index is in the middle of a UTF-8 character"
```

Deliberate error (my addition):
```javascript
// no-run
db.articles.aggregate([{ $project: { x: { $substrCP: ["$title", -1, 2] } } }])
// MongoServerError: ... :: caused by :: $substrCP: the starting index must be nonnegative integer.
```

### Important points
- `$substrCP` takes a substring by **code point index and count**.
- It is **safe** for non-ASCII and multi-byte characters.
- It gives **Unicode-aware** string handling in aggregation.

One line to remember: **string expressions build new strings in a pipeline — `$concat` returns null if any part is null, `$toUpper`/`$toLower` return "" for null, and `$substrCP` counts characters, not bytes.**

---

# Part 9 — Mini project: a class gradebook (my own)

A small gradebook for one class. It uses operators from every part of this section. Each step is explained in comments; the whole block runs as one script.

```
students collection (one document per student)
{
  _id, name, section,
  scores: [ { subject, marks } ... ],     <- array of embedded documents
  attendance: [ "P", "A", ... ],          <- array of values
  badges: [ ... ], fees: { due, paid }
}
```

```javascript
db.gradebook.drop();
db.gradebook.insertMany([
  { _id: 1, name: "asha rao",   section: "A", scores: [{ subject: "maths", marks: 92 }, { subject: "science", marks: 38 }],
    attendance: ["P", "P", "A", "P"], badges: ["topper"], fees: { due: 12000, paid: 12000 } },
  { _id: 2, name: "ravi menon", section: "B", scores: [{ subject: "maths", marks: 35 }, { subject: "science", marks: 61 }],
    attendance: ["P", "A", "A", "P"], badges: [], fees: { due: 12000, paid: 9000 } },
  { _id: 3, name: "neha shah",  section: "A", scores: [{ subject: "maths", marks: 74 }, { subject: "science", marks: 88 }],
    attendance: ["P", "P", "P", "P"], badges: [], fees: { due: 12000, paid: 12500 } },
  { _id: 4, name: "karan gill", section: "B", scores: [{ subject: "maths", marks: 58 }, { subject: "science", marks: 39 }],
    attendance: ["A", "P", "P", "P"], fees: { due: 12000, paid: 0 } }               // no badges field
]);

// ---- 1. QUERY operators: who needs attention? ----
// failed (< 40) in some subject - $elemMatch keeps subject+marks on the same element
printjson(db.gradebook.find({ scores: { $elemMatch: { marks: { $lt: 40 } } } }).toArray().map(s => s.name));
// result: [ 'asha rao', 'ravi menon', 'karan gill' ]
// section A or fees fully paid, but NOT in section B with zero payment
printjson(db.gradebook.find({
  $or: [{ section: "A" }, { "fees.paid": { $gte: 12000 } }],
  $nor: [{ section: "B", "fees.paid": 0 }]
}).toArray().map(s => s.name));
// result: [ 'asha rao', 'neha shah' ]
// students with no badges field at all, or an empty badges list
printjson(db.gradebook.find({ $or: [{ badges: { $exists: false } }, { badges: { $size: 0 } }] }).toArray().map(s => s.name));
// result: [ 'ravi menon', 'neha shah', 'karan gill' ]

// ---- 2. ARRAY UPDATE with arrayFilters: +5 grace marks for every score from 35 to 39 ----
db.gradebook.updateMany({},
  { $inc: { "scores.$[g].marks": 5 } },
  { arrayFilters: [{ "g.marks": { $gte: 35, $lte: 39 } }] }
);
printjson(db.gradebook.find({}, { _id: 0, name: 1, "scores.marks": 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'asha rao', scores: [ { marks: 92 }, { marks: 43 } ] },
//           { name: 'ravi menon', scores: [ { marks: 40 }, { marks: 61 } ] },
//           { name: 'neha shah', scores: [ { marks: 74 }, { marks: 88 } ] },
//           { name: 'karan gill', scores: [ { marks: 58 }, { marks: 44 } ] } ]

// ---- 3. FIELD and ARRAY UPDATE operators ----
// a new test: $push one score with $each + $sort (highest first)
db.gradebook.updateOne({ _id: 3 }, { $push: { scores: { $each: [{ subject: "english", marks: 81 }], $sort: { marks: -1 } } } });
// badges: $addToSet does not duplicate, and creates the array for Karan
db.gradebook.updateMany({ "fees.paid": { $gte: 12000 } }, { $addToSet: { badges: "fees-clear" } });
db.gradebook.updateOne({ _id: 4 }, { $addToSet: { badges: "improver" } });
// Ravi pays 3000 more ($inc), keep his best maths mark so far ($max), and stamp the payment time ($currentDate)
db.gradebook.updateOne({ _id: 2 }, { $inc: { "fees.paid": 3000 }, $max: { bestMaths: 40 }, $currentDate: { lastPayment: true } });
// drop the oldest attendance entry for everyone ($pop) and rename a field ($rename)
db.gradebook.updateMany({}, { $pop: { attendance: -1 }, $rename: { section: "classSection" } });
// remove the "topper" badge from anyone who has it, then give it to the new topper
db.gradebook.updateMany({}, { $pull: { badges: "topper" } });
db.gradebook.updateOne({ _id: 3 }, { $push: { badges: { $each: ["topper"], $position: 0 } } });
printjson(db.gradebook.find({}, { _id: 0, name: 1, classSection: 1, badges: 1, attendance: 1, "fees.paid": 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'asha rao',   attendance: [ 'P', 'A', 'P' ], badges: [ 'fees-clear' ], fees: { paid: 12000 }, classSection: 'A' },
//           { name: 'ravi menon', attendance: [ 'A', 'A', 'P' ], badges: [], fees: { paid: 12000 }, classSection: 'B' },
//           { name: 'neha shah',  attendance: [ 'P', 'P', 'P' ], badges: [ 'topper', 'fees-clear' ], fees: { paid: 12500 }, classSection: 'A' },
//           { name: 'karan gill', attendance: [ 'P', 'P', 'P' ], fees: { paid: 0 }, badges: [ 'improver' ], classSection: 'B' } ]
// classSection is last because $rename moves the field to the end; Karan's badges came after fees because $addToSet created it.

// a new admission arrives through an upsert: $setOnInsert gives defaults only on insert
db.gradebook.updateOne({ _id: 5 }, { $set: { name: "meera iyer" },
  $setOnInsert: { classSection: "A", scores: [], attendance: [], badges: [], fees: { due: 12000, paid: 0 } } }, { upsert: true });
print(db.gradebook.countDocuments());   // result: 5

// ---- 4. REPORT CARD with expression operators (nothing stored changes) ----
printjson(db.gradebook.aggregate([
  { $match: { $expr: { $gt: [{ $size: "$scores" }, 0] } } },               // skip students with no scores
  { $project: {
      _id: 0,
      student: { $concat: [{ $toUpper: { $substrCP: ["$name", 0, 1] } },   // capitalise first letter
                           { $substrCP: ["$name", 1, 50] }] },
      code: { $concat: [{ $toUpper: "$classSection" }, "-", { $toString: "$_id" }] },
      subjects: { $size: "$scores" },
      total: { $sum: "$scores.marks" },
      average: { $floor: { $divide: [{ $sum: "$scores.marks" }, { $size: "$scores" }] } },
      best: { $arrayElemAt: [{ $sortArray: { input: "$scores.marks", sortBy: -1 } }, 0] },
      attendancePct: { $multiply: [{ $divide: [
          { $size: { $filter: { input: "$attendance", cond: { $eq: ["$$this", "P"] } } } },
          { $size: "$attendance" }] }, 100] },
      feeBalance: { $abs: { $subtract: ["$fees.due", "$fees.paid"] } },
      feeStatus: { $switch: { branches: [
          { case: { $gt: ["$fees.paid", "$fees.due"] }, then: "advance" },
          { case: { $eq: [{ $cmp: ["$fees.paid", "$fees.due"] }, 0] }, then: "clear" } ], default: "due" } },
      isSectionA: { $eq: [{ $strcasecmp: ["$classSection", "a"] }, 0] },
      latestFirst: { $reverseArray: "$attendance" },
      hasBadgeList: { $isArray: "$badges" }
  } },
  { $sort: { average: -1 } }
]).toArray());
// result:
// [ { student: 'Neha shah',  code: 'A-3', subjects: 3, total: 243, average: 81, best: 88, attendancePct: 100,
//     feeBalance: 500, feeStatus: 'advance', isSectionA: true, latestFirst: [ 'P', 'P', 'P' ], hasBadgeList: true },
//   { student: 'Asha rao',   code: 'A-1', subjects: 2, total: 135, average: 67, best: 92, attendancePct: 66.66666666666666,
//     feeBalance: 0, feeStatus: 'clear', isSectionA: true, latestFirst: [ 'P', 'A', 'P' ], hasBadgeList: true },
//   { student: 'Karan gill', code: 'B-4', subjects: 2, total: 102, average: 51, best: 58, attendancePct: 100,
//     feeBalance: 12000, feeStatus: 'due', isSectionA: false, latestFirst: [ 'P', 'P', 'P' ], hasBadgeList: true },
//   { student: 'Ravi menon', code: 'B-2', subjects: 2, total: 101, average: 50, best: 61, attendancePct: 33.33333333333333,
//     feeBalance: 0, feeStatus: 'clear', isSectionA: false, latestFirst: [ 'P', 'A', 'A' ], hasBadgeList: true } ]
```

Operators used, by kind:
| Kind | Operators in the project |
|---|---|
| Query | `$elemMatch`, `$lt`, `$or`, `$nor`, `$gte`, `$exists`, `$size` (query form), `$expr` |
| Update | `$inc`, `$max`, `$currentDate`, `$rename`, `$setOnInsert`, `$set`, `$push` (+ `$each`, `$sort`, `$position`), `$addToSet`, `$pop`, `$pull`, `$[g]` + `arrayFilters` |
| Expression | `$concat`, `$toUpper`, `$substrCP`, `$toString`, `$size`, `$sum`, `$floor`, `$divide`, `$multiply`, `$arrayElemAt`, `$sortArray`, `$filter`, `$eq`, `$gt`, `$abs`, `$subtract`, `$cmp`, `$switch`, `$strcasecmp`, `$reverseArray`, `$isArray` |

Ideas to extend it yourself: add `$pullAll` to remove several badges at once, `$min` to keep the lowest rank, and `$toLower` to search names without caring about case.

---

### One line to remember
**Look at where the `$` sits: inside a field in a filter it is a query operator, at the top of an update it is an update operator, and inside a pipeline with `"$field"` arguments it is an expression that only calculates.**

### Practice questions
1. You want to give every student a 10% raise in their stored `stipend`. Which operator do you use, `$multiply` or `$mul`? Why?
<details><summary>Answer</summary>

`$mul`, inside `updateMany({}, { $mul: { stipend: 1.1 } })`. `$mul` is an **update** operator and changes the stored value. `$multiply` is an **aggregation expression**; it only calculates a value in a pipeline and does not change the document (unless you use it inside an update-with-pipeline, `[{ $set: { stipend: { $multiply: ["$stipend", 1.1] } } }]`).
</details>

2. Collection `orders` has documents `{ status: "paid" }`, `{ status: "cancelled" }` and `{ }` (no status). What does each filter return: (a) `{ status: { $ne: "cancelled" } }`, (b) `{ status: { $nin: ["cancelled", "refunded"] } }`, (c) `{ $nor: [ { status: "cancelled" } ] }`?
<details><summary>Answer</summary>

All three return **two** documents: the `"paid"` one **and** the one with no status. Negative operators (`$ne`, `$nin`, `$nor`, `$not`) also match documents where the field is **missing**. Add `status: { $exists: true }` to skip them.
</details>

3. A document has `exams: [ { subject: "maths", marks: 35 }, { subject: "art", marks: 30 } ]`. What is the difference between `{ $set: { "exams.$.passed": false } }` (with filter `{ "exams.marks": { $lt: 40 } }`), `{ $set: { "exams.$[].passed": false } }` and `{ $set: { "exams.$[e].passed": false } }` with `arrayFilters: [ { "e.marks": { $lt: 40 } } ]`?
<details><summary>Answer</summary>

- `$` updates only the **first** element that matched the query — here only maths.
- `$[]` updates **every** element, with no condition — both maths and art (it would also change passing exams).
- `$[e]` updates **every element that passes the array filter** — here both, because both are below 40; an exam with 75 would be left alone.
</details>

4. Why does `{ $concat: ["$first", " ", "$middle", " ", "$last"] }` give `null` for some people, and how do you fix it? And what does `$toUpper` return for a missing field?
<details><summary>Answer</summary>

`$concat` returns `null` if **any** argument is `null` or missing — people without a `middle` field get `null`. Fix it with `{ $ifNull: ["$middle", ""] }` (or a placeholder). `$toUpper` (and `$toLower`) return an **empty string `""`** for `null` or missing input, not `null`.
</details>
