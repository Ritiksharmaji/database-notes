# $concat
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$concat`** joins **several strings** into **one** string.

Key points:
- Typically used in **`$project`** and **`$addFields`**.
- Accepts **string literals**, **field values** and **computed expressions**.
- Useful for **formatting** and **reports**; it runs on the server.

## Syntax
```javascript
// no-run
{ $concat: [ <expression1>, <expression2>, ... ] }
```
Each input is evaluated first, then they are joined into one string.

## Features
- **Inputs** — literals, field references, expressions that give strings.
- **null** — if **any** argument is `null`, the result is `null`.
- **Missing field** — if a referenced field is missing, the result is `null`.
- **Output** — one string.
- **Where** — mostly in `$project`.

## Use cases
- Join first, middle and last names into a **full name**.
- Add a **prefix or suffix** (e.g. "Dear " + name, title + " (draft)").
- Build **messages** for reports or notifications.

## Examples: static text + field, embedded fields, null case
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

## Summary
- Used in `$project` to create **computed fields**.
- Takes field references, literals and expressions.
- Returns `null` if any argument is `null` or missing.
- Combine with `$trim`, `$toUpper`, `$toLower`.
- Merges many fields into one string.
- Builds **labels, messages, formatted output** at query time.
- Supports data transformation for **reports and UI display**.

---
← [Filtered positional $[<identifier>] with arrayFilters (my addition)](47-filtered-positional-identifier-with-arrayfilters.md) | [Section overview](README.md) · [Quick view](notes.md) | [$strcasecmp](49-strcasecmp.md) →
