# Indexing
> Source topics: GeeksforGeeks MongoDB tutorial, section 8. Notes are in my own words.

An **index** is a small, **sorted** data structure that stores the values of one or more fields, each with a pointer to its document. With an index, MongoDB can **jump** to the matching documents instead of reading **every** document in the collection.

What this section covers:

| Topic | Main idea |
|---|---|
| How an index helps (explain) | `COLLSCAN` vs `IXSCAN`, `totalDocsExamined` |
| `createIndex()` | create an index, with options |
| `getIndexes()` | list the indexes of a collection |
| `dropIndex()` | remove one index (and `dropIndexes()`) |
| Index types | single field, compound, multikey, geospatial, text, hashed, wildcard |
| Single field indexes | one field, embedded fields, properties |
| Compound indexes | several fields, prefixes, sorting |
| Multikey indexes | indexes on arrays |
| Text indexes | full-text search, weights, wildcard text |
| Index rules and special indexes (my addition) | ESR rule, partial, unique, TTL, sparse, wildcard, hidden |

## ===== What an Index Is =====
Without an index, MongoDB must do a **collection scan** (`COLLSCAN`): read every document and test it. With an index, it does an **index scan** (`IXSCAN`): walk the sorted index to the right place, then **fetch** only the matching documents.

```
 Collection "students" (stored in no special order)
 +-------------------------------------------------------------+
 | {_id:1, name:"Ravi"}  {_id:2, name:"Asha"}  {_id:3, name:"Neha"} ...
 +-------------------------------------------------------------+
          ^                    ^                   ^
          |                    |                   |       pointers (record ids)
 Index on { name: 1 }  (a B-tree, kept sorted)
                  [ "Karan" ]
                 /           \
        [ "Asha" | "Divya" ]   [ "Neha" | "Ravi" ]
             |                       |
     find({name:"Neha"}) walks the tree: Karan -> right -> Neha -> fetch _id:3
```

Key facts:
- Indexes make **reads faster**: fewer documents to look at.
- MongoDB indexes are **B-tree** structures (tree-shaped and sorted).
- Every collection gets an index on **`_id`** automatically. It is **unique** and cannot be dropped.
- The index stores **field values in sorted order** plus a reference to each document. So it also helps **sorting**.
- The cost: **extra storage**, and **slower writes**, because every insert/update/delete must update each index too.

## ===== Seeing the Difference with explain() =====
`explain("executionStats")` shows **how** MongoDB ran a query. The fields we care about (they do not change between runs):

| Field | Meaning |
|---|---|
| `winningPlan.stage` (and its `inputStage`) | the plan: `COLLSCAN`, or `FETCH` ← `IXSCAN`, or `PROJECTION_COVERED` ← `IXSCAN`, plus `SORT` if an in-memory sort was needed |
| `nReturned` | how many documents the query returned |
| `totalKeysExamined` | how many **index entries** were read |
| `totalDocsExamined` | how many **documents** were read |

The ideal is `totalDocsExamined` close to `nReturned`. (Timing fields like `executionTimeMillis` change every run, so I don't print them.)

The helper `stages()` below walks from the top stage down through `inputStage`, so we can print the plan as a short list.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) {
  docs.push({ _id: i, customer: "cust" + (i % 500), city: ["Pune", "Delhi", "Goa", "Agra"][i % 4], amount: i % 1000 });
}
db.orders.insertMany(docs);

