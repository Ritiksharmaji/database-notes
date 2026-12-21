# $abs
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$abs`** returns the **absolute value** of a number: a negative number becomes positive; a positive number stays the same.

Key points:
- Used in **`$project`, `$addFields`, `$group`** and other stages.
- Takes a **number or a numeric field / expression**.
- Helps **standardise values** for comparisons and reports.
- Common in **money** and **time-difference** calculations (where only the size of the difference matters).
- Often wraps other expressions like `$add` and `$subtract`.

## Syntax
```javascript
// no-run
{ $abs: <number> }
```
- `<number>` can be a field, a constant or an expression.
- It returns a **non-negative** value (`null` stays `null` — my addition).

## Features
- **Absolute values** — never negative.
- **Chaining** — works with `$add`, `$subtract`, `$multiply`, `$divide`.
- **Data cleaning** — turns stray negative values into positive ones.
- **Pipeline use** — part of normal aggregation processing.

## Examples: wrap $add, embedded fields, a time difference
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

---
← [$divide](21-divide.md) | [Section overview](README.md) · [Quick view](notes.md) | [$floor](23-floor.md) →
