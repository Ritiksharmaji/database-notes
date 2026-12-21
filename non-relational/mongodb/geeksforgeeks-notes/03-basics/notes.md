# MongoDB Basics
> Source topics: GeeksforGeeks MongoDB tutorial, section 3. Notes are in my own words.

This section covers the building blocks you use in every MongoDB program: **databases, collections and documents**, the **cursor** that `find()` gives back, the **data types**, the **ObjectId**, how to write a **query**, and the two formats behind it all: **JSON** and **BSON**.

| Topic | What you learn |
|---|---|
| Database, collection, document | the hierarchy, naming rules, 16 MB limit, `_id`, how they are created |
| Cursor | iterating results by hand, `next()`, `forEach()`, `toArray()`, cursor methods |
| Data types | all BSON types you can store, with `$type` checks |
| ObjectId | its 12 bytes, methods, querying by `_id`, ObjectId vs custom `_id` |
| MongoDB query | `find()`, `findOne()`, comparison and logical operators, `limit()` |
| JSON | what it is, structure, data flow, parsing in many languages |
| BSON | why it exists, byte layout, types, tools, BSON vs JSON |

**How to read the examples.** Every ```javascript block is a mongosh script: it drops its own collections, inserts its own data and prints results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed; I write documents on one line, while `printjson()` spreads them over several lines (same values). (my addition)

## ===== Database, Collection and Document =====
MongoDB has a **flexible structure** with three levels:
- a **database** holds data,
- a **collection** groups related records,
- a **document** is one record, written in a JSON-like form.

```
  MongoDB server (mongod)
  ├── admin        (built-in)
  ├── config       (built-in)
  ├── local        (built-in)
  └── college                         <- database
      ├── students                    <- collection
      │   ├── { _id: 1, name: "Asha", course: "BCA" }    <- document
      │   └── { _id: 2, name: "Ravi", city: "Delhi" }    <- document (other fields: OK)
      └── courses                     <- collection
          └── { _id: "BCA", years: 3 }
```

Key points:
- **One server** can hold **many databases**, and each one is **separate** (its own collections, files and permissions).
- Three databases exist by default: **`admin`** (users, admin commands), **`local`** (data that is never replicated, like the replication log), **`config`** (sharding and session metadata). They are for MongoDB's own use.
- A database is **created lazily**: `use <dbname>` only **switches** to it. It really appears when you **store the first document** in it.

### 1. View databases
```javascript
// no-run
// shell commands (interactive mongosh)
show dbs        // list databases that contain data
use college     // switch to "college" (it does not exist yet)
show dbs        // "college" is still NOT listed -- it has no data
```

On a brand-new server, `show dbs` lists only `admin`, `config` and `local`.

Proof that a database appears only after the first insert (my addition; it uses the current database):

```javascript
db.dropDatabase();

function exists() {
  return db.adminCommand({ listDatabases: 1, nameOnly: true, filter: { name: db.getName() } }).databases.length === 1;
}

print("before insert:", exists());
// result: before insert: false
db.students.insertOne({ _id: 1, name: "Asha" });
print("after insert:", exists());
// result: after insert: true
```

#### 1.1 Naming rules for databases
- Names are **case-sensitive**, but you cannot have two databases whose names differ only in case (`College` and `college`). (my addition)
- A name must **not be empty** and must be **shorter than 64 characters** (at most 63).
- Avoid special characters such as `/ \ . " $ * < > : | ?`, spaces and the **null** character.
  - On **Windows** these are forbidden: `/ \ . " $ * < > : | ?`
  - On **Unix/Linux/macOS** these are forbidden: `/ \ . " $`
- Example: `use libraryDB` switches to (or prepares) `libraryDB`.

Real errors from my server when breaking the rules (I ran them by hand):

```javascript
// no-run
// deliberate errors
db.getSiblingDB("my.db").x.insertOne({ a: 1 })
// MongoshInvalidInputError: [COMMON-10001] Invalid database name: my.db

db.getSiblingDB("a".repeat(71)).x.insertOne({ a: 1 })
// MongoServerError: db name must be at most 63 characters, found: 71
```

### 2. Collection
A **collection** is a group of documents. It is like a **table** in an RDBMS, and it lives inside one database.
- Collections are **schema-flexible**: documents in one collection do **not** need the same fields.
- One database can have **many collections**, each for a different kind of document (students, courses, fees...).

#### 2.1 Naming rules for collections
- Should start with a **letter** or an **underscore** (`_`).
- Must **not** contain **`$`** or the **null** character, and must not be empty.
- Must **not** start with **`system.`** — that prefix is reserved for MongoDB's own collections.
- The full name `database.collection` (the **namespace**) has a length limit. The source says **120 bytes**; since MongoDB 4.4 the limit is **255 bytes** for unsharded collections (my addition).
- Example: inserting into `db.books` creates the collection `books`.

Fact check (my addition): the server actually **accepts** a name starting with a digit (`db.getCollection("1abc")` works), but such names are awkward (`db.1abc` is a syntax error in the shell), so follow the "start with a letter or `_`" rule anyway.

```javascript
// no-run
// deliberate errors (real messages from my server)
db.getCollection("price$list").insertOne({ a: 1 })
// MongoshInvalidInputError: [COMMON-10001] Invalid collection name: price$list

db.getCollection("system.mine").insertOne({ a: 1 })
// MongoServerError: Invalid system namespace: <db>.system.mine
```

#### 2.2 Creating a collection
You usually do **not** create a collection by hand. The **first insert creates it**:

```javascript
// no-run
// syntax template
db.collection_name.insertOne({ field1: value1, field2: value2 })
```

- `insertOne()` stores **one** document.
- The `{ ... }` inside the brackets is the document.

```javascript
db.teachers.drop();

printjson(db.teachers.insertOne({ name: "Neha" }));
// result: { acknowledged: true, insertedId: ObjectId('...') }   <- a new ObjectId every run

printjson(db.teachers.insertOne({ _id: "T2", name: "Karan" }));
// result: { acknowledged: true, insertedId: 'T2' }              <- our own _id

printjson(db.getCollectionNames().includes("teachers"));
// result: true
```

- `acknowledged: true` means the server confirmed the write.
- Without an `_id`, MongoDB **generated an ObjectId**. You can also give your **own `_id`**.
- To create an **empty** collection, or one with options (validation, capped size), use `db.createCollection("name", {...})`. (my addition)

### 3. Document
A **document** is one record. MongoDB stores documents as **BSON** (Binary JSON), which has **more data types** than JSON (dates, ObjectId, 64-bit integers, decimals, binary...).
- A document is a set of **field: value** pairs (also called key-value pairs).
- A value can be any BSON type, including another document or an array.

```javascript
// no-run
// syntax template
{
  field1: value1,
  field2: value2,
  ...
  fieldN: valueN
}
```

Example structure: `{ title: "Learning MongoDB", author: "Asha Rao", year: 2026 }`.

#### 3.1 Naming rules for fields
- Field names are **strings**.
- **`_id`** is reserved for the **primary key**. Its value must be **unique** in the collection, it **cannot be changed** after insert, and it **cannot be an array**.
- Field names cannot contain the **null** character.
- Avoid **top-level** names that start with **`$`**. (MongoDB 5.0+ accepts them, but many operators and tools treat `$name` as special, so avoid it — my addition.)
- Avoid dots (`.`) in names: a dot is used for nested paths like `address.city`. (my addition)

```javascript
// no-run
// deliberate error (real message)
db.students.insertOne({ _id: [1, 2] })
// MongoServerError: The '_id' value cannot be of type array
```

#### 3.2 Document size and field order
- Maximum size of one BSON document: **16 MB**. The limit protects **RAM** and **network bandwidth** from one huge document.
- For bigger files (videos, large PDFs) use **GridFS**, which splits a file into chunks of 255 KB stored as separate documents.
- The source says **duplicate field names** are allowed. The BSON format can technically hold them, but drivers and mongosh **cannot create** them, and the server's behaviour with them is undefined — treat field names as **unique** (my addition).
- **Field order is kept** as you inserted it, **except** that the server always moves **`_id` to the first position**. Renaming a field with `$rename` moves it to the **end**.