function stages(plan) {                  // e.g. [ 'FETCH', 'IXSCAN' ]
  const out = [];
  let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function show(label, exp) {
  const s = exp.executionStats;
  print(label, JSON.stringify(stages(exp.queryPlanner.winningPlan)),
        "nReturned=" + s.nReturned, "keys=" + s.totalKeysExamined, "docs=" + s.totalDocsExamined);
}

// 1. no index on "customer" -> COLLSCAN reads all 10000 documents
show("before:", db.orders.find({ customer: "cust42" }).explain("executionStats"));
// result: before: ["COLLSCAN"] nReturned=20 keys=0 docs=10000

// 2. create an index -> IXSCAN reads 20 index keys and 20 documents
db.orders.createIndex({ customer: 1 });
show("after: ", db.orders.find({ customer: "cust42" }).explain("executionStats"));
// result: after:  ["FETCH","IXSCAN"] nReturned=20 keys=20 docs=20
```

From 10 000 documents read down to 20. `FETCH` still reads each of the 20 matching documents. You get `docs=0` only with a **covered query** (next block).

### Covered query
If the query **filters** and **returns** only fields that are **in the index** (and hides `_id`), MongoDB answers from the index alone. The plan shows `PROJECTION_COVERED` and **no documents are read**.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) {
  docs.push({ _id: i, customer: "cust" + (i % 500), city: ["Pune", "Delhi", "Goa", "Agra"][i % 4], amount: i % 1000 });
}
db.orders.insertMany(docs);
db.orders.createIndex({ customer: 1 });

function stages(plan) {
  const out = [];
  let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
const exp = db.orders.find({ customer: "cust42" }, { _id: 0, customer: 1 }).explain("executionStats");
print(JSON.stringify(stages(exp.queryPlanner.winningPlan)),
      exp.executionStats.nReturned, exp.executionStats.totalKeysExamined, exp.executionStats.totalDocsExamined);
// result: ["PROJECTION_COVERED","IXSCAN"] 20 20 0
```

### SQL ↔ MongoDB (my addition)
| SQL (PostgreSQL) | MongoDB |
|---|---|
| `EXPLAIN ANALYZE SELECT ...` | `.explain("executionStats")` |
| `Seq Scan` | `COLLSCAN` |
| `Index Scan` | `FETCH` + `IXSCAN` |
| `Index Only Scan` | `PROJECTION_COVERED` + `IXSCAN` |
| `CREATE INDEX ON t (col)` | `db.t.createIndex({ col: 1 })` |

### One line to remember
`COLLSCAN` with `totalDocsExamined` = whole collection means "no useful index"; `IXSCAN` with `totalDocsExamined` ≈ `nReturned` means the index is doing its job.

## ===== createIndex() Method =====
`db.collection.createIndex()` creates an index on one or more fields, so that **queries and sorts** on those fields run faster.

Key points:
- Creates **one** index per call (`createIndexes([...])` creates several — my addition).
- Supports many **types**: normal (ascending/descending), `text`, `2dsphere`, `2d`, `hashed`, wildcard.
- Takes a **keys document** plus an optional **options document**.
- If an index with the **same keys and options** already exists, nothing new is created (no error). If the keys are the same but the **name or options differ**, you get an error.
- An index can be **hidden** / **unhidden** with `hideIndex()` / `unhideIndex()`.

### Syntax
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

### Common options (all optional, for all index types unless noted)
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

### Options for special index types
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

### Examples
All examples use a `student` collection.

#### Example 1: ascending index on one field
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

#### Example 2: descending index on one field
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

#### Example 3: compound index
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

#### Example 4: unique index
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

#### Example 5: wildcard index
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

#### Example 6: index with a collation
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

#### Example 7: commit quorum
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

### Same keys, different name → error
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

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX student_name_idx ON student (name);` | `db.student.createIndex({ name: 1 }, { name: "student_name_idx" })` |
| `CREATE UNIQUE INDEX ON student (name);` | `createIndex({ name: 1 }, { unique: true })` |
| `CREATE INDEX ON student (name, language DESC);` | `createIndex({ name: 1, language: -1 })` |
| `CREATE INDEX ... WHERE active` (partial) | `createIndex({...}, { partialFilterExpression: { active: true } })` |
| `CREATE INDEX ... (name COLLATE "en-x-icu")` | `createIndex({...}, { collation: { locale: "en" } })` |

### One line to remember
`createIndex({ field: 1 }, { options })` returns the index name; same keys + same options = no-op, same keys + different options = error.

## ===== getIndexes() Method =====
`db.collection.getIndexes()` returns **information about every index** on a collection. Use it to check keys and options, and to plan your indexing.

Key points:
- Returns an **array of documents**, one per index.
- Each document shows the **keys** and the **options** used to create the index.
- It takes **no parameters**.
- **Hidden** indexes are listed too, with `hidden: true` (since 4.4).

### Syntax
```javascript
// no-run
db.collection_name.getIndexes()
```

### What each document contains
| Field | Meaning |
|---|---|
| `v` | index **version** (2 for current MongoDB) |
| `key` | the indexed fields and direction, e.g. `{ name: 1, language: -1 }` |
| `name` | the index name |
| other fields | the options, if set: `unique`, `sparse`, `hidden`, `expireAfterSeconds`, `partialFilterExpression`, `collation`, `weights`, ... |

### Example 1: a new collection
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

### Example 2: after createIndex()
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

### Example 3: a hidden index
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

### (my addition) Related helpers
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

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `\di` or `SELECT * FROM pg_indexes WHERE tablename = 'student';` | `db.student.getIndexes()` |
| `pg_stat_user_indexes.idx_scan` | `$indexStats` → `accesses.ops` |

### One line to remember
`getIndexes()` lists every index (always including `_id_`), with its keys, name and options.

## ===== dropIndex() Method =====
`db.collection.dropIndex()` **removes one index**. The default **`_id`** index can **never** be dropped.

Key points:
- Drops **one** index per call.
- Cannot drop the `_id` index.
- **Can** drop a **hidden** index.
- Since **4.4**, if the index is **still being built**, `dropIndex()` **aborts** the build.
- To drop **several** (or all non-`_id`) indexes, use **`dropIndexes()`**. `dropIndex("*")` is not the way since 4.2.

### Syntax
```javascript
// no-run
db.collection_name.dropIndex(<index>)
```

| Parameter | Meaning |
|---|---|
| `index` | either the index **name** (a string, e.g. `"name_1"`), or the index **key document** (e.g. `{ name: 1 }`) |

**Returns:** a document with `nIndexesWas` (how many indexes existed **before** the drop) and `ok: 1` on success.

### Setup and check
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

### Example 1: drop by name
```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.student.createIndex({ name: 1 });

printjson(db.student.dropIndex("name_1"));
// result: { nIndexesWas: 2, ok: 1 }
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_' ]
```

### Example 2: drop by key document
The key document must match **exactly**, including the direction.

```javascript
db.student.drop();
db.student.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.student.createIndex({ name: -1 });

printjson(db.student.dropIndex({ name: -1 }));
// result: { nIndexesWas: 2, ok: 1 }
```

### Rules, with the real errors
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

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `DROP INDEX student_name_idx;` | `db.student.dropIndex("student_name_idx")` |
| (primary key index cannot be dropped alone) | `_id_` cannot be dropped |

### One line to remember
`dropIndex()` removes one index by name or key; `dropIndexes()` removes many; `_id_` stays forever.

## ===== Types of Indexes =====
Indexes speed up reads by keeping field values **organised**, so MongoDB avoids **full collection scans**. The price is extra **storage**.

- Fast lookup of documents → better query performance.
- A **tree-based** (B-tree) structure for efficient searching.
- A default index on **`_id`** in every collection.
- Stores **sorted values** with references to the documents.
- Trades **disk space** for **faster reads**.

You create every type with `createIndex()`:

```javascript
// no-run
db.collection.createIndex({ fieldName: 1 | -1 | "text" | "2dsphere" | "2d" | "hashed" }, options, commitQuorum)
```

You choose the type by the **kind of data** and the **queries** you run:

| Type | Key value | Use it for |
|---|---|---|
| **Single field** | `{ f: 1 }` | queries/sorts on one field |
| **Compound** | `{ a: 1, b: -1 }` | queries/sorts on several fields together |
| **Multikey** | `{ arrayField: 1 }` (automatic) | values **inside arrays** |
| **Geospatial** | `"2dsphere"`, `"2d"` | locations, "near me" queries |
| **Text** | `"text"` | word search in strings |
| **Hashed** | `"hashed"` | even data spread in **sharding**; equality only |
| **Wildcard** | `{ "$**": 1 }`, `{ "f.$**": 1 }` | unknown / changing field names |

### 1. Single field index
Indexes **one** field; MongoDB can read it in **either direction**.

```javascript
// no-run
db.collection.createIndex({ "<fieldName>": <1 or -1> })
```

Use case: find a student by `studentId`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 101, studentName: "Asha",  studentAge: 20 },
  { _id: 2, studentId: 102, studentName: "Ravi",  studentAge: 22 },
  { _id: 3, studentId: 103, studentName: "Neha",  studentAge: 20 },
  { _id: 4, studentId: 104, studentName: "Karan" }               // no age
]);

print(db.students.createIndex({ studentId: 1 }));
// result: studentId_1
printjson(db.students.find({ studentId: 103 }, { _id: 0, studentName: 1 }).toArray());
// result: [ { studentName: 'Neha' } ]
```

### 2. Compound index
Several fields in **one** index, for queries that use those fields **together**. A compound index may contain **one hashed field** (4.4+).

```javascript
// no-run
db.collection.createIndex({ <field1>: <type1>, <field2>: <type2>, ... })
```

Index on age, then name; then sort by age and name:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentName: "Ravi",  studentAge: 22 },
  { _id: 2, studentName: "Neha",  studentAge: 20 },
  { _id: 3, studentName: "Asha",  studentAge: 20 },
  { _id: 4, studentName: "Karan" }                 // no age
]);

print(db.students.createIndex({ studentAge: 1, studentName: 1 }));
// result: studentAge_1_studentName_1
printjson(db.students.find({}, { _id: 0 }).sort({ studentAge: 1, studentName: 1 }).toArray());
// result:
// [ { studentName: 'Karan' },
//   { studentName: 'Asha', studentAge: 20 },
//   { studentName: 'Neha', studentAge: 20 },
//   { studentName: 'Ravi', studentAge: 22 } ]
```

What the output shows:
- Sorted by **age ascending**. Karan has **no age**; a missing field sorts like `null`, which comes **before** numbers, so he is first.
- Asha and Neha have the **same age** (20), so they are ordered by **name**.
- This sort pattern matches the index exactly, so the index provides the order.

### 3. Multikey index
When the indexed field holds an **array**, MongoDB **automatically** makes a **multikey** index: **each element** gets its own index entry.

```javascript
// no-run
db.collection.createIndex({ <arrayField>: <1 or -1> })
```

Use case: find students by a **skill** inside a `skillsets` array.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentName: "Asha", skillsets: ["Java", "Android"] },
  { _id: 2, studentName: "Ravi", skillsets: ["Python", "Java"] },
  { _id: 3, studentName: "Neha", skillsets: ["Go"] }
]);

print(db.students.createIndex({ skillsets: 1 }));
// result: skillsets_1

// exact whole-array match (same elements, same order)
printjson(db.students.find({ skillsets: ["Java", "Android"] }, { _id: 0, studentName: 1 }).toArray());
// result: [ { studentName: 'Asha' } ]

// any element equal to "Java"
printjson(db.students.find({ skillsets: "Java" }, { _id: 0, studentName: 1 }).sort({ _id: 1 }).toArray());
// result: [ { studentName: 'Asha' }, { studentName: 'Ravi' } ]
```

