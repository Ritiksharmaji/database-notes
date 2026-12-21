# Conditional Operators
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

Conditional (comparison and element) operators compare a field with a value, check if a field exists, look inside arrays, or compare dates.

| Operator | True when the field ... | SQL (my addition) |
|---|---|---|
| **`$gt`** | is **greater than** the value | `>` |
| **`$gte`** | is **greater than or equal** | `>=` |
| **`$lt`** | is **less than** | `<` |
| **`$lte`** | is **less than or equal** | `<=` |
| **`$ne`** | is **not equal** | `<>` / `!=` |
| **`$exists`** | is **present** (`true`) or **missing** (`false`) in the document | `IS NOT NULL` (close, not the same) |
| **`$elemMatch`** | is an **array** and **at least one element** meets all the given conditions | `EXISTS (subquery)` on a child table |
| **date comparison** | is a **date** before / after a given date | `WHERE joined > DATE '2026-01-01'` |

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 52000, status: "Active",   email: "asha@ex.com",
    skills: [ { name: "Python", level: 4 }, { name: "SQL", level: 3 } ], joined: ISODate("2026-01-10") },
  { _id: 2, name: "Ravi",  salary: 45000, status: "Inactive",
    skills: [ { name: "Java", level: 5 } ],                               joined: ISODate("2025-11-20") },
  { _id: 3, name: "Neha",  salary: 50000, status: "Active",   email: "neha@ex.com",
    skills: [ { name: "Python", level: 2 } ],                             joined: ISODate("2026-03-15") },
  { _id: 4, name: "Karan", salary: 78000, status: "Active",
    skills: [ { name: "Go", level: 4 }, { name: "SQL", level: 5 } ],     joined: ISODate("2025-08-01") }
]);
const p = { name: 1 };

printjson(db.employees.find({ salary: { $gt: 50000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

printjson(db.employees.find({ salary: { $gte: 50000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

printjson(db.employees.find({ salary: { $lt: 50000 } }, p).toArray());
// result: [ { _id: 2, name: 'Ravi' } ]

printjson(db.employees.find({ salary: { $lte: 50000 } }, p).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// a range: two operators on one field = AND (my addition)
printjson(db.employees.find({ salary: { $gte: 45000, $lte: 52000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

printjson(db.employees.find({ status: { $ne: "Inactive" } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

// $exists: only documents that HAVE an email field
printjson(db.employees.find({ email: { $exists: true } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' } ]

// $elemMatch: ONE array element must have name Python AND level >= 3
printjson(db.employees.find({ skills: { $elemMatch: { name: "Python", level: { $gte: 3 } } } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' } ]

// Without $elemMatch the two conditions may be met by DIFFERENT elements (my addition):
// Karan has SQL level 5, but no Python at all; Neha has Python but only level 2.
printjson(db.employees.find({ "skills.name": "Python", "skills.level": { $gte: 3 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' } ]
printjson(db.employees.find({ "skills.name": "SQL", "skills.level": { $gte: 5 } }, p).toArray());
// result: [ { _id: 4, name: 'Karan' } ]

// Dates: compare with an ISODate value
printjson(db.employees.find({ joined: { $gt: ISODate("2026-01-01") } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' } ]
```

## About `$date`
The page writes the date filter as `{ joined: { $gt: { $date: "2026-01-01" } } }`. `$date` is **not a query operator**. It is the **Extended JSON** way to write a date inside plain JSON text, where there is no `ISODate()` function. (my addition)

| Where you type the filter | How to write a date |
|---|---|
| mongosh / a driver | `ISODate("2026-01-01")` or `new Date("2026-01-01")` |
| plain JSON text: Compass filter bar, `mongoexport --query`, REST APIs | `{ "$date": "2026-01-01T00:00:00Z" }` |

In mongosh, `{ $date: ... }` is **not** turned into a date. MongoDB compares the field with an **object**, so the query silently returns nothing. I ran it on MongoDB 9.0:

```javascript
// no-run
db.employees.find({ joined: { $gt: { $date: "2026-01-01" } } })
// result: no documents (no error) - the value is treated as an object, not a date
```

## One line to remember
`$gt / $gte / $lt / $lte / $ne` compare values, `$exists` checks if a field is there, `$elemMatch` forces all conditions onto the **same** array element, and dates are compared with `ISODate(...)`.

---
← [Logical Operators](03-logical-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [NoSQL Database Design](05-nosql-database-design.md) →
