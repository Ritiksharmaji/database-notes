# CRUD Operations
> Source topics: GeeksforGeeks MongoDB tutorial, section 5. Notes are in my own words.

This section is about the four basic actions on data in MongoDB, plus creating and dropping databases and collections, and the main ways to **query** documents.

| Letter | Action | Main mongosh methods |
|---|---|---|
| **C** | Create | `insertOne()`, `insertMany()` (old: `insert()`) |
| **R** | Read | `find()`, `findOne()` + query and projection operators |
| **U** | Update | `updateOne()`, `updateMany()`, `replaceOne()` (old: `update()`) |
| **D** | Delete | `deleteOne()`, `deleteMany()` (old: `remove()`) |
| (combined) | read + write in one atomic step | `findOneAndUpdate()`, `findOneAndReplace()`, `findOneAndDelete()`, `findAndModify()` |
| (structure) | create / drop containers | `use`, `db.createCollection()`, `db.coll.drop()`, `db.dropDatabase()` |

How to run the examples: every ```javascript block below is a complete mongosh script. Save it as `x.js` and run `mongosh --quiet "mongodb://127.0.0.1:27017/<some_test_db>" x.js`. Blocks that start with `// no-run` are syntax templates, shell-only commands, deliberate errors or app code. (my addition)

## ===== MongoDB CRUD Operations (overview) =====
**CRUD** means **C**reate, **R**ead, **U**pdate and **D**elete. These are the four basic things you do with **documents** inside a **collection**.

```
                 +-------------------------------+
                 |        collection: books      |
                 |  { _id, title, author, ... }  |
                 +-------------------------------+
   CREATE  ---->  insertOne / insertMany        (add new documents)
   READ    <----  find / findOne                (get documents back)
   UPDATE  ---->  updateOne / updateMany /      (change documents
                  replaceOne                     that already exist)
   DELETE  ---->  deleteOne / deleteMany        (remove documents)
```

### 1. Create operations
- They **add new documents** to a collection.
- If the collection does **not exist yet**, MongoDB **creates it automatically** on the first insert.
- If you do not give an `_id`, MongoDB **generates a unique `_id`** (an `ObjectId`).
- You can insert **one** document or **many** documents in one call.

### 2. Read operations
- They **fetch documents** from a collection.
- You can **filter** (which documents), **project** (which fields), **sort** and **limit** the result.
- They are how you look at and analyse the stored data.

### 3. Update operations
- They change **one** or **many** documents that match a filter.
- They use **update operators** such as `$set` (set a field), `$inc` (add to a number) and `$unset` (remove a field).
- A document can also be **replaced completely** (`replaceOne()`).

### 4. Delete operations
- They remove documents that match a condition.
- You can remove **one** document or **many** documents.
- With an **empty filter** `{}`, `deleteMany()` removes **every** document in the collection.

### All four in one script
We use a `students` collection. The examples follow the same order as above: create the collection, insert, read, update, replace, delete.

```javascript
db.students.drop();

// C: create the collection explicitly (optional, insert would also create it)
printjson(db.createCollection("students"));
// result: { ok: 1 }

// C: insert one document
printjson(db.students.insertOne({ _id: 1, name: "Asha", age: 20, course: "BCA", year: 1 }));
// result: { acknowledged: true, insertedId: 1 }

// C: insert many documents
printjson(db.students.insertMany([
  { _id: 2, name: "Ravi",  age: 21, course: "BCA", year: 1 },
  { _id: 3, name: "Neha",  age: 19, course: "BSc", year: 1 },
  { _id: 4, name: "Karan", age: 22, course: "BCA", year: 1 }
]));
// result: { acknowledged: true, insertedIds: { '0': 2, '1': 3, '2': 4 } }

// R: read all documents
printjson(db.students.find().toArray());
// result: the 4 documents above (Asha, Ravi, Neha, Karan)

// R: read one document
printjson(db.students.findOne({ name: "Neha" }));
// result: { _id: 3, name: 'Neha', age: 19, course: 'BSc', year: 1 }

// U: update one document (Asha's age)
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 21 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// U: update many documents (everyone moves to year 2)
printjson(db.students.updateMany({}, { $set: { year: 2 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 4, modifiedCount: 4, upsertedCount: 0 }

// U: replace one whole document
printjson(db.students.replaceOne({ _id: 4 }, { name: "Karan Mehta", age: 22, course: "MCA" }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
printjson(db.students.findOne({ _id: 4 }));
// result: { _id: 4, name: 'Karan Mehta', age: 22, course: 'MCA' }   <- 'year' is gone

// D: delete one document
printjson(db.students.deleteOne({ name: "Ravi" }));
// result: { acknowledged: true, deletedCount: 1 }

// D: delete many documents (empty filter = all remaining)
printjson(db.students.deleteMany({}));
// result: { acknowledged: true, deletedCount: 3 }
```

**About `pretty()`:** in the old `mongo` shell, `find().pretty()` printed documents on many lines with indentation. In **mongosh** the output is already formatted, so `pretty()` still exists but changes nothing. (my addition)

One line to remember: **insert = create, find = read, update/replace = update, delete = delete; all work on documents inside a collection.**

## ===== Database, Collection and Document =====
MongoDB is a **document-oriented NoSQL** database. It does not store data in **tables and rows**. It stores **JSON-like documents** in a **flexible** format.

```
   MongoDB server
   ├── database: college              <- container of collections
   │     ├── collection: students     <- group of documents (like a table)
   │     │     ├── { _id: 1, name: "Asha", age: 20 }     <- document (like a row)
   │     │     └── { _id: 2, name: "Ravi", hobbies: [...] }
   │     └── collection: courses
   └── database: library
         └── collection: books
```

- **Database** — a **container for collections**. One server can hold **many databases**, and each database is **isolated** from the others (its own collections, files and permissions).
- **Collection** — the MongoDB version of a **table**. It holds documents. It does **not force a fixed schema**, so two documents in the same collection can have **different fields and data types**.
- **Document** — the smallest unit of data. A set of **field–value pairs** (key–value pairs), like a **row**, but it can also hold **nested documents** and **arrays**. You can add a new field to one document without touching the others.

### BSON and JSON
- Internally MongoDB stores documents as **BSON** ("Binary JSON").
- You **read and write them as JSON-like text**. The drivers and the shell **convert JSON to BSON** for you.
- BSON has more types than JSON, for example `ObjectId`, `Date`, `Int32`, `Int64`, `Decimal128`. (my addition)

### Mapping to relational terms

| Relational (MySQL, PostgreSQL) | MongoDB | Difference |
|---|---|---|
| database | database | same idea |
| table | **collection** | no fixed structure |
| row | **document** | can be nested (sub-documents, arrays) |
| column | **field** (key–value pair) | each document can have its own set of fields |
| primary key | `_id` field | added automatically if you leave it out |

### Example of one document
A single student, written as JSON:

```
{
  "name":   "Priya",
  "age":    20,
  "gender": "Female",
  "dept":   "IT"
}
```

### Example of a collection
A collection is just **many documents grouped together**. Values may repeat (two students called "Arjun" is fine; only `_id` must be unique):

```
[
  { "name": "Arjun", "age": 21, "gender": "Male",   "dept": "IT"  },
  { "name": "Meera", "age": 19, "gender": "Female", "dept": "BBA" },
  { "name": "Arjun", "age": 22, "gender": "Male",   "dept": "History" },
  { "name": "Vikram","age": 20, "gender": "Male",   "dept": "IT", "hostel": true }
]
```

The last document has an extra field `hostel`. That is allowed: this is the **flexible schema**.

One line to remember: **database > collection > document > field; collections do not force a schema.**

## ===== Create a Database and Collection (mongosh) =====
MongoDB is flexible, scalable and fast. It stores data as documents, organised into **databases → collections → documents**. Its schema can change while the app grows, and it supports **horizontal scaling** and **high availability**, so it fits small apps and very large systems.

### Step 1: Create (or switch to) a database
There is **no `CREATE DATABASE` command**. You just **switch** to a name with `use`:

```javascript
// no-run   (shell helper commands, typed in interactive mongosh)
use college        // switch to 'college'; it is created later, on the first write
show dbs           // list databases with their sizes (empty ones are NOT listed)
db                 // print the name of the current database -> college
use library        // switch to another database (same rule: created on first write)
show collections   // list collections in the current database
```

Rules:
1. `use <name>` **switches** to the database. If it already exists, you just move into it.
2. If it does **not** exist, nothing is created yet. The database is **really created (saved on disk) only when you store data** in it — for example the first `insertOne()` or `createCollection()`.
3. So a brand-new empty database **does not appear** in `show dbs`.
4. `db` returns the **name of the active database**.
5. When mongosh starts without a database name, the current database is **`test`**. If you insert without choosing a database, your collections end up in `test`.

The same thing in a runnable script. A script cannot use `use`, so we read the current name with `db.getName()` and check the database list with the `listDatabases` command, **filtered to our own database only** (my addition):

```javascript
db.students.drop();

function isListed() {
  // same information as 'show dbs', but only for the current database
  return db.adminCommand({ listDatabases: 1, nameOnly: true, filter: { name: db.getName() } })
           .databases.length === 1;
}

print(typeof db.getName());        // what 'db' prints in the shell
// result: string   (the name of the current database)

print("listed before insert: " + isListed());
// result: listed before insert: false

db.students.insertOne({ _id: 1, name: "Asha", age: 20 });   // first write creates db + collection

print("listed after insert: " + isListed());
// result: listed after insert: true
```

### Step 2: Create a collection
A **collection** is a group of documents with a flexible schema, similar to a **table**.

**Explicit creation** with `db.createCollection(name)`:

```javascript
db.courses.drop();
db.teachers.drop();

printjson(db.createCollection("courses"));        // creates an EMPTY collection
// result: { ok: 1 }

// Implicit creation: inserting into a collection that does not exist creates it
db.teachers.insertOne({ _id: 1, name: "Mr. Rao", age: 45 });

printjson(db.getCollectionNames().filter(n => n === "courses" || n === "teachers").sort());
// result: [ 'courses', 'teachers' ]
```

- Calling `createCollection()` is **optional**. You need it only when you want **options** such as a capped size or a **validator**. (the options part is my addition)
- Documents in one collection can have **different fields and types**.

### Step 3: Insert documents
**3.1 `insertOne()`** — puts **one** document in. If the collection is missing, it is created.

**3.2 `insertMany()`** — takes an **array** of documents and inserts them in **one operation**. This is faster than calling `insertOne()` again and again, because there are fewer round trips to the server.

```javascript
db.notices.drop();
db.clubs.drop();

printjson(db.notices.insertOne({ title: "Exam timetable out" }));
// result: { acknowledged: true, insertedId: ObjectId(...) }   <- new ObjectId each run

// two documents with DIFFERENT fields, in one call
printjson(db.clubs.insertMany([
  { _id: 1, name: "Coding Club", city: "Pune" },
  { _id: 2, name: "Ravi", age: 21 }
]));
// result: { acknowledged: true, insertedIds: { '0': 1, '1': 2 } }
```

### Step 4: View existing collections
In interactive mongosh, `show collections` lists the collections of the current database. In a script, use `db.getCollectionNames()` (my addition):

```javascript
db.students.drop();
db.courses.drop();
db.students.insertOne({ _id: 1, name: "Neha" });
db.courses.insertOne({ _id: "C1", title: "DBMS" });

printjson(db.getCollectionNames().sort());
// result: [ 'courses', 'students' ]
```

### Best practices for databases and collections
1. **Naming** — use clear, **lowercase** names, with underscores between words, for example `student_data`, `exam_results`.
2. **Indexes** — `_id` is **indexed automatically**. Add indexes on fields you **search often** to make queries faster.
3. **Schema design** — even though the schema is flexible, **plan** your collections so the data stays **consistent**.
4. **Data validation** — you can attach **schema validation** rules to a collection to protect data quality.

A small validation demo (my addition):

```javascript
db.staff.drop();
db.createCollection("staff", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "salary"],
    properties: { salary: { bsonType: "number", minimum: 0 } }
  } }
});

db.staff.insertOne({ _id: 1, name: "Karan", salary: 50000 });     // OK
try {
  db.staff.insertOne({ _id: 2, name: "Meera" });                  // no salary -> rejected
} catch (e) {
  print(e.errmsg);
}
// result: Document failed validation
print(db.staff.countDocuments());
// result: 1
```

One line to remember: **`use` only switches; a database and a collection really appear on the first write (or `createCollection`).**

## ===== Create a Database using MongoDB Compass =====
**MongoDB Compass** is the **free graphical (GUI) tool** for MongoDB. You click instead of typing commands.

What Compass gives you:
- A **visual interface** for managing databases.
- You can **create, query, update and delete** documents with forms and buttons.
- You do **not** need to write complex MongoDB commands.
- Good for people who prefer a GUI, and for quickly **exploring data** without knowing the query syntax well.