### 4. Geospatial indexes
For **location** data (coordinates).

| Index | Data | Geometry |
|---|---|---|
| `2d` | legacy **coordinate pairs** `[x, y]` | a **flat** plane |
| `2dsphere` | coordinate pairs **and GeoJSON** (`Point`, `LineString`, `Polygon`) | a **sphere** (the Earth) |

```javascript
// no-run
db.collection.createIndex({ <locationField>: "2dsphere" })
```

Example: offices around Pune. GeoJSON coordinates are **[longitude, latitude]** (longitude first!).

```javascript
db.offices.drop();
db.offices.insertMany([
  { _id: 1, name: "Shivajinagar Office", location: { type: "Point", coordinates: [73.8478, 18.5308] } },
  { _id: 2, name: "Hinjewadi Office",    location: { type: "Point", coordinates: [73.7389, 18.5912] } },
  { _id: 3, name: "Kharadi Office",      location: { type: "Point", coordinates: [73.9400, 18.5515] } },
  { _id: 4, name: "Mumbai Office",       location: { type: "Point", coordinates: [72.8777, 19.0760] } }
]);

print(db.offices.createIndex({ location: "2dsphere" }));
// result: location_2dsphere

// offices between 1 km and 15 km from Pune railway station, nearest first
printjson(db.offices.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [73.8742, 18.5286] },
      $minDistance: 1000,      // metres
      $maxDistance: 15000
    }
  }
}, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Shivajinagar Office' }, { name: 'Kharadi Office' } ]
```

Hinjewadi is about 15.9 km away and Mumbai about 121 km, so both are outside the range (see the distances in the next block). `$near` returns results **sorted by distance**.

Other geospatial operators:

| Operator | Does |
|---|---|
| `$near` | documents near a point, nearest first |
| `$nearSphere` | like `$near`, distances on a sphere |
| `$geoWithin` | documents **inside** a shape (circle, polygon, box) |
| `$geoIntersects` | documents whose shape **intersects** a given shape |
| `$geoNear` | **aggregation stage**; must be the first stage; adds a distance field |

```javascript
db.offices.drop();
db.offices.insertMany([
  { _id: 1, name: "Shivajinagar Office", location: { type: "Point", coordinates: [73.8478, 18.5308] } },
  { _id: 2, name: "Hinjewadi Office",    location: { type: "Point", coordinates: [73.7389, 18.5912] } },
  { _id: 3, name: "Mumbai Office",       location: { type: "Point", coordinates: [72.8777, 19.0760] } }
]);
db.offices.createIndex({ location: "2dsphere" });

// (my addition) $geoNear stage: distance in km, rounded
printjson(db.offices.aggregate([
  { $geoNear: {
      near: { type: "Point", coordinates: [73.8742, 18.5286] },
      distanceField: "metres",
      spherical: true
  } },
  { $project: { _id: 0, name: 1, km: { $round: [ { $divide: ["$metres", 1000] }, 1 ] } } }
]).toArray());
// result:
// [ { name: 'Shivajinagar Office', km: 2.8 }, { name: 'Hinjewadi Office', km: 15.9 },
//   { name: 'Mumbai Office', km: 121.4 } ]
```

### 5. Text index
For **full-text search** on string fields (and arrays of strings).
- Only **one text index per collection**, but it may cover **several fields**.
- It can be part of a **compound** index.
- **Exact phrase**: put the phrase in **double quotes** inside `$search`.
- **Exclude a word**: put a **minus** sign in front.

```javascript
// no-run
db.collection.createIndex({ <field>: "text" })
```

```javascript
db.accessories.drop();
db.accessories.insertMany([
  { _id: 1, name: "Wireless Keyboard", description: "Input device with silent keys" },
  { _id: 2, name: "Gaming Mouse",      description: "Fast input with RGB light" },
  { _id: 3, name: "USB Hub",           description: "Four port hub for laptops" }
]);

print(db.accessories.createIndex({ name: "text", description: "text" }));
// result: name_text_description_text

// one word
printjson(db.accessories.find({ $text: { $search: "input" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// exact phrase (escaped quotes inside the string)
printjson(db.accessories.find({ $text: { $search: "\"silent keys\"" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]

// "input" but NOT "mouse"
printjson(db.accessories.find({ $text: { $search: "input -mouse" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

(See the Text Indexes topic for weights, scores and limits.)

### 6. Hashed index
Stores a **hash** of the field value instead of the value. Mostly used as a **hashed shard key**, so documents spread **evenly** across shards.
- Supports **equality** queries only, not ranges or sorting (my addition).
- **Compound hashed** indexes (one hashed field + normal fields) exist since **4.4**.

```javascript
// no-run
db.<collection>.createIndex({ _id: "hashed" })
```

```javascript
db.users.drop();
db.users.insertMany([ { _id: 1, email: "asha@example.com" }, { _id: 2, email: "ravi@example.com" } ]);

print(db.users.createIndex({ email: "hashed" }));
// result: email_hashed
print(db.users.createIndex({ email: "hashed", _id: 1 }, { name: "compound_hashed" }));  // 4.4+
// result: compound_hashed
printjson(db.users.find({ email: "ravi@example.com" }).toArray());   // equality: can use the hash
// result: [ { _id: 2, email: 'ravi@example.com' } ]
```

### 7. Wildcard index
Indexes fields whose names you **don't know in advance** (dynamic attributes).
- `_id` is **left out** by default unless you include it.
- You may create **several** wildcard indexes on one collection.

| Form | Indexes |
|---|---|
| `{ "field.$**": 1 }` | every path **under one field** |
| `{ "$**": 1 }` | **all** fields of the document |
| `{ "$**": 1 }` + `wildcardProjection` | only the fields you include (or all except those you exclude) |

```javascript
db.book.drop();
db.book.insertMany([
  { _id: 1, title: "SQL Basics",     authorTags: { inclusions: "RDBMS", level: "beginner" } },
  { _id: 2, title: "Mongo in Depth", authorTags: { usedin: "Multipurpose", level: "advanced" } },
  { _id: 3, title: "Data Patterns",  authorTags: { inclusions: "NoSQL" } }
]);

