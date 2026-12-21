# $subtract
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$subtract`** subtracts the **second** value from the **first**. It works with numbers and with dates.

Key points:
- It takes **exactly two** expressions.
- The second is subtracted **from** the first (order matters).

| First | Second | Result |
|---|---|---|
| number | number | the difference (a number) |
| date | date | the difference in **milliseconds** |
| date | number | a **new date**, moved back by that many milliseconds |

## Syntax
```javascript
// no-run
{ $subtract: [ <expression1>, <expression2> ] }
```
- `<expression1>` — the starting value (number or date).
- `<expression2>` — the value to take away.
- The array must have **exactly two** items, and the types must fit the table above.

## Examples: numbers, two dates, date minus milliseconds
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

## Use cases
- **Age calculation** — today's date minus the birth date.
- **Time between events** — e.g. delivery time = delivered − ordered.
- **Date changes** — move a date back by some days.
- **Money** — the difference between two amounts (salaries, balances).

---
← [$add](18-add.md) | [Section overview](README.md) · [Quick view](notes.md) | [$multiply](20-multiply.md) →
