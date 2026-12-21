# Database, Collection and Document
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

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

## 1. View databases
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

### 1.1 Naming rules for databases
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

## 2. Collection
A **collection** is a group of documents. It is like a **table** in an RDBMS, and it lives inside one database.
- Collections are **schema-flexible**: documents in one collection do **not** need the same fields.
- One database can have **many collections**, each for a different kind of document (students, courses, fees...).

### 2.1 Naming rules for collections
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

### 2.2 Creating a collection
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

## 3. Document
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

### 3.1 Naming rules for fields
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

### 3.2 Document size and field order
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

### 3.3 The `_id` field
- **Every** document must have a **unique `_id`**. It works like a **primary key**.
- **Automatic:** if you leave it out, MongoDB adds an **ObjectId**.
- **Custom:** you can set your own value (number, string, date, embedded document — anything except an array).
- MongoDB creates a **unique index on `_id`** for every collection automatically, so lookups by `_id` are fast and duplicates are rejected.

### 3.4 Example with an automatic ObjectId
```javascript
db.admissions.drop();

db.admissions.insertOne({ name: "Asha", branch: "CSE", course: "BTech", paid: "yes", amount: 85000 });
const doc = db.admissions.findOne({ name: "Asha" });
print(doc._id instanceof ObjectId, typeof doc.amount);
// result: true number
```
Strings for `name`, `branch`, `course`, `paid`; a number for `amount`; and a generated `_id`.

### 3.5 Example with a custom `_id`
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

## 4. Database vs collection vs document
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

## 5. Creating a database, a collection and a document, step by step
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

---
[Section overview](README.md) · [Quick view](notes.md) | [MongoDB Cursor](02-mongodb-cursor.md) →
