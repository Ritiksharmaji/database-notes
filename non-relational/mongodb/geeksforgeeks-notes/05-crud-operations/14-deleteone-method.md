# deleteOne() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`deleteOne()` removes **one** document — the **first** that matches the filter.

- Only the first match is removed, so a **precise filter** decides what is deleted.
- Useful for **selective clean-up** of old or wrong data.
- Works with **query operators** (`$lt`, `$in`...) for complex conditions.

## Syntax
```javascript
// no-run   (syntax template)
db.collection_name.deleteOne(selection_criteria, { writeConcern, collation, hint })
```

| Parameter | Meaning |
|---|---|
| `selection_criteria` | the filter |
| `writeConcern` | overrides the default write concern |
| `collation` | language rules for string comparison |
| `hint` | index to use (document like `{ name: 1 }` or index name string); the index **must exist** |

## Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` if the write was acknowledged (false with `w: 0`) |
| `deletedCount` | how many documents were deleted (0 or 1) |

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 20, branch: "CSE" },
  { _id: 2, name: "Ravi",  age: 22, branch: "ECE" },
  { _id: 3, name: "Neha",  age: 18, branch: "CSE" },
  { _id: 4, name: "Karan", age: 17, branch: "CSE" },
  { _id: 5, name: "Meera", age: 21, branch: "ME" },
  { _id: 6, name: "Vikram",age: 23, branch: "IT" }
]);

// Example 1: empty filter -> deletes the FIRST document (Asha)
printjson(db.students.deleteOne({}));
// result: { acknowledged: true, deletedCount: 1 }

// Example 2: a document that matches (age 22 -> Ravi)
printjson(db.students.deleteOne({ age: 22 }));
// result: { acknowledged: true, deletedCount: 1 }
printjson(db.students.deleteOne({ age: 99 }));          // nobody is 99
// result: { acknowledged: true, deletedCount: 0 }

// Example 3: several match (Neha, Karan are CSE) -> only the first goes
db.students.deleteOne({ branch: "CSE" });
print(db.students.countDocuments({ branch: "CSE" }));
// result: 1

// Example 4: query operator - age less than 19 (only Karan is left who matches)
printjson(db.students.deleteOne({ age: { $lt: 19 } }));
// result: { acknowledged: true, deletedCount: 1 }

// Example 5: collation - "meera" matches "Meera" (case-insensitive)
printjson(db.students.deleteOne({ name: "meera" }, { collation: { locale: "en", strength: 2 } }));
// result: { acknowledged: true, deletedCount: 1 }

// Example 6: hint - use a named index
db.students.createIndex({ name: 1 }, { name: "name_index" });
printjson(db.students.deleteOne({ name: "Vikram" }, { hint: "name_index" }));
// result: { acknowledged: true, deletedCount: 1 }

print(db.students.countDocuments());
// result: 0
```

`hint` does not make one delete magically faster; it **forces** the planner to use that index. It helps when the planner picks a worse plan on a large collection. (my addition)

## Common errors and fixes
1. **Capped collections** — older MongoDB versions refused deletes on a **capped** (fixed-size) collection ("cannot remove from a capped collection"); the fix was to check with `db.collection.stats()` and use a normal collection. **Since MongoDB 5.0 deletes on capped collections are allowed** — the block below runs on 9.0. (version detail is my addition)
2. **Deleting the wrong document** — a filter that is too broad removes something you did not want. **Fix:** run `findOne()` / `find()` with the **same filter** first.
3. **Slow on big collections** — without an index MongoDB **scans every document** to find the match. **Fix:** create an index on the filter field.
4. **Hint to a missing index** fails (my addition, run by hand):

```javascript
// no-run   (deliberate error: no index called n_1)
db.students.deleteOne({ name: "Asha" }, { hint: "n_1" })
// MongoServerError: error enumerating plans for query: ... planner returned error :: caused by :: hint provided does not correspond to an existing index
```

```javascript
db.ticker.drop();
db.createCollection("ticker", { capped: true, size: 4096 });
db.ticker.insertMany([ { _id: 1, msg: "start" }, { _id: 2, msg: "tick" } ]);
printjson(db.ticker.isCapped());
// result: true
printjson(db.ticker.deleteOne({ _id: 1 }));      // allowed in MongoDB 5.0+
// result: { acknowledged: true, deletedCount: 1 }
```

## Important points
1. **Use specific filters**; avoid `{}` unless you really want "delete the first document".
2. **Test with `findOne()` first**, using the same filter.
3. **Index** the fields you filter on often.
4. Use a **write concern** for important deletes.

One line to remember: **`deleteOne()` deletes only the first match — check the filter with `findOne()` before you delete.**

---
← [Replace Documents (replaceOne)](13-replace-documents.md) | [Section overview](README.md) · [Quick view](notes.md) | [deleteMany() Method](15-deletemany-method.md) →
