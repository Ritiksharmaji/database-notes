# update() Method (deprecated)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

Update operations **change** existing documents with **update operators** such as `$set` and `$inc`. The `_id` never changes.

- It could change **one** or **many** documents.
- `update()` is **deprecated**. Use **`updateOne()`** (one document) or **`updateMany()`** (all matches) instead. mongosh 2.x still runs it but prints a deprecation warning.
- With the old method you needed **`multi: true`** to update **all** matching documents; by default only the first match changed.

## Syntax (old form)
```javascript
// no-run   (deprecated method)
db.COLLECTION_NAME.update(
  SELECTION_CRITERIA,
  { $set: UPDATED_DATA },
  { upsert, multi, writeConcern, collation, arrayFilters, hint }
)
```

| Option | Meaning |
|---|---|
| `upsert` | `true` = if nothing matches, **insert** a new document |
| `multi` | `true` = update **all** matches; `false` (default) = only the first |
| `writeConcern` | the write concern level |
| `collation` | language rules for comparing strings (for example case-insensitive) |
| `arrayFilters` | conditions that pick **which array elements** to change |
| `hint` | force the query to use a given index |

Old → new mapping (my addition):

| Old call | Modern replacement |
|---|---|
| `update(filter, {$set:...})` | `updateOne(filter, {$set:...})` |
| `update(filter, {$set:...}, {multi: true})` | `updateMany(filter, {$set:...})` |
| `update(filter, {a: 1, b: 2})` (no operators = replace) | `replaceOne(filter, {a: 1, b: 2})` |

## Examples (with the modern methods)
Sample data: a `students` collection, each with a `grades` array.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 25, grades: [ { subject: "Maths", score: 70 }, { subject: "Science", score: 75 } ] },
  { _id: 2, name: "Ravi",  age: 30, grades: [ { subject: "Maths", score: 60 }, { subject: "Science", score: 65 } ] },
  { _id: 3, name: "Karan", age: 35, grades: [ { subject: "Maths", score: 80 }, { subject: "Science", score: 85 } ] }
]);

// Example 1: update one document
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 26 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Example 2: update operator $inc (add 1 to Ravi's age: 30 -> 31)
db.students.updateOne({ name: "Ravi" }, { $inc: { age: 1 } });
print(db.students.findOne({ name: "Ravi" }).age);
// result: 31

// Example 3: upsert when NO document matches -> a new document is inserted
printjson(db.students.updateOne({ name: "Neha" }, { $set: { age: 22 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }

// Example 4: upsert when a document DOES match -> normal update, no duplicate
//            (Asha is already 26, so nothing is modified)
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 26 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 0, upsertedCount: 0 }

// Example 5: update with an aggregation pipeline (compute from the old value: 26 -> 27)
db.students.updateOne({ name: "Asha" }, [ { $set: { age: { $add: ["$age", 1] } } } ]);
print(db.students.findOne({ name: "Asha" }).age);
// result: 27

// Example 6: arrayFilters - change only the Maths element
db.students.updateOne(
  { _id: 1 },
  { $set: { "grades.$[g].score": 85 } },
  { arrayFilters: [ { "g.subject": "Maths" } ] }
);
// Example 7: same pattern, a different element (Science)
db.students.updateOne(
  { _id: 1 },
  { $set: { "grades.$[g].score": 90 } },
  { arrayFilters: [ { "g.subject": "Science" } ] }
);
printjson(db.students.findOne({ _id: 1 }).grades);
// result: [ { subject: 'Maths', score: 85 }, { subject: 'Science', score: 90 } ]

print(db.students.countDocuments());
// result: 4      (3 original + Neha from the upsert)
```

How `$[g]` works: `g` is a **name you choose** (an identifier). `arrayFilters` says which elements `g` stands for. Only those elements are changed. (my addition)

One line to remember: **`update()` is gone from modern code — `updateOne()`, `updateMany()` and `replaceOne()` replace it.**

---
← [insertMany() Method](09-insertmany-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [updateOne() Method](11-updateone-method.md) →