```javascript
db.people.drop();

db.people.insertOne({ name: "Ravi", _id: 1, city: "Delhi" });   // _id given in the middle
printjson(db.people.findOne());
// result: { _id: 1, name: 'Ravi', city: 'Delhi' }                <- _id moved to the front

db.people.updateOne({ _id: 1 }, { $rename: { name: "fullName" } });
printjson(db.people.findOne());
// result: { _id: 1, city: 'Delhi', fullName: 'Ravi' }            <- renamed field is now last
```

The 16 MB limit in action (my addition; run by hand because it is a deliberate error):

```javascript
// no-run
db.files.insertOne({ _id: 1, data: "x".repeat(16 * 1024 * 1024 + 100) })
// MongoServerError: object to insert too large. size in bytes: 16777340, max size: 16777216
```

#### 3.3 The `_id` field
- **Every** document must have a **unique `_id`**. It works like a **primary key**.
- **Automatic:** if you leave it out, MongoDB adds an **ObjectId**.
- **Custom:** you can set your own value (number, string, date, embedded document — anything except an array).
- MongoDB creates a **unique index on `_id`** for every collection automatically, so lookups by `_id` are fast and duplicates are rejected.

#### 3.4 Example with an automatic ObjectId
```javascript
db.admissions.drop();

db.admissions.insertOne({ name: "Asha", branch: "CSE", course: "BTech", paid: "yes", amount: 85000 });
const doc = db.admissions.findOne({ name: "Asha" });
print(doc._id instanceof ObjectId, typeof doc.amount);
// result: true number
```
Strings for `name`, `branch`, `course`, `paid`; a number for `amount`; and a generated `_id`.

#### 3.5 Example with a custom `_id`
```javascript
db.admissions.drop();

db.admissions.insertOne({ _id: "ADM-2026-001", name: "Ravi", branch: "ECE", amount: 80000 });
printjson(db.admissions.findOne({ _id: "ADM-2026-001" }));
// result: { _id: 'ADM-2026-001', name: 'Ravi', branch: 'ECE', amount: 80000 }

try {
  db.admissions.insertOne({ _id: "ADM-2026-001", name: "Neha" });
} catch (e) {
  print(e.code);
}
// result: 11000            <- duplicate key error: _id must be unique
```

**Tip:** write the whole document **inside** the brackets of `insertOne( ... )`. If you close the bracket too early, you get a syntax error.

### 4. Database vs collection vs document
| Level | What it is | RDBMS word (my addition) |
|---|---|---|
| **Database** | container of collections; keeps them **logically separate** from other databases | database / schema |
| **Collection** | group of documents | table |
| **Document** | one record, stored as a **BSON object** | row |
| **Field** (my addition) | one key: value inside a document | column |

```
 Database  ⊃  Collection  ⊃  Document  ⊃  Field: value
 college      students       {_id:1,...}   name: "Asha"
```

### 5. Creating a database, a collection and a document, step by step
1. `use libraryDB` — switch to (prepare) the database. (Shell only, so not in the runnable block.)
2. `db.books.insertOne({...})` — creates the `books` collection **and** stores the first document.
3. `db.books.find()` — shows what was stored.

```javascript
db.books.drop();

db.books.insertOne({ _id: 1, title: "Learning MongoDB", author: "Asha Rao", year: 2026 });
printjson(db.books.find().toArray());
// result: [ { _id: 1, title: 'Learning MongoDB', author: 'Asha Rao', year: 2026 } ]

printjson(db.books.getIndexes().map(i => i.name));
// result: [ '_id_' ]          <- the automatic unique index on _id
```

One line to remember: **database ⊃ collection ⊃ document; both appear on the first insert; every document has a unique, non-array `_id` and is at most 16 MB.**

## ===== MongoDB Cursor =====
A **cursor** is an object that **points to the result set** of a query. `find()` does **not** return all documents at once; it returns a cursor, and you walk through the results with it.
- A cursor is **created automatically** when you run `find()` (and `aggregate()`).
- You can let mongosh **iterate it automatically**, or iterate it **by hand**.
- It fetches results in **batches**, so it does **not load everything into memory** — good for large data.
- It has many **methods** to read, shape and tune the results.
- An idle cursor on the server is **closed after 10 minutes** of inactivity (default), so do not keep one open and unused.

```
  db.students.find()  -->  CURSOR  --batch 1-->  doc, doc, doc ...
                             |      --batch 2-->  doc, doc ...     (fetched when needed)
                             v
                hasNext()? next() / forEach() / toArray()
```

### Setup for the examples
A `students` collection with three students:

```javascript
db.students.drop();

db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha",  course: "BCA" },
  { _id: 2, studentId: 2, name: "Ravi",  course: "BSc" },
  { _id: 3, studentId: 3, name: "Neha",  course: "BCA" }
]);

// In the interactive shell you would just type: db.students.find().pretty()
printjson(db.students.find().toArray());
// result: [ { _id: 1, studentId: 1, name: 'Asha', course: 'BCA' },
//           { _id: 2, studentId: 2, name: 'Ravi', course: 'BSc' },
//           { _id: 3, studentId: 3, name: 'Neha', course: 'BCA' } ]
```

### Iterating a cursor by hand
In the **interactive** shell, a cursor that is not saved in a variable is printed automatically, **20 documents at a time** (type `it` for the next 20). In scripts, or when you want control, iterate it yourself.

#### 1. Save the cursor in a variable
```javascript
// no-run
// interactive shell
var mycursor = db.students.find({ studentId: 3 })
mycursor          // typing the variable name prints the results (up to 20)
```

In a script, print it explicitly:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var mycursor = db.students.find({ studentId: 3 });
printjson(mycursor.toArray());
// result: [ { _id: 3, studentId: 3, name: 'Neha' } ]
```

#### 2. `hasNext()` and `next()` in a loop
`hasNext()` says whether another document is waiting; `next()` returns it and moves forward.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var mycursor = db.students.find({ studentId: { $gt: 1 } });
while (mycursor.hasNext()) {
  printjson(mycursor.next());        // print(tojson(...)) does the same thing
}
// result: { _id: 2, studentId: 2, name: 'Ravi' }
//         { _id: 3, studentId: 3, name: 'Neha' }
```
- The filter `studentId > 1` already removed Asha, so the loop starts at Ravi.
- `printjson(x)` and `print(tojson(x))` both print a document.

#### 3. `forEach()`
Runs a function **for every document**, without writing the loop yourself.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

db.students.find({ studentId: 3 }).forEach(printjson);
// result: { _id: 3, studentId: 3, name: 'Neha' }

db.students.find().forEach(s => print(s.studentId + ": " + s.name));
// result: 1: Asha
//         2: Ravi
//         3: Neha
```

#### 4. `toArray()`, and 5. reading by index
`toArray()` loads **all** remaining results into a normal JavaScript array. Then you can use `[0]`, `[1]`, `.length`... Use it only when the result is small.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var docs = db.students.find().toArray();
var first = docs[0];
printjson(first);
// result: { _id: 1, studentId: 1, name: 'Asha' }
print(docs.length, docs[2].name);
// result: 3 Neha
```

### Commonly used cursor methods
#### 1. Counting: `count()` is deprecated — use `countDocuments()`
The source's heading says `count()` but its example calls `find().countDocuments()`. In current mongosh, **`countDocuments()` is a collection method, not a cursor method**, so that example fails:

```javascript
// no-run
// deliberate error (real message)
db.students.find().countDocuments()
// TypeError: db.students.find().countDocuments is not a function

// deprecated forms (still work in mongosh 2.x but print a deprecation warning)
db.students.find().count()
db.students.count()
```

Modern replacements:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", course: "BCA" }, { _id: 2, name: "Ravi", course: "BSc" }, { _id: 3, name: "Neha", course: "BCA" }
]);

print(db.students.countDocuments());                    // exact count, all documents
// result: 3
print(db.students.countDocuments({ course: "BCA" }));   // exact count with a filter
// result: 2
print(db.students.estimatedDocumentCount());            // fast count from metadata, no filter
// result: 3
print(db.students.find({ course: "BCA" }).itcount());   // cursor method: iterate and count
// result: 2
```

#### 2. `limit()`
Return at most N documents.

```javascript
// no-run
// syntax template
db.collection_name.find().limit(<number>)
```

#### 3. `sort()`
`1` = ascending, `-1` = descending.

```javascript
// no-run
// syntax template
db.collection_name.find().sort({ field: 1 or -1 })
```

#### 4. `toArray()` and 5. `next()`
`find().toArray()` gives an array of all results. `find().next()` gives the **first** document of the cursor.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

// limit: first two documents
printjson(db.students.find().limit(2).toArray());
// result: [ { _id: 1, studentId: 1, name: 'Asha' }, { _id: 2, studentId: 2, name: 'Ravi' } ]

// sort: by studentId, highest first
printjson(db.students.find({}, { _id: 0, name: 1 }).sort({ studentId: -1 }).toArray());
// result: [ { name: 'Neha' }, { name: 'Ravi' }, { name: 'Asha' } ]

// next: first document of the cursor
printjson(db.students.find().next());
// result: { _id: 1, studentId: 1, name: 'Asha' }
```

