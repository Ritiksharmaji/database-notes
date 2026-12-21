# $strcasecmp
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$strcasecmp`** compares **two strings** while **ignoring upper/lower case**, and returns a number.

| Result | Meaning |
|---|---|
| `0` | the strings are equal (ignoring case) |
| `1` | the first string comes **after** the second (alphabetically greater) |
| `-1` | the first string comes **before** the second |

It is used in `$project`, `$addFields` and in `$expr` filters.

## Syntax
```javascript
// no-run
{ $strcasecmp: [ <expression1>, <expression2> ] }
```
Both expressions are turned into strings before comparing.

## Examples: top-level field, embedded field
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

## In aggregation pipelines
- It does a **case-insensitive, alphabetical** comparison inside pipeline stages.
- It returns `1`, `0` or `-1`.
- It suits **simple** comparisons where case does not matter.
- For **language-aware** rules (accents, other alphabets), use a **collation** instead. (my addition: `$strcasecmp` itself does not use collation, and it is only reliable for plain **ASCII** letters.)

## Common use cases
- **Input validation** — match names or emails no matter the case.
- **Case-insensitive sorting helpers** — compare names without caring about case.
- **Filtering** — find records by department etc., ignoring case.
- **Deduplication** — find entries that differ only in case ("asha@x.com" vs "Asha@X.com").
- **Flexible matching** — whenever case should not matter.

---
← [$concat](48-concat.md) | [Section overview](README.md) · [Quick view](notes.md) | [$toUpper](50-toupper.md) →