Remember the data model behind it: data is stored as **BSON**, shown to you as JSON. A **collection ≈ table**, a **document ≈ row** (but nested), a **field ≈ column** (but more flexible).

### Install Compass
1. Go to the **official MongoDB website** and open the Compass download page.
2. Pick your operating system and click **Download**.
3. **Double-click** the downloaded file to start the installer.
4. The installer runs and finishes in a few seconds.
5. Compass **opens by itself** when installation is done.

On macOS with Homebrew you can also run this (my addition):

```bash
brew install --cask mongodb-compass
```

### Create a database in Compass
1. Open **MongoDB Compass**.
2. Click **Connect** (or "Add new connection") to reach a server.
3. Give the connection string:
   - for **MongoDB Atlas**, paste the string copied from the Atlas dashboard;
   - for a **local server**, use the default `mongodb://localhost:27017`.
4. In the left sidebar, find **Databases** and click the **plus (+)** sign next to it.
5. A popup opens and asks for **two names**: a **database name** and a **collection name**. (Compass needs both, because an empty database cannot exist.)
6. Type them, for example database `campus` and collection `departments`.
7. Click **Create Database**. The database now appears in the sidebar.
8. Open the collection, click **ADD DATA** → **Insert document**.
9. An **Insert Document** popup appears.
10. Type or paste one document (or an array of documents), then click **Insert**.

```
 +-------------------- Compass ---------------------+
 | Databases (+)        | campus.departments        |
 |  ├─ admin            |  [ADD DATA v]  [EXPORT]   |
 |  ├─ campus  <- new   |   ├─ Import JSON or CSV   |
 |  │   └─ departments  |   └─ Insert document  <-- |
 |  └─ local            |                           |
 +--------------------------------------------------+
```

The same result in mongosh would be `use campus` followed by `db.departments.insertOne({...})`. (my addition)

One line to remember: **in Compass you create a database and its first collection together, then add documents with ADD DATA → Insert document.**

## ===== Drop a Collection =====
**Dropping** a collection **permanently removes** the collection, **all its documents** and **all its indexes**. Method: `db.<collection>.drop()`.

- It **cannot be undone**. Use it with care.
- Typical uses: removing **old data** you no longer need, or **restructuring** a database.

### What happens during a drop
- MongoDB takes an **exclusive lock** on that collection while dropping it. Other operations on the same collection **wait** until the drop is done.
- Any open **change stream** on that collection receives a **`drop` event and then an `invalidate` event**, and the stream closes.

### Syntax
```javascript
// no-run   (syntax template)
db.collection_name.drop({ writeConcern: <document> })
```

| Part | Meaning |
|---|---|
| `writeConcern` | **optional**; overrides the default write concern for this one drop |
| return value | `true` in mongosh 2.x when it finishes (older shells/drivers may return a status document like `{ ok: 1 }`, or `false` if there was nothing to drop) |

### Behaviour
1. **Irreversible** — all data in the collection is lost.
2. **Exclusive lock** — other operations on it are blocked until it finishes.
3. **Indexes go too** — every index on the collection is deleted.
4. **System collections** — collections whose names start with `system.` are internal. You must not drop them; MongoDB refuses for most of them.
5. **Missing collection** — dropping a collection that does not exist is **not an error**.

### Examples
```javascript
db.students.drop();
db.teachers.drop();
db.students.insertMany([{ _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }]);
db.students.createIndex({ name: 1 });
db.teachers.insertOne({ _id: 1, name: "Mrs. Iyer" });

print(db.students.getIndexes().length);      // _id_ and name_1
// result: 2

// Example 1: drop the students collection (documents + indexes)
printjson(db.students.drop());
// result: true

// Example 2: drop the teachers collection
printjson(db.teachers.drop());
// result: true

printjson(db.getCollectionNames().filter(n => n === "students" || n === "teachers"));
// result: []

// dropping again (collection no longer exists) is not an error in MongoDB 9
printjson(db.students.drop());
// result: true

// with an explicit write concern
db.logs.insertOne({ msg: "temp" });
printjson(db.logs.drop({ writeConcern: { w: 1 } }));
// result: true
```

### Demo: the change stream sees the drop (my addition)
Change streams need a **replica set**, so this block runs against the 27018 replica set.

```javascript
// replset
db.orders.drop();
db.orders.insertOne({ _id: 1, item: "pen" });

const stream = db.orders.watch();       // start watching the collection
db.orders.drop();

const seen = [];
while (seen.length < 2) {
  const ev = stream.tryNext();
  if (ev) seen.push(ev.operationType);
}
printjson(seen);
// result: [ 'drop', 'invalidate' ]
printjson(stream.isClosed());
// result: true
```

One line to remember: **`drop()` deletes the collection, its documents and its indexes — forever.**

## ===== Drop a Database =====
**Dropping a database** permanently deletes the database and **every collection and document inside it**. Method: `db.dropDatabase()`.

- **Irreversible** — there is no undo.
- Useful to **clean up** unused or test databases.
- Needs **care**, because data is lost.

Quick reminder of the model: MongoDB stores **BSON documents**; collections have a **flexible schema**; it **scales horizontally**; it is built for **fast queries**. A database groups related collections, and one server can hold many databases.

### Why would you drop a database?
1. **Data clean-up and performance**
   - removes clutter that makes management and operations slower;
   - frees disk space taken by old or unused data;
   - may help performance indirectly (less data to back up, cache and scan), depending on the workload.
2. **Development and testing**
   - reset the environment before a fresh test run;
   - remove the temporary data that piles up after many runs;
   - start clean, so old settings do not affect new tests.
3. **Security and compliance**
   - permanently remove **sensitive** data;
   - help meet privacy laws such as **GDPR** (EU), **HIPAA** (US health data) and **CCPA** (California);
   - stop anyone from reading old or confidential data.
4. **Storage management**
   - unused databases still use **disk space** and cost money;
   - they add **admin work**;
   - they make **backup and restore slower** because there is more data.

### Steps (interactive mongosh)
```javascript
// no-run   (interactive shell helpers; never drop a database you are not sure about)
show dbs                 // Step 1: list databases and sizes (empty ones are hidden)
db                       //         check which database you are in now
use old_testdb           // Step 2: switch to the database you want to delete
db.dropDatabase()        // Step 3: drop it
// { ok: 1, dropped: 'old_testdb' }
show dbs                 // Step 4: verify - old_testdb is no longer listed
```

`db.dropDatabase()` always drops the **current** database:
- If you never ran `use`, the current database is **`test`**, so `test` is what gets dropped.
- To delete a database you are **not** in, first switch to it with `use <name>`, then drop.
- Other databases on the same server are **not affected**.

The output has two fields: **`ok: 1`** (success) and **`dropped`** (the name of the database that was removed).

### Runnable version on the current database
This script creates two collections in the **current** test database, drops the whole database, and checks that it is gone:

```javascript
db.students.drop();
db.courses.drop();
db.students.insertOne({ _id: 1, name: "Asha" });
db.courses.insertOne({ _id: 1, title: "DBMS" });

function isListed() {
  return db.adminCommand({ listDatabases: 1, nameOnly: true, filter: { name: db.getName() } })
           .databases.length === 1;
}
print("before: " + isListed());
// result: before: true

const res = db.dropDatabase();
print(res.ok + " " + (res.dropped === db.getName()));
// result: 1 true        (the real output is { ok: 1, dropped: '<current db name>' })

print("after: " + isListed());
// result: after: false
print(db.students.countDocuments());
// result: 0
```

### Precautions before dropping
1. **Back up** first if the data may be needed later, for example with `mongodump`.
2. **Check the name** of the current database (`db`) before you run `db.dropDatabase()`.
3. **Permissions** — your user needs a role that allows `dropDatabase` (for example `dbAdmin` on that database, or a cluster admin role).

```bash
# back up one database to a folder before dropping it (my addition: example names)
mongodump --uri="mongodb://127.0.0.1:27017" --db=old_testdb --out=./backup-before-drop
```

One line to remember: **`db.dropDatabase()` deletes the database you are currently in, with all its collections — check `db` first.**

## ===== insert() Method (deprecated) =====
`insert()` was the **old** way to add **one or many** documents. If no `_id` is given, one is generated.

Key points:
- Adds **one document** or an **array** of documents.
- Generates `_id` automatically if you leave it out.
- If you give your own `_id`, it must be **unique**.
- Can be used inside **multi-document transactions**.
- **Deprecated in mongosh.** Use **`insertOne()`** or **`insertMany()`** instead. In mongosh 2.x it still runs but prints `DeprecationWarning: Collection.insert() is deprecated. Use insertOne, insertMany, or bulkWrite.` (the exact warning is my addition)

### Syntax (old form)
```javascript
// no-run   (deprecated method)
db.collection_name.insert(
  <document or [document1, document2, ...]>,
  { writeConcern: <document>, ordered: <boolean> }
)
```

| Parameter | Meaning |
|---|---|
| document | one document, or an array of documents (key–value pairs, like JSON objects) |
| `writeConcern` | optional; only when you want something other than the default write concern |
| `ordered` | optional; `true` (default) = insert in order and **stop at the first error**; `false` = unordered, keep going after an error |

**Return type:** in the old shell, a single insert returned a **`WriteResult`** and an array returned a **`BulkWriteResult`**. In mongosh it returns `{ acknowledged, insertedIds }`. (mongosh part is my addition)

### The old examples
```javascript
// no-run   (deprecated: same data as the modern block below)
db.marks.insert({ name: "Asha", marks: 480 })                        // 1: no _id -> generated
db.marks.insert([ { name: "Ravi", marks: 520 },                     // 2: many documents
                  { name: "Neha", marks: 410 },
                  { name: "Karan", marks: 455 } ])
db.marks.insert({ _id: 102, name: "Meera", marks: 390 })             // 3: own _id
```

### The same with modern methods
```javascript
db.marks.drop();

// Example 1: one document without _id -> MongoDB generates an ObjectId
const r1 = db.marks.insertOne({ name: "Asha", marks: 480 });
print(r1.insertedId instanceof ObjectId);
// result: true

// Example 2: several documents, each gets its own ObjectId
const r2 = db.marks.insertMany([
  { name: "Ravi",  marks: 520 },
  { name: "Neha",  marks: 410 },
  { name: "Karan", marks: 455 }
]);
print(Object.keys(r2.insertedIds).length);
// result: 3

// Example 3: own _id
printjson(db.marks.insertOne({ _id: 102, name: "Meera", marks: 390 }));
// result: { acknowledged: true, insertedId: 102 }

// the same _id again -> duplicate key error
try {
  db.marks.insertOne({ _id: 102, name: "Vikram", marks: 300 });
} catch (e) {
  print(e.code + " " + e.errmsg.split(" dup key")[0]);
}
// result: 11000 E11000 duplicate key error collection: <db>.marks index: _id_
```

### Behaviours of insert (also true for insertOne/insertMany)
**1. Write concern** — tells MongoDB **how much confirmation** you want before the write counts as done.
- Default: acknowledged once the **primary** has the write.
- Set it as an option, for example `{ writeConcern: { w: 1, j: true } }`.
- `w: 1` → acknowledged after the **primary** confirms.
- `j: true` → acknowledged only after the write is in the **on-disk journal**.

**2. Collection creation**
- **Implicit**: inserting into a missing collection creates it (the usual way).
- **Explicit**: `db.createCollection()` first, then insert (less common; used when you need options).

**3. The `_id` field**
- It is the **primary key** of the document.
- It must be **unique** in the collection.
- It is **generated** (an `ObjectId`) if you leave it out.
- A **duplicate** `_id` gives an **error** (code `11000`).

```javascript
db.visitors.drop();
db.guests.drop();

// write concern: primary confirms + journaled
printjson(db.visitors.insertOne({ _id: 1, name: "Priya", age: 25 }, { writeConcern: { w: 1, j: true } }));
// result: { acknowledged: true, insertedId: 1 }

// explicit creation, then insert
db.createCollection("guests");
printjson(db.guests.insertOne({ _id: 1, name: "Arjun", age: 30 }));
// result: { acknowledged: true, insertedId: 1 }
```

One line to remember: **`insert()` is old — use `insertOne()` for one document and `insertMany()` for an array.**

## ===== insertOne() Method =====
`insertOne()` adds **exactly one** document per call.

- Values can be any BSON type: strings, numbers, arrays, nested documents, dates...
- It returns the new document's **`_id`**.
- If the collection does not exist, it is **created**.

### Syntax
```javascript
// no-run   (syntax template)
db.collection_name.insertOne(<document>, { writeConcern: <document> })
```

| Part | Meaning |
|---|---|
| `collection_name` | the target collection (created automatically if missing) |
| `<document>` | the document to insert, as key–value pairs |
| `writeConcern` | optional; your own write guarantee (for example "confirmed by a majority of nodes") |

### Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` if the write was acknowledged (it is `false` only with `w: 0`) |
| `insertedId` | the `_id` of the new document |

