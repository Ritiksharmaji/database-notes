# createIndex() Method
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

`db.collection.createIndex()` creates an index on one or more fields, so that **queries and sorts** on those fields run faster.

Key points:
- Creates **one** index per call (`createIndexes([...])` creates several — my addition).
- Supports many **types**: normal (ascending/descending), `text`, `2dsphere`, `2d`, `hashed`, wildcard.
- Takes a **keys document** plus an optional **options document**.
- If an index with the **same keys and options** already exists, nothing new is created (no error). If the keys are the same but the **name or options differ**, you get an error.
- An index can be **hidden** / **unhidden** with `hideIndex()` / `unhideIndex()`.

## Syntax
```javascript
// no-run
db.collectionName.createIndex(
  { <field1>: 1, <field2>: -1, ... },      // keys: 1 = ascending, -1 = descending
  { <option>: <value>, ... },              // options (optional)
  <commitQuorum>                           // optional, replica sets only
)
```

| Part | Meaning |
|---|---|
| **keys** | the fields to index. `1` = ascending, `-1` = descending. For special types use a string: `"text"`, `"2dsphere"`, `"hashed"` |
| **options** | extra settings (table below) |
| **commitQuorum** | how many **replica set members** must finish building the index before it is ready. Can be given as an option or as the third argument |

## Common options (all optional, for all index types unless noted)
| Option | What it does |
|---|---|
| `background` | old option: build without blocking reads/writes. Since **4.2** all builds use an optimised process and this flag is **ignored** (my addition) |
| `unique` | no two documents may have the same value for the indexed field(s) |
| `name` | your own name for the index (default: `field_1`, `field_-1`, ...) |
| `partialFilterExpression` | index **only** documents that match a filter |
| `sparse` | index only documents that **have** the field |
| `expireAfterSeconds` | **TTL**: delete documents automatically after N seconds (on a date field) |
| `hidden` | the query planner **ignores** the index, but it is still kept up to date |
| `storageEngine` | settings for the storage engine (WiredTiger) |
| `collation` | language rules for string comparison (used in Example 6) |

## Options for special index types
| Index type | Option | Meaning |
|---|---|---|
| `text` | `weights` | importance of each field for the relevance score (default 1) |
| | `default_language` | language for **stop words** and **stemming** (default `"english"`) |
| | `language_override` | name of a field in the document that sets its own language (default `"language"`) |
| | `textIndexVersion` | text index version number |
| `2dsphere` | `2dsphereIndexVersion` | version number of the 2dsphere index |
| `2d` | `bits` | precision of the stored geohash (default 26) |
| | `min` / `max` | lowest / highest coordinate (defaults −180.0 / 180.0) |
| `geoHaystack` | `bucketSize` | grouping distance (> 0). **Removed in 5.0** — see below |
| wildcard | `wildcardProjection` | include or exclude certain field paths |

`geoHaystack` indexes no longer exist. On MongoDB 9.0:

```javascript
// no-run
// Deliberate error, run by hand on MongoDB 9.0:
db.places.createIndex({ pos: "geoHaystack", type: 1 }, { bucketSize: 1 });
// MongoServerError: ... GeoHaystack indexes cannot be created in version 5.0 and above
```
Use a **`2d`** or **`2dsphere`** index instead.

## Examples
All examples use a `student` collection.

### Example 1: ascending index on one field
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha",  language: "Java" },
  { _id: 2, name: "Ravi",  language: "Python" },
  { _id: 3, name: "Neha",  language: "Go" }
]);

print(db.student.createIndex({ name: 1 }));   // returns the index name
// result: name_1
```

### Example 2: descending index on one field
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" }
]);

print(db.student.createIndex({ language: -1 }));
// result: language_-1
```

For a **single field**, ascending or descending does not matter much: MongoDB can read the index **in both directions**. Direction matters for **compound** indexes. (my addition)

