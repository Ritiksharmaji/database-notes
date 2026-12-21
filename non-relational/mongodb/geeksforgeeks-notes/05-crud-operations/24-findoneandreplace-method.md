# findOneAndReplace() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`findOneAndReplace()` **replaces** the **first** matching document (including all its embedded documents) and **returns** a document.

- Returns the **original** document by default; it can return the **new** one instead.
- Finds the target with a **filter**.
- **Full replacement** — the whole document changes, but **`_id` stays the same**.
- Nested content is replaced as part of the document.
- Can be used in **multi-document transactions**.
- **Options** control what is returned and more.

## Syntax
```javascript
// no-run   (syntax template)
db.collection.findOneAndReplace(filter, replacement, options)
```

| Option | Meaning |
|---|---|
| `projection` | fields to return (`1`/`true` include, `0`/`false` exclude) |
| `sort` | which document to replace if several match |
| `maxTimeMS` | time limit in milliseconds |
| `upsert` | insert the replacement if nothing matches |
| `returnDocument: "after"` | return the **new** document (default `"before"`) |
| `returnNewDocument: true` | older name for the same thing |
| `collation` | case / accent rules for string comparison |

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", age: 18 },
  { _id: 2, name: "Ravi", age: 18 },
  { _id: 3, name: "Neha", age: 25 },
  { _id: 4, name: "Karan", age: 25 }
]);

// Example 1: replace the first age-18 student; the ORIGINAL comes back (default)
printjson(db.students.findOneAndReplace({ age: 18 }, { name: "Meera", age: 17 }));
// result: { _id: 1, name: 'Asha', age: 18 }
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Meera', age: 17 }     <- same _id, new content

// Example 2: return the NEW document
printjson(db.students.findOneAndReplace({ age: 25 }, { name: "Priya", age: 45 }, { returnDocument: "after" }));
// result: { _id: 3, name: 'Priya', age: 45 }

// sort decides which match is replaced (my addition): oldest-_id-last
printjson(db.students.findOneAndReplace({ age: { $lt: 30 } }, { name: "Vikram", age: 20 },
                                        { sort: { _id: -1 }, returnNewDocument: true }));
// result: { _id: 4, name: 'Vikram', age: 20 }

// upsert + projection (my addition)
printjson(db.students.findOneAndReplace({ name: "Arjun" }, { name: "Arjun", age: 22 },
                                        { upsert: true, returnDocument: "after", projection: { _id: 0 } }));
// result: { name: 'Arjun', age: 22 }
```

## Important points
1. Only the **first** match is replaced.
2. Default return is the **original**; `returnDocument: "after"` gives the new one.
3. Options: `projection`, `sort`, `maxTimeMS`, `upsert`, `returnDocument`, `collation`.
4. Good for **atomic single-document** replacements, also inside transactions.

One line to remember: **`findOneAndReplace()` = `replaceOne()` that also hands you the document (before by default).**

---
← [findOneAndUpdate() Method](23-findoneandupdate-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [findOneAndDelete() Method](25-findoneanddelete-method.md) →
