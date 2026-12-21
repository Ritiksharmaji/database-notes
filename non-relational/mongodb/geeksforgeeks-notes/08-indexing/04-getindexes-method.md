# getIndexes() Method
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

`db.collection.getIndexes()` returns **information about every index** on a collection. Use it to check keys and options, and to plan your indexing.

Key points:
- Returns an **array of documents**, one per index.
- Each document shows the **keys** and the **options** used to create the index.
- It takes **no parameters**.
- **Hidden** indexes are listed too, with `hidden: true` (since 4.4).

## Syntax
```javascript
// no-run
db.collection_name.getIndexes()
```

## What each document contains
| Field | Meaning |
|---|---|
| `v` | index **version** (2 for current MongoDB) |
| `key` | the indexed fields and direction, e.g. `{ name: 1, language: -1 }` |
| `name` | the index name |
| other fields | the options, if set: `unique`, `sparse`, `hidden`, `expireAfterSeconds`, `partialFilterExpression`, `collation`, `weights`, ... |

## Example 1: a new collection
Every collection has the default **`_id_`** index: ascending on `_id`.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" },
  { _id: 3, name: "Neha", language: "Go" }
]);

printjson(db.student.getIndexes());
// result: [ { v: 2, key: { _id: 1 }, name: '_id_' } ]
```

## Example 2: after createIndex()
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" }
]);

db.student.createIndex({ name: 1, language: -1 }, { name: "name_language_index" });
printjson(db.student.getIndexes());
// result:
// [ { v: 2, key: { _id: 1 }, name: '_id_' },
//   { v: 2, key: { name: 1, language: -1 }, name: 'name_language_index' } ]
```

## Example 3: a hidden index
A **hidden** index is still maintained and still listed, but the query planner **does not use it**. You can not even force it with `hint()` (my addition — tested below). Use it to test "what happens if I drop this index?" safely.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

db.student.createIndex({ email: 1 }, { hidden: true, name: "email_hidden_index" });
printjson(db.student.getIndexes());
// result:
// [ { v: 2, key: { _id: 1 }, name: '_id_' },
//   { v: 2, key: { email: 1 }, name: 'email_hidden_index', hidden: true } ]

try {
  db.student.find({ email: "asha@example.com" }).hint("email_hidden_index").toArray();
} catch (e) {
  print(e.message.includes("hint provided does not correspond to an existing index"));
}
// result: true
```

## (my addition) Related helpers
| Command | Shows |
|---|---|
| `db.c.getIndexKeys()` | only the `key` part of each index |
| `db.c.getIndexSpecs()` | same as `getIndexes()` |
| `db.c.aggregate([ { $indexStats: {} } ])` | how often each index has been **used** since the server started |
| `db.c.totalIndexSize()` | bytes used by all indexes of the collection |

```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.student.createIndex({ name: 1 });
db.student.find({ name: "Asha" }).toArray();

printjson(db.student.getIndexKeys());
// result: [ { _id: 1 }, { name: 1 } ]
printjson(db.student.aggregate([
  { $indexStats: {} },
  { $project: { _id: 0, name: 1, ops: "$accesses.ops" } },
  { $sort: { name: 1 } }
]).toArray());
// result: [ { name: '_id_', ops: Long('0') }, { name: 'name_1', ops: Long('1') } ]
```

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `\di` or `SELECT * FROM pg_indexes WHERE tablename = 'student';` | `db.student.getIndexes()` |
| `pg_stat_user_indexes.idx_scan` | `$indexStats` → `accesses.ops` |

## One line to remember
`getIndexes()` lists every index (always including `_id_`), with its keys, name and options.

---
← [createIndex() Method](03-createindex-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [dropIndex() Method](05-dropindex-method.md) →
