# $add
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$add`** adds numbers together. It can also add a number to a **date**.

Key points:
- It **adds numeric values**.
- It can combine a **date with a number**. The number is read as **milliseconds**.
- It works with **integers, decimals and dates**.
- Types must be compatible: **number + number**, or **date + number** (only one date is allowed).
- It is useful for **calculated fields** and **data transformation**.

## Syntax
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

## Examples: two fields, embedded fields, a date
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

---
← [$nor (NOR operator)](17-nor.md) | [Section overview](README.md) · [Quick view](notes.md) | [$subtract](19-subtract.md) →
