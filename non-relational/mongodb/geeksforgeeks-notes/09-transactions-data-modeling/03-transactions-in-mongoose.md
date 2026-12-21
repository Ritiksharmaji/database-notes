# Transactions in Mongoose
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

**Mongoose** is a Node.js library (an ODM — object document mapper) that adds models and schemas on top of MongoDB. Mongoose transactions are simply **MongoDB transactions used through Mongoose models**.

Key points:
- They are built on MongoDB transactions. The ACID guarantee depends on the **deployment** (replica set or sharded cluster — not a standalone server) and on the **read and write concern** settings.
- They use **sessions**.
- They work across **many documents and collections**.
- All changes are **committed together** or **rolled back together**.

All Mongoose code below is Node.js app code, so it is `// no-run`. After each part there is a runnable **mongosh equivalent**.

## 1. Setup
**Step 1 — set up Mongoose:** install it (`npm install mongoose`) and connect.

**Step 2 — create a session:** `mongoose.startSession()` (default connection) or `conn.startSession()` (a custom connection).

**Step 3 — run the work in a transaction:** use `session.withTransaction()` or the helper `connection.transaction()`. Both commit and roll back for you.

```javascript
// no-run
// Node.js + Mongoose
const mongoose = require("mongoose");

await mongoose.connect("mongodb://127.0.0.1:27018/college?replicaSet=rs0");
const Student = mongoose.model("Student", new mongoose.Schema({ name: String, course: String }));

const session = await mongoose.startSession();
await session.withTransaction(async () => {
  // pass the session to every operation
  await Student.create([{ name: "Asha", course: "DBMS" }], { session });
});
await session.endSession();

// Alternative helper on the connection:
await mongoose.connection.transaction(async (session) => {
  await Student.create([{ name: "Ravi", course: "Java" }], { session });
});
```
Note (my addition): when you pass options to `Model.create()`, the documents must be given as an **array**.

mongosh equivalent:
```javascript
// replset
db.students.drop();
db.createCollection("students");

const session = db.getMongo().startSession();
const sdb = session.getDatabase(db.getName());
session.withTransaction(() => {
  sdb.students.insertOne({ _id: 1, name: "Asha", course: "DBMS" });
});
session.endSession();

printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', course: 'DBMS' } ]
```

## 2. Transactions with Mongoose documents
If you **load** a document with a session, Mongoose **remembers** that session on the document. A later `doc.save()` uses the same session automatically. You can read or set it with `doc.$session()`.

```javascript
// no-run
// Node.js + Mongoose
const Employee = mongoose.model("Employee", new mongoose.Schema({ name: String, dept: String }));
await Employee.createCollection();

const session = await mongoose.startSession();
session.startTransaction();
try {
  await Employee.create([{ name: "Karan", dept: "Sales" }], { session });

  const emp = await Employee.findOne({ name: "Karan" }).session(session);
  console.log(emp.$session() === session);   // true: the doc remembers the session

  emp.dept = "Marketing";
  await emp.save();                           // uses the same session automatically

  await session.commitTransaction();
} catch (err) {
  await session.abortTransaction();
} finally {
  await session.endSession();
}
console.log(await Employee.findOne({ name: "Karan" }));  // dept: 'Marketing'
```

