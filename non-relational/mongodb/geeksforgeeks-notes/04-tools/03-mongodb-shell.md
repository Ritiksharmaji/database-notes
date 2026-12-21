# MongoDB Shell (mongosh)
> Part of **MongoDB Tools and Interfaces** (GeeksforGeeks MongoDB tutorial, section 4). Notes are in my own words.

**mongosh** is MongoDB's **interactive, JavaScript-based command-line tool**. You use it to:
- do **CRUD** operations (create, read, update, delete),
- run **queries** written in JavaScript syntax,
- run **aggregation** queries to analyse data,
- work with **large data sets**,
- talk to the database **in real time** and see answers at once.

## 1. The shell as an interface
- mongosh is a **direct line** between you and the database.
- It makes it easy to **create and drop databases**, **insert and change documents**, run **complex queries** and **manage collections**.
- Because it uses **JavaScript**, you can use variables, loops and functions.
- You get **immediate feedback** and a **command history** (arrow keys), which helps both beginners and advanced users.

## 2. Features of mongosh
- **Interactive environment** — every command runs immediately; great for learning and testing.
- **JavaScript-based** — the full power of JavaScript to process data and build queries.
- **CRUD support** — `insertOne/Many`, `find`, `updateOne/Many`, `deleteOne/Many`, and more.
- **Aggregation framework** — run pipelines for advanced data processing.
- **Cross-platform** — Windows, macOS and Linux.
- Extras over the old `mongo` shell (my addition): **syntax highlighting**, **autocomplete** (Tab), clearer errors, `.mongoshrc.js` startup file, and it can `load()` script files and `require()` npm packages.

## 3. Getting started
1. **Install** — download the **MongoDB Shell** from the official website and follow the guide for your OS (Homebrew: `brew install mongosh`).
2. **Launch** — open a terminal (or Command Prompt) and type `mongosh`. With no arguments it connects to `mongodb://127.0.0.1:27017`.
3. **Get help** — type `help` to list the commands with a short description of each.

```javascript
// no-run
// interactive shell
help                  // general help
db.help()             // methods on the database object
db.students.help()    // methods on a collection
exit                  // leave the shell (or Ctrl+D)
```

Two ways to run mongosh without typing interactively (my addition) — this is how every example in these notes was tested:

```bash
mongosh --quiet "mongodb://127.0.0.1:27017/nosqlnotes_tmp_demo" --eval 'print(db.getName())'
# nosqlnotes_tmp_demo

mongosh --quiet "mongodb://127.0.0.1:27017/nosqlnotes_tmp_demo" myscript.js   # run a script file
```

## 4. Connecting with a connection string
To connect to anything other than the local default, give mongosh a **connection string**: the server's **address** plus **login details**.

```bash
# no-run (connection templates; placeholders)
mongosh                                                     # local server, port 27017
mongosh "mongodb://127.0.0.1:27017/college"                 # local, open database "college"
mongosh "mongodb://localhost:27018/?replicaSet=rs0"         # a replica set
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>   # Atlas
```

- `--apiVersion 1` asks the server to use **Stable API** version 1, so your commands keep working after server upgrades.
- `--username` makes mongosh **ask for the password** (safer than writing it in the string, where it lands in your shell history).

After connecting you can query the database.

## 5. Basic commands
| # | Task | Command | Runnable equivalent in a script (my addition) |
|---|---|---|---|
| 1 | show databases | `show dbs` | `db.adminCommand({ listDatabases: 1 })` |
| 2 | switch database | `use college` | `db = db.getSiblingDB("college")` |
| 3 | show collections | `show collections` | `db.getCollectionNames()` |
| 4 | insert documents | `db.students.insertOne({...})`, `insertMany([...])` | same |
| 5 | find documents | `db.students.find()` | `db.students.find().toArray()` |

```javascript
// no-run
// interactive shell versions
show dbs
use college
show collections
```

