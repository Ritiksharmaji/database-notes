# dropIndex() Method
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

`db.collection.dropIndex()` **removes one index**. The default **`_id`** index can **never** be dropped.

Key points:
- Drops **one** index per call.
- Cannot drop the `_id` index.
- **Can** drop a **hidden** index.
- Since **4.4**, if the index is **still being built**, `dropIndex()` **aborts** the build.
- To drop **several** (or all non-`_id`) indexes, use **`dropIndexes()`**. `dropIndex("*")` is not the way since 4.2.

## Syntax
```javascript
// no-run
db.collection_name.dropIndex(<index>)
```

| Parameter | Meaning |
|---|---|
| `index` | either the index **name** (a string, e.g. `"name_1"`), or the index **key document** (e.g. `{ name: 1 }`) |

**Returns:** a document with `nIndexesWas` (how many indexes existed **before** the drop) and `ok: 1` on success.

## Setup and check
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" },
  { _id: 3, name: "Neha", language: "Go" }
]);

db.student.createIndex({ name: 1 });
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_', 'name_1' ]
```

## Example 1: drop by name
```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.student.createIndex({ name: 1 });

printjson(db.student.dropIndex("name_1"));
// result: { nIndexesWas: 2, ok: 1 }
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_' ]
```

## Example 2: drop by key document
The key document must match **exactly**, including the direction.

```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.student.createIndex({ name: -1 });

printjson(db.student.dropIndex({ name: -1 }));
// result: { nIndexesWas: 2, ok: 1 }
```

## Rules, with the real errors
```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha", email: "a@x.com" } ]);
db.student.createIndex({ name: 1 });
db.student.createIndex({ email: 1 }, { hidden: true });

// 1. the _id index cannot be dropped
try { db.student.dropIndex("_id_"); } catch (e) { print(e.message); }
// result: cannot drop _id index

// 2. "*" is not accepted by dropIndex
try { db.student.dropIndex("*"); } catch (e) { print(e.message); }
// result: [COMMON-10001] To drop indexes in the collection using '*', use db.collection.dropIndexes().

// 3. a hidden index can be dropped normally
printjson(db.student.dropIndex("email_1"));
// result: { nIndexesWas: 3, ok: 1 }

// 4. dropIndexes(): a list of names, or no argument = all except _id
printjson(db.student.dropIndexes());
// result: { nIndexesWas: 2, msg: 'non-_id indexes dropped for collection', ok: 1 }
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_' ]
```

| Want to drop | Use |
|---|---|
| one index | `dropIndex("name")` or `dropIndex({ key })` |
| a few indexes | `dropIndexes(["a_1", "b_1"])` |
| all indexes except `_id` | `dropIndexes()` |
| an index build that is still running | `dropIndex(...)` on it (4.4+) |

(my addition) Before dropping an index in production, **hide** it first (`hideIndex()`), watch performance for a while, and drop it only if nothing got slower. `unhideIndex()` brings it back instantly, while re-creating a dropped index can take a long time.

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `DROP INDEX student_name_idx;` | `db.student.dropIndex("student_name_idx")` |
| (primary key index cannot be dropped alone) | `_id_` cannot be dropped |

## One line to remember
`dropIndex()` removes one index by name or key; `dropIndexes()` removes many; `_id_` stays forever.

---
← [getIndexes() Method](04-getindexes-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of Indexes](06-types-of-indexes.md) →