Note (my addition): without `sort()`, MongoDB does **not promise any order**. "First document" with `next()` or `limit()` is only stable if you sort.

### Other cursor methods
| Method | What it does |
|---|---|
| `addOption(flag)` | adds a low-level **wire-protocol flag** to change how the query behaves (legacy; prefer the named methods) |
| `allowDiskUse()` | lets a big **sort** spill to **temporary files on disk** when it needs more than the **100 MB** memory limit (needs a `sort()`) |
| `allowPartialResults()` | on a sharded cluster, return what the **available shards** have instead of an error when some are down |
| `batchSize(n)` | how many documents are sent to the client **in each network batch** |
| `close()` | closes the cursor and frees its server resources |
| `tryNext()` (my addition) | returns the next document or `null` without waiting (useful for tailable cursors) |
| `isClosed()` | `true` if the cursor is closed |
| `collation({...})` | language rules for comparing strings (case-insensitive, accents...) |
| `comment("text")` | attaches a note that appears in **logs** and the **profiler** (`system.profile`), to trace a query |
| `explain()` | shows the **query plan** (index used, documents examined) |
| `forEach(fn)` | runs a function for every document |
| `hasNext()` | `true` if more documents can be read |
| `hint({...})` | **forces** the query to use a specific index |
| `isExhausted()` | `true` when the cursor is closed **and** no documents are left in the batch |
| `itcount()` | walks the cursor and returns **how many** documents it had (uses up the cursor) |
| `map(fn)` | applies a function to each document and returns the results **as an array** |
| `max({...})` | **exclusive upper** bound on an index (needs `hint()`) |
| `maxTimeMS(ms)` | stop the query with an error if it runs **longer than** this many milliseconds |
| `min({...})` | **inclusive lower** bound on an index (needs `hint()`) |
| `next()` | returns the next document |
| `noCursorTimeout()` | the server will **not close** this cursor after 10 idle minutes (you must close it yourself) |
| `objsLeftInBatch()` | how many documents are left in the **current batch** on the client |
| `pretty()` | pretty-print results (in mongosh output is already pretty; kept for compatibility) |
| `readConcern(level)` | the **read concern** for this find (`"local"`, `"majority"`, ...) |
| `readPref(mode)` | the **read preference**: which replica set member to read from (`"primary"`, `"secondary"`, ...) |
| `returnKey()` | return only the **index keys**, not the full documents (in mongosh write `returnKey(true)`) |
| `showRecordId()` | add the storage engine's internal **record id** (`$recordId`) to each result |
| `skip(n)` | skip the first n documents |
| `tailable()` | make a **tailable** cursor on a **capped** collection — it stays open and waits for new documents, like `tail -f` |

Many of them in one runnable script (my addition):

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" }, { _id: 4, name: "Karan" }
]);
db.students.createIndex({ name: 1 });

// skip + limit = paging (page 2 with 2 per page)
printjson(db.students.find().sort({ _id: 1 }).skip(2).limit(2).toArray());
// result: [ { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

// map: transform every document, get an array back
printjson(db.students.find().sort({ _id: 1 }).map(s => s.name.toUpperCase()));
// result: [ 'ASHA', 'RAVI', 'NEHA', 'KARAN' ]

