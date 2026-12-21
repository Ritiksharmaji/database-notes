# find() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`find()` returns the documents that match a filter. It supports **filters**, **projection** and **options**, and it can use **indexes**.

Key features:
- **Query operators** — comparison (`$gt`...), logical (`$or`...), element (`$exists`...) and more.
- **Field selection (projection)** — include or exclude fields so less data travels over the network.
- **Index use** — the query planner may use an index (for example the default `_id` index) to answer faster.

## Syntax
```javascript
// no-run   (syntax template)
db.collection_name.find(selection_criteria, projection, options)
```

| Part | Meaning |
|---|---|
| `db.collection_name` | the collection in the **current** database (`db`) |
| `selection_criteria` | filter document; `{}` or nothing = **all** documents |
| `projection` | which fields to include (`1`) or exclude (`0`) |
| `options` | extra settings such as `sort`, `limit`, `skip` |

`find()` returns a **cursor**, not an array. Interactive mongosh prints the first 20 documents and lets you type `it` for more. In a script, use `.toArray()` or loop with `.forEach()`. (my addition)

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", age: 18, score: { math: 90, science: 85 } },
  { _id: 2, name: "Ravi", age: 20, score: { math: 70, science: 75 } },
  { _id: 3, name: "Neha", age: 18, score: { math: 88, science: 92 } }
]);

// Example 1: all documents
print(db.students.find().toArray().length);
// result: 3

// Example 2: equality condition
printjson(db.students.find({ age: 18 }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Example 3: match a whole nested document (exact, same field order)
printjson(db.students.find({ score: { math: 70, science: 75 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]

// Example 4: projection - hide the score field
printjson(db.students.find({}, { score: 0 }).toArray());
// result: [ { _id: 1, name: 'Asha', age: 18 }, { _id: 2, name: 'Ravi', age: 20 }, { _id: 3, name: 'Neha', age: 18 } ]

// Example 5: sort by age ascending (ties keep no guaranteed order, so add name)
printjson(db.students.find({}, { _id: 0, name: 1, age: 1 }).sort({ age: 1, name: 1 }).toArray());
// result: [ { name: 'Asha', age: 18 }, { name: 'Neha', age: 18 }, { name: 'Ravi', age: 20 } ]

// Example 6: limit to 2 documents
print(db.students.find().limit(2).toArray().length);
// result: 2

// options as the 3rd argument (same as chaining .sort().skip().limit()) (my addition)
printjson(db.students.find({}, { _id: 0, name: 1 }, { sort: { name: -1 }, skip: 1, limit: 1 }).toArray());
// result: [ { name: 'Neha' } ]

// looping over a cursor (my addition)
db.students.find({ age: { $gt: 18 } }).forEach(doc => print(doc.name + " is " + doc.age));
// result: Ravi is 20
```

One line to remember: **`find(filter, projection)` returns a cursor; chain `sort()`, `skip()`, `limit()` on it.**

---
← [deleteMany() Method](15-deletemany-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [findOne() Method](17-findone-method.md) →