### Examples
```javascript
db.results.drop();

// Example 1: no _id -> MongoDB creates a unique ObjectId
const a = db.results.insertOne({ name: "Neha", marks: 410 });
print(a.acknowledged + " " + a.insertedId.constructor.name);
// result: true ObjectId

// Example 2: own _id (any unique value, here a string)
printjson(db.results.insertOne({ _id: "STU102", name: "Ravi", marks: 260 }));
// result: { acknowledged: true, insertedId: 'STU102' }

// Example 3: custom write concern
printjson(db.results.insertOne(
  { _id: "STU103", name: "Meera", marks: 420 },
  { writeConcern: { w: 1, j: true, wtimeout: 5000 } }
));
// result: { acknowledged: true, insertedId: 'STU103' }

// a document with an array and a nested document
printjson(db.results.insertOne({
  _id: "STU104", name: "Karan",
  subjects: ["DBMS", "OS"],
  address: { city: "Pune", pin: "411001" }
}));
// result: { acknowledged: true, insertedId: 'STU104' }
```

### Write concern options
| Option | Meaning |
|---|---|
| `w` | how many nodes must confirm the write (`1`, `2`, ... or `"majority"`) |
| `j` | `true` = the write must be in the **journal** on disk |
| `wtimeout` | maximum time (ms) to wait for that confirmation |

`w: 1` waits for **one** node (the primary). To wait for several nodes you need a **replica set** and `w: 2` or `w: "majority"`. (my addition)

### Common errors
1. **Duplicate `_id`** → a **duplicate key error** (E11000). The driver class is often called `MongoServerError` with `code: 11000` (some drivers call it `DuplicateKeyError`).
2. **Write concern error** → the write concern could not be met (for example not enough nodes, or `wtimeout` passed).

```javascript
db.results.drop();
db.results.insertOne({ _id: "STU102", name: "Ravi" });
try {
  db.results.insertOne({ _id: "STU102", name: "Someone else" });
} catch (e) {
  print("caught " + e.name + ", code " + e.code);
}
// result: caught MongoServerError, code 11000
```

A write concern that cannot be met. On a **standalone** server, asking for 2 nodes fails at once (run by hand):

```javascript
// no-run   (deliberate error on the standalone server)
db.results.insertOne({ name: "Asha" }, { writeConcern: { w: 2, wtimeout: 1000 } })
// MongoServerError: cannot use 'w' > 1 when a host is not replicated
```

One line to remember: **`insertOne()` adds one document and returns `{ acknowledged, insertedId }`.**

## ===== insertMany() Method =====
`insertMany()` inserts **many documents in one operation**.

- It adds many documents at once.
- It is usually **faster** than many single inserts (fewer network round trips). How much faster depends on batch size, network and workload.
- Good for **large data loads**.

### Syntax
```javascript
// no-run   (syntax template)
db.collection_name.insertMany(
  [ <document1>, <document2>, ... ],
  { writeConcern: <document>, ordered: <boolean> }
)
```

| Parameter | Meaning |
|---|---|
| array of documents | **required** |
| `writeConcern` | optional; overrides the default |
| `ordered` | optional; `true` (default) = insert in order, **stop at first error**; `false` = **unordered**, continue after errors |

### Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` when the write concern is acknowledged, `false` with `w: 0` |
| `insertedIds` | object: array position → `_id` of each inserted document |

### Examples
```javascript
db.students.drop();

// Example 1: three documents, no _id -> three ObjectIds
const r = db.students.insertMany([
  { name: "Asha",  age: 20 },
  { name: "Ravi",  age: 21 },
  { name: "Neha",  age: 19 }
]);
print(Object.keys(r.insertedIds).join(","));
// result: 0,1,2

// Example 2: own _id values
printjson(db.students.insertMany([
  { _id: "stu200", name: "Karan", age: 22 },
  { _id: "stu201", name: "Meera", age: 20 }
]));
// result: { acknowledged: true, insertedIds: { '0': 'stu200', '1': 'stu201' } }

print(db.students.countDocuments());
// result: 5
```

### Error handling
A bulk insert can fail with a **bulk write error** (in mongosh / Node: `MongoBulkWriteError`), for example because of a **duplicate `_id`**. Things to watch:

1. **Duplicate key errors** — do not repeat values in `_id` or other **unique** fields. Use `{ ordered: false }` if you want the **other** documents to still be inserted.
2. **Validation errors** — documents must pass the collection's **schema validation** rules.
3. **Network problems** — add **retry logic** for short network failures.
4. **Error details** — read the error object (`writeErrors`, each with an `index` and a message) to see **which** document failed and why.

Catching it in mongosh (my addition: shows ordered vs unordered side by side):

```javascript
db.students.drop();
db.students.insertOne({ _id: "stu201", name: "Meera" });   // already there

// ORDERED (default): stops at the first error
try {
  db.students.insertMany([
    { _id: "stu202", name: "Priya" },
    { _id: "stu201", name: "Duplicate" },   // error here
    { _id: "stu203", name: "Arjun" }        // never tried
  ]);
} catch (e) {
  print(e.name + " inserted=" + e.result.insertedCount + " failedIndex=" + e.writeErrors[0].index);
}
// result: MongoBulkWriteError inserted=1 failedIndex=1
printjson(db.students.find({}, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'stu201' }, { _id: 'stu202' } ]
```

The same pattern in a Node.js app (driver code, not a mongosh script):

```javascript
// no-run   (Node.js driver code)
const docs = [ { _id: "stu204", name: "Vikram" }, { _id: "stu201", name: "Dup" } ];

students.insertMany(docs, { ordered: false })
  .then(result => console.log("Inserted:", result.insertedCount))
  .catch(err => {
    if (err.name === "MongoBulkWriteError") {
      for (const we of err.writeErrors) {
        console.log(`Document at index ${we.index} failed: ${we.errmsg}`);
      }
    } else {
      console.error("Unexpected error:", err);
    }
  });
```

### Unordered inserts
With `ordered: false`:
- MongoDB **keeps inserting** the rest even if some documents fail.
- One bad document does **not stop** the whole batch.
- Very useful for **bulk loads** where a few duplicates are expected.
- At the end you still get an error that lists the failed documents. (my addition)

```javascript
db.students.drop();
db.students.insertOne({ _id: "stu201", name: "Meera" });

try {
  db.students.insertMany([
    { _id: "stu203", name: "Arjun" },
    { _id: "stu201", name: "Duplicate" },   // fails
    { _id: "stu206", name: "Priya" }        // still inserted
  ], { ordered: false });
} catch (e) {
  print("inserted=" + e.result.insertedCount + " errors=" + e.writeErrors.length);
}
// result: inserted=2 errors=1
printjson(db.students.find({}, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'stu201' }, { _id: 'stu203' }, { _id: 'stu206' } ]
```

One line to remember: **`insertMany()` is ordered by default (stops at the first error); `ordered: false` skips bad documents and keeps going.**

## ===== update() Method (deprecated) =====
Update operations **change** existing documents with **update operators** such as `$set` and `$inc`. The `_id` never changes.

- It could change **one** or **many** documents.
- `update()` is **deprecated**. Use **`updateOne()`** (one document) or **`updateMany()`** (all matches) instead. mongosh 2.x still runs it but prints a deprecation warning.
- With the old method you needed **`multi: true`** to update **all** matching documents; by default only the first match changed.

### Syntax (old form)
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

### Examples (with the modern methods)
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

## ===== updateOne() Method =====
`updateOne()` changes the **first document that matches** the filter. Other documents are not touched, even if they also match.

### Syntax
```javascript
// no-run   (syntax template)
db.collection.updateOne(
  <filter>,
  <update>,
  { upsert, writeConcern, collation, arrayFilters, hint }
)
```

| Parameter | Meaning |
|---|---|
| `filter` | which document to change (first match) |
| `update` | the change: an **update document** with operators (`$set`, `$inc`...) **or** an **aggregation pipeline** (array of stages) |
| `upsert` | default `false`; `true` = insert a new document if nothing matches |
| `writeConcern` | overrides the default write concern |
| `collation` | language rules for string comparison |
| `arrayFilters` | which array elements to change |
| `hint` | which index to use (available since MongoDB 4.2.1) |

### Return value
| Field | Meaning |
|---|---|
| `matchedCount` | how many documents matched (0 or 1) |
| `modifiedCount` | how many were really changed (0 if the new value equals the old one) |
| `upsertedId` | `_id` of the inserted document after an upsert — **mongosh shows it as `insertedId`** (my addition) |
| `upsertedCount` | 1 if an upsert inserted a document (my addition) |
| `acknowledged` | `true` unless the write concern is `w: 0` |

### Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Arjun", age: 20 },
  { _id: 2, name: "Ravi",  age: 21 },
  { _id: 3, name: "Ravi",  age: 23 },
  { _id: 4, name: "Neha",  age: 19 }
]);

// Example 1: change a number
db.students.updateOne({ name: "Arjun" }, { $set: { age: 25 } });

// Example 2: change a string - only the FIRST "Ravi" (_id 2) changes
db.students.updateOne({ name: "Ravi" }, { $set: { name: "Ravindra" } });

// Example 3: add a new field (it did not exist before)
db.students.updateOne({ name: "Neha" }, { $set: { class: 3 } });

// Example 4: update operator expression ($set again, on age)
db.students.updateOne({ name: "Neha" }, { $set: { age: 25 } });

// Example 5: aggregation pipeline - add 1 to the stored age (25 -> 26)
db.students.updateOne({ name: "Neha" }, [ { $set: { age: { $add: ["$age", 1] } } } ]);

printjson(db.students.find().toArray());
// result: [
//   { _id: 1, name: 'Arjun', age: 25 },
//   { _id: 2, name: 'Ravindra', age: 21 },
//   { _id: 3, name: 'Ravi', age: 23 },
//   { _id: 4, name: 'Neha', age: 26, class: 3 }
// ]

