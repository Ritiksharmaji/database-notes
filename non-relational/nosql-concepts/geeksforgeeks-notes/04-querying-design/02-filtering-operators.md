# Filtering Operators
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

Filtering operators decide **which values** a field must have. The page groups five of them:

| Operator / style | What it matches |
|---|---|
| **Field match** | one field equals one value |
| **Multiple field match** | several fields must all match (an implicit AND) |
| **Match sub-fields** | a field inside an embedded document, using **dot notation** |
| **`$regex`** | a field whose text matches a regular expression |
| **"starts with" / "ends with"** | text that begins or ends with given letters (see the warning below) |

## Field match, multiple field match, sub-fields, $regex
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 22, city: "Pune",   address: { city: "Pune",   pin: "411001" } },
  { _id: 2, name: "Ravi",  age: 25, city: "Delhi",  address: { city: "Delhi",  pin: "110001" } },
  { _id: 3, name: "Neha",  age: 25, city: "Delhi",  address: { city: "Noida",  pin: "201301" } },
  { _id: 4, name: "Karan", age: 28, city: "Mumbai", address: { city: "Mumbai", pin: "400001" } }
]);

// 1. Field match: one field = one value
printjson(db.students.find({ name: "Neha" }, { name: 1 }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]

// 2. Multiple field match: all pairs must match (implicit AND)
printjson(db.students.find({ city: "Delhi", age: 25 }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// Same query written with an explicit $and
printjson(db.students.find({ $and: [ { city: "Delhi" }, { age: 25 } ] }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// 3. Sub-field match: dot notation reaches inside the embedded "address" document.
//    The path must be in quotes.
printjson(db.students.find({ "address.city": "Noida" }, { name: 1 }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]

// 4. $regex: names that begin with "K"
printjson(db.students.find({ name: { $regex: "^K" } }, { name: 1 }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]
```

Notes:
- Writing `{ city: "Delhi", age: 25 }` is the same as `$and` with the two conditions. You need the explicit `$and` only when the **same field** appears twice, or when you combine two `$or` groups. (my addition)
- A `$regex` that starts with `^` (anchored at the start) and is case-sensitive can use an index. A regex like `/vi$/` (ends with) must scan every value. (my addition)

## Warning: `$startsWith` and `$endsWith` are not MongoDB operators
The page lists `$startsWith` and `$endsWith` as query operators. MongoDB has **no such query operators**. I ran them on MongoDB 9.0 and got an error:

```javascript
// no-run
db.students.find({ name: { $startsWith: "As" } })
// MongoServerError: unknown operator: $startsWith
db.students.find({ name: { $endsWith: "vi" } })
// MongoServerError: unknown operator: $endsWith
```

The working way is `$regex` with `^` (starts with) or `$` (ends with):

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" },
  { _id: 3, name: "Neha" }, { _id: 4, name: "Karan" }
]);

// "starts with As"
printjson(db.students.find({ name: { $regex: "^As" } }).toArray());
// result: [ { _id: 1, name: 'Asha' } ]

// "ends with vi"
printjson(db.students.find({ name: { $regex: "vi$" } }).toArray());
// result: [ { _id: 2, name: 'Ravi' } ]

// case-insensitive "starts with ne" (option "i")
printjson(db.students.find({ name: { $regex: "^ne", $options: "i" } }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]
```

(`$startsWith`-like checks do exist as **string expressions inside aggregation**, for example `$indexOfCP` or `$regexMatch`, but not as `find()` operators.) (my addition)

## One line to remember
Plain `{ field: value }` pairs are an AND; dot notation reaches into sub-documents; for "starts with / ends with" use `$regex` with `^` / `$`.

---
← [Querying in NoSQL](01-querying-in-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Logical Operators](03-logical-operators.md) →