### Example 3: compound index
`name` ascending, then `language` descending. Helps queries that filter or sort on **both** fields (and on `name` alone).

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" }
]);

print(db.student.createIndex({ name: 1, language: -1 }));
// result: name_1_language_-1
```

### Example 4: unique index
After this, inserting or updating to a **duplicate** `name` fails.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" }
]);

print(db.student.createIndex({ name: 1 }, { unique: true }));
// result: name_1
try {
  db.student.insertOne({ _id: 3, name: "Asha", language: "Go" });
} catch (e) {
  print(e.message);
}
// result: E11000 duplicate key error collection: <db>.student index: name_1 dup key: { name: "Asha" }
```

### Example 5: wildcard index
A new document has a `branch` sub-document whose fields are not known in advance. `"branch.$**"` indexes **every field under `branch`**.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: "Java" },
  { _id: 2, name: "Ravi", language: "Python" }
]);
db.student.insertOne({ _id: 3, name: "Neha", branch: { dept: "CSE", year: 2, section: "B" } });

print(db.student.createIndex({ "branch.$**": 1 }));
// result: branch.$**_1
printjson(db.student.find({ "branch.dept": "CSE" }, { _id: 1 }).toArray());
// result: [ { _id: 3 } ]
```

### Example 6: index with a collation
A **collation** sets language rules for comparing strings. `locale: "en", strength: 2` = English, **case-insensitive**.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha" },
  { _id: 2, name: "asha" },
  { _id: 3, name: "Ravi" }
]);

print(db.student.createIndex({ name: 1 }, { collation: { locale: "en", strength: 2 } }));
// result: name_1

// the query must use the SAME collation to use this index (and to ignore case)
printjson(db.student.find({ name: "ASHA" }).collation({ locale: "en", strength: 2 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 2, name: 'asha' } ]
printjson(db.student.find({ name: "ASHA" }).toArray());   // no collation: exact match only
// result: []
```

### Example 7: commit quorum
On a **replica set**, `commitQuorum: "majority"` means the index is ready only when a **majority** of data-bearing members have built it. This block runs on the replica set.

```javascript
// replset
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha" },
  { _id: 2, name: "Ravi" }
]);

print(db.student.createIndex({ name: 1 }, { commitQuorum: "majority" }));
// result: name_1
```

On a **standalone** server (no replica set) it fails:

```javascript
// no-run
// Deliberate error, run by hand on the standalone server (27017), MongoDB 9.0:
db.student.createIndex({ name: 1 }, { commitQuorum: "majority" });
// MongoServerError: Standalones can't specify commitQuorum
```

## Same keys, different name → error
```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, email: "asha@example.com" } ]);

print(db.student.createIndex({ email: 1 }));        // first time: created
// result: email_1
print(db.student.createIndex({ email: 1 }));        // same again: nothing new, no error
// result: email_1
try {
  db.student.createIndex({ email: 1 }, { name: "by_email" });  // same keys, new name
} catch (e) {
  print(e.codeName);
}
// result: IndexOptionsConflict
```

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX student_name_idx ON student (name);` | `db.student.createIndex({ name: 1 }, { name: "student_name_idx" })` |
| `CREATE UNIQUE INDEX ON student (name);` | `createIndex({ name: 1 }, { unique: true })` |
| `CREATE INDEX ON student (name, language DESC);` | `createIndex({ name: 1, language: -1 })` |
| `CREATE INDEX ... WHERE active` (partial) | `createIndex({...}, { partialFilterExpression: { active: true } })` |
| `CREATE INDEX ... (name COLLATE "en-x-icu")` | `createIndex({...}, { collation: { locale: "en" } })` |

## One line to remember
`createIndex({ field: 1 }, { options })` returns the index name; same keys + same options = no-op, same keys + different options = error.

---
← [Seeing the Difference with explain()](02-seeing-the-difference-with-explain.md) | [Section overview](README.md) · [Quick view](notes.md) | [getIndexes() Method](04-getindexes-method.md) →