print(db.book.createIndex({ "authorTags.$**": 1 }));
// result: authorTags.$**_1
printjson(db.book.find({ "authorTags.inclusions": "RDBMS" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'SQL Basics' } ]
printjson(db.book.find({ "authorTags.usedin": "Multipurpose" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'Mongo in Depth' } ]
```

### Best practices
- **Don't create too many** indexes: each one speeds up some reads but slows down **every write**.
- **Check** with `explain()` that your queries really use the index you expect.
- **Index fields you sort on** often, to avoid in-memory sorts.
- Use **compound** indexes only for **common** multi-field queries (they take space).
- In **write-heavy** apps, keep the number of indexes small to keep writes fast.

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| B-tree index | single field / compound index |
| GIN index on an array column | multikey index |
| GiST / PostGIS spatial index | `2dsphere` index |
| GIN index on `to_tsvector(...)` | `text` index |
| `USING HASH` | `"hashed"` index |
| GIN on a `jsonb` column | wildcard index |

### One line to remember
Choose the index type by the data: plain values → single/compound, arrays → multikey (automatic), places → 2dsphere, words → text, sharding → hashed, unknown fields → wildcard.

## ===== Single Field Indexes =====
A **single field index** indexes **one** field of the documents.
- The values are stored in an **ordered** structure, so lookups are fast.
- Each such index covers **one field**.
- **Queries and sorts** on that field run faster.
- **Full collection scans** are avoided.

### Index properties
You can add options to change how the index behaves:

| Property | Meaning |
|---|---|
| **Unique** | every value must be **different** across the collection |
| **Sparse** | only documents that **contain** the field are indexed; the rest are skipped |
| **Partial** | only documents that match a **filter** are indexed |

(These get full examples in the "Special Indexes" topic — my addition.)

### Sample data `books`
| _id | title | author | publishedYear |
|---|---|---|---|
| 1 | Learning Mongo | Asha Rao | 2021 |
| 2 | Data at Scale | Ravi Kumar | 2019 |
| 3 | Query Craft | Neha Shah | 2023 |

### Example 1: ascending index on one field
```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: "Asha Rao",   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: "Ravi Kumar", publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: "Neha Shah",  publishedYear: 2023 }
]);

print(db.books.createIndex({ title: 1 }));
// result: title_1
```

### Example 2: descending index on one field
Good for "**newest first**" lists.

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: "Asha Rao",   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: "Ravi Kumar", publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: "Neha Shah",  publishedYear: 2023 }
]);

print(db.books.createIndex({ publishedYear: -1 }));
// result: publishedYear_-1
printjson(db.books.find({}, { _id: 0, title: 1, publishedYear: 1 }).sort({ publishedYear: -1 }).toArray());
// result:
// [ { title: 'Query Craft', publishedYear: 2023 },
//   { title: 'Learning Mongo', publishedYear: 2021 },
//   { title: 'Data at Scale', publishedYear: 2019 } ]
```

### Example 3: index on an embedded field
Now `author` is a sub-document. Use **dot notation** to index one field inside it.

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: { firstName: "Asha", lastName: "Rao" },   publishedYear: 2021 },
  { _id: 2, title: "Data at Scale",  author: { firstName: "Ravi", lastName: "Kumar" }, publishedYear: 2019 },
  { _id: 3, title: "Query Craft",    author: { firstName: "Neha", lastName: "Shah" },  publishedYear: 2023 }
]);

print(db.books.createIndex({ "author.firstName": 1 }));
// result: author.firstName_1
printjson(db.books.find({ "author.firstName": "Ravi" }, { _id: 0, title: 1 }).toArray());
// result: [ { title: 'Data at Scale' } ]
```

### Example 4: index on a whole embedded document
`{ author: 1 }` indexes the **entire** `author` object as one value. It helps only queries that match the **whole object**, with the fields in the **same order**. (The order detail is my addition.)

```javascript
db.books.drop();
db.books.insertMany([
  { _id: 1, title: "Learning Mongo", author: { firstName: "Asha", lastName: "Rao" } },
  { _id: 2, title: "Data at Scale",  author: { firstName: "Ravi", lastName: "Kumar" } }
]);

print(db.books.createIndex({ author: 1 }));
// result: author_1