```javascript
db.students.drop();

// 4. insert one, then many
db.students.insertOne({ _id: 1, name: "Asha", age: 25 });
printjson(db.students.insertMany([
  { _id: 2, name: "Ravi", age: 23 },
  { _id: 3, name: "Neha", age: 24 }
]));
// result: { acknowledged: true, insertedIds: { '0': 2, '1': 3 } }

// 3. show collections (script form)
printjson(db.getCollectionNames().filter(n => n === "students"));
// result: [ 'students' ]

// 5. find
printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', age: 25 }, { _id: 2, name: 'Ravi', age: 23 }, { _id: 3, name: 'Neha', age: 24 } ]
```

## 6. Advanced operations
1. **Aggregation** — a pipeline of stages. Example: keep only `completed` orders (`$match`), then **total the amount per customer** (`$group` with `$sum`).
2. **Indexing** — `createIndex({ name: 1 })` builds an index so queries on `name` get faster.
3. **Updating** — `updateOne()` (first match) or `updateMany()` (all matches) with an operator such as `$set`.
4. **Deleting** — `deleteOne()` (first match) or `deleteMany()` (all matches).

```javascript
db.orders.drop();
db.students.drop();

// 1. Aggregation: total of completed orders per customer
db.orders.insertMany([
  { _id: 1, customer_id: "C1", status: "completed", amount: 500 },
  { _id: 2, customer_id: "C2", status: "completed", amount: 300 },
  { _id: 3, customer_id: "C1", status: "completed", amount: 250 },
  { _id: 4, customer_id: "C2", status: "cancelled", amount: 900 }
]);
printjson(db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$customer_id", total: { $sum: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'C1', total: 750 }, { _id: 'C2', total: 300 } ]

// 2. Indexing
db.students.insertMany([{ _id: 1, name: "Asha", age: 25 }, { _id: 2, name: "Ravi", age: 23 }]);
print(db.students.createIndex({ name: 1 }));
// result: name_1

// 3. Updating
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 26 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
printjson(db.students.updateMany({}, { $inc: { age: 1 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }

// 4. Deleting
printjson(db.students.deleteOne({ name: "Asha" }));
// result: { acknowledged: true, deletedCount: 1 }
printjson(db.students.find().toArray());
// result: [ { _id: 2, name: 'Ravi', age: 24 } ]
```

SQL for the same operations (my addition):

| mongosh | SQL |
|---|---|
| `aggregate([{ $match: { status: "completed" } }, { $group: { _id: "$customer_id", total: { $sum: "$amount" } } }])` | `SELECT customer_id, SUM(amount) FROM orders WHERE status = 'completed' GROUP BY customer_id;` |
| `createIndex({ name: 1 })` | `CREATE INDEX ON students (name);` |
| `updateOne({ name: "Asha" }, { $set: { age: 26 } })` | `UPDATE students SET age = 26 WHERE name = 'Asha';` (but SQL updates **all** matches) |
| `deleteOne({ name: "Asha" })` | `DELETE FROM students WHERE name = 'Asha';` (again, all matches) |

## Handy mongosh helpers (my addition)
```javascript
db.staff.drop();
db.staff.insertMany([{ _id: 1, name: "Karan" }, { _id: 2, name: "Meera" }]);

print(typeof db.getName());                          // name of the current database
// result: string
print(db.staff.countDocuments());                    // how many documents
// result: 2
printjson(db.staff.stats().count);                   // collection statistics
// result: 2
const other = db.getSiblingDB(db.getName());          // another database handle without "use"
print(other.staff.findOne({ _id: 2 }).name);
// result: Meera
```

One line to remember: **mongosh = a JavaScript REPL for MongoDB: connect with a connection string, `show dbs` / `use` / `show collections` to move around, and CRUD + `aggregate()` + `createIndex()` to work.**

---
← [MongoDB Compass](02-mongodb-compass.md) | [Section overview](README.md) · [Quick view](notes.md)
