# $multiply
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$multiply`** multiplies **two or more** numbers and returns one result.

Key points:
- Used in stages like **`$project`, `$addFields` and `$group`**.
- Common for **totals, discounts, unit conversions and scores**.
- Accepts **fields, constants and computed expressions**.
- Returns **`null`** if an argument is `null` or missing.
- The calculation happens **inside the database**, not in your app.

## Syntax
```javascript
// no-run
{ $multiply: [ <expression1>, <expression2>, ... <expressionN> ] }
```
All arguments must be numbers. A non-number (like a string) gives an **error**; `null`/missing gives `null`.

## Examples: top-level field, embedded field, combined with $add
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

## Combining with other operators
`$multiply` can be **nested** inside (or contain) `$add`, `$subtract` and `$divide`. That way a multi-step formula fits in **one stage**. It works with field values and constants together.

## Benefits
1. Complex calculations run **in the pipeline**, so the app does not need to post-process.
2. Flexible: works on fields, constants and **embedded** values.
3. Good for **real-time transformations** like salary adjustments and order totals.

---
← [$subtract](19-subtract.md) | [Section overview](README.md) · [Quick view](notes.md) | [$divide](21-divide.md) →
