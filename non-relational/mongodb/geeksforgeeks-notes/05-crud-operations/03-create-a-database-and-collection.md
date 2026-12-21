# Create a Database and Collection (mongosh)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

MongoDB is flexible, scalable and fast. It stores data as documents, organised into **databases → collections → documents**. Its schema can change while the app grows, and it supports **horizontal scaling** and **high availability**, so it fits small apps and very large systems.

## Step 1: Create (or switch to) a database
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

## Step 2: Create a collection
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

## Step 3: Insert documents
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

## Step 4: View existing collections
In interactive mongosh, `show collections` lists the collections of the current database. In a script, use `db.getCollectionNames()` (my addition):

```javascript
db.students.drop();
db.courses.drop();
db.students.insertOne({ _id: 1, name: "Neha" });
db.courses.insertOne({ _id: "C1", title: "DBMS" });

printjson(db.getCollectionNames().sort());
// result: [ 'courses', 'students' ]
```

## Best practices for databases and collections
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

---
← [Database, Collection and Document](02-database-collection-and-document.md) | [Section overview](README.md) · [Quick view](notes.md) | [Create a Database using MongoDB Compass](04-create-a-database-using-mongodb-compass.md) →