// whole object, same field order -> matches
printjson(db.books.find({ author: { firstName: "Asha", lastName: "Rao" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
// same fields, different order -> NO match
printjson(db.books.find({ author: { lastName: "Rao", firstName: "Asha" } }, { _id: 1 }).toArray());
// result: []
```

So for searching by first name, Example 3 (`"author.firstName"`) is usually the better choice.

### Benefits
- **Faster queries**: quick lookups on the indexed field.
- **Less disk I/O**: no full collection scans.
- **Faster sorting** when you sort by the indexed field.
- **Efficient access**: MongoDB finds and fetches only matching documents.

### Things to consider
- **Maintenance cost**: every index uses storage and slows down writes.
- **Selectivity**: an index helps most when the field has **many different values** (like `email`). A field with only a few values (like `status: "active"/"inactive"`) gives **little** benefit, because each value still matches a large part of the collection.
- **Query patterns**: index the fields you really use in **filters, sorts and aggregations**.

Selectivity, measured (my addition):

```javascript
db.people.drop();
const docs = [];
for (let i = 1; i <= 10000; i++) docs.push({ _id: i, email: "user" + i + "@example.com", active: i % 2 === 0 });
db.people.insertMany(docs);
db.people.createIndex({ email: 1 });
db.people.createIndex({ active: 1 });

const a = db.people.find({ email: "user77@example.com" }).explain("executionStats").executionStats;
print("email :", a.nReturned, a.totalDocsExamined);
// result: email : 1 1
const b = db.people.find({ active: true }).explain("executionStats").executionStats;
print("active:", b.nReturned, b.totalDocsExamined);
// result: active: 5000 5000
```

The `email` index narrows 10 000 documents to 1. The `active` index still has to fetch half the collection, so it barely helps.

### One line to remember
A single field index speeds up filters and sorts on one field; it pays off most on fields with many distinct values.

## ===== Compound Indexes =====
A **compound index** holds **several fields** in **one** index structure.
1. It stores the **combined** values of the fields in **sorted** order (by the first field, then the second inside it, and so on).
2. It speeds up queries that **filter or sort** on several fields.
3. It can **cover** a query, if the query uses only indexed fields.
4. It avoids full scans — but **how well** it works depends on the **order of the fields** in the index.

### Syntax
```javascript
// no-run
db.collection.createIndex({ <field1>: <type1>, <field2>: <type2>, ... })
```
- `<field1>`, `<field2>`… are the indexed fields.
- `<type>` is the order: `1` ascending, `-1` descending.

How a compound index on `{ manufacturer: 1, price: -1 }` is laid out:

```
 manufacturer ->   amul             |  lays                    |  parle
 price (desc) ->   60   40   20     |  50   30   20   10       |  25   10
                   ^ sorted by manufacturer first, then price (high to low) inside each
```

### Sample data `products`
| _id | product | manufacturer | price | rating |
|---|---|---|---|---|
| 1 | chips | lays | 20 | 4 |
| 2 | chips | lays | 50 | 5 |
| 3 | biscuits | parle | 10 | 3 |
| 4 | biscuits | parle | 25 | 4 |
| 5 | butter | amul | 60 | 5 |
| 6 | chips | lays | 50 | 3 |

### Example 1: manufacturer + price
```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 2, product: "chips",    manufacturer: "lays",  price: 50, rating: 5 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 4, product: "biscuits", manufacturer: "parle", price: 25, rating: 4 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 },
  { _id: 6, product: "chips",    manufacturer: "lays",  price: 50, rating: 3 }
]);

print(db.products.createIndex({ manufacturer: 1, price: -1 }));
// result: manufacturer_1_price_-1
```

### Example 2: three fields
Entries are sorted by `product`, then `manufacturer` inside each product, then `price`.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 }
]);

print(db.products.createIndex({ product: 1, manufacturer: 1, price: 1 }));
// result: product_1_manufacturer_1_price_1
```

### Index prefixes (my addition, needed to understand the sort rules)
A **prefix** is the index's fields **from the start, without gaps**. For `{ a: 1, b: 1, c: 1 }` the prefixes are `{ a }`, `{ a, b }` and `{ a, b, c }`. A query on `b` alone or `c` alone **cannot** use the index efficiently, because the index is sorted by `a` first.

```javascript
db.t.drop();
const docs = [];
for (let i = 1; i <= 5000; i++) docs.push({ _id: i, a: i % 50, b: i % 7, c: i });
db.t.insertMany(docs);
db.t.createIndex({ a: 1, b: 1, c: 1 });

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function show(label, cursor) {
  const e = cursor.explain("executionStats");
  print(label, JSON.stringify(stages(e.queryPlanner.winningPlan)), "docs=" + e.executionStats.totalDocsExamined);
}
show("a      :", db.t.find({ a: 3 }));
// result: a      : ["FETCH","IXSCAN"] docs=100
show("a,b    :", db.t.find({ a: 3, b: 2 }));
// result: a,b    : ["FETCH","IXSCAN"] docs=14
show("b only :", db.t.find({ b: 2 }));
// result: b only : ["COLLSCAN"] docs=5000
```

### Sorting with compound indexes
- `sort()` can use an index, because the index is **already sorted**.
- The sort keys must match an index **prefix** — in the **same directions**, or **all directions reversed**.
- If no index fits, MongoDB does a **blocking in-memory sort** (a `SORT` stage): it must read all matching documents before returning the first one.
- When the sort fits a prefix, results come straight from the index with **no extra sort stage**.

For an index `{ a: 1, b: -1, c: 1 }`:

| Sort | Uses prefix | OK? |
|---|---|---|
| `sort({ a: 1 })` | `{ a: 1 }` | yes |
| `sort({ a: -1 })` | `{ a: 1 }` read backwards | yes |
| `sort({ a: 1, b: -1 })` | `{ a: 1, b: -1 }` | yes |
| `sort({ a: -1, b: 1 })` | `{ a: 1, b: -1 }` read backwards | yes |
| `sort({ a: 1, b: -1, c: 1 })` | the whole index | yes |
| `sort({ a: 1, b: 1 })` (my addition) | directions mix differently | **no** → in-memory `SORT` |
| `sort({ b: -1 })` (my addition) | not a prefix | **no** |

Proof with `explain` (my addition):

```javascript
db.t.drop();
const docs = [];
for (let i = 1; i <= 2000; i++) docs.push({ _id: i, a: i % 10, b: i % 13, c: i % 17 });
db.t.insertMany(docs);
db.t.createIndex({ a: 1, b: -1, c: 1 });

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function plan(sortSpec) {
  return JSON.stringify(stages(db.t.find({ a: { $gte: 0 } }).sort(sortSpec).explain().queryPlanner.winningPlan));
}
print(plan({ a: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: -1, b: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: 1, b: -1, c: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: 1, b: 1 }));
// result: ["FETCH","SORT","IXSCAN"]
```

The last plan has an extra `SORT` stage: the index was used to **find** the entries, but the **order** had to be computed in memory.

### Equality on the first field, sort on the rest
If the query has an **equality** on the leading field, you can **sort by the next fields** and still use the index. Index `{ manufacturer: 1, price: -1, rating: 1 }`, query "lays products, by price high→low, then rating":

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 2, product: "chips",    manufacturer: "lays",  price: 50, rating: 5 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 4, product: "biscuits", manufacturer: "parle", price: 25, rating: 4 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 },
  { _id: 6, product: "chips",    manufacturer: "lays",  price: 50, rating: 3 }
]);
db.products.createIndex({ manufacturer: 1, price: -1, rating: 1 });

const cur = db.products.find({ manufacturer: "lays" }, { _id: 1, price: 1, rating: 1 }).sort({ price: -1, rating: 1 });
printjson(cur.toArray());
// result:
// [ { _id: 6, price: 50, rating: 3 }, { _id: 2, price: 50, rating: 5 }, { _id: 1, price: 20, rating: 4 } ]

const w = db.products.find({ manufacturer: "lays" }).sort({ price: -1, rating: 1 }).explain().queryPlanner.winningPlan;
print(w.stage, w.inputStage.stage);     // no SORT stage
// result: FETCH IXSCAN
```

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX ON products (manufacturer, price DESC);` | `createIndex({ manufacturer: 1, price: -1 })` |
| "leftmost column" rule of multicolumn B-trees | index **prefix** rule |
| `Sort` node in `EXPLAIN` | `SORT` stage in `explain()` |

### One line to remember
A compound index helps only queries/sorts that use a **prefix** of it, in the same directions or all reversed — so field order matters.

## ===== Multikey Indexes =====
A **multikey index** is an index on a field that holds an **array**. MongoDB makes it **automatically** when it sees an array value.
- The array field and **each element** in it are indexed.
- Queries on **array elements** become fast.
- You can look up **one value** inside an array efficiently.

### How it is created
When you index a field that contains arrays, MongoDB creates **one index entry per array element**. This supports:
- **equality** and "contains" (membership) queries on elements,
- **sorting** by array values using the index.

```javascript
// no-run
db.Collection_name.createIndex({ field_name: 1 / -1 })   // the same syntax as any index
```

```
 { _id: 1, language: ["Java", "SQL"] }      index entries:  "Go"     -> _id 2
 { _id: 2, language: ["Go", "Java"] }                       "Java"   -> _id 1
                                                            "Java"   -> _id 2
                                                            "SQL"    -> _id 1
```

### Example 1: index a simple array
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "SQL"],  details: [ { age: 20, branch: "CSE" } ] },
  { _id: 2, name: "Ravi", language: ["Go", "Java"],   details: [ { age: 22, branch: "IT" }, { age: 23, branch: "ECE" } ] }
]);

print(db.student.createIndex({ language: 1 }));
// result: language_1

const e = db.student.find({ language: "Go" }).explain("executionStats");
print(e.queryPlanner.winningPlan.inputStage.stage, e.queryPlanner.winningPlan.inputStage.isMultiKey);
// result: IXSCAN true
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_', 'language_1' ]
```

`isMultiKey: true` in the plan confirms MongoDB turned it into a multikey index.

### Example 2: index fields inside an array of embedded documents
`details` is an **array of sub-documents**. Indexing `details.age` and `details.branch` makes a **compound multikey** index. Only **one** array is involved (`details`), so this is allowed.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "SQL"], details: [ { age: 20, branch: "CSE" } ] },
  { _id: 2, name: "Ravi", language: ["Go", "Java"],  details: [ { age: 22, branch: "IT" }, { age: 23, branch: "ECE" } ] }
]);

print(db.student.createIndex({ "details.age": 1, "details.branch": 1 }));
// result: details.age_1_details.branch_1
printjson(db.student.find({ "details.branch": "ECE" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]
```

