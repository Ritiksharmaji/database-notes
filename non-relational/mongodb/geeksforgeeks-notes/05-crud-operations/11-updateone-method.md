# updateOne() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`updateOne()` changes the **first document that matches** the filter. Other documents are not touched, even if they also match.

## Syntax
```javascript
// no-run   (syntax template)
db.collection.updateOne(
  <filter>,
  <update>,
  { upsert, writeConcern, collation, arrayFilters, hint }
)
```

| Parameter | Meaning |
|---|---|
| `filter` | which document to change (first match) |
| `update` | the change: an **update document** with operators (`$set`, `$inc`...) **or** an **aggregation pipeline** (array of stages) |
| `upsert` | default `false`; `true` = insert a new document if nothing matches |
| `writeConcern` | overrides the default write concern |
| `collation` | language rules for string comparison |
| `arrayFilters` | which array elements to change |
| `hint` | which index to use (available since MongoDB 4.2.1) |

## Return value
| Field | Meaning |
|---|---|
| `matchedCount` | how many documents matched (0 or 1) |
| `modifiedCount` | how many were really changed (0 if the new value equals the old one) |
| `upsertedId` | `_id` of the inserted document after an upsert — **mongosh shows it as `insertedId`** (my addition) |
| `upsertedCount` | 1 if an upsert inserted a document (my addition) |
| `acknowledged` | `true` unless the write concern is `w: 0` |

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Arjun", age: 20 },
  { _id: 2, name: "Ravi",  age: 21 },
  { _id: 3, name: "Ravi",  age: 23 },
  { _id: 4, name: "Neha",  age: 19 }
]);

// Example 1: change a number
db.students.updateOne({ name: "Arjun" }, { $set: { age: 25 } });

// Example 2: change a string - only the FIRST "Ravi" (_id 2) changes
db.students.updateOne({ name: "Ravi" }, { $set: { name: "Ravindra" } });

// Example 3: add a new field (it did not exist before)
db.students.updateOne({ name: "Neha" }, { $set: { class: 3 } });

// Example 4: update operator expression ($set again, on age)
db.students.updateOne({ name: "Neha" }, { $set: { age: 25 } });

// Example 5: aggregation pipeline - add 1 to the stored age (25 -> 26)
db.students.updateOne({ name: "Neha" }, [ { $set: { age: { $add: ["$age", 1] } } } ]);

printjson(db.students.find().toArray());
// result: [
//   { _id: 1, name: 'Arjun', age: 25 },
//   { _id: 2, name: 'Ravindra', age: 21 },
//   { _id: 3, name: 'Ravi', age: 23 },
//   { _id: 4, name: 'Neha', age: 26, class: 3 }
// ]

// Example 6: upsert - "Priya" does not exist, so she is inserted
printjson(db.students.updateOne({ name: "Priya" }, { $set: { age: 28 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }
printjson(db.students.findOne({ name: "Priya" }, { _id: 0 }));
// result: { name: 'Priya', age: 28 }    <- the filter field + the $set field
```

**Field names are case-sensitive** (my addition): `{ name: "Neha" }` and `{ Name: "Neha" }` are different filters. A filter on a field that no document has simply matches nothing (`matchedCount: 0`).

## `hint` and `collation` with updateOne (my addition)
```javascript
db.students.drop();
db.students.insertMany([ { _id: 1, name: "Meera", age: 20 }, { _id: 2, name: "Vikram", age: 22 } ]);
db.students.createIndex({ name: 1 });

// use the name_1 index on purpose
printjson(db.students.updateOne({ name: "Meera" }, { $inc: { age: 1 } }, { hint: "name_1" }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// case-insensitive match: strength 2 ignores upper/lower case
printjson(db.students.updateOne({ name: "vikram" }, { $set: { age: 23 } },
                                { collation: { locale: "en", strength: 2 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
```

One line to remember: **`updateOne()` changes only the first match; `$set` can also add new fields; `upsert: true` inserts when nothing matches.**

---
← [update() Method (deprecated)](10-update-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [updateMany() Method](12-updatemany-method.md) →
