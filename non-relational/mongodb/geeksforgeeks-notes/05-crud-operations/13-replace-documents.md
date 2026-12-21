# Replace Documents (replaceOne)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`replaceOne()` replaces the **whole** first matching document with a new one.

- It swaps the **entire** document — fields you do not repeat are **lost**. Only `_id` is kept.
- `updateOne()` changes **only the fields you name**; `replaceOne()` changes **everything**.
- It supports **upsert** (insert when nothing matches).
- It returns a **result object**, not the document. If you need the document back, use **`findOneAndReplace()`**.

## Syntax
```javascript
// no-run   (syntax template)
db.collection.replaceOne(
  <filter>,
  <replacementDocument>,
  { upsert, writeConcern, collation, hint }
)
```

| Parameter | Meaning |
|---|---|
| `filter` | finds the **first** document to replace |
| `replacementDocument` | the new document; **no update operators** allowed (`$set`, `$inc`... are rejected) |
| `upsert` | optional, default `false` |
| `writeConcern` | optional acknowledgement level |
| `collation` | optional string comparison rules |
| `hint` | optional index to use |

## Return value
`acknowledged`, `matchedCount`, `modifiedCount`, and the upserted `_id` (shown as `insertedId` in mongosh) when an upsert inserted a document.

## Examples
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  age: 30, branch: "IT",  dept: "Dev",    joiningYear: 2020 },
  { _id: 2, name: "Meera", age: 26, branch: "ECE", dept: "QA",     joiningYear: 2021 },
  { _id: 3, name: "Ravi",  age: 28, branch: "ME",  dept: "Design", joiningYear: 2019 }
]);

// Example 1: empty filter -> replaces the FIRST document (here Asha!)
printjson(db.employees.replaceOne({}, { name: "Vikram", age: 27, branch: "EEE", dept: "HR", joiningYear: 2024 }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Example 2: replace the document that matches a filter
db.employees.replaceOne({ name: "Meera" }, { name: "Meera", age: 27, branch: "CSE", dept: "Designing" });

printjson(db.employees.find().toArray());
// result: [
//   { _id: 1, name: 'Vikram', age: 27, branch: 'EEE', dept: 'HR', joiningYear: 2024 },
//   { _id: 2, name: 'Meera', age: 27, branch: 'CSE', dept: 'Designing' },     <- joiningYear lost
//   { _id: 3, name: 'Ravi', age: 28, branch: 'ME', dept: 'Design', joiningYear: 2019 }
// ]

// upsert (my addition): nobody called Priya -> she is inserted
printjson(db.employees.replaceOne({ name: "Priya" }, { name: "Priya", age: 24, dept: "Dev" }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }
```

Warnings:
1. An **empty filter** `{}` replaces **some** document (the first in natural order). This can easily hit the **wrong** document.
2. Any field **missing** from the replacement **disappears** (Meera lost `joiningYear`).

Deliberate error: operators inside a replacement (run by hand):

```javascript
// no-run   (deliberate error)
db.employees.replaceOne({ _id: 2 }, { $set: { age: 30 } })
// MongoInvalidArgumentError: Replacement document must not contain atomic operators
```

And the opposite mistake — a plain document given to `updateOne()`:

```javascript
// no-run   (deliberate error)
db.employees.updateOne({ _id: 2 }, { age: 30 })
// MongoInvalidArgumentError: Update document requires atomic operators
```

One line to remember: **`replaceOne()` keeps only `_id` and swaps in the new document; no `$` operators allowed.**

---
← [updateMany() Method](12-updatemany-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [deleteOne() Method](14-deleteone-method.md) →
