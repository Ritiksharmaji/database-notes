# deleteMany() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`deleteMany()` removes **all documents** that match the filter — the tool for **bulk deletes**.

- Deletes every match.
- Returns how many were deleted.
- Old versions did not allow it on **capped collections**; MongoDB 5.0+ does (my addition).
- Supports `writeConcern` and `collation` (and `hint`, my addition).

## Syntax
```javascript
// no-run   (syntax template)
db.collection.deleteMany(<filter>, { writeConcern, collation })
```

| Parameter | Meaning |
|---|---|
| `filter` | which documents; **`{}` deletes all documents** |
| `writeConcern` | write concern for this delete |
| `collation` | string comparison rules |

## Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` by default; `false` with `w: 0` |
| `deletedCount` | number of deleted documents (0 or more) |

## Examples
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",   language: "Java" },
  { _id: 2, name: "Ravi",   language: "C#" },
  { _id: 3, name: "Neha",   language: "C#" },
  { _id: 4, name: "Karan",  language: "Python" },
  { _id: 5, name: "Meera",  language: "Go" }
]);

// Example 1: delete by an exact value - two C# contributors
printjson(db.contributors.deleteMany({ language: "C#" }));
// result: { acknowledged: true, deletedCount: 2 }

// Example 3 (done before 2 so there is data left): query operator $gt on _id
printjson(db.contributors.deleteMany({ _id: { $gt: 3 } }));
// result: { acknowledged: true, deletedCount: 2 }

// Example 2: empty filter -> delete everything that is left
printjson(db.contributors.deleteMany({}));
// result: { acknowledged: true, deletedCount: 1 }
```

## deleteMany({}) vs drop()
| | `deleteMany({})` | `drop()` |
|---|---|---|
| documents | all removed | all removed |
| collection itself | **stays** (empty) | **removed** |
| indexes | **kept** | **removed** |
| options / validator | kept | removed |
| speed on huge collections | slow (deletes one by one) | fast (my addition) |

```javascript
db.logs.drop();
db.logs.insertMany([ { _id: 1, level: "info" }, { _id: 2, level: "error" } ]);
db.logs.createIndex({ level: 1 });

db.logs.deleteMany({});
print(db.getCollectionNames().includes("logs") + " " + db.logs.getIndexes().length);
// result: true 2       (collection and both indexes still there)

db.logs.drop();
print(db.getCollectionNames().includes("logs"));
// result: false
```

## Best practices
1. **Always give a filter** — `{}` wipes the whole collection.
2. **Index** the filter field so the delete finds documents faster.
3. Run **`find()` with the same filter** first to see what will be deleted (or `countDocuments(filter)`).
4. Use a **write concern** for critical deletes.
5. Use **collation** when you need, for example, case-insensitive matching.

One line to remember: **`deleteMany({})` empties a collection but keeps it and its indexes; `drop()` removes everything.**

---
← [deleteOne() Method](14-deleteone-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [find() Method](16-find-method.md) →
