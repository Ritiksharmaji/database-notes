# updateMany() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`updateMany()` changes **all documents that match** the filter, in one operation.

- Options: `upsert`, `writeConcern`, `collation`, `arrayFilters`, `hint`.
- Can be used inside **multi-document transactions**.
- Accepts an **aggregation pipeline** as the update, for complex changes.
- Each **single document** is updated **atomically** (but the whole set of documents is **not** one atomic unit — see the note below).

## Syntax
```javascript
// no-run   (syntax template)
db.collection.updateMany(
  <filter>,
  <update>,
  { upsert, writeConcern, collation, arrayFilters, hint }
)
```

| Parameter | Meaning |
|---|---|
| `filter` | selects the documents to change |
| `update` | the changes, with operators like `$set`, `$unset`, `$inc` (or a pipeline) |
| `upsert` | optional, default `false`; insert one new document if nothing matches |
| `writeConcern` | optional write concern document |
| `collation` | optional language rules for strings |
| `arrayFilters` | optional; which array elements to change |
| `hint` | optional; which index to use |

## Behaviour
| Point | Meaning |
|---|---|
| **Bulk update** | every match is updated by one call |
| **Efficient** | less network traffic than many separate updates |
| **Flexible options** | write concern, collation and more |
| **Atomic per document** | each document is either fully updated or not; if the server stops halfway, some documents may be updated and others not (my addition) |
| **Pipelines** | can compute new values from existing fields |
| **Index choice** | `hint` forces an index |

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 19 },
  { _id: 2, name: "Ravi",  age: 19 },
  { _id: 3, name: "Neha",  age: 21 },
  { _id: 4, name: "Karan", age: 18 }
]);

// Example 1: updateMany also works when only ONE document matches
printjson(db.students.updateMany({ name: "Karan" }, { $set: { age: 20 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Example 2: several documents match -> all get the new field
printjson(db.students.updateMany({ age: 19 }, { $set: { eligible: true } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// Example 3: upsert - nobody is 30, so one new document is created
printjson(db.students.updateMany({ age: 30 }, { $set: { eligible: false } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }

// Example 4: with a write concern (majority of nodes, wait max 5 s)
printjson(db.students.updateMany({ age: 19 }, { $set: { age: 22 } },
                                 { writeConcern: { w: "majority", wtimeout: 5000 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// Example 5: write concern + collation together
printjson(db.students.updateMany({ name: "neha" }, { $set: { age: 26 } },
  { writeConcern: { w: "majority", wtimeout: 5000 }, collation: { locale: "en", strength: 2 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

printjson(db.students.find({ name: { $exists: true } }).toArray());
// result: [
//   { _id: 1, name: 'Asha', age: 22, eligible: true },
//   { _id: 2, name: 'Ravi', age: 22, eligible: true },
//   { _id: 3, name: 'Neha', age: 26 },
//   { _id: 4, name: 'Karan', age: 20 }
// ]
```

`w: "majority"` means "a majority of the **data-bearing nodes**". On a single standalone server that majority is just the one server, so it works here too. (my addition)

`$unset` and `$inc` with updateMany (my addition):

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Priya",  dept: "IT", salary: 50000, temp: true },
  { _id: 2, name: "Arjun",  dept: "IT", salary: 55000, temp: true },
  { _id: 3, name: "Vikram", dept: "HR", salary: 45000 }
]);
// 10% raise for IT and remove the temp flag
db.staff.updateMany({ dept: "IT" }, { $mul: { salary: 1.1 }, $unset: { temp: "" } });
printjson(db.staff.find({}, { _id: 0, name: 1, salary: 1, temp: 1 }).toArray());
// result: [ { name: 'Priya', salary: 55000.00000000001 }, { name: 'Arjun', salary: 60500.00000000001 }, { name: 'Vikram', salary: 45000 } ]
```

The odd `.00000000001` comes from **floating point** maths. For money, store `Decimal128` or whole paise/cents. (my addition)

One line to remember: **`updateMany()` = one call that updates every match; each document is atomic, the batch is not.**

---
← [updateOne() Method](11-updateone-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Replace Documents (replaceOne)](13-replace-documents.md) →