### Limitations
| Limitation | Detail |
|---|---|
| **One array per compound multikey** | in a compound index, at most **one** indexed field may be an array **in the same document** ("parallel arrays" are not allowed) |
| **Not a shard key** | a multikey index cannot be the shard key index, and shard key values cannot be arrays |
| **No `$expr`** | multikey indexes cannot support queries written with `$expr` |
| **Inserts can be rejected** | if a document would make a compound index have two array fields, the insert/update **fails** |

The "parallel arrays" error, live:

```javascript
db.student.drop();
db.student.createIndex({ language: 1, hobbies: 1 });
db.student.insertOne({ _id: 1, language: ["Java", "Go"], hobbies: "chess" });   // OK: only one array
try {
  db.student.insertOne({ _id: 2, language: ["Java"], hobbies: ["chess", "music"] }); // two arrays
} catch (e) {
  print(e.message);
}
// result: cannot index parallel arrays [hobbies] [language]
```

### Important points
- Multikey indexes make **array queries** fast by indexing every element.
- They **cannot** be shard key indexes.
- **Hashed** indexes can **not** be multikey (an array value in a hashed field is rejected — my addition).
- `$expr` queries cannot use them.
- When you match an **entire array** (`{ language: ["Java", "SQL"] }`), MongoDB uses the index to find documents containing the **first element**, then checks the whole array on those documents.

### One line to remember
Index an array field and MongoDB makes a multikey index automatically — one entry per element — but never two array fields in one compound index.

## ===== Text Indexes =====
A **text index** makes **full-text search** on string content fast.
- Built for **word search** in text fields.
- Finds **words and phrases** inside strings.
- Faster search on **large** amounts of text.
- Good for **unstructured** or semi-structured text (posts, descriptions, reviews).

How it works (my addition): the text is split into **words**, common **stop words** ("the", "is", "a") are removed, and words are reduced to their **stem** ("learning" → "learn"), using the index language. So a search for "learn" also finds "learning".

### Create a text index
Mark one or more string fields as `"text"`. A text index can cover **several fields**, and can be **compound** with normal fields.

```javascript
// no-run
db.collectionName.createIndex({ field: "text" })
```

### Example: create and search
```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Learning MongoDB step by step", tags: ["database", "nosql"] },
  { _id: 2, title: "Why I like PostgreSQL",         tags: ["database", "sql"] },
  { _id: 3, title: "MongoDB indexes explained",     tags: ["mongodb", "performance"] }
]);

print(db.posts.createIndex({ title: "text" }));
// result: title_text

printjson(db.posts.find({ $text: { $search: "mongodb" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// several words = OR: documents with "mongodb" OR "postgresql"
printjson(db.posts.find({ $text: { $search: "mongodb postgresql" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 }, { _id: 3 } ]

// stemming: "learn" finds "Learning"
printjson(db.posts.find({ $text: { $search: "learn" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

What these show:
- A document matches if the search word appears in **any text-indexed field** (here only `title` is indexed, so `tags` are **not** searched).
- **Variations** of a word match thanks to stemming.
- Several words are combined with **OR**.
- Only documents matched **through the text index** are returned; `$text` needs a text index, otherwise you get an error (my addition).

### Relevance score (my addition)
Each match gets a **score**. Read it with `{ $meta: "textScore" }` and sort by it to get the **best matches first**.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "MongoDB tips" },
  { _id: 2, title: "MongoDB MongoDB everywhere" },
  { _id: 3, title: "Cooking tips" }
]);
db.posts.createIndex({ title: "text" });

printjson(db.posts.find(
  { $text: { $search: "mongodb" } },
  { _id: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } }).toArray().map(d => d._id));
// result: [ 2, 1 ]
```

Document 2 uses the word twice, so it scores higher.

### Drop a text index
Drop it like any index, by **name**. Find the name first with `getIndexes()`.

```javascript
// no-run
db.collection.dropIndex("<text index name>")
```

```javascript
db.posts.drop();
db.posts.insertMany([ { _id: 1, title: "Learning MongoDB" } ]);
db.posts.createIndex({ title: "text" });

// Step 1: find the name
printjson(db.posts.getIndexes().map(i => i.name));
// result: [ '_id_', 'title_text' ]
// Step 2: drop it
printjson(db.posts.dropIndex("title_text"));
// result: { nIndexesWas: 2, ok: 1 }
```

You **must** drop it by name: the key pattern stored for a text index is the internal `{ _fts: "text", _ftsx: 1 }`, not `{ title: "text" }`. (my addition)

### Field weights
**Weights** decide how much each field adds to the score. A match in a field with a **bigger weight** counts **more**.
- Weights change the **relevance score**.
- MongoDB multiplies the matches in a field by that field's weight.
- The default weight is **1**. Set weights in `createIndex()`.

Example: `title` weight 10, `tags` weight 5 → a match in the title counts **twice** as much as a match in the tags.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Intro to databases", tags: ["mongodb"] },     // word only in tags
  { _id: 2, title: "MongoDB for beginners", tags: ["basics"] }    // word in title
]);

db.posts.createIndex(
  { title: "text", tags: "text" },
  { weights: { title: 10, tags: 5 }, name: "TextIndex" }
);
printjson(db.posts.find(
  { $text: { $search: "mongodb" } },
  { _id: 1, score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } }).toArray().map(d => d._id));
// result: [ 2, 1 ]
printjson(db.posts.getIndexes().find(i => i.name === "TextIndex").weights);
// result: { tags: 5, title: 10 }
```

### Wildcard text index
`{ "$**": "text" }` puts **every string field** of every document into the text index.
- All string fields are indexed, including ones you add later.
- Good when the fields are **unknown** or change often.
- Useful for **ad-hoc** search over unstructured data.
- Can be part of a **compound** index.

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Hello",  body: "Notes about replication" },
  { _id: 2, title: "Shards", extra: { note: "replication and sharding" } },
  { _id: 3, title: "Misc",   body: "Nothing here" }
]);

print(db.posts.createIndex({ "$**": "text" }));
// result: $**_text
printjson(db.posts.find({ $text: { $search: "replication" } }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]
printjson(db.posts.getIndexes().map(i => i.name));
// result: [ '_id_', '$**_text' ]
```

The word was found in `body` and in the nested `extra.note` without naming either field.

### Limitations
| Limitation | Detail |
|---|---|
| **One text index per collection** | a second one is rejected (put all fields in one index instead) |
| **`hint()` cannot be used** | a `$text` query always uses the text index; combining with `hint()` is an error |
| **Sorting** | results are usually sorted by **`textScore`**, not by normal fields |
| **Compound restrictions** | a compound text index can **not** include multikey or geospatial keys |

The real errors on MongoDB 9.0:

```javascript
db.posts.drop();
db.posts.insertMany([ { _id: 1, title: "x", body: "y" } ]);
db.posts.createIndex({ title: "text" });

try { db.posts.createIndex({ body: "text" }); }          // a second text index
catch (e) { print(e.codeName); }
// result: IndexOptionsConflict

try { db.posts.find({ $text: { $search: "x" } }).hint({ _id: 1 }).toArray(); }
catch (e) { print(e.message); }
// result: text and hint not allowed in same query
```

### Important points
- Text indexes give **fast full-text search** on stored text.
- Create them with `createIndex()` and the value `"text"`.
- **Weights** control relevance.
- Can cover **several fields** and be combined with other keys.
- Remove them with `dropIndex()` and the **index name**.
- (my addition) For advanced search (fuzzy matching, autocomplete, facets), MongoDB **Atlas Search** / `$search` is the modern option; `$text` is the built-in, simpler one.

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX ON posts USING GIN (to_tsvector('english', title));` | `db.posts.createIndex({ title: "text" })` |
| `WHERE to_tsvector(title) @@ to_tsquery('mongodb')` | `find({ $text: { $search: "mongodb" } })` |
| `ts_rank(...)` | `{ $meta: "textScore" }` |
| `setweight(..., 'A')` | `weights: { title: 10 }` |

### One line to remember
One text index per collection, created with `"text"` (or `"$**": "text"`), searched with `$text`, ranked with `textScore`, dropped by name.

## ===== Index Rules and Special Indexes (my addition) =====
Everything in this topic is (my addition): the ESR rule for compound indexes, and the index options **partial**, **unique**, **TTL**, **sparse**, **wildcard** and **hidden** with full examples.

### The ESR rule (my addition)
When you design a **compound** index for a query, order the fields like this:
1. **E**quality fields first (`status: "paid"`),
2. then **S**ort fields (`sort({ date: -1 })`),
3. then **R**ange fields (`amount: { $gt: 100 }`).

Why: after the equality fields, the index entries are already in **sort order**, so no in-memory `SORT` is needed. If the range field came before the sort field, the matching entries would be ordered by the **range** field, and MongoDB would have to sort them again.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 5000; i++) {
  docs.push({ _id: i, status: ["paid", "pending", "failed"][i % 3], amount: i % 500, date: new Date(Date.UTC(2026, 0, 1) + i * 60000) });
}
db.orders.insertMany(docs);

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
const query = { status: "paid", amount: { $gt: 400 } };   // E = status, R = amount
const sortSpec = { date: -1 };                             // S = date

// Wrong order: E, R, S  -> needs an in-memory SORT
db.orders.createIndex({ status: 1, amount: 1, date: -1 }, { name: "ERS" });
let e = db.orders.find(query).sort(sortSpec).hint("ERS").explain("executionStats");
print("ERS:", JSON.stringify(stages(e.queryPlanner.winningPlan)), e.executionStats.nReturned);
// result: ERS: ["FETCH","SORT","IXSCAN"] 330

// Right order: E, S, R  -> no SORT stage
db.orders.createIndex({ status: 1, date: -1, amount: 1 }, { name: "ESR" });
e = db.orders.find(query).sort(sortSpec).hint("ESR").explain("executionStats");
print("ESR:", JSON.stringify(stages(e.queryPlanner.winningPlan)), e.executionStats.nReturned);
// result: ESR: ["FETCH","IXSCAN"] 330
```

(`hint()` forces each index so we can compare them; normally the planner picks one itself.) The ESR plan may read a few more index keys, but it avoids a blocking sort and can stream results — great with `limit()`.

### Unique index (my addition)
`unique: true` rejects a second document with the same value. On a **compound** index, the **combination** must be unique. Documents **missing** the field count as `null`, so only **one** such document is allowed — unless you combine `unique` with `sparse` or a `partialFilterExpression`.

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true });
db.users.insertOne({ _id: 1, email: "asha@example.com" });
try { db.users.insertOne({ _id: 2, email: "asha@example.com" }); } catch (e) { print(e.code); }
// result: 11000

// missing field counts as null: only one such document allowed
db.users.insertOne({ _id: 3 });
try { db.users.insertOne({ _id: 4 }); } catch (e) { print(e.message.includes("dup key: { email: null }")); }
// result: true

// compound unique: the pair must be unique
db.enrol.drop();
db.enrol.createIndex({ student: 1, course: 1 }, { unique: true });
db.enrol.insertMany([ { student: "Asha", course: "DBMS" }, { student: "Asha", course: "OS" } ]);  // OK
try { db.enrol.insertOne({ student: "Asha", course: "DBMS" }); } catch (e) { print(e.code); }
// result: 11000
```

### Sparse index (my addition)
`sparse: true` indexes **only documents that have the field** (even if its value is `null`). It is smaller, and with `unique` it allows **many** documents without the field.

```javascript
db.users.drop();
db.users.insertMany([ { _id: 1, phone: "98000" }, { _id: 2 }, { _id: 3 } ]);  // 2 and 3 have no phone

db.users.createIndex({ phone: 1 }, { unique: true, sparse: true });
db.users.insertOne({ _id: 4 });                     // fine: no phone -> not in the index
try { db.users.insertOne({ _id: 5, phone: "98000" }); } catch (e) { print(e.code); }
// result: 11000

// careful: a sparse index is NOT used when it would miss documents, e.g. a sort over everything
const w = db.users.find().sort({ phone: 1 }).explain().queryPlanner.winningPlan;
print(w.stage);
// result: SORT
```

### Partial index (my addition)
`partialFilterExpression` indexes only documents that match a filter. It is the **more flexible** form of sparse (MongoDB recommends partial over sparse). A query uses it only if its filter is **inside** the partial filter.

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 3000; i++) docs.push({ _id: i, status: i % 100 === 0 ? "failed" : "paid", customer: "c" + (i % 300) });
db.orders.insertMany(docs);

// only the few "failed" orders are indexed: a tiny index
db.orders.createIndex({ customer: 1 }, { partialFilterExpression: { status: "failed" } });

function topStages(c) {
  const out = []; let p = c.explain().queryPlanner.winningPlan;
  p = p.queryPlan || p;
  while (p) { out.push(p.stage); p = p.inputStage; }
  return JSON.stringify(out);
}
print(topStages(db.orders.find({ customer: "c0", status: "failed" })));   // filter is covered by the partial filter
// result: ["FETCH","IXSCAN"]
print(topStages(db.orders.find({ customer: "c0" })));                     // could match "paid" docs too
// result: ["COLLSCAN"]
printjson(db.orders.find({ customer: "c0", status: "failed" }, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 300 }, { _id: 600 }, { _id: 900 }, { _id: 1200 }, { _id: 1500 }, { _id: 1800 }, { _id: 2100 }, { _id: 2400 }, { _id: 2700 }, { _id: 3000 } ]
```