// Example 6: upsert - "Priya" does not exist, so she is inserted
printjson(db.students.updateOne({ name: "Priya" }, { $set: { age: 28 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }
printjson(db.students.findOne({ name: "Priya" }, { _id: 0 }));
// result: { name: 'Priya', age: 28 }    <- the filter field + the $set field
```

**Field names are case-sensitive** (my addition): `{ name: "Neha" }` and `{ Name: "Neha" }` are different filters. A filter on a field that no document has simply matches nothing (`matchedCount: 0`).

### `hint` and `collation` with updateOne (my addition)
```javascript
db.students.drop();
db.students.insertMany([ { _id: 1, name: "Meera", age: 20 }, { _id: 2, name: "Vikram", age: 22 } ]);
db.students.createIndex({ name: 1 });

// use the name_1 index on purpose
printjson(db.students.updateOne({ name: "Meera" }, { $inc: { age: 1 } }, { hint: "name_1" }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// case-insensitive match: strength 2 ignores upper/lower case
printjson(db.students.updateOne({ name: "vikram" }, { $set: { age: 23 } },
                                { collation: { locale: "en", strength: 2 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
```

One line to remember: **`updateOne()` changes only the first match; `$set` can also add new fields; `upsert: true` inserts when nothing matches.**

## ===== updateMany() Method =====
`updateMany()` changes **all documents that match** the filter, in one operation.

- Options: `upsert`, `writeConcern`, `collation`, `arrayFilters`, `hint`.
- Can be used inside **multi-document transactions**.
- Accepts an **aggregation pipeline** as the update, for complex changes.
- Each **single document** is updated **atomically** (but the whole set of documents is **not** one atomic unit — see the note below).

### Syntax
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

### Behaviour
| Point | Meaning |
|---|---|
| **Bulk update** | every match is updated by one call |
| **Efficient** | less network traffic than many separate updates |
| **Flexible options** | write concern, collation and more |
| **Atomic per document** | each document is either fully updated or not; if the server stops halfway, some documents may be updated and others not (my addition) |
| **Pipelines** | can compute new values from existing fields |
| **Index choice** | `hint` forces an index |

### Examples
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

## ===== Replace Documents (replaceOne) =====
`replaceOne()` replaces the **whole** first matching document with a new one.

- It swaps the **entire** document — fields you do not repeat are **lost**. Only `_id` is kept.
- `updateOne()` changes **only the fields you name**; `replaceOne()` changes **everything**.
- It supports **upsert** (insert when nothing matches).
- It returns a **result object**, not the document. If you need the document back, use **`findOneAndReplace()`**.

### Syntax
```javascript
// no-run   (syntax template)
db.collection.replaceOne(
  <filter>,
  <replacementDocument>,
  { upsert, writeConcern, collation, hint }
)
```

| Parameter | Meaning |
|---|---|
| `filter` | finds the **first** document to replace |
| `replacementDocument` | the new document; **no update operators** allowed (`$set`, `$inc`... are rejected) |
| `upsert` | optional, default `false` |
| `writeConcern` | optional acknowledgement level |
| `collation` | optional string comparison rules |
| `hint` | optional index to use |

### Return value
`acknowledged`, `matchedCount`, `modifiedCount`, and the upserted `_id` (shown as `insertedId` in mongosh) when an upsert inserted a document.

### Examples
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  age: 30, branch: "IT",  dept: "Dev",    joiningYear: 2020 },
  { _id: 2, name: "Meera", age: 26, branch: "ECE", dept: "QA",     joiningYear: 2021 },
  { _id: 3, name: "Ravi",  age: 28, branch: "ME",  dept: "Design", joiningYear: 2019 }
]);

// Example 1: empty filter -> replaces the FIRST document (here Asha!)
printjson(db.employees.replaceOne({}, { name: "Vikram", age: 27, branch: "EEE", dept: "HR", joiningYear: 2024 }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Example 2: replace the document that matches a filter
db.employees.replaceOne({ name: "Meera" }, { name: "Meera", age: 27, branch: "CSE", dept: "Designing" });

printjson(db.employees.find().toArray());
// result: [
//   { _id: 1, name: 'Vikram', age: 27, branch: 'EEE', dept: 'HR', joiningYear: 2024 },
//   { _id: 2, name: 'Meera', age: 27, branch: 'CSE', dept: 'Designing' },     <- joiningYear lost
//   { _id: 3, name: 'Ravi', age: 28, branch: 'ME', dept: 'Design', joiningYear: 2019 }
// ]

// upsert (my addition): nobody called Priya -> she is inserted
printjson(db.employees.replaceOne({ name: "Priya" }, { name: "Priya", age: 24, dept: "Dev" }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }
```

Warnings:
1. An **empty filter** `{}` replaces **some** document (the first in natural order). This can easily hit the **wrong** document.
2. Any field **missing** from the replacement **disappears** (Meera lost `joiningYear`).

Deliberate error: operators inside a replacement (run by hand):

```javascript
// no-run   (deliberate error)
db.employees.replaceOne({ _id: 2 }, { $set: { age: 30 } })
// MongoInvalidArgumentError: Replacement document must not contain atomic operators
```

And the opposite mistake — a plain document given to `updateOne()`:

```javascript
// no-run   (deliberate error)
db.employees.updateOne({ _id: 2 }, { age: 30 })
// MongoInvalidArgumentError: Update document requires atomic operators
```

One line to remember: **`replaceOne()` keeps only `_id` and swaps in the new document; no `$` operators allowed.**

## ===== deleteOne() Method =====
`deleteOne()` removes **one** document — the **first** that matches the filter.

- Only the first match is removed, so a **precise filter** decides what is deleted.
- Useful for **selective clean-up** of old or wrong data.
- Works with **query operators** (`$lt`, `$in`...) for complex conditions.

### Syntax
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

### Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` if the write was acknowledged (false with `w: 0`) |
| `deletedCount` | how many documents were deleted (0 or 1) |

### Examples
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

### Common errors and fixes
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

### Important points
1. **Use specific filters**; avoid `{}` unless you really want "delete the first document".
2. **Test with `findOne()` first**, using the same filter.
3. **Index** the fields you filter on often.
4. Use a **write concern** for important deletes.

One line to remember: **`deleteOne()` deletes only the first match — check the filter with `findOne()` before you delete.**

## ===== deleteMany() Method =====
`deleteMany()` removes **all documents** that match the filter — the tool for **bulk deletes**.

- Deletes every match.
- Returns how many were deleted.
- Old versions did not allow it on **capped collections**; MongoDB 5.0+ does (my addition).
- Supports `writeConcern` and `collation` (and `hint`, my addition).

### Syntax
```javascript
// no-run   (syntax template)
db.collection.deleteMany(<filter>, { writeConcern, collation })
```

| Parameter | Meaning |
|---|---|
| `filter` | which documents; **`{}` deletes all documents** |
| `writeConcern` | write concern for this delete |
| `collation` | string comparison rules |

### Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` by default; `false` with `w: 0` |
| `deletedCount` | number of deleted documents (0 or more) |

### Examples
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

### deleteMany({}) vs drop()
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

### Best practices
1. **Always give a filter** — `{}` wipes the whole collection.
2. **Index** the filter field so the delete finds documents faster.
3. Run **`find()` with the same filter** first to see what will be deleted (or `countDocuments(filter)`).
4. Use a **write concern** for critical deletes.
5. Use **collation** when you need, for example, case-insensitive matching.

One line to remember: **`deleteMany({})` empties a collection but keeps it and its indexes; `drop()` removes everything.**

## ===== find() Method =====
`find()` returns the documents that match a filter. It supports **filters**, **projection** and **options**, and it can use **indexes**.

Key features:
- **Query operators** — comparison (`$gt`...), logical (`$or`...), element (`$exists`...) and more.
- **Field selection (projection)** — include or exclude fields so less data travels over the network.
- **Index use** — the query planner may use an index (for example the default `_id` index) to answer faster.

### Syntax
```javascript
// no-run   (syntax template)
db.collection_name.find(selection_criteria, projection, options)
```

| Part | Meaning |
|---|---|
| `db.collection_name` | the collection in the **current** database (`db`) |
| `selection_criteria` | filter document; `{}` or nothing = **all** documents |
| `projection` | which fields to include (`1`) or exclude (`0`) |
| `options` | extra settings such as `sort`, `limit`, `skip` |

`find()` returns a **cursor**, not an array. Interactive mongosh prints the first 20 documents and lets you type `it` for more. In a script, use `.toArray()` or loop with `.forEach()`. (my addition)

### Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", age: 18, score: { math: 90, science: 85 } },
  { _id: 2, name: "Ravi", age: 20, score: { math: 70, science: 75 } },
  { _id: 3, name: "Neha", age: 18, score: { math: 88, science: 92 } }
]);

// Example 1: all documents
print(db.students.find().toArray().length);
// result: 3

// Example 2: equality condition
printjson(db.students.find({ age: 18 }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Example 3: match a whole nested document (exact, same field order)
printjson(db.students.find({ score: { math: 70, science: 75 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]

// Example 4: projection - hide the score field
printjson(db.students.find({}, { score: 0 }).toArray());
// result: [ { _id: 1, name: 'Asha', age: 18 }, { _id: 2, name: 'Ravi', age: 20 }, { _id: 3, name: 'Neha', age: 18 } ]

// Example 5: sort by age ascending (ties keep no guaranteed order, so add name)
printjson(db.students.find({}, { _id: 0, name: 1, age: 1 }).sort({ age: 1, name: 1 }).toArray());
// result: [ { name: 'Asha', age: 18 }, { name: 'Neha', age: 18 }, { name: 'Ravi', age: 20 } ]

// Example 6: limit to 2 documents
print(db.students.find().limit(2).toArray().length);
// result: 2

// options as the 3rd argument (same as chaining .sort().skip().limit()) (my addition)
printjson(db.students.find({}, { _id: 0, name: 1 }, { sort: { name: -1 }, skip: 1, limit: 1 }).toArray());
// result: [ { name: 'Neha' } ]

// looping over a cursor (my addition)
db.students.find({ age: { $gt: 18 } }).forEach(doc => print(doc.name + " is " + doc.age));
// result: Ravi is 20
```

One line to remember: **`find(filter, projection)` returns a cursor; chain `sort()`, `skip()`, `limit()` on it.**

## ===== findOne() Method =====
`findOne()` returns **one** document — the first that matches. Use it when you need **only one** result.

- Returns **one** document. **Which** one is not guaranteed if many match (natural order); `findOne()` has **no sort**, so use `find().sort(...).limit(1)` if order matters. (the workaround is my addition)
- Returns **`null`** when nothing matches.
- Supports **projection**.
- Less work than `find()` when you only need one document.
- Unlike `find()`, it returns the **document itself**, not a cursor. (my addition)

### Syntax
```javascript
// no-run   (syntax template)
db.collection.findOne(query, projection)
```

| Part | Meaning |
|---|---|
| `query` | the filter; `{}` matches any document |
| `projection` | optional; include / exclude fields |

### Examples
```javascript
db.coders.drop();
db.coders.insertMany([
  { _id: 1, name: "Priya",  language: "C++" },
  { _id: 2, name: "Arjun",  language: "Python" },
  { _id: 3, name: "Vikram", language: "Python" }
]);

// Example 1: empty query -> the first document
printjson(db.coders.findOne({}));
// result: { _id: 1, name: 'Priya', language: 'C++' }

// Example 2: by a field value
printjson(db.coders.findOne({ name: "Arjun" }));
// result: { _id: 2, name: 'Arjun', language: 'Python' }

// Example 3: include only some fields (and hide _id)
printjson(db.coders.findOne({ name: "Vikram" }, { _id: 0, name: 1, language: 1 }));
// result: { name: 'Vikram', language: 'Python' }

// Example 4: exclude one field
printjson(db.coders.findOne({ name: "Priya" }, { _id: 0 }));
// result: { name: 'Priya', language: 'C++' }

// Example 5: keep the result in a variable; two Python coders, the first one is returned
const coder = db.coders.findOne({ language: "Python" });
print(coder.name);
// result: Arjun

// no match -> null
printjson(db.coders.findOne({ language: "Rust" }));
// result: null

// "first by some order" (my addition)
printjson(db.coders.find({ language: "Python" }).sort({ name: -1 }).limit(1).toArray()[0]);
// result: { _id: 3, name: 'Vikram', language: 'Python' }
```

One line to remember: **`findOne()` gives one document or `null` — no cursor, no sort.**

## ===== Query Embedded Documents =====
An **embedded document** is a document **inside** another document. Related data lives **in one record**, so you do not need joins.

- Related fields are **grouped** in one document.
- You avoid **joins** across collections.
- Reads can be **faster** (one document read instead of several), depending on data size and access pattern.
- You can query **nested fields directly**.

Query embedded documents with the normal `find(filter, projection)`. Both arguments are optional; it returns a **cursor**.

```
   student document
   +-------------------------------------------+
   | _id: 1                                    |
   | name:   { first, middle, last }   <------ embedded document
   | branch: "CSE"                             |
   | course: { title, mode, fee }      <------ embedded document
   +-------------------------------------------+
```

### Sample data and all examples
```javascript
db.learners.drop();
db.learners.insertMany([
  { _id: 1, name: { first: "Asha",  middle: "K", last: "Rao"   }, branch: "CSE",
    course: { title: "Java Backend", mode: "online", fee: 12000 } },
  { _id: 2, name: { first: "Ravi",  middle: "S", last: "Patil" }, branch: "ECE",
    course: { title: "Data Science", mode: "offline", fee: 15000 } },
  { _id: 3, name: { first: "Neha",  middle: "R", last: "Shah"  }, branch: "CSE",
    course: { title: "GATE Prep",    mode: "online", fee: 8000 } }
]);

// Example 1: match a WHOLE embedded document - exact fields, exact order
printjson(db.learners.find({ name: { first: "Asha", middle: "K", last: "Rao" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]

// ... a missing field or a different order does NOT match
print(db.learners.countDocuments({ name: { first: "Asha", last: "Rao" } }));
// result: 0
print(db.learners.countDocuments({ name: { last: "Rao", middle: "K", first: "Asha" } }));
// result: 0

// Example 2: dot notation - one field inside the embedded document
printjson(db.learners.find({ "course.title": "Java Backend" }, { _id: 0, "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha' } } ]

// Example 3.1: $in - first name is Asha OR Neha
printjson(db.learners.find({ "name.first": { $in: ["Asha", "Neha"] } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// Example 3.2: $and - both conditions must be true
printjson(db.learners.find({ $and: [ { "course.title": "GATE Prep" }, { "name.first": "Neha" } ] }, { _id: 1 }).toArray());
// result: [ { _id: 3 } ]

// Example 4: projection on nested fields - only first and last name of CSE students
printjson(db.learners.find({ branch: "CSE" }, { _id: 0, "name.first": 1, "name.last": 1 }).toArray());
// result: [ { name: { first: 'Asha', last: 'Rao' } }, { name: { first: 'Neha', last: 'Shah' } } ]

// comparison on a nested number (my addition)
printjson(db.learners.find({ "course.fee": { $gte: 12000 } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]
```

**Why does Example 1 need the exact order?** A filter like `{ name: {...} }` compares the **whole embedded document** byte by byte (as BSON). Dot notation (`"name.first"`) does not care about order or other fields, so it is usually what you want. (explanation is my addition)

The two `$and` conditions are on different fields, so they could also be written as one object: `{ "course.title": "GATE Prep", "name.first": "Neha" }` (implicit AND). (my addition)

### Best practices
1. **Index** nested fields you search often, for example `createIndex({ "course.title": 1 })`.
2. Use **projection** to fetch only the fields you need.
3. **Avoid very deep nesting**; flatter documents are easier to query and index.
4. Use **`$exists`** to check whether a (nested) field is present before relying on it:

```javascript
db.learners.drop();
db.learners.insertMany([
  { _id: 1, name: { first: "Asha" },  course: { title: "Java", mentor: "Mr. Rao" } },
  { _id: 2, name: { first: "Karan" }, course: { title: "Python" } }
]);
printjson(db.learners.find({ "course.mentor": { $exists: true } }, { _id: 0, "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha' } } ]
```

One line to remember: **use dot notation (`"a.b"`) for nested fields; matching a whole sub-document needs every field in the same order.**

## ===== Query an Array =====
Documents can hold strings, numbers, objects and **arrays**. An array keeps **ordered, related values** in one document (tags, marks, comments). Good array queries pull out exactly the data you need.

Before this topic you should know: **JSON/BSON**, **basic CRUD**, and how to use **mongosh** or **Compass**.

Sample collection: `posts`, each with a `comments` array of small documents.

```
 posts
 { _id: 1, title: "...", comments: [ {user, likes}, {user, likes}, ... ] }
                                     ^ element 0     ^ element 1
```

### The methods
| # | Method | What it does |
|---|---|---|
| 1 | **dot notation** `"comments.user"` | match a field inside **any** element |
| 2 | **`$elemMatch`** (query) | **one** element must satisfy **all** given conditions |
| 3 | **`$slice`** (projection) | return only some elements of the array |
| 4 | **`$all`** | the array must contain **all** the given values / conditions |
| 5 | **`$in`** | the value must be **one of** a list |
| 6 | **`$unwind`** (aggregation) | turn each array element into its own document |

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Intro to MongoDB",
    comments: [ { user: "Asha", likes: 5 }, { user: "Ravi", likes: 1 }, { user: "Neha", likes: 3 } ] },
  { _id: 2, title: "Indexes 101",
    comments: [ { user: "Karan", likes: 7 }, { user: "Asha", likes: 0 } ] },
  { _id: 3, title: "Aggregation tips",
    comments: [ { user: "Meera", likes: 2 }, { user: "Vikram", likes: 9 } ] }
]);

// 1. Dot notation: at least one comment by Asha
printjson(db.posts.find({ "comments.user": "Asha" }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// 2. $elemMatch: one comment by Karan
printjson(db.posts.find({ comments: { $elemMatch: { user: "Karan" } } }, { _id: 1 }).toArray());
// result: [ { _id: 2 } ]

// 3. $slice: title + only the FIRST comment
printjson(db.posts.find({ _id: 1 }, { title: 1, comments: { $slice: 1 } }).toArray());
// result: [ { _id: 1, title: 'Intro to MongoDB', comments: [ { user: 'Asha', likes: 5 } ] } ]
//         ($slice: 2 would return the first two comments)

// 4. $all with $elemMatch: BOTH Meera and Vikram must have commented
printjson(db.posts.find({ comments: { $all: [
  { $elemMatch: { user: "Meera" } },
  { $elemMatch: { user: "Vikram" } }
] } }, { _id: 1 }).toArray());
// result: [ { _id: 3 } ]

// 5. $in inside $elemMatch: a comment by Ravi OR Vikram
printjson(db.posts.find({ comments: { $elemMatch: { user: { $in: ["Ravi", "Vikram"] } } } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// 6. $unwind: one output document per comment (parent fields repeated)
printjson(db.posts.aggregate([
  { $match: { _id: 2 } },
  { $unwind: "$comments" }
]).toArray());
// result: [
//   { _id: 2, title: 'Indexes 101', comments: { user: 'Karan', likes: 7 } },
//   { _id: 2, title: 'Indexes 101', comments: { user: 'Asha', likes: 0 } }
// ]
```

About each method:
- **Dot notation** reaches fields in embedded documents **and** in array elements, and filters **without reshaping** the documents.
- **`$elemMatch`** applies **several conditions to the same element**. Without it, the conditions may be satisfied by **different** elements (see below).
- **`$slice`** returns only part of an array — handy to **preview** a long list. (`$slice: -2` = last two; `$slice: [1, 2]` = skip 1, take 2 — my addition)
- **`$all`** makes sure **every** listed value/condition is present. It can be combined with `$elemMatch`.
- **`$in`** checks many possible values in **one** condition. It works on array **and** normal fields, and is a short form of several `$or` conditions on one field.
- **`$unwind`** is an **aggregation** stage. It creates **one document per element**, repeating the parent fields. Then you can filter, group or count per element.

### Why `$elemMatch` matters (my addition)
"A comment by Asha **with more than 3 likes**":

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, comments: [ { user: "Asha", likes: 5 }, { user: "Ravi", likes: 1 } ] },
  { _id: 2, comments: [ { user: "Karan", likes: 7 }, { user: "Asha", likes: 0 } ] }
]);

// WITHOUT $elemMatch: conditions can be met by DIFFERENT elements
// post 2 matches because Asha commented (likes 0) and Karan has 7 likes
printjson(db.posts.find({ "comments.user": "Asha", "comments.likes": { $gt: 3 } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]

// WITH $elemMatch: the SAME element must meet both
printjson(db.posts.find({ comments: { $elemMatch: { user: "Asha", likes: { $gt: 3 } } } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]
```

### Arrays of plain values (my addition)
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  subjects: ["DBMS", "OS", "CN"], marks: [78, 91, 66] },
  { _id: 2, name: "Ravi",  subjects: ["OS", "DSA"],        marks: [55, 82] },
  { _id: 3, name: "Neha",  subjects: ["DBMS", "DSA"],      marks: [95, 88] }
]);
// contains a value
printjson(db.students.find({ subjects: "DBMS" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
// exact array (same elements, same order)
printjson(db.students.find({ subjects: ["OS", "DSA"] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]
// by position (index 0)
printjson(db.students.find({ "marks.0": { $gt: 70 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
// by size
printjson(db.students.find({ subjects: { $size: 3 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```

**In Compass:** type the same filter (for example `{ "comments.user": "Asha" }`) in the **Filter** box, a projection like `{ title: 1, comments: { $slice: 2 } }` in **Project**, and for `$unwind` open the **Aggregations** tab, add a `$unwind` stage with `"$comments"`, and expand the preview to see all output documents.

One line to remember: **dot notation = "any element has it"; `$elemMatch` = "one element has all of it".**

## ===== Query for Null or Missing Fields =====
Real data is often **incomplete**. Two different situations:

| Case | Meaning | Example |
|---|---|---|
| **null field** | the field **exists**, but its value is `null` | `{ email: null }` |
| **missing field** | the field **does not exist** in the document | `{ name: "Asha" }` (no `email` key at all) |

Tools: **`$eq`** / plain equality to match `null`, **`$exists`** to check presence, **`$ne`**, and **`$or`** to combine conditions.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  email: "asha@example.com", phone: "98200-11111" },
  { _id: 2, name: "Ravi",  email: null,               phone: "98200-22222" },
  { _id: 3, name: "Neha",  email: "neha@example.com", phone: null },
  { _id: 4, name: "Karan", email: null,               phone: null },
  { _id: 5, name: "Meera" }                                   // no email, no phone (my addition)
]);

// Null values: { $eq: null } matches null AND missing
printjson(db.students.find({ email: { $eq: null } }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 4 }, { _id: 5 } ]

// Missing fields: $exists: false
printjson(db.students.find({ remarks: { $exists: false } }, { _id: 1 }).toArray());
// result: all five documents, because nobody has a 'remarks' field
printjson(db.students.find({ email: { $exists: false } }, { _id: 1 }).toArray());
// result: [ { _id: 5 } ]

// Null OR missing in email OR phone
printjson(db.students.find({ $or: [
  { email: { $exists: false } }, { email: null },
  { phone: { $exists: false } }, { phone: null }
] }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 3 }, { _id: 4 }, { _id: 5 } ]

// ONLY real null values, not missing ones (my addition): BSON type "null"
printjson(db.students.find({ email: { $type: "null" } }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 4 } ]

// has a real value: not null and not missing (my addition)
printjson(db.students.find({ email: { $ne: null } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]
```

Notes:
- `{ email: null }` and `{ email: { $eq: null } }` behave the same: **null or missing**.
- In the `$or` above, `{ email: null }` already covers "missing", so the `$exists: false` parts are extra (they make the intent clear). (my addition)
- You can also combine checks with **`$and`** and **`$not`**.

| You want | Filter |
|---|---|
| null **or** missing | `{ f: null }` |
| only missing | `{ f: { $exists: false } }` |
| only null | `{ f: { $type: "null" } }` |
| has a real value | `{ f: { $ne: null } }` |

One line to remember: **`{ field: null }` finds null *and* missing; use `$exists` or `$type: "null"` to tell them apart.**

## ===== Query and Projection Operators =====
- **Query operators** decide **which documents** come back (like SQL `WHERE`).
- **Projection operators** decide **which fields** come back (like the column list in SQL `SELECT`).
- Returning only needed fields makes queries **faster** and lighter.
- Both work on fields inside **embedded documents** too.

### Query operators: what they can do
- filter by **conditions**
- **compare** values (`$eq`, `$gt`, `$lt`, `$in` ...)
- match **patterns** (text search, regex)
- query **arrays**
- **geospatial** filtering (near a point, inside a shape)
- **combine** conditions on several fields

### Setting up
We create a collection `people` with `createCollection()` and add data:

```javascript
db.people.drop();
db.createCollection("people");
db.people.insertMany([
  { _id: 1, name: "Asha",  age: 25, likes: 50 },
  { _id: 2, name: "Ravi",  age: 21, likes: 10 },
  { _id: 3, name: "Neha",  age: 40, likes: 50 },
  { _id: 4, name: "Karan", age: 17, likes: 5 },
  { _id: 5, name: "Meera", age: 25, likes: 30, colors: ["Red", "Green", "Blue"] }
]);

// --- 1. Comparison operators ---
// $gte: 25 or older
printjson(db.people.find({ age: { $gte: 25 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' }, { name: 'Meera' } ]
// $gt: older than 21
printjson(db.people.find({ age: { $gt: 21 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' }, { name: 'Meera' } ]
// $eq: is there someone called Ravi?
printjson(db.people.find({ name: { $eq: "Ravi" } }, { _id: 0 }).toArray());
// result: [ { name: 'Ravi', age: 21, likes: 10 } ]

// --- 2. Logical operators ---
// $and: likes 50 AND age 25
printjson(db.people.find({ $and: [ { likes: 50 }, { age: 25 } ] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
printjson(db.people.find({ $and: [ { likes: 5 }, { age: 25 } ] }).toArray());
// result: []        (nobody matches both -> empty)
// $or: age 21 OR 40
printjson(db.people.find({ $or: [ { age: 21 }, { age: 40 } ] }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]

// --- 3. Array operators ---
// $all on a plain number field: works like equality for a single value
printjson(db.people.find({ age: { $all: [25] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Meera' } ]
// $elemMatch + countDocuments: how many have "Red" in colors?
print(db.people.countDocuments({ colors: { $elemMatch: { $eq: "Red" } } }));
// result: 1          (a count, not documents)
```

Full operator lists (the extra operators in these tables are my addition, for completeness):

| Comparison | Meaning | | Logical | Meaning |
|---|---|---|---|---|
| `$eq` | equal | | `$and` | all conditions true |
| `$ne` | not equal | | `$or` | at least one true |
| `$gt` / `$gte` | greater / greater or equal | | `$nor` | none true |
| `$lt` / `$lte` | less / less or equal | | `$not` | invert one operator expression |
| `$in` / `$nin` | in / not in a list | | | |

| Array | Meaning |
|---|---|
| `$all` | array contains all given values |
| `$elemMatch` | one element meets all conditions |
| `$size` | array has exactly N elements |

### 4. Evaluation operators
| Operator | Syntax | Meaning |
|---|---|---|
| `$mod` | `{ f: { $mod: [divisor, remainder] } }` | value **modulo** divisor equals remainder |
| `$expr` | `{ $expr: <aggregation expression> }` | use **aggregation expressions** in a query (compare two fields, compute) |
| `$where` | `{ $where: <JavaScript> }` | run **JavaScript** for every document — slow, cannot use indexes; deprecated since MongoDB 8.0 together with other server-side JavaScript (version detail is my addition) |
| `$regex` | `{ f: { $regex: /pattern/ } }` | pattern match (my addition) |
| `$text` | `{ $text: { $search: "words" } }` | text search with a text index (my addition) |

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha",  age: 25, likes: 50, shares: 70 },
  { _id: 2, name: "Ravi",  age: 21, likes: 10, shares: 5 },
  { _id: 3, name: "Neha",  age: 40, likes: 50, shares: 20 }
]);

// $mod: age divisible by 5
printjson(db.people.find({ age: { $mod: [5, 0] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// $expr: compare two fields of the same document (shares > likes)
printjson(db.people.find({ $expr: { $gt: ["$shares", "$likes"] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]

// $regex: names starting with "R" or "N"
printjson(db.people.find({ name: { $regex: /^[RN]/ } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]
```

`$where` (old, avoid — prefer `$expr`):

```javascript
// no-run   (server-side JavaScript; deprecated since MongoDB 8.0)
db.people.find({ $where: "this.shares > this.likes" })
// same result as the $expr query above, but much slower
```

### 5. Element operators
| Operator | Syntax | Meaning |
|---|---|---|
| `$exists` | `{ f: { $exists: true/false } }` | field is present / absent |
| `$type` | `{ f: { $type: <BSON type number or alias> } }` | field has this **BSON type** |

Common type codes: `1` = `"double"`, `2` = `"string"`, `8` = `"bool"`, `10` = `"null"`, **`16` = `"int"`** (32-bit integer), `18` = `"long"`, `"number"` = any numeric type. (list is my addition)

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha", age: 25 },          // mongosh stores whole numbers as int (32-bit)
  { _id: 2, name: "Ravi", age: 21.5 },        // double
  { _id: 3, name: "Neha", age: "forty" },     // string (bad data!)
  { _id: 4, name: "Karan" }                   // no age
]);

// $type 16 (= "int")
printjson(db.people.find({ age: { $type: 16 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
// alias form, any number
printjson(db.people.find({ age: { $type: "number" } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
// find bad data: age stored as a string
printjson(db.people.find({ age: { $type: "string" } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Neha' } ]
// $exists
printjson(db.people.find({ age: { $exists: false } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Karan' } ]
```

**Gotcha (my addition):** **mongosh** saves a whole number like `25` as a 32-bit **int**, but the old `mongo` shell and plain JavaScript drivers often save it as a **double**. So `$type: 16` can give different answers depending on who inserted the data. `$type: "number"` is safer.

### 6. Bitwise operators
They look at the **bits** of a **number** (bit positions count from the **right**, starting at 0). Syntax: `{ field: { <operator>: <bitmask or [positions]> } }`.

| Operator | Matches when |
|---|---|
| `$bitsAllSet` | **all** given bits are `1` |
| `$bitsAnySet` | **at least one** given bit is `1` |
| `$bitsAllClear` | **all** given bits are `0` |
| `$bitsAnyClear` | **at least one** given bit is `0` |

```
 value 17 = 1 0 0 0 1      value 18 = 1 0 0 1 0
 bit no.    4 3 2 1 0                 4 3 2 1 0
 bits 0 and 4 both set -> yes        bit 0 is 0 -> no
```

```javascript
db.flags.drop();
db.flags.insertMany([
  { _id: 1, name: "Asha",  age: 17 },   // 10001
  { _id: 2, name: "Ravi",  age: 18 },   // 10010
  { _id: 3, name: "Neha",  age: 25 },   // 11001
  { _id: 4, name: "Karan", age: 4 }     // 00100
]);

// positions [0, 4] means bit 0 AND bit 4 (not "0 through 4")
printjson(db.flags.find({ age: { $bitsAllSet: [0, 4] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
printjson(db.flags.find({ age: { $bitsAnySet: [1, 2] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
printjson(db.flags.find({ age: { $bitsAllClear: [0, 1] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Karan' } ]
printjson(db.flags.find({ age: { $bitsAnyClear: [0, 4] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
```

### 7. Geospatial operators
| Operator | Meaning |
|---|---|
| `$near` | documents **near a point**, nearest first; **needs a geospatial index** (`2dsphere` or `2d`) |
| `$center` | a **circle** (flat geometry) used inside `$geoWithin`: `{ $geoWithin: { $center: [ [x, y], radius ] } }` |
| `$maxDistance` | **upper** distance limit for `$near` / `$nearSphere` |
| `$minDistance` | **lower** distance limit for `$near` / `$nearSphere` |

```javascript
db.cafes.drop();
db.cafes.insertMany([
  { _id: 1, name: "Brew Point",   loc: { type: "Point", coordinates: [77.5946, 12.9716] } },
  { _id: 2, name: "Chai Corner",  loc: { type: "Point", coordinates: [77.6046, 12.9716] } },  // ~1.1 km east
  { _id: 3, name: "Filter House", loc: { type: "Point", coordinates: [77.6446, 12.9716] } }   // ~5.4 km east
]);
db.cafes.createIndex({ loc: "2dsphere" });     // $near needs this

// cafes between 500 m and 3 km from the point, nearest first (distances in metres)
printjson(db.cafes.find({ loc: { $near: {
  $geometry: { type: "Point", coordinates: [77.5946, 12.9716] },
  $minDistance: 500,
  $maxDistance: 3000
} } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Chai Corner' } ]

// $center: flat circle on legacy [x, y] pairs - no index needed for $geoWithin
db.spots.drop();
db.spots.insertMany([ { _id: 1, xy: [2, 2] }, { _id: 2, xy: [5, 5] }, { _id: 3, xy: [9, 1] } ]);
printjson(db.spots.find({ xy: { $geoWithin: { $center: [ [0, 0], 4 ] } } }).toArray());
// result: [ { _id: 1, xy: [ 2, 2 ] } ]
```

### 8. Comment operator
`$comment` attaches a **note** to a query. It does not change the result; it shows up in **logs and the profiler**, so you can find the query later.

```javascript
db.people.drop();
db.people.insertMany([ { _id: 1, name: "Asha", age: 25 }, { _id: 2, name: "Ravi", age: 21 } ]);

// cursor method
printjson(db.people.find({ age: { $gte: 23 } }, { _id: 0, name: 1 }).comment("adults 23+ for report").toArray());
// result: [ { name: 'Asha' } ]
// same thing as a query operator
printjson(db.people.find({ age: { $gte: 23 }, $comment: "adults 23+ for report" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```

### Projection operators
Projection controls **which fields come back**. This reduces **data transfer** and **response time**, and also works on **embedded** fields.

Syntax: `db.collection_name.find({}, { <field>: <value> })`

| # | Projection | Example | Meaning |
|---|---|---|---|
| 1 | include | `{ name: 1, age: 1 }` | only these fields (+ `_id` unless you hide it) |
| 2 | exclude | `{ marks: 0 }` | everything except these |
| 3 | `$elemMatch` | `{ grades: { $elemMatch: { score: { $gt: 80 } } } }` | only the **first** array element that matches |
| 4 | `$slice` | `{ comments: { $slice: 3 } }` | only the first N array elements |
| 5 | `$meta` | `{ score: { $meta: "textScore" } }` | metadata, such as the **text search score** |

You **cannot mix** include and exclude in one projection — the only exception is `_id: 0`. (my addition)

```javascript
db.people.drop();
db.people.insertMany([
  { _id: 1, name: "Asha", age: 25, bio: "loves mongodb and java",
    grades: [ { sub: "DBMS", score: 72 }, { sub: "OS", score: 88 }, { sub: "CN", score: 91 } ] },
  { _id: 2, name: "Ravi", age: 21, bio: "learning mongodb mongodb every day",
    grades: [ { sub: "DBMS", score: 95 }, { sub: "OS", score: 60 } ] }
]);

// include name and age, hide _id
printjson(db.people.find({}, { name: 1, age: 1, _id: 0 }).toArray());
// result: [ { name: 'Asha', age: 25 }, { name: 'Ravi', age: 21 } ]

// exclude two fields
printjson(db.people.find({ _id: 2 }, { grades: 0, bio: 0 }).toArray());
// result: [ { _id: 2, name: 'Ravi', age: 21 } ]

// $elemMatch projection: first grade above 80 only
printjson(db.people.find({}, { _id: 0, name: 1, grades: { $elemMatch: { score: { $gt: 80 } } } }).toArray());
// result: [ { name: 'Asha', grades: [ { sub: 'OS', score: 88 } ] }, { name: 'Ravi', grades: [ { sub: 'DBMS', score: 95 } ] } ]

// $slice projection: first 2 grades
printjson(db.people.find({ _id: 1 }, { _id: 0, grades: { $slice: 2 } }).toArray());
// result: [ { name: 'Asha', age: 25, bio: 'loves mongodb and java', grades: [ { sub: 'DBMS', score: 72 }, { sub: 'OS', score: 88 } ] } ]

// mixing include and exclude is an error (my addition)
try { db.people.find({}, { name: 1, age: 0 }).toArray(); } catch (e) { print(e.codeName); }
// result: Location31254

// $meta: text score (needs a text index)
db.people.createIndex({ bio: "text" });
const hits = db.people.find({ $text: { $search: "mongodb" } },
                            { _id: 0, name: 1, score: { $meta: "textScore" } })
                      .sort({ score: { $meta: "textScore" } }).toArray();
print(hits.map(h => h.name + ":" + (typeof h.score)).join(", "));
// result: Ravi:number, Asha:number     (Ravi says "mongodb" twice, so he scores higher)
```

One line to remember: **query operators pick documents, projection picks fields; projection is all-include or all-exclude (except `_id`).**

## ===== findAndModify() Method =====
`findAndModify()` **finds one document and changes it** (update, remove or upsert) **and returns it**, all in **one atomic step**. This makes **read-modify-write** safe when many users act at the same time.

- Works on **one** document: update, remove or upsert.
- **Atomic** — no other write can sneak in between the find and the change (no race condition).
- Returns the **original** (before) document by default.
- `new: true` → returns the **modified** document.
- Supports a **query filter** and **projection**.
- Good for **counters**, **job queues** and **state changes** (for example "pending" → "processing").

### Syntax
```javascript
// no-run   (syntax template)
db.collection.findAndModify({
  query: <document>,
  sort: <document>,
  remove: <boolean>,
  update: <document or pipeline>,
  new: <boolean>,
  fields: <document>,          // projection (mongosh also accepts 'projection')
  upsert: <boolean>,
  writeConcern: <document>,
  collation: <document>,
  arrayFilters: [ <filter>, ... ]
})
```

| Field | Meaning |
|---|---|
| `remove` | `true` = **delete** the matched document. Needed if there is no `update` |
| `update` | the change (operators or pipeline). Needed if there is no `remove` |
| `query` | the filter; only **one** match is modified |
| `sort` | optional; which document is picked when several match |
| `new` | optional, default `false`; `true` = return the **updated** document (ignored for remove) |
| `fields` / projection | optional; which fields to return |
| `upsert` | optional, default `false`; insert when nothing matches |
| `writeConcern` | optional |
| `collation` | optional string rules |
| `arrayFilters` | optional; which array elements to update |

### Return value
1. By default: the **original** document (before the change).
2. With `new: true`: the **updated** document.
3. Upsert that **inserted** a document with `new: false`: **`null`** (there was no "before").
4. The documentation also says that the same case **with a `sort`** returns an empty document `{}`; in MongoDB 9.0 with mongosh 2.x I got `null` there too (tested, my addition).

### Examples
```javascript
db.coders.drop();
db.coders.insertMany([
  { _id: 1, name: "Priya",  language: "Python", score: 210 },
  { _id: 2, name: "Arjun",  language: "Java",   score: 180 },
  { _id: 3, name: "Vikram", language: "C++",    score: 240 }
]);

// Example 1: update, get the ORIGINAL back (default)
printjson(db.coders.findAndModify({ query: { name: "Priya" }, update: { $inc: { score: 4 } } }));
// result: { _id: 1, name: 'Priya', language: 'Python', score: 210 }    <- before

// Example 2: new: true -> get the UPDATED document
printjson(db.coders.findAndModify({ query: { name: "Priya" }, update: { $inc: { score: 4 } }, new: true }));
// result: { _id: 1, name: 'Priya', language: 'Python', score: 218 }    <- after (210+4+4)

// Example 3: the modern alternative findOneAndUpdate with returnDocument: "after"
printjson(db.coders.findOneAndUpdate({ name: "Arjun" }, { $set: { score: 220 } }, { returnDocument: "after" }));
// result: { _id: 2, name: 'Arjun', language: 'Java', score: 220 }

// Example 4: upsert with updateOne (recommended when you do not need the document back)
printjson(db.coders.updateOne({ name: "Meera" }, { $set: { language: "C#", score: 195 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }

// remove: true + sort + fields (my addition): remove the lowest scorer, return name only
printjson(db.coders.findAndModify({ query: {}, sort: { score: 1 }, remove: true, fields: { _id: 0, name: 1 } }));
// result: { name: 'Meera' }

// upsert that inserts, new: false -> null (my addition)
printjson(db.coders.findAndModify({ query: { name: "Karan" }, update: { $set: { score: 100 } }, upsert: true }));
// result: null
print(db.coders.countDocuments());
// result: 4
```

### A counter with findAndModify (my addition)
A classic use: an **auto-increment counter**. Two users calling it at the same time will **never** get the same number, because each call is atomic.

```javascript
db.counters.drop();
function nextId(name) {
  return db.counters.findAndModify({
    query: { _id: name }, update: { $inc: { seq: 1 } }, new: true, upsert: true
  }).seq;
}
print(nextId("invoice"), nextId("invoice"), nextId("invoice"));
// result: 1 2 3
```

### Best practices
1. Use it when you need an **atomic** read + change.
2. Set **`new: true`** when you want to see the **updated** data.
3. Use **`upsert`** to insert when nothing matches.
4. Put an **index** on the query fields so the match is fast.

Today the **`findOneAndUpdate()` / `findOneAndReplace()` / `findOneAndDelete()`** methods are the clearer, recommended way; `findAndModify()` is the older "all-in-one" form. (my addition)

One line to remember: **`findAndModify()` = find + change + return in one atomic step; `new: true` returns the after-image.**

## ===== findOneAndUpdate() Method =====
`findOneAndUpdate()` **finds one document, updates it, and returns it**, atomically. It prevents **race conditions** when many users update the same data.

- **Atomic** — find and update happen as **one** step.
- **Concurrency-safe per document** — but your **application logic** can still have races (for example reading a value, deciding in code, then writing).
- Updates **one** matching document only.
- Can return the **updated** document.
- Supports **upsert**.

### Atomic single-document operations
- **Single-document atomicity** — a write to **one** document is always atomic.
- **No partial updates** — only the fields you name change, and either all of them change or none. (A full replacement happens only if you ask for it, for example `findOneAndReplace()`.)
- **Filter-based** — only documents matching the filter are touched.
- **Document-level isolation** — other operations see the **old** or the **new** document, never something half-written.

### In mongosh
```javascript
// no-run   (syntax template)
db.collection.findOneAndUpdate(
  <filter>,
  <update>,                     // operators or a pipeline
  { projection, sort, upsert, returnDocument: "before" | "after",
    returnNewDocument, maxTimeMS, collation, arrayFilters, hint, writeConcern }
)
```

| Option | Meaning |
|---|---|
| `returnDocument: "after"` | return the document **after** the update (default `"before"`) |
| `returnNewDocument: true` | older mongosh option with the same meaning as `returnDocument: "after"` |
| `upsert: true` | insert if nothing matches |
| `sort` | which document to pick if several match |
| `projection` | which fields to return |

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", email: "asha@old.com", age: 4 },
  { _id: 2, name: "Ravi", email: "ravi@old.com", age: 9 },
  { _id: 3, name: "Neha", email: "neha@old.com", age: 12 }
]);

// Example 1: basic - change Asha's email, return the UPDATED document
printjson(db.users.findOneAndUpdate(
  { name: "Asha" }, { $set: { email: "asha@example.com" } }, { returnDocument: "after" }));
// result: { _id: 1, name: 'Asha', email: 'asha@example.com', age: 4 }

// default: returns the document as it was BEFORE
printjson(db.users.findOneAndUpdate({ name: "Ravi" }, { $inc: { age: 1 } }, { projection: { _id: 0, age: 1 } }));
// result: { age: 9 }

// Example 2: upsert - a book that does not exist yet
db.books.drop();
printjson(db.books.findOneAndUpdate(
  { title: "Wings of Fire" }, { $set: { price: 199 } }, { upsert: true, returnDocument: "after", projection: { _id: 0 } }));
// result: { title: 'Wings of Fire', price: 199 }
// same call again: now it updates the existing book
printjson(db.books.findOneAndUpdate(
  { title: "Wings of Fire" }, { $set: { price: 249 } }, { upsert: true, returnDocument: "after", projection: { _id: 0 } }));
// result: { title: 'Wings of Fire', price: 249 }
print(db.books.countDocuments());
// result: 1

// Example 3: change a "type" field (what Mongoose calls a discriminator key)
db.animals.drop();
db.animals.insertOne({ _id: 1, name: "Bruno", __t: "Dog" });
printjson(db.animals.findOneAndUpdate({ name: "Bruno", __t: "Dog" }, { $set: { __t: "Cat" } }, { returnDocument: "after" }));
// result: { _id: 1, name: 'Bruno', __t: 'Cat' }

// the project example: first user with age >= 5, rename, return the ORIGINAL
printjson(db.users.findOneAndUpdate(
  { age: { $gte: 5 } }, { $set: { name: "Karan" } }, { sort: { _id: 1 }, returnDocument: "before" }));
// result: { _id: 2, name: 'Ravi', email: 'ravi@old.com', age: 10 }

// no match and no upsert -> null
printjson(db.users.findOneAndUpdate({ name: "Nobody" }, { $set: { age: 1 } }));
// result: null
```

### The same with Mongoose (Node.js)
**Mongoose** is an ODM library for Node.js. A **Model** wraps a collection, and `Model.findOneAndUpdate(filter, update, options)` sends the same command.

| Mongoose option | Meaning |
|---|---|
| `new: true` | return the **updated** document (default: the original) |
| `returnDocument: "after"` / `"before"` | the same choice, newer style |
| `upsert: true` | insert if no match |

Note (my addition): **Mongoose 7+ removed callbacks** — the old `Model.findOneAndUpdate(filter, update, opts, (err, doc) => ...)` style no longer works. Use `await` (shown below).

```javascript
// no-run   (Node.js + Mongoose app code)
const mongoose = require("mongoose");

async function main() {
  await mongoose.connect("mongodb://127.0.0.1:27017/campus_app");

  // Example 1: basic usage
  const User = mongoose.model("User", new mongoose.Schema({ name: String, email: String }));
  const user = await User.findOneAndUpdate(
    { name: "Asha" },
    { $set: { email: "asha@example.com" } },
    { new: true }                               // return the updated document
  );
  console.log(user);

  // Example 2: upsert
  const Book = mongoose.model("Book", new mongoose.Schema({ title: String, price: Number }));
  const book = await Book.findOneAndUpdate(
    { title: "Wings of Fire" },
    { $set: { price: 199 } },
    { upsert: true, new: true }                 // update if found, insert if not
  );
  console.log(book);

  // Example 3: change a discriminator key (__t) from Dog to Cat
  const animalSchema = new mongoose.Schema({ name: String }, { discriminatorKey: "__t" });
  const Animal = mongoose.model("Animal", animalSchema);
  const pet = await Animal.findOneAndUpdate(
    { name: "Bruno", __t: "Dog" },
    { $set: { __t: "Cat" } },
    { new: true, overwriteDiscriminatorKey: true }   // newer Mongoose needs this flag (my addition)
  );
  console.log(pet);

  await mongoose.disconnect();
}
main().catch(console.error);
```

### Steps to set up a Mongoose project
1. **Install Mongoose** from npm:

```bash
npm install mongoose
```

2. **Check the installed version:**

```bash
npm list mongoose        # (npm version mongoose also prints version info)
```

3. **Create the project** — a folder, then an `app.js` file:

```bash
mkdir mongoose-demo && cd mongoose-demo
npm init -y && npm install mongoose
```

```javascript
// no-run   (app.js - Node.js + Mongoose)
const mongoose = require("mongoose");

async function run() {
  await mongoose.connect("mongodb://127.0.0.1:27017/campus_app");
  const studentSchema = new mongoose.Schema({ name: String, age: Number }, { collection: "student" });
  const Student = mongoose.model("Student", studentSchema);

  // first student aged 5 or more -> rename to Karan, print the ORIGINAL document
  const original = await Student.findOneAndUpdate(
    { age: { $gte: 5 } },
    { $set: { name: "Karan" } },
    { returnDocument: "before" }
  );
  console.log("Original doc:", original);
  await mongoose.disconnect();
}
run().catch(console.error);
```

4. **Run it:**

```bash
node app.js
```

5. **Check the change** in a GUI tool such as **MongoDB Compass** (or Studio 3T / Robo 3T), or in mongosh with `db.student.find()`.

One line to remember: **`findOneAndUpdate()` returns the before-image by default; ask for `returnDocument: "after"` (Mongoose: `new: true`) to get the updated one.**

## ===== findOneAndReplace() Method =====
`findOneAndReplace()` **replaces** the **first** matching document (including all its embedded documents) and **returns** a document.

- Returns the **original** document by default; it can return the **new** one instead.
- Finds the target with a **filter**.
- **Full replacement** — the whole document changes, but **`_id` stays the same**.
- Nested content is replaced as part of the document.
- Can be used in **multi-document transactions**.
- **Options** control what is returned and more.

### Syntax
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

### Examples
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

### Important points
1. Only the **first** match is replaced.
2. Default return is the **original**; `returnDocument: "after"` gives the new one.
3. Options: `projection`, `sort`, `maxTimeMS`, `upsert`, `returnDocument`, `collation`.
4. Good for **atomic single-document** replacements, also inside transactions.

One line to remember: **`findOneAndReplace()` = `replaceOne()` that also hands you the document (before by default).**

## ===== findOneAndDelete() Method =====
`findOneAndDelete()` **deletes one** matching document **and returns it**. Useful when you need the deleted data, for example for **logging, auditing** or a **job queue**.

- Deletes **one** document; which one is undefined if many match — use **`sort`** to decide.
- Returns the **deleted document**, or **`null`** if nothing matched.
- Supports `projection`, `sort`, write concern and more.
- Good for **audit logs** and **follow-up work** after deleting.

### Syntax
```javascript
// no-run   (syntax template)
db.collection.findOneAndDelete(selection_criteria,
  { projection, sort, maxTimeMS, collation, writeConcern, hint })
```

| Option | Meaning |
|---|---|
| `selection_criteria` | filter; the first match is deleted |
| `projection` | which fields of the deleted document to return |
| `sort` | which document is deleted when several match |
| `maxTimeMS` | time limit |
| `collation` | case / accent rules |
| `writeConcern` | acknowledgement level |

### Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 17 },
  { _id: 2, name: "Ravi",  age: 19 },
  { _id: 3, name: "Neha",  age: 17 },
  { _id: 4, name: "Karan", age: 20 },
  { _id: 5, name: "Meera", age: 17 }
]);

// Example 1: delete by name, get the document back
printjson(db.students.findOneAndDelete({ name: "Ravi" }));
// result: { _id: 2, name: 'Ravi', age: 19 }

// Example 2: several age-17 students -> sort picks which one (here: highest _id)
printjson(db.students.findOneAndDelete({ age: 17 }, { sort: { _id: -1 } }));
// result: { _id: 5, name: 'Meera', age: 17 }

// Example 3: no match -> null
printjson(db.students.findOneAndDelete({ name: "Priya" }));
// result: null

// Example 4: by _id with a write concern
printjson(db.students.findOneAndDelete({ _id: 4 }, { writeConcern: { w: "majority", wtimeout: 5000 } }));
// result: { _id: 4, name: 'Karan', age: 20 }

// Example 5: empty filter + sort by name -> the alphabetically first is deleted
printjson(db.students.findOneAndDelete({}, { sort: { name: 1 }, projection: { _id: 0, name: 1 } }));
// result: { name: 'Asha' }

printjson(db.students.find().toArray());
// result: [ { _id: 3, name: 'Neha', age: 17 } ]
```

If you only need to **know** that it was deleted (not the data), `deleteOne()` is simpler and returns just `{ acknowledged, deletedCount }`.

### A tiny job queue (my addition)
```javascript
db.jobs.drop();
db.jobs.insertMany([
  { _id: 1, task: "send email",   priority: 2 },
  { _id: 2, task: "make invoice", priority: 1 },
  { _id: 3, task: "resize photo", priority: 3 }
]);
// each worker takes the most urgent job; two workers never get the same job
const job = db.jobs.findOneAndDelete({}, { sort: { priority: 1 } });
print("working on: " + job.task);
// result: working on: make invoice
```

### Best practices
1. Use **projection** to return only needed fields.
2. Give a **sort** when several documents can match.
3. Handle the **`null`** case (nothing deleted).
4. **Index** the fields you filter on.
5. Use a **write concern** for critical deletes.

One line to remember: **`findOneAndDelete()` removes one document and returns it (or `null`); `sort` chooses which one.**

## ===== Which update/delete method should I use? (my addition) =====
| You want to... | Method | Returns |
|---|---|---|
| change some fields of one doc | `updateOne()` | counts |
| change some fields of all matches | `updateMany()` | counts |
| swap the whole document | `replaceOne()` | counts |
| change one doc **and** see it | `findOneAndUpdate()` | the document |
| swap one doc **and** see it | `findOneAndReplace()` | the document |
| delete one doc | `deleteOne()` | `deletedCount` |
| delete all matches | `deleteMany()` | `deletedCount` |
| delete one doc **and** keep its data | `findOneAndDelete()` | the document |
| any of the above, old all-in-one | `findAndModify()` | the document |
| remove the collection itself | `drop()` | `true` |
| remove the whole database | `db.dropDatabase()` | `{ ok, dropped }` |

## ===== SQL ↔ MongoDB CRUD mapping (my addition) =====
Assume a SQL table `students(id, name, age, city)` and a MongoDB collection `students`.

| SQL | MongoDB (mongosh) |
|---|---|
| `CREATE DATABASE college;` | `use college` (+ first write) |
| `DROP DATABASE college;` | `use college` then `db.dropDatabase()` |
| `CREATE TABLE students (...);` | `db.createCollection("students")` (or just insert) |
| `DROP TABLE students;` | `db.students.drop()` |
| `TRUNCATE students;` | `db.students.deleteMany({})` |
| `INSERT INTO students VALUES (...);` | `db.students.insertOne({...})` |
| `INSERT ... VALUES (...), (...);` | `db.students.insertMany([{...}, {...}])` |
| `SELECT * FROM students;` | `db.students.find()` |
| `SELECT name, age FROM students;` | `db.students.find({}, { name: 1, age: 1, _id: 0 })` |
| `SELECT * FROM students WHERE age > 20;` | `db.students.find({ age: { $gt: 20 } })` |
| `... WHERE age > 20 AND city = 'Pune'` | `find({ age: { $gt: 20 }, city: "Pune" })` |
| `... WHERE city = 'Pune' OR city = 'Goa'` | `find({ $or: [ { city: "Pune" }, { city: "Goa" } ] })` or `{ city: { $in: [...] } }` |
| `... WHERE email IS NULL` | `find({ email: null })` (null **or** missing) |
| `... WHERE name LIKE 'A%'` | `find({ name: /^A/ })` |
| `... ORDER BY age DESC LIMIT 5 OFFSET 10` | `find().sort({ age: -1 }).skip(10).limit(5)` |
| `SELECT ... LIMIT 1` | `findOne(...)` |
| `SELECT COUNT(*) ... WHERE ...` | `countDocuments({...})` |
| `UPDATE students SET age = 21 WHERE id = 1;` | `updateOne({ _id: 1 }, { $set: { age: 21 } })` |
| `UPDATE students SET age = age + 1 WHERE city = 'Pune';` | `updateMany({ city: "Pune" }, { $inc: { age: 1 } })` |
| `INSERT ... ON CONFLICT DO UPDATE` (upsert) | `updateOne(filter, update, { upsert: true })` |
| `UPDATE ... RETURNING *` (PostgreSQL) | `findOneAndUpdate(..., { returnDocument: "after" })` |
| `DELETE FROM students WHERE id = 1;` | `deleteOne({ _id: 1 })` |
| `DELETE FROM students WHERE age < 18;` | `deleteMany({ age: { $lt: 18 } })` |
| `DELETE ... RETURNING *` (PostgreSQL) | `findOneAndDelete(...)` (one document) |
| `ALTER TABLE ADD COLUMN` | not needed — just `$set` the new field on the documents that need it |

Big differences:
1. SQL `UPDATE`/`DELETE` without `WHERE` hits **all rows**; in MongoDB, `updateOne`/`deleteOne` hit only **one** document even with `{}`, and you must say `Many` to hit all.
2. MongoDB has no `ALTER TABLE`; the schema lives in the documents (plus optional validators).
3. A SQL statement on many rows is atomic as a whole; `updateMany`/`deleteMany` are atomic **per document** only (use a **transaction** if you need all-or-nothing).

The same task side by side, with each line of the MongoDB script matching one SQL statement:

```javascript
db.students.drop();
db.students.insertMany([                                   // INSERT ... VALUES (...), (...), (...)
  { _id: 1, name: "Asha", age: 20, city: "Pune" },
  { _id: 2, name: "Ravi", age: 17, city: "Goa" },
  { _id: 3, name: "Neha", age: 22, city: "Pune" }
]);
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).sort({ age: -1 }).toArray());
// SELECT name FROM students WHERE city = 'Pune' ORDER BY age DESC;
// result: [ { name: 'Neha' }, { name: 'Asha' } ]
db.students.updateMany({ city: "Pune" }, { $inc: { age: 1 } });
// UPDATE students SET age = age + 1 WHERE city = 'Pune';
printjson(db.students.deleteMany({ age: { $lt: 18 } }));
// DELETE FROM students WHERE age < 18;
// result: { acknowledged: true, deletedCount: 1 }
print(db.students.countDocuments());
// SELECT COUNT(*) FROM students;
// result: 2
```

## ===== Mini project: Library Catalogue (my addition) =====
A small library system that uses **every** method from this section. One script, three collections:

```
  books                         members                 loans (log)
  { _id: "B1", title,           { _id: "M1", name,      { _id, bookId, memberId,
    author: {first,last},         city, phone? }          issued, returned? }
    tags: [...], copies,
    ratings: [ {by, stars} ] }
```

```javascript
// ---------- setup: clean slate ----------
["books", "members", "loans", "counters", "archive"].forEach(c => db.getCollection(c).drop());

// ---------- CREATE ----------
db.createCollection("books");                                     // explicit
db.books.insertOne({ _id: "B1", title: "Wings of Fire", author: { first: "A.P.J.", last: "Kalam" },
                     tags: ["biography", "india"], copies: 3, ratings: [ { by: "M1", stars: 5 } ] });
db.books.insertMany([
  { _id: "B2", title: "The Guide", author: { first: "R.K.", last: "Narayan" },
    tags: ["fiction", "india"], copies: 2, ratings: [ { by: "M2", stars: 4 }, { by: "M1", stars: 2 } ] },
  { _id: "B3", title: "Malgudi Days", author: { first: "R.K.", last: "Narayan" },
    tags: ["fiction", "short-stories"], copies: 0, ratings: [] },
  { _id: "B4", title: "Clean Code", author: { first: "Robert", last: "Martin" },
    tags: ["programming"], copies: 1, ratings: [ { by: "M3", stars: 5 } ] }
]);
db.members.insertMany([                                            // implicit collection creation
  { _id: "M1", name: "Asha", city: "Pune", phone: "98200-11111" },
  { _id: "M2", name: "Ravi", city: "Goa",  phone: null },
  { _id: "M3", name: "Neha", city: "Pune" }
]);
db.books.createIndex({ "author.last": 1 });

// ---------- READ ----------
// all fiction books by Narayan, titles only, A-Z
printjson(db.books.find({ "author.last": "Narayan", tags: "fiction" }, { _id: 0, title: 1 }).sort({ title: 1 }).toArray());
// result: [ { title: 'Malgudi Days' }, { title: 'The Guide' } ]

// one book, with only its first rating
printjson(db.books.findOne({ _id: "B2" }, { _id: 0, title: 1, ratings: { $slice: 1 } }));
// result: { title: 'The Guide', ratings: [ { by: 'M2', stars: 4 } ] }

// books where member M1 gave fewer than 3 stars (same element -> $elemMatch)
printjson(db.books.find({ ratings: { $elemMatch: { by: "M1", stars: { $lt: 3 } } } }, { _id: 1 }).toArray());
// result: [ { _id: 'B2' } ]

// members without a usable phone (null or missing)
printjson(db.members.find({ phone: null }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]

// out of stock
printjson(db.books.find({ copies: { $lte: 0 } }, { _id: 1 }).toArray());
// result: [ { _id: 'B3' } ]

// ---------- issue a book: atomic "take one copy if available" ----------
function nextLoanId() {
  return db.counters.findAndModify({ query: { _id: "loan" }, update: { $inc: { seq: 1 } }, new: true, upsert: true }).seq;
}
function issue(bookId, memberId) {
  const book = db.books.findOneAndUpdate(
    { _id: bookId, copies: { $gt: 0 } },          // only if a copy is left
    { $inc: { copies: -1 } },
    { returnDocument: "after" });
  if (book === null) return "not available: " + bookId;
  db.loans.insertOne({ _id: nextLoanId(), bookId, memberId, issued: ISODate("2026-03-15") });
  return "issued " + book.title + ", copies left " + book.copies;
}
print(issue("B4", "M2"));
// result: issued Clean Code, copies left 0
print(issue("B4", "M3"));
// result: not available: B4
print(issue("B1", "M3"));
// result: issued Wings of Fire, copies left 2

// ---------- UPDATE ----------
// return a book: mark the loan and put the copy back
db.loans.updateOne({ bookId: "B4", returned: { $exists: false } }, { $set: { returned: ISODate("2026-03-20") } });
db.books.updateOne({ _id: "B4" }, { $inc: { copies: 1 } });

// add a tag to every Narayan book
printjson(db.books.updateMany({ "author.last": "Narayan" }, { $addToSet: { tags: "classic" } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// fix one rating inside the array (M1 changes 2 stars -> 3 stars on B2)
db.books.updateOne({ _id: "B2" }, { $set: { "ratings.$[r].stars": 3 } }, { arrayFilters: [ { "r.by": "M1" } ] });

// upsert a new member
db.members.updateOne({ _id: "M4" }, { $set: { name: "Karan", city: "Delhi" } }, { upsert: true });

// replace a member record completely (Ravi moved; old phone field disappears)
db.members.replaceOne({ _id: "M2" }, { name: "Ravi", city: "Mumbai", email: "ravi@example.com" });

// replace a book and see the old version (e.g. for an audit trail)
const oldB3 = db.books.findOneAndReplace({ _id: "B3" },
  { title: "Malgudi Days (2nd ed.)", author: { first: "R.K.", last: "Narayan" }, tags: ["fiction"], copies: 4, ratings: [] });
db.archive.insertOne(Object.assign({}, oldB3, { _id: "B3-v1" }));

// ---------- DELETE ----------
// remove members from Delhi (one) and then all members who never borrowed
db.members.deleteOne({ city: "Delhi" });
const borrowers = db.loans.distinct("memberId");
printjson(db.members.deleteMany({ _id: { $nin: borrowers } }));
// result: { acknowledged: true, deletedCount: 1 }       (Asha never borrowed)

// remove the oldest finished loan and keep its data
const closed = db.loans.findOneAndDelete({ returned: { $exists: true } }, { sort: { issued: 1 } });
print("closed loan for book " + closed.bookId);
// result: closed loan for book B4

// ---------- final state ----------
printjson(db.books.find({}, { _id: 1, copies: 1, tags: 1 }).sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'B1', tags: [ 'biography', 'india' ], copies: 2 },
//   { _id: 'B2', tags: [ 'fiction', 'india', 'classic' ], copies: 2 },
//   { _id: 'B3', tags: [ 'fiction' ], copies: 4 },
//   { _id: 'B4', tags: [ 'programming' ], copies: 1 }
// ]
printjson(db.books.findOne({ _id: "B2" }).ratings);
// result: [ { by: 'M2', stars: 4 }, { by: 'M1', stars: 3 } ]
printjson(db.members.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'M2', name: 'Ravi', city: 'Mumbai', email: 'ravi@example.com' }, { _id: 'M3', name: 'Neha', city: 'Pune' } ]
print(db.archive.findOne().title + " | loans left: " + db.loans.countDocuments());
// result: Malgudi Days | loans left: 1

// ---------- clean up: drop the collections, then the whole (test) database ----------
printjson(db.archive.drop());
// result: true
print(db.dropDatabase().ok);
// result: 1
```

Methods used: `createCollection`, `insertOne`, `insertMany`, `createIndex`, `find` (+ `sort`, projection, `$slice`, `$elemMatch`, null query, dot notation), `findOne`, `findAndModify`, `findOneAndUpdate`, `updateOne` (+ `upsert`, `arrayFilters`), `updateMany`, `replaceOne`, `findOneAndReplace`, `deleteOne`, `deleteMany`, `findOneAndDelete`, `countDocuments`, `distinct`, `drop`, `dropDatabase`.

### One line to remember
**Create with `insertOne/insertMany`, read with `find/findOne` (+ operators and projection), change with `updateOne/updateMany/replaceOne`, remove with `deleteOne/deleteMany` — and use the `findOneAnd...` methods when you need the document back atomically.**

### Practice questions
1. A collection has 3 documents with `city: "Pune"`. What does `db.c.updateOne({ city: "Pune" }, { $set: { zone: "W" } })` change, and what do you write to change all three?
<details><summary>Answer</summary>

Only the **first** matching document gets `zone: "W"` (`matchedCount: 1, modifiedCount: 1`). To change all three use `db.c.updateMany({ city: "Pune" }, { $set: { zone: "W" } })`.
</details>

2. What is the difference between `db.c.updateOne({ _id: 1 }, { $set: { age: 30 } })` and `db.c.replaceOne({ _id: 1 }, { age: 30 })`?
<details><summary>Answer</summary>

`updateOne` with `$set` changes **only** `age`; every other field stays. `replaceOne` replaces the **whole document**: afterwards it is just `{ _id: 1, age: 30 }`, and all other fields are gone. `replaceOne` does not accept `$` operators, and `updateOne` requires them.
</details>

3. Documents: `{ _id: 1, email: null }`, `{ _id: 2 }`, `{ _id: 3, email: "a@x.com" }`. Which `_id`s do `{ email: null }`, `{ email: { $exists: false } }` and `{ email: { $type: "null" } }` return?
<details><summary>Answer</summary>

- `{ email: null }` → **1 and 2** (null **or** missing)
- `{ email: { $exists: false } }` → **2** only
- `{ email: { $type: "null" } }` → **1** only
</details>

4. Why does `deleteMany({})` leave something behind that `drop()` removes, and when would you pick `findOneAndDelete()` over `deleteOne()`?
<details><summary>Answer</summary>

`deleteMany({})` removes all documents but **keeps the collection, its indexes and its options/validator**; `drop()` removes the collection **with** its indexes. Pick `findOneAndDelete()` when you need the **deleted document's data** (for logging, a job queue, undo), because `deleteOne()` only returns `{ acknowledged, deletedCount }`.
</details>