mongosh equivalent (mongosh has no `$session()`; you simply keep using the session's db handle):
```javascript
// replset
db.employees.drop();
db.createCollection("employees");

const session = db.getMongo().startSession();
const emps = session.getDatabase(db.getName()).employees;
session.startTransaction();
try {
  emps.insertOne({ _id: 7, name: "Karan", dept: "Sales" });
  const emp = emps.findOne({ name: "Karan" });
  emp.dept = "Marketing";
  emps.replaceOne({ _id: emp._id }, emp);    // like doc.save()
  session.commitTransaction();
} catch (e) {
  session.abortTransaction();
  print("aborted: " + e.message);
} finally {
  session.endSession();
}
printjson(db.employees.findOne({ name: "Karan" }));
// result: { _id: 7, name: 'Karan', dept: 'Marketing' }
```

## 3. Transactions with the aggregation framework
`Model.aggregate([...]).session(session)` attaches an aggregation to the transaction. This is useful when you need a report that sees the transaction's own, not-yet-committed writes.

```javascript
// no-run
// Node.js + Mongoose
const Sale = mongoose.model("Sale", new mongoose.Schema({ city: String, amount: Number, day: Date }));
await Sale.createCollection();

const session = await mongoose.startSession();
session.startTransaction();
try {
  await Sale.insertMany([
    { city: "Pune",  amount: 400, day: new Date("2026-03-01") },
    { city: "Pune",  amount: 250, day: new Date("2026-03-02") },
    { city: "Delhi", amount: 900, day: new Date("2026-03-02") }
  ], { session });

  const totals = await Sale.aggregate([
    { $group: { _id: "$city", total: { $sum: "$amount" } } }
  ]).session(session);

  await session.commitTransaction();
  console.log(totals);
} catch (err) {
  await session.abortTransaction();
} finally {
  await session.endSession();
}
```

mongosh equivalent:
```javascript
// replset
db.sales.drop();
db.createCollection("sales");

const session = db.getMongo().startSession();
const sales = session.getDatabase(db.getName()).sales;
session.startTransaction();
sales.insertMany([
  { _id: 1, city: "Pune",  amount: 400, day: ISODate("2026-03-01") },
  { _id: 2, city: "Pune",  amount: 250, day: ISODate("2026-03-02") },
  { _id: 3, city: "Delhi", amount: 900, day: ISODate("2026-03-02") }
]);
const totals = sales.aggregate([
  { $group: { _id: "$city", total: { $sum: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray();
session.commitTransaction();
session.endSession();

printjson(totals);
// result: [ { _id: 'Delhi', total: 900 }, { _id: 'Pune', total: 650 } ]
```

## 4. Manual control and rollbacks
### 4.1 Manual transaction control
Call `session.startTransaction()` yourself, then `commitTransaction()` or `abortTransaction()`. Always end the session in `finally`.

```javascript
// no-run
// Node.js + Mongoose
const session = await mongoose.startSession();
session.startTransaction();
try {
  await Student.create([{ name: "Neha", course: "Python" }], { session });
  await session.commitTransaction();
} catch (err) {
  await session.abortTransaction();
  console.error("transaction failed:", err.message);
} finally {
  await session.endSession();
}
```
(The mongosh version is the "Core API: commit" example in the first topic.)

### 4.2 Automatic rollback with `withTransaction()`
`withTransaction()` commits when the function succeeds and rolls back when it throws. You should **not** call `abortTransaction()` yourself inside it — throwing an error is enough. Calling abort by hand there is unnecessary.

```javascript
// no-run
// Node.js + Mongoose
const Order = mongoose.model("Order", new mongoose.Schema({ item: String, qty: Number }));
const session = await mongoose.startSession();
try {
  await session.withTransaction(async () => {
    await Order.create([{ item: "pen", qty: 0 }], { session });
    if (true /* qty check failed */) {
      throw new Error("quantity must be more than zero");   // -> automatic rollback
    }
  });
} catch (err) {
  console.error(err.message);
} finally {
  await session.endSession();
}
```

mongosh equivalent:
```javascript
// replset
db.orders.drop();
db.createCollection("orders");

const session = db.getMongo().startSession();
const orders = session.getDatabase(db.getName()).orders;
try {
  session.withTransaction(() => {
    orders.insertOne({ _id: 1, item: "pen", qty: 0 });
    if (orders.findOne({ _id: 1 }).qty <= 0) {
      throw new Error("quantity must be more than zero");
    }
  });
} catch (e) {
  print(e.message);
  // result: quantity must be more than zero
} finally {
  session.endSession();
}
print(db.orders.countDocuments());
// result: 0
```

## Key ideas summary
| Idea | Mongoose | mongosh |
|---|---|---|
| open a session | `mongoose.startSession()` | `db.getMongo().startSession()` |
| run work in it | pass `{ session }` / `.session(session)` | use `session.getDatabase(name)` |
| auto commit/abort | `session.withTransaction()` or `connection.transaction()` | `session.withTransaction()` |
| manual | `startTransaction` / `commitTransaction` / `abortTransaction` | same names |
| document remembers session | `doc.$session()`, `doc.save()` | — |
| aggregation in a transaction | `Model.aggregate().session(s)` | `sdb.coll.aggregate()` |
| finish | `session.endSession()` | `session.endSession()` |

## One line to remember
In Mongoose, a transaction is only as good as the **session you pass**: an operation without `{ session }` runs **outside** the transaction.

---
← [How ACID Transactions Work in MongoDB](02-how-acid-transactions-work-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Modeling in MongoDB](04-data-modeling-in-mongodb.md) →