// hint + min (inclusive) + max (exclusive) on the name index
printjson(db.students.find().hint({ name: 1 }).min({ name: "B" }).max({ name: "N" }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]

// returnKey: only the index key
// (in mongosh pass true: returnKey(true) -- a bare returnKey() did not change the result in my test)
printjson(db.students.find({ name: "Asha" }).hint({ name: 1 }).returnKey(true).toArray());
// result: [ { name: 'Asha' } ]

// showRecordId: adds the internal record id
printjson(Object.keys(db.students.find({ _id: 1 }).showRecordId().next()));
// result: [ '_id', 'name', '$recordId' ]

// batchSize + objsLeftInBatch + isExhausted
const c = db.students.find().sort({ _id: 1 }).batchSize(3);
c.next();
print(c.objsLeftInBatch(), c.isExhausted());
// result: 2 false

// isClosed: becomes true once the cursor has been read to the end
c.toArray();
print(c.isClosed(), c.isExhausted());
// result: true true
// (c.close() closes a cursor early; free cursors you stop reading half-way)

// collation: case-insensitive match
print(db.students.find({ name: "asha" }).collation({ locale: "en", strength: 2 }).itcount());
// result: 1

// comment + maxTimeMS + readPref + readConcern just change how the query runs
print(db.students.find().comment("report page").maxTimeMS(500).readPref("primary").readConcern("local").itcount());
// result: 4

// allowDiskUse needs a sort
print(db.students.find().sort({ name: 1 }).allowDiskUse().next().name);
// result: Asha

// explain: which plan was chosen
print(db.students.find({ name: "Ravi" }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN
```

A tailable cursor needs a **capped** collection:

```javascript
db.log.drop();
db.createCollection("log", { capped: true, size: 4096 });
db.log.insertMany([{ _id: 1, msg: "start" }, { _id: 2, msg: "login Asha" }]);

const t = db.log.find().tailable();
// (mongosh first prints a warning that next() can block on a tailable cursor)
print(t.next().msg);
// result: start
print(t.next().msg);
// result: login Asha
print(t.isClosed());
// result: false     <- still open, waiting for new documents
t.close();
// Careful: a loop like while (t.hasNext()) never ends on a tailable cursor -- hasNext() waits
// for new documents. mongosh also prints a warning about this; use tryNext() to poll instead.
```

One line to remember: **`find()` returns a lazy cursor; read it with `next()`/`forEach()`/`toArray()`, shape it with `sort()`/`skip()`/`limit()`, and count with `countDocuments()`.**

## ===== Data Types in MongoDB =====
A **data type** says what kind of value a field holds: text, number, date, and so on. Choosing the right type:
- saves **storage** space,
- makes queries **correct** (the number `5` and the string `"5"` are different!),
- makes queries **faster**, because **indexes** compare values by type,
- keeps your data **consistent**.

Check a value's type with the `$type` query operator or aggregation expression (my addition).

### 1. Integer
Whole numbers. Two sizes: **32-bit `int`** and **64-bit `long`**. Use for ages, counts, quantities.

### 2. Double
**64-bit floating-point** numbers (with decimals): prices, percentages, marks.

### 3. Boolean
Only **`true`** or **`false`**: passed/failed, active/inactive.

### 4. Null
**`null`** means "no value": for example a student with no phone number.

### 5. Array
**Many values in one field**, written in **square brackets** `[ ]`. Elements may even have **different types**.

### 6. Object (embedded document)
A **document inside a document**, for nested (hierarchical) data, for example an `address` with `city` and `pin`.

```javascript
db.students.drop();

db.students.insertOne({
  _id: 1,
  name: "Asha",
  age: NumberInt(20),                       // 1. int (32-bit)
  rollNo: NumberLong("2026000123"),         // 1. long (64-bit)
  marks: 87.5,                              // 2. double
  passed: true,                             // 3. boolean
  phone: null,                              // 4. null
  skills: ["Java", "SQL", "MongoDB"],       // 5. array
  address: { city: "Pune", pin: "411001" }  // 6. embedded document
});

printjson(db.students.aggregate([{ $project: { _id: 0,
  age: { $type: "$age" }, rollNo: { $type: "$rollNo" }, marks: { $type: "$marks" },
  passed: { $type: "$passed" }, phone: { $type: "$phone" },
  skills: { $type: "$skills" }, address: { $type: "$address" } } }]).toArray());
// result: [ { age: 'int', rollNo: 'long', marks: 'double', passed: 'bool', phone: 'null', skills: 'array', address: 'object' } ]

// query inside an array and inside an embedded document
print(db.students.countDocuments({ skills: "SQL", "address.city": "Pune" }));
// result: 1
```

Shell tip (my addition): in mongosh, a whole number you type (like `20`) is stored as **int**, and a number with a fraction (`87.5`) as **double**. `NumberInt()`/`Int32()`, `NumberLong()`/`Long()`, `Double()` and `NumberDecimal()`/`Decimal128()` force a type.

### 7. ObjectId
If you insert without `_id`, MongoDB creates an **ObjectId**: a **12-byte** value, shown as **24 hex characters**.
- **4 bytes:** timestamp (seconds since 1970).
- **5 bytes:** random value (unique per machine and process). Older versions used 3 bytes machine id + 2 bytes process id here.
- **3 bytes:** counter that starts at a random value.

You may use your own `_id` instead, as long as it is unique. (Full topic below.)

### 8. Undefined
`undefined` is an **old, deprecated** BSON type. Use **`null`** instead.
Fact check (my addition): mongosh does **not** store `undefined` — the driver converts it to **`null`**:

```javascript
db.projects.drop();

db.projects.insertOne({ _id: 1, title: "Library app", duration: undefined });
printjson(db.projects.findOne());
// result: { _id: 1, title: 'Library app', duration: null }
print(db.projects.countDocuments({ duration: { $type: "null" } }));
// result: 1
```

### 9. Binary data
Bytes that are not text: small images, files, encrypted values, hashes. In mongosh: `BinData(subtype, base64)`.

### 10. Date
A date is stored as a **64-bit integer**: milliseconds since **1 January 1970 UTC** (the Unix epoch). **Negative** values are dates **before 1970**. Dates are always stored in **UTC**.

Three ways to make dates in the shell:
| Call | Returns |
|---|---|
| `Date()` | the current date as a **string** (do not store this!) |
| `new Date()` | a **Date object**, shown as `ISODate(...)` |
| `ISODate()` / `new ISODate()` | also a **Date object** |

```javascript
db.events.drop();

print(typeof Date(), typeof new Date(), typeof ISODate());
// result: string object object

db.events.insertMany([
  { _id: 1, name: "Admission opens", at: ISODate("2026-03-15T10:00:00Z") },
  { _id: 2, name: "Old record",      at: new Date("1965-08-01T00:00:00Z") }
]);

printjson(db.events.findOne({ _id: 1 }).at);
// result: ISODate('2026-03-15T10:00:00.000Z')
print(db.events.findOne({ _id: 2 }).at.getTime() < 0);
// result: true       <- before 1970 = negative milliseconds

// dates compare correctly in queries
printjson(db.events.find({ at: { $gte: ISODate("2026-01-01") } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Admission opens' } ]
```

### 11. MinKey and MaxKey
**MinKey** compares **lower** than every other BSON value; **MaxKey** compares **higher** than all. MongoDB uses them internally (for example for shard chunk ranges), and you can use them in sorts and range bounds.

### 12. Regular expression
A stored **regex pattern**, for pattern matching on strings. The same syntax is used to **query** with a regex.

### 13. JavaScript (code)
Stores **JavaScript code** in a document, in mongosh `Code("...")`. Rarely needed today.

### 14. JavaScript with scope
Code **plus** a scope (variables it can use). **Deprecated since MongoDB 4.4**; use aggregation expressions or do the logic in your application instead.

### 15. Timestamp
A **special 64-bit internal type**: 32 bits of seconds + 32 bits of an increment counter. MongoDB uses it in the **oplog** (replication log). Within one `mongod`, each generated timestamp is unique. For your own "created/updated at" fields use **Date**, not Timestamp (my addition).

### 16. Decimal (Decimal128)
A **128-bit decimal** type (added in MongoDB 3.4). It stores decimal fractions **exactly**, so it is right for **money**.

```javascript
db.misc.drop();

db.misc.insertOne({
  _id: 1,
  photo:   BinData(0, "SGVsbG8="),                     // 9. binary (bytes of "Hello")
  low:     MinKey(),                                   // 11.
  high:    MaxKey(),                                   // 11.
  pattern: /^as/i,                                     // 12. regex
  code:    Code("function () { return 'hi'; }"),       // 13. JavaScript
  changed: Timestamp({ t: 1773568800, i: 1 }),         // 15. timestamp
  fee:     NumberDecimal("19.99")                      // 16. decimal
});

printjson(db.misc.aggregate([{ $project: { _id: 0,
  photo: { $type: "$photo" }, low: { $type: "$low" }, high: { $type: "$high" },
  pattern: { $type: "$pattern" }, code: { $type: "$code" },
  changed: { $type: "$changed" }, fee: { $type: "$fee" } } }]).toArray());
// result: [ { photo: 'binData', low: 'minKey', high: 'maxKey', pattern: 'regex', code: 'javascript', changed: 'timestamp', fee: 'decimal' } ]

// why Decimal128 matters for money
print(0.1 + 0.2);
// result: 0.30000000000000004
printjson(db.misc.aggregate([{ $project: { _id: 0, total: { $add: [NumberDecimal("0.1"), NumberDecimal("0.2")] } } }]).toArray());
// result: [ { total: Decimal128('0.3') } ]

// using a regex to query
db.names.drop();
db.names.insertMany([{ _id: 1, n: "Asha" }, { _id: 2, n: "Ravi" }, { _id: 3, n: "ashwin" }]);
printjson(db.names.find({ n: /^as/i }).toArray());
// result: [ { _id: 1, n: 'Asha' }, { _id: 3, n: 'ashwin' } ]

// MinKey / MaxKey sort below / above everything
db.names.insertMany([{ _id: 4, n: MaxKey() }, { _id: 5, n: MinKey() }]);
printjson(db.names.find().sort({ n: 1 }).map(d => d._id));
// result: [ 5, 1, 2, 3, 4 ]     <- MinKey, 'Asha', 'Ravi', 'ashwin', MaxKey
// ('ashwin' comes after 'Ravi' because strings compare by byte value: lowercase letters are bigger)
```

### Summary table (my addition)
| # | Type | `$type` alias | Shell example |
|---|---|---|---|
| 1 | 32-bit / 64-bit integer | `int` / `long` | `NumberInt(5)`, `NumberLong("5")` |
| 2 | Double | `double` | `87.5` |
| 3 | Boolean | `bool` | `true` |
| 4 | Null | `null` | `null` |
| 5 | Array | `array` | `["a", 1]` |
| 6 | Object | `object` | `{ city: "Pune" }` |
| 7 | ObjectId | `objectId` | `ObjectId()` |
| 8 | Undefined | `undefined` (deprecated) | becomes `null` in mongosh |
| 9 | Binary | `binData` | `BinData(0, "SGVsbG8=")` |
| 10 | Date | `date` | `ISODate("2026-03-15")` |
| 11 | MinKey / MaxKey | `minKey` / `maxKey` | `MinKey()`, `MaxKey()` |
| 12 | Regex | `regex` | `/^as/i` |
| 13 | JavaScript | `javascript` | `Code("...")` |
| 14 | JS with scope | `javascriptWithScope` (deprecated) | — |
| 15 | Timestamp | `timestamp` | `Timestamp({ t: ..., i: 1 })` |
| 16 | Decimal128 | `decimal` | `NumberDecimal("19.99")` |
| — | String (my addition — the source skips it!) | `string` | `"Asha"` (UTF-8) |

One line to remember: **pick the real type — int/long/double/Decimal128 for numbers, Date for time, ObjectId for ids — because `5` and `"5"` never match each other.**

## ===== ObjectId in MongoDB =====
Every document has an **`_id`** field that **uniquely identifies** it, and the default type for `_id` is **ObjectId**.
- `_id` is the **primary key** of the collection.
- An ObjectId is a **12-byte BSON** value, with an extremely high chance of being **unique** — even when many servers create ids at the same time, without talking to each other.
- It carries **metadata**: the **time** it was created.

### ObjectId structure
```
  ObjectId('64f1a2b3 c4d5e6f789 012345')
            |------| |--------| |----|
             4 bytes   5 bytes   3 bytes
            timestamp  random    counter
            (seconds   (per      (increments,
            since 1970) process)  random start)

  12 bytes  =  24 hexadecimal characters
```
- **First 4 bytes:** Unix **timestamp** in seconds.
- **Next 5 bytes:** a **random** value, generated once per process.
- **Last 3 bytes:** a **counter**, so ids made in the same second by the same process are still different.

Because the timestamp comes first, ObjectIds created later are (roughly) **bigger**, so sorting by `_id` ≈ sorting by creation time. (my addition)

You can also give an ObjectId yourself, as long as it is unique:

```javascript
db.students.drop();

db.students.insertOne({ _id: ObjectId("64f1a2b3c4d5e6f789012345"), name: "Karan" });
printjson(db.students.findOne());
// result: { _id: ObjectId('64f1a2b3c4d5e6f789012345'), name: 'Karan' }
```

### Example: MongoDB makes the `_id` for you
```javascript
db.student_list.drop();

const r = db.student_list.insertOne({ name: "Neha", course: "MCA" });
print(r.insertedId instanceof ObjectId, r.insertedId.toString().length);
// result: true 24
```
1. We gave no `_id`.
2. The document went into `student_list`.
3. MongoDB (the driver in mongosh) created an ObjectId and put it in `_id`.

### ObjectId methods
| Method | Returns |
|---|---|
| `ObjectId()` / `new ObjectId()` | a **new** ObjectId |
| `toString()` | the **24-character hex string** |
| `toHexString()` (my addition) | the same hex string |
| `getTimestamp()` | the **creation time** as a Date |
| `valueOf()` | the ObjectId value itself (in mongosh it prints as `ObjectId('...')`) |

Fact check (my addition): the old `mongo` shell had an **`.str`** property for the hex string. In mongosh `.str` is **`undefined`** — use `toString()` or `toHexString()`.

```javascript
// 1. create a new ObjectId
const fresh = ObjectId();
print(fresh instanceof ObjectId);
// result: true                      (the value itself changes every run)

// 2-4. use a fixed id so the output is stable
const id = ObjectId("64f1a2b3c4d5e6f789012345");

printjson(id.getTimestamp());
// result: ISODate('2023-09-01T08:37:07.000Z')     <- decoded from the first 4 bytes (0x64f1a2b3)

print(id.toString());
// result: 64f1a2b3c4d5e6f789012345
print(id.toHexString());
// result: 64f1a2b3c4d5e6f789012345

printjson(id.valueOf());
// result: ObjectId('64f1a2b3c4d5e6f789012345')

print(typeof id.str);
// result: undefined                 <- legacy-shell property, not in mongosh
```

### Querying by ObjectId
`_id` always has an index, so finding by `_id` is very fast. Wrap the hex string in `ObjectId(...)` — a plain string will **not** match.

```javascript
db.student_list.drop();
db.student_list.insertOne({ _id: ObjectId("5f92cbf10cf217478ba93561"), name: "Ravi" });

printjson(db.student_list.findOne({ _id: ObjectId("5f92cbf10cf217478ba93561") }));
// result: { _id: ObjectId('5f92cbf10cf217478ba93561'), name: 'Ravi' }

printjson(db.student_list.findOne({ _id: "5f92cbf10cf217478ba93561" }));
// result: null        <- a string is not an ObjectId (my addition)

// bonus: find documents created after a date using an ObjectId built from that time (my addition)
const since = ObjectId.createFromTime(new Date("2020-01-01").getTime() / 1000);
print(db.student_list.countDocuments({ _id: { $gte: since } }));
// result: 1           <- 5f92cbf1... is from October 2020
```

### ObjectId or custom `_id`?
| Use **ObjectId** when... | Use a **custom `_id`** when... |
|---|---|
| you just need a unique id generated **automatically** | you need **control** over the id's format |
| you like having the **creation time** inside the id | you **already have** a unique id: roll number, email, UUID, an id from another system |
| you want ids that index well (they grow over time) | you want natural lookups like `findOne({ _id: "ADM-2026-001" })` |

One line to remember: **ObjectId = 4-byte time + 5-byte random + 3-byte counter = 24 hex chars; `getTimestamp()` tells when it was made.**

## ===== MongoDB Query =====
A **query** asks MongoDB for the documents in a collection that **match some conditions**. The query is written as a **JavaScript-style object**, not as SQL text.
- A query says **which data** you want.
- The syntax looks like JavaScript objects.
- **`find()`** is the most used query method.
- It supports simple conditions and advanced ones (ranges, AND/OR, existence...).
- It is used for both basic and complex data retrieval.

### How a query works
You call `db.collection.find(filter)`. The filter uses **query operators** such as `$eq`, `$gte`, `$lte`, `$in`, `$or`, `$and`.

```javascript
// no-run
// syntax template
db.collection_name.find({ field: value })

// example: every tutorial written by Asha
db.tutorials.find({ author: "Asha" })
```

### What a query returns
`find()` returns a **cursor** to the matching documents (see the Cursor topic). You can iterate it, format it (`.pretty()` in the old shell), or it is simply **empty** if nothing matched. `findOne()` returns **one document or `null`**.

### Practice data
A `tutorials` collection: each tutorial has a `title`, `author`, `level`, `minutes` and `lessons`. One tutorial has **no `level`** but an extra **`quiz`** field.

| _id | title | author | level | minutes | lessons | extra |
|---|---|---|---|---|---|---|
| 1 | Loops | Asha | basic | 30 | 6 | |
| 2 | Arrays | Asha | basic | 25 | 4 | |
| 3 | Stacks | Ravi | easy | 45 | 8 | |
| 4 | Queues | Ravi | medium | 40 | 3 | |
| 5 | Trees | Karan | high | 90 | 8 | |
| 6 | Graphs | Asha | high | 120 | 12 | |
| 7 | Heaps | Karan | very high | 60 | 14 | |
| 8 | Tries | Ravi | *(none)* | 60 | 14 | quiz: 20 |

### Basic query operations
#### 1. One document: `findOne()`
Returns the **first** matching document, or **`null`** if none match.

#### 2. All documents: `find()`
With no filter (or `{}`), returns **every** document, as a cursor.

#### 3. Equality: `$eq`
`{ field: { $eq: value } }` — same as the short form `{ field: value }`.

#### 4. Greater / less than: `$gte`, `$lte` (and `$gt`, `$lt`)
```javascript
// no-run
// syntax templates
db.collection_name.find({ field: { $gte: value } })
db.collection_name.find({ field: { $lte: value } })
```

#### 5. Field exists: `$exists`
`{ field: { $exists: true } }` — documents that **have** the field; `false` — documents that **do not**.

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  level: "basic",     minutes: 30,  lessons: 6 },
  { _id: 2, title: "Arrays", author: "Asha",  level: "basic",     minutes: 25,  lessons: 4 },
  { _id: 3, title: "Stacks", author: "Ravi",  level: "easy",      minutes: 45,  lessons: 8 },
  { _id: 4, title: "Queues", author: "Ravi",  level: "medium",    minutes: 40,  lessons: 3 },
  { _id: 5, title: "Trees",  author: "Karan", level: "high",      minutes: 90,  lessons: 8 },
  { _id: 6, title: "Graphs", author: "Asha",  level: "high",      minutes: 120, lessons: 12 },
  { _id: 7, title: "Heaps",  author: "Karan", level: "very high", minutes: 60,  lessons: 14 },
  { _id: 8, title: "Tries",  author: "Ravi",                      minutes: 60,  lessons: 14, quiz: 20 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

// 1. findOne: the first document
printjson(db.tutorials.findOne());
// result: { _id: 1, title: 'Loops', author: 'Asha', level: 'basic', minutes: 30, lessons: 6 }

// 1b. findOne with a filter, and with no match
print(db.tutorials.findOne({ author: "Karan" }).title);
// result: Trees
printjson(db.tutorials.findOne({ author: "Meera" }));
// result: null

// 2. find: all documents
printjson(titles({}));
// result: [ 'Loops', 'Arrays', 'Stacks', 'Queues', 'Trees', 'Graphs', 'Heaps', 'Tries' ]

// 3. $eq: author is Karan
printjson(titles({ author: { $eq: "Karan" } }));
// result: [ 'Trees', 'Heaps' ]

// 4. $gte: 61 minutes or more
printjson(titles({ minutes: { $gte: 61 } }));
// result: [ 'Trees', 'Graphs' ]

// 4b. $lte: 30 minutes or less
printjson(titles({ minutes: { $lte: 30 } }));
// result: [ 'Loops', 'Arrays' ]

// 5. $exists: only documents that have a quiz field
printjson(titles({ quiz: { $exists: true } }));
// result: [ 'Tries' ]

// 5b. and the ones WITHOUT a level
printjson(titles({ level: { $exists: false } }));
// result: [ 'Tries' ]
```

### Advanced query techniques
#### 1. AND conditions: `$and`
`$and` takes an **array** of conditions; a document must match **all** of them.
- "Asha **and** basic" gives Loops and Arrays.
- Graphs is **not** included: it is by Asha but its level is `high`.
- Basic tutorials by **other** authors would also be excluded.
- Short form (my addition): putting two fields in one filter object is already an AND: `{ author: "Asha", level: "basic" }`.

#### 2. AND together with OR
- `$and` = **all** conditions must be true.
- `$or` = **at least one** condition must be true.
- Example: "(by Asha **and** basic) **or** (by Ravi **and** medium)".

#### 3. OR conditions: `$or`
Returns documents that match **any** of the conditions. Example: "by Ravi **or** level high".

#### 4. Limit the number of results: `limit()`
`limit(n)` is added **after** `find()` and caps the result at n documents.

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  level: "basic",     minutes: 30,  lessons: 6 },
  { _id: 2, title: "Arrays", author: "Asha",  level: "basic",     minutes: 25,  lessons: 4 },
  { _id: 3, title: "Stacks", author: "Ravi",  level: "easy",      minutes: 45,  lessons: 8 },
  { _id: 4, title: "Queues", author: "Ravi",  level: "medium",    minutes: 40,  lessons: 3 },
  { _id: 5, title: "Trees",  author: "Karan", level: "high",      minutes: 90,  lessons: 8 },
  { _id: 6, title: "Graphs", author: "Asha",  level: "high",      minutes: 120, lessons: 12 },
  { _id: 7, title: "Heaps",  author: "Karan", level: "very high", minutes: 60,  lessons: 14 },
  { _id: 8, title: "Tries",  author: "Ravi",                      minutes: 60,  lessons: 14, quiz: 20 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

// 1. $and: by Asha AND basic
printjson(titles({ $and: [{ author: "Asha" }, { level: "basic" }] }));
// result: [ 'Loops', 'Arrays' ]

// 2. (Asha AND basic) OR (Ravi AND medium)
printjson(titles({ $or: [
  { $and: [{ author: "Asha" }, { level: "basic" }] },
  { $and: [{ author: "Ravi" }, { level: "medium" }] }
] }));
// result: [ 'Loops', 'Arrays', 'Queues' ]

// 3. $or: by Ravi OR level high
printjson(titles({ $or: [{ author: "Ravi" }, { level: "high" }] }));
// result: [ 'Stacks', 'Queues', 'Trees', 'Graphs', 'Tries' ]

// 4. limit: only 2 of Ravi's tutorials
printjson(db.tutorials.find({ author: "Ravi" }).sort({ _id: 1 }).limit(2).map(d => d.title));
// result: [ 'Stacks', 'Queues' ]
```

### Query operator reference
| Operator | Meaning | SQL (my addition) |
|---|---|---|
| `$eq` | equal to | `=` |
| `$ne` | not equal to | `<>` |
| `$gt` | greater than | `>` |
| `$gte` | greater than or equal | `>=` |
| `$lt` | less than | `<` |
| `$lte` | less than or equal | `<=` |
| `$in` | equal to **any** value in a list | `IN (...)` |
| `$nin` | equal to **none** of the values in a list | `NOT IN (...)` |
| `$exists` | the field is present (or not) | (no direct equivalent; closest is `IS NOT NULL`) |
| `$or` | at least one condition is true | `OR` |
| `$and` (my addition) | all conditions are true | `AND` |
| `$not`, `$nor` (my addition) | negate a condition / none of the conditions | `NOT` |

The operators the advanced examples did not use yet:

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  minutes: 30 },
  { _id: 2, title: "Stacks", author: "Ravi",  minutes: 45 },
  { _id: 3, title: "Trees",  author: "Karan", minutes: 90 },
  { _id: 4, title: "Tries",  author: "Ravi",  minutes: 60 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

printjson(titles({ author: { $ne: "Ravi" } }));                    // not Ravi
// result: [ 'Loops', 'Trees' ]
printjson(titles({ minutes: { $gt: 30, $lt: 90 } }));               // between, exclusive
// result: [ 'Stacks', 'Tries' ]
printjson(titles({ author: { $in: ["Asha", "Karan"] } }));          // Asha or Karan
// result: [ 'Loops', 'Trees' ]
printjson(titles({ author: { $nin: ["Asha", "Karan"] } }));         // neither
// result: [ 'Stacks', 'Tries' ]
printjson(titles({ $nor: [{ author: "Ravi" }, { minutes: { $gte: 90 } }] }));  // not Ravi AND not >= 90
// result: [ 'Loops' ]
```

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT * FROM tutorials` | `db.tutorials.find()` |
| `SELECT * FROM tutorials LIMIT 1` | `db.tutorials.findOne()` |
| `... WHERE author = 'Asha'` | `find({ author: "Asha" })` |
| `... WHERE minutes >= 61` | `find({ minutes: { $gte: 61 } })` |
| `... WHERE author = 'Asha' AND level = 'basic'` | `find({ author: "Asha", level: "basic" })` |
| `... WHERE author = 'Ravi' OR level = 'high'` | `find({ $or: [{ author: "Ravi" }, { level: "high" }] })` |
| `... WHERE quiz IS NOT NULL` | `find({ quiz: { $exists: true, $ne: null } })` |
| `SELECT title FROM ...` | `find({}, { title: 1, _id: 0 })` |
| `... ORDER BY minutes DESC LIMIT 2` | `find().sort({ minutes: -1 }).limit(2)` |

One line to remember: **`find(filter)` returns a cursor, `findOne(filter)` one document or null; the filter is an object built from operators like `$eq`, `$gte`, `$in`, `$exists`, `$and`, `$or`.**

## ===== JSON =====
**JSON** (JavaScript Object Notation) is a **light, text-based format** for structured data.
- Used everywhere: **APIs**, **config files**, data exchange between **client and server**.
- It is **plain text**.
- It is **easy for humans to read**, because it is made of key-value pairs.
- It came from JavaScript, but it is **language-independent**: almost every language can read and write it.
- It supports **objects, arrays, strings, numbers, booleans and null** — and nothing else (no dates, no binary — my addition).

### JSON data flow: server to client
```
  SERVER (Java / Python / Node...)                  CLIENT (browser / mobile app)
  +----------------------------+                    +-----------------------------+
  | object in memory           |                    |                             |
  |  { name: "Asha", age: 21 } |                    |  JSON.parse(text)           |
  |        |  serialize        |  HTTP response     |        |                    |
  |        v  (stringify)      |  Content-Type:     |        v                    |
  | '{"name":"Asha","age":21}' | -----------------> |  object: data.name -> Asha  |
  +----------------------------+  application/json  +-----------------------------+
```

### JSON vs XML
For web apps JSON is usually preferred over XML because it is **smaller**, **easier to write and read**, and **faster to parse**. The source promises a comparison here but does not give it, so this table is mine (my addition):

| | JSON | XML |
|---|---|---|
| Looks like | `{"name":"Asha","age":21}` | `<student><name>Asha</name><age>21</age></student>` |
| Size | smaller (no closing tags) | bigger |
| Arrays | built in `[ ]` | no real arrays (repeat elements) |
| Data types | string, number, boolean, null, object, array | everything is text |
| Comments | not allowed | allowed |
| Parsing in JS | `JSON.parse()` (built in) | needs a DOM / XML parser |
| Extra features | — | attributes, namespaces, schemas (XSD), XSLT |

### How JSON works in a web application
JSON lets a client and a server built with **different technologies** exchange data.
- **Server side:** data is converted (**serialised**) to a JSON string and sent in the API response.
- **Client side:** the JSON text is **parsed** back into a native object, so the code can use the values.
- Example JSON text: `{"name":"Asha","age":21}` — a name and an age.

### JSON structure
Two building blocks:
- **Object** — **curly braces** `{ }` with `"key": value` pairs separated by commas. Keys **must** be in **double quotes**.
- **Array** — **square brackets** `[ ]` with an **ordered** list of values.

```javascript
// no-run
// a JSON document (not a mongosh script)
{
  "name": "Asha",
  "age": 21,
  "student": true,
  "phone": null,
  "skills": ["Java", "SQL"],
  "address": { "city": "Pune", "pin": "411001" }
}
```

### Parsing JSON in different languages
Every language has its own function or library, but the idea is the same: **text in → object out**. Each example below reads `name` and `age` from `{"name":"Asha","age":21}` and prints `Name: Asha, Age: 21`. These are app code, not mongosh scripts.

**C++** (with the `nlohmann/json` library):
```cpp
// no-run
#include <iostream>
#include <nlohmann/json.hpp>
using json = nlohmann::json;

int main() {
    std::string text = R"({"name":"Asha","age":21})";
    json data = json::parse(text);
    std::cout << "Name: " << data["name"].get<std::string>()
              << ", Age: " << data["age"].get<int>() << std::endl;
}
```

**C** (with the `Jansson` library):
```c
// no-run
#include <stdio.h>
#include <jansson.h>

int main(void) {
    json_error_t err;
    json_t *root = json_loads("{\"name\":\"Asha\",\"age\":21}", 0, &err);
    if (!root) { printf("error: %s\n", err.text); return 1; }
    const char *name = json_string_value(json_object_get(root, "name"));
    int age = (int) json_integer_value(json_object_get(root, "age"));
    printf("Name: %s, Age: %d\n", name, age);
    json_decref(root);              /* free the memory */
    return 0;
}
```

**Java** (with the `org.json` library):
```java
// no-run
import org.json.JSONObject;

public class ReadStudent {
    public static void main(String[] args) {
        JSONObject data = new JSONObject("{\"name\":\"Asha\",\"age\":21}");
        System.out.println("Name: " + data.getString("name") + ", Age: " + data.getInt("age"));
    }
}
```

**Python** (built-in `json` module):
```python
# no-run
import json

data = json.loads('{"name": "Asha", "age": 21}')   # becomes a dict
print(f"Name: {data['name']}, Age: {data['age']}")
```

**C#** (with `Newtonsoft.Json`):
```csharp
// no-run
using System;
using Newtonsoft.Json;

class ReadStudent {
    static void Main() {
        dynamic data = JsonConvert.DeserializeObject("{\"name\":\"Asha\",\"age\":21}");
        Console.WriteLine($"Name: {data.name}, Age: {data.age}");
    }
}
```

**JavaScript** (built-in `JSON.parse`) — this one runs in mongosh too, because mongosh is JavaScript:

```javascript
const text = '{"name":"Asha","age":21}';
const data = JSON.parse(text);                 // text -> object
print(`Name: ${data.name}, Age: ${data.age}`);
// result: Name: Asha, Age: 21

print(JSON.stringify({ name: "Ravi", skills: ["SQL"] }));   // object -> text
// result: {"name":"Ravi","skills":["SQL"]}
```

### Related JSON topics (short notes on the source's topic list)
**Fundamentals**
- **JSON objects in JavaScript** — `{ "key": value }` blocks; read with `obj.key` after parsing.
- **JSON data types** — string (double quotes), number, boolean, null, object, array. No `undefined`, no functions, no dates.
- **JSON vs JavaScript object** — JSON is **text** with strict rules (quoted keys, double quotes, no trailing commas, no functions); a JS object is a **live value in memory** with looser syntax.
- **Comments in JSON** — **not allowed**. Use a field like `"_comment"`, or a format that allows comments (JSONC, JSON5, YAML).

**Methods and operations**
- **`JSON.parse()`** — text → value (optional *reviver* function to transform values).
- **`JSON.stringify()`** — value → text (optional *replacer* and *indent*, e.g. `JSON.stringify(obj, null, 2)`).
- **Map → JSON** — a `Map` stringifies to `{}`; convert first: `JSON.stringify(Object.fromEntries(map))`.
- **JSON → CSV** — take the keys of the first object as the header row, then one line of values per object.
- **Blob → JSON** — in the browser: `JSON.parse(await blob.text())`.
- **Excel → JSON** — read the sheet with a library (for example SheetJS) and turn each row into an object.

**API integration**
- **Fetch API** — `const data = await (await fetch(url)).json();`.
- **JSON Server** — a small npm tool that turns a `db.json` file into a fake REST API for front-end practice.

**Tools and setup**
- **Format JSON in VS Code** — "Format Document" (Shift+Alt+F / Shift+Option+F).
- **Formatters and validators** — tools that pretty-print JSON and point at syntax errors.
- **JSON Server + REST** — see above.

**JSON in programming languages**
- **Python** — `json.loads` / `json.dumps`, `json.load` / `json.dump` for files.
- **Java** — libraries `org.json`, Jackson, Gson to read, write and parse JSON (files or strings).

**Formats compared**
- **JSON vs XML** — table above.
- **YAML vs JSON** — YAML uses indentation, allows comments, nicer for config files; every JSON document is (almost always) valid YAML.
- **JSON vs BSON** — next topic.
- **JSON vs AJAX** — not the same kind of thing: **AJAX** is a technique for making background HTTP requests from a page; **JSON** is the data format those requests usually carry.

**Advanced**
- **JSON Schema** — a JSON document that describes the allowed shape of other JSON (types, required fields). MongoDB uses it for collection validation with `$jsonSchema`.
- **JSON Web Token (JWT)** — a signed token: `header.payload.signature`, each part Base64URL-encoded JSON; used for login sessions in APIs.
- **JSON → CSV / JSON → XML converters** — tools that change the format for other programs.

**Reference / interviews** — a full reference of JSON methods and a set of interview questions exist as separate pages; the key interview points are the ones in this topic.

### Applications of JSON
- **APIs** — the most common format for **API responses**, because it is light.
- **Configuration files** — `package.json`, `tsconfig.json`, VS Code settings...
- **Databases** — some NoSQL databases, like **MongoDB**, store data in a **JSON-like** format (BSON).
- **Data transfer** — moving data between servers and clients.

JSON Schema validation in MongoDB (my addition):

```javascript
db.students.drop();
db.createCollection("students", { validator: { $jsonSchema: {
  bsonType: "object",
  required: ["name", "age"],
  properties: { name: { bsonType: "string" }, age: { bsonType: "int", minimum: 16 } }
} } });

db.students.insertOne({ name: "Asha", age: NumberInt(21) });     // valid
try {
  db.students.insertOne({ name: "Ravi" });                       // age missing
} catch (e) {
  print(e.code, e.errmsg);
}
// result: 121 Document failed validation
print(db.students.countDocuments());
// result: 1
```

One line to remember: **JSON is plain-text objects and arrays with six value types; `JSON.parse` turns text into objects, `JSON.stringify` does the reverse.**

## ===== BSON =====
**BSON** (Binary JSON) is a **binary encoding** of JSON-like documents. It was made for **efficient storage** and **fast processing**, and MongoDB uses it for everything.
- It is a **binary** version of JSON.
- It **stores and transfers** data efficiently.
- It has **more, and more precise, data types** than JSON.
- It is **faster to scan** (traverse) and read.
- It is **not human-readable** (you need a tool to view it).
- It is used by high-performance databases, especially **MongoDB**.

### Why BSON is needed
JSON has limits: few types and slower machine processing. BSON fixes them.
- It solves JSON's **limitations**.
- It adds types like **ObjectId**, **Date**, **Binary**, **int/long**, **Decimal128**.
- It encodes data **more precisely** (a 64-bit integer stays a 64-bit integer).
- It enables **efficient storage** and **fast queries**.
- It is MongoDB's **main data format** — on disk, on the network and in drivers.
- It suits applications that need a **robust and efficient** format.

### BSON structure
A BSON document has three parts:
1. **Document size** — the first **4 bytes** hold the **total size** of the document in bytes (little-endian int32).
2. **Elements** — one after another. Each element = **type byte** + **field name** (ending with a `0x00` byte) + **value** (encoded according to its type, with a length prefix for strings).
3. **End of object (EOO)** — a final **`0x00`** byte, so the reader knows where the document ends.

Because of the size and length prefixes, a reader can **skip** a field without reading it — this is why BSON is fast to traverse. (my addition)

#### Example: JSON
```javascript
// no-run
// a JSON document
{"hello": "world"}
```

#### Example: the same document in BSON
```
 16 00 00 00                  total size = 0x16 = 22 bytes
 02                           type 0x02 = string
 68 65 6c 6c 6f 00            field name "hello" + 0x00
 06 00 00 00                  string length = 6 ("world" + its 0x00)
 77 6f 72 6c 64 00            "world" + 0x00
 00                           end of object (EOO)
```
4 + 1 + 6 + 4 + 6 + 1 = **22 bytes**. mongosh's `bsonsize()` confirms it (my addition):

```javascript
print(bsonsize({ hello: "world" }));
// result: 22
```

Real bytes from a MongoDB dump on my Mac (my addition). I stored `{ _id: 1, hello: "world" }` in a throwaway database, dumped it with `mongodump`, and looked at the file with `xxd`:

```bash
$ xxd dump/nosqlnotes_tmp_mg01/greetings.bson
00000000: 1f00 0000 105f 6964 0001 0000 0002 6865  ....._id......he
00000010: 6c6c 6f00 0600 0000 776f 726c 6400 00    llo.....world..
```
- `1f 00 00 00` = size **31** bytes (the 22 bytes above + 9 for the `_id` element).
- `10` = type **int32**, then `_id\0`, then `01 00 00 00` = the number **1**.
- Then the same `02 hello\0 06000000 world\0` element as above, and the final `00`.

### BSON data types
| Type | What it holds | Size | Used for |
|---|---|---|---|
| **Double** | 64-bit IEEE 754 floating point | 8 bytes | decimal numbers |
| **String** | UTF-8 text | variable (length prefix) | text |
| **Object** | embedded document | variable (length prefix) | nested documents |
| **Array** | ordered list of any BSON values | variable (length prefix) | lists |
| **Binary data** | raw bytes | variable (length prefix) | files, images, hashes |
| **Undefined** | old "undefined" value | 0 bytes of value (my correction: source says 1) | **deprecated** |
| **ObjectId** | 12-byte id | 12 bytes | unique document ids |
| **Boolean** | true / false | 1 byte | logic values |
| **Date** | 64-bit int, ms since Unix epoch | 8 bytes | date and time |
| **Null** | null | 0 bytes of value (my correction: source says 1) | missing / empty values |
| **Regular expression** | pattern + options | variable (two C-strings) | stored regexes |
| **DBPointer** | pointer to a document in another collection | variable | **deprecated** — use DBRef or a plain id |
| **JavaScript** | code (optionally with scope) | variable (length prefix) | stored code (scope variant deprecated) |
| **Symbol** | symbol | variable (length prefix) | **deprecated** |
| **Decimal128** | 128-bit decimal | 16 bytes | **money**, high precision |
| **MinKey** | lower than every value | 0 bytes of value | lowest bound in comparisons |
| **MaxKey** | higher than every value | 0 bytes of value | highest bound in comparisons |
| 32-bit int (my addition) | whole number | 4 bytes | counts, ages |
| 64-bit int / long (my addition) | whole number | 8 bytes | large numbers |
| Timestamp (my addition) | seconds + counter | 8 bytes | replication internals |

(Every element also has a 1-byte type code and the field name; the sizes above are for the **value** part.)

### Advantages of BSON
- **Light and efficient** — fast to parse and traverse, and it has extra types.
- **Rich data types** — dates, binary, high-precision decimals; important for finance and big systems.
- **Fast parsing** — binary format, good for real-time systems and for MongoDB.
- **Schema flexibility** — like JSON, BSON does not force a schema, so the data shape can change without big migrations.

Small honesty note (my addition): BSON is **not always smaller** than JSON. Length prefixes and fixed-size numbers can make it bigger (`{"a":1}` is 7 bytes as JSON and 12 bytes as BSON). Its real win is **speed and types**, not size.

### Using BSON in MongoDB
- MongoDB **stores** every document internally as **BSON**.
- BSON is also used for **reading**, **writing** and **network communication** between drivers and the server.
- The **driver** encodes your objects to BSON and decodes BSON back to objects for you.
- **`mongodump`** exports data as `.bson` files.
- **`bsondump`** turns a `.bson` file into readable **JSON** (Extended JSON).

```bash
# no-run (template)
bsondump --outFile=output.json input.bson
```

Real run on my Mac with the file dumped above (my addition):

```bash
$ bsondump dump/nosqlnotes_tmp_mg01/greetings.bson
{"_id":{"$numberInt":"1"},"hello":"world"}
2026-12-21T21:16:35.860+0530	1 objects found
```
`{"$numberInt":"1"}` is **Extended JSON**: a way to write BSON types in JSON text without losing the type. mongosh has the same converter as `EJSON`:

```javascript
print(EJSON.stringify({ price: NumberDecimal("19.99"), at: ISODate("2026-03-15") }));
// result: {"price":{"$numberDecimal":"19.99"},"at":{"$date":"2026-03-15T00:00:00Z"}}
```

### Converting JSON ↔ BSON
- Many tools and libraries convert between the two (every MongoDB driver does it).
- **`mongoimport`** / **`mongoexport`** — read and write **JSON or CSV** (human-friendly, may lose some type detail).
- **`mongorestore`** / **`bsondump`** — read **BSON** dumps (exact, keeps every type).

```bash
# no-run (template from the source; -d is the database name)
mongorestore -d mydatabase /path/to/file.bson
```

Real run, restoring the dumped file into another throwaway database, then dropping it (my addition):

```bash
$ mongorestore --uri=mongodb://127.0.0.1:27017 --db=nosqlnotes_tmp_mg01b --collection=greetings dump/nosqlnotes_tmp_mg01/greetings.bson
... finished restoring `nosqlnotes_tmp_mg01b.greetings` (1 document, 0 failures)
... 1 document(s) restored successfully. 0 document(s) failed to restore.
```

### Use cases of BSON
- **Database storage** — efficient documents and fast queries, with types like ObjectId and Date.
- **Network transfer** — a compact binary format between app and database.
- **Real-time applications** — low overhead, good for games, social media, analytics.

### BSON vs JSON
| JSON | BSON |
|---|---|
| **text**, human-readable | **binary**, machine-friendly |
| few data types | rich types: ObjectId, Date, Binary, int/long, Decimal128 |
| slower to parse and scan | faster to parse and access fields |
| less efficient for database storage | efficient to store and query (MongoDB) |
| bigger for sending over a network (per the source; see my note above) | compact and quick to transfer |
| good for simple data exchange (APIs, config) | good for high-performance and real-time systems |

One line to remember: **BSON = size prefix + typed elements + 0x00; it is how MongoDB stores and sends documents, and it adds the types JSON is missing.**

### One line to remember
**A MongoDB server holds databases, databases hold collections, collections hold BSON documents with a unique `_id` (ObjectId by default); `find(filter)` returns a cursor you iterate or shape, and choosing the right BSON type decides whether your queries match.**

**Practice question 1:** You insert `{ _id: 1, marks: "90" }` and then run `db.results.find({ marks: { $gt: 80 } })`. Nothing comes back. Why?
<details><summary>Answer</summary>

`"90"` is a **string**, and `80` is a **number**. MongoDB compares values of different types by type order, so a string is never `$gt` a number in a query. Store marks as numbers:

```javascript
db.results.drop();
db.results.insertMany([{ _id: 1, marks: "90" }, { _id: 2, marks: 90 }]);
printjson(db.results.find({ marks: { $gt: 80 } }).toArray());
// result: [ { _id: 2, marks: 90 } ]
```
</details>

**Practice question 2:** What are the three parts of an ObjectId, and how do you get its creation time?
<details><summary>Answer</summary>

4-byte **timestamp**, 5-byte **random** value, 3-byte **counter**. Call `getTimestamp()`:

```javascript
printjson(ObjectId("64f1a2b3c4d5e6f789012345").getTimestamp());
// result: ISODate('2023-09-01T08:37:07.000Z')
```
</details>

**Practice question 3:** Write a query for tutorials by Asha **or** Karan that are 60 minutes or longer, showing only the titles, longest first.
<details><summary>Answer</summary>

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops", author: "Asha", minutes: 30 },
  { _id: 2, title: "Trees", author: "Karan", minutes: 90 },
  { _id: 3, title: "Graphs", author: "Asha", minutes: 120 },
  { _id: 4, title: "Tries", author: "Ravi", minutes: 60 }
]);
printjson(db.tutorials.find(
  { author: { $in: ["Asha", "Karan"] }, minutes: { $gte: 60 } },
  { _id: 0, title: 1 }
).sort({ minutes: -1 }).toArray());
// result: [ { title: 'Graphs' }, { title: 'Trees' } ]
```
</details>

**Practice question 4:** Why should you not write `db.students.find().count()` in new code, and what do you use instead?
<details><summary>Answer</summary>

`cursor.count()` and `collection.count()` are **deprecated** (they print a warning and can be inaccurate on sharded clusters). Use `db.students.countDocuments(filter)` for an exact count, or `db.students.estimatedDocumentCount()` for a fast total without a filter.
</details>
