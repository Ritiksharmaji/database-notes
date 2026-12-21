# $divide
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$divide`** divides one number by another.

Key points:
- Arguments are an array: **[dividend, divisor]** — the first is divided by the second.
- Works with **fields, constants and computed expressions**.
- Used in **`$project`, `$addFields`, `$group`**.
- Returns a **number** (usually a double).
- **Errors** if an argument is not a number, or if the **divisor is zero**.

## Syntax
```javascript
// no-run
{ $divide: [ <expression1>, <expression2> ] }   // expression1 / expression2
```

## Features
- **Accurate arithmetic** done by the database.
- **Flexible inputs** — fields, constants, expressions.
- **Pipeline support** — fits into any aggregation stage that takes expressions.
- **Server-side** — handles large data sets on the server.

## Examples: top-level field, embedded field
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

---
← [$multiply](20-multiply.md) | [Section overview](README.md) · [Quick view](notes.md) | [$abs](22-abs.md) →