Unique + partial: "an email must be unique **among active users** only":

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true, partialFilterExpression: { active: true } });
db.users.insertMany([
  { _id: 1, email: "asha@example.com", active: false },
  { _id: 2, email: "asha@example.com", active: false },   // OK: inactive users are not indexed
  { _id: 3, email: "asha@example.com", active: true }     // OK: first active one
]);
try { db.users.insertOne({ _id: 4, email: "asha@example.com", active: true }); } catch (e) { print(e.code); }
// result: 11000
```

### TTL index (my addition)
A **TTL** (time to live) index deletes documents **automatically** after `expireAfterSeconds`, counted from a **date** field. A background task checks about **every 60 seconds**, so deletion is not instant. Rules: single field only, the field must hold a **Date** (or an array of dates), and it cannot be on `_id`.

```javascript
db.sessions.drop();
db.sessions.insertMany([
  { _id: "s1", user: "Asha", createdAt: ISODate("2026-03-15T10:00:00Z") },
  { _id: "s2", user: "Ravi", createdAt: ISODate("2026-03-15T10:05:00Z") }
]);

print(db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }));   // 1 hour
// result: createdAt_1
printjson(db.sessions.getIndexes().find(i => i.name === "createdAt_1"));
// result: { v: 2, key: { createdAt: 1 }, name: 'createdAt_1', expireAfterSeconds: 3600 }

// change the time later without rebuilding: collMod
printjson(db.runCommand({ collMod: "sessions", index: { name: "createdAt_1", expireAfterSeconds: 7200 } }).expireAfterSeconds_new);
// result: Long('7200')
```

Both sessions have old dates, so the TTL monitor will delete them on one of its next passes (within about a minute) — that is why I don't print the count afterwards. Another pattern: `expireAfterSeconds: 0` with an `expireAt` date field → each document expires **at its own** time.

### Wildcard index, more options (my addition)
`{ "$**": 1 }` with **`wildcardProjection`** chooses which paths go in. Wildcard indexes help **one field at a time** queries on unknown fields; they are not a replacement for a well-designed compound index.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Phone",  attrs: { ram: "8GB", color: "black" }, internal: { cost: 100 } },
  { _id: 2, name: "Laptop", attrs: { ram: "16GB", weight: "1.2kg" }, internal: { cost: 500 } }
]);

// all fields except the "internal" sub-document
print(db.products.createIndex({ "$**": 1 }, { wildcardProjection: { internal: 0 } }));
// result: $**_1

const w1 = db.products.find({ "attrs.weight": "1.2kg" }).explain().queryPlanner.winningPlan;
print(w1.stage, w1.inputStage.stage);        // indexed path
// result: FETCH IXSCAN
const w2 = db.products.find({ "internal.cost": 500 }).explain().queryPlanner.winningPlan;
print(w2.stage);                              // excluded path -> collection scan
// result: COLLSCAN
```

### Hidden index (my addition)
A **hidden** index is **maintained** on every write but **ignored** by the planner. Use it to test the effect of removing an index, **without** the cost of rebuilding it if you change your mind. (Hidden `unique` indexes still **enforce** uniqueness; TTL hidden indexes still **expire** documents.)

```javascript
db.orders.drop();
const docs = [];
for (let i = 1; i <= 2000; i++) docs.push({ _id: i, customer: "c" + (i % 100) });
db.orders.insertMany(docs);
db.orders.createIndex({ customer: 1 });

function firstStage() {
  const p = db.orders.find({ customer: "c7" }).explain().queryPlanner.winningPlan;
  return (p.inputStage || p).stage;
}
print(firstStage());
// result: IXSCAN
db.orders.hideIndex("customer_1");          // planner ignores it now
print(firstStage());
// result: COLLSCAN
print(db.orders.getIndexes().find(i => i.name === "customer_1").hidden);
// result: true
db.orders.unhideIndex("customer_1");        // instantly back, no rebuild
print(firstStage());
// result: IXSCAN
```

### Summary of index options (my addition)
| Option | One-line meaning | Typical use |
|---|---|---|
| `unique` | no duplicate values | emails, usernames, (student, course) pairs |
| `sparse` | skip documents without the field | optional unique fields (older style) |
| `partialFilterExpression` | index only matching documents | "only active", "only failed", unique among a subset |
| `expireAfterSeconds` | auto-delete after N seconds | sessions, OTP codes, logs |
| `wildcardProjection` | choose paths for a `$**` index | dynamic attributes |
| `hidden` | keep the index but don't use it | safe test before dropping |
| ESR order | Equality → Sort → Range | designing compound indexes |

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE UNIQUE INDEX ... WHERE active` | `unique` + `partialFilterExpression` |
| (no built-in TTL; use a cron job / `pg_cron` to `DELETE` old rows) | TTL index |
| (no hidden indexes; drop and recreate) | `hideIndex()` / `unhideIndex()` |

### One line to remember
Order compound keys Equality → Sort → Range, and use options (unique, partial, sparse, TTL, wildcard, hidden) to make an index do exactly the job you need.

## ===== Summary =====
| Task | Command |
|---|---|
| Create | `db.c.createIndex({ f: 1 }, { options })` |
| List | `db.c.getIndexes()` |
| Drop one / many | `db.c.dropIndex("name")` / `db.c.dropIndexes()` |
| Check a query | `.explain("executionStats")` → `COLLSCAN` vs `IXSCAN`, `totalDocsExamined` |
| Array field | multikey (automatic) |
| Word search | `"text"` index + `$text` |
| Location | `"2dsphere"` + `$near` / `$geoWithin` |
| Sharding spread | `"hashed"` |
| Unknown fields | `"$**"` wildcard |

### One line to remember
Indexes trade disk space and write speed for fast reads; create them for the queries you really run, check them with `explain()`, and remove the ones nobody uses.

### Practice questions
1. A query `find({ city: "Pune" }).sort({ joined: -1 })` shows `["FETCH","SORT","IXSCAN"]` with an index on `{ joined: -1, city: 1 }`. Which index would remove the `SORT` stage, and why?

<details><summary>Answer</summary>

`{ city: 1, joined: -1 }`. By the **ESR** rule the equality field (`city`) must come first. Inside one city, the index entries are then already ordered by `joined`, so no in-memory sort is needed. With `{ joined: -1, city: 1 }` MongoDB must either scan in `joined` order and filter by city, or find the city entries and sort them.
</details>

2. Why does `db.c.createIndex({ tags: 1, sizes: 1 })` succeed, but inserting `{ tags: ["a"], sizes: ["S", "M"] }` fail?

<details><summary>Answer</summary>

A compound multikey index may have **only one array field per document**. Creating the index is fine, but a document where **both** `tags` and `sizes` are arrays would create "parallel arrays", so MongoDB rejects it with `cannot index parallel arrays`.
</details>

3. You want usernames to be unique, but many old accounts have no username at all. A plain unique index fails. What are two fixes?

<details><summary>Answer</summary>

A plain unique index treats a missing field as `null`, so only one document without a username is allowed. Fixes: (1) `createIndex({ username: 1 }, { unique: true, sparse: true })`, or better (2) `createIndex({ username: 1 }, { unique: true, partialFilterExpression: { username: { $exists: true } } })`. Both leave documents without the field out of the index.
</details>

4. What do `totalKeysExamined: 20, totalDocsExamined: 0, nReturned: 20` tell you about a query?

<details><summary>Answer</summary>

The query was **covered**: MongoDB read 20 index entries and answered **from the index alone**, without reading any document. The plan shows `PROJECTION_COVERED` over `IXSCAN`. This happens when the filter and the returned fields are all in the index and `_id` is excluded from the projection.
</details>
