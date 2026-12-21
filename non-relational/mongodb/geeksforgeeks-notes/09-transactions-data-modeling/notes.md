# Transactions and Data Modeling
> Source topics: GeeksforGeeks MongoDB tutorial, section 9. Notes are in my own words.

This section has two halves:

| Part | Topics | Main question it answers |
|---|---|---|
| **Transactions** | transactions, ACID, Mongoose transactions | How do I change many documents so that **all** changes happen or **none**? |
| **Data modeling** | data modelling, relationships, embedded documents, JSON Schema validation, scaling | How should I **shape** my documents and collections, and how do I keep them valid and fast as they grow? |

Setup used in these notes (my addition):
- Normal examples run on a standalone server (`mongodb://127.0.0.1:27017`).
- Transaction examples need a **replica set**. Their code blocks start with `// replset` and run on `mongodb://127.0.0.1:27018/?replicaSet=rs0`.
- MongoDB server **9.0**, shell **mongosh**.

## ===== Transactions in MongoDB =====
A **transaction** is a group of read and write operations that MongoDB treats as **one unit**. Either every operation in the group is saved, or none of them is.

Before version 4.0, MongoDB was atomic only for **one document** at a time. **MongoDB 4.0** added **multi-document ACID transactions** (for replica sets). **MongoDB 4.2** extended them to **sharded clusters** (distributed transactions). (the 4.2 detail is my addition)

Key points:
- One transaction can touch **many documents**, in **many collections**, and even in **many databases**.
- It gives **ACID** guarantees, so the data stays correct even when something fails in the middle.
- It makes **multi-step** jobs (like "take money from A, give it to B, write a log") simple and safe.
- It protects **data integrity** in distributed apps, where many clients write at the same time.

### Why we need it: a single document is already atomic
A write to **one** document is always atomic in MongoDB, even if it changes many fields or array items. So if all the data for one action lives in one document, you do **not** need a transaction. (my addition)

You need a transaction when one business action must change **two or more documents**. Classic examples:
- **Banking**: debit one account, credit another.
- **Order processing / e-commerce**: create the order, reduce the stock, write a payment record.
- **Supply chain and shipping**: move goods from one warehouse record to another.

### ACID transactions in MongoDB
- Several operations are grouped into **one atomic unit**.
- If the transaction is **aborted** on purpose, or **fails before it commits**, MongoDB **rolls back** all its changes.
- Both **multi-document** transactions (one replica set) and **distributed** transactions (across shards) are supported.
- They matter most in critical flows such as **orders and payments**, used by enterprise apps in banking, supply chain, shipping and e-commerce.

### Features of transactions
| Feature | Meaning |
|---|---|
| **Atomic unit** | All operations commit together, or all roll back together. |
| **Consistency across scopes** | Works across documents, collections and databases. |
| **Use cases** | "System of record" apps (the official source of truth, like a bank ledger) and "line of business" apps (the main apps a company runs on, like billing or HR). |
| **Two APIs** | **Core API**: you call start, commit and abort yourself. **Callback API** (`withTransaction`): you give a function; the driver commits if it succeeds and aborts if it throws. |
| **Session-based** | Every transaction runs inside a **client session**. |
| **Time limit** | A transaction that runs longer than **60 seconds** is aborted automatically. (The server setting is `transactionLifetimeLimitSeconds`, default 60 — the setting name is my addition.) |

### How a transaction is written (the steps)
1. **Connect** a client to the server (a replica set or sharded cluster).
2. **Start a session** on that client.
3. **Start a transaction** on the session.
4. Run every read and write **through the session** (pass the session, or use a database handle taken from the session).
5. If all steps worked, **commit** the transaction.
6. If any step failed, **abort** it (roll back).
7. **End the session**.

The page shows these steps with a Python (PyMongo) program. Here is the same idea in my own Python example. It is app code, so it does not run as a mongosh script.

```javascript
// no-run
// Python (PyMongo) — shown in a javascript block only for the checker; it is Python code.
// from pymongo import MongoClient
//
// client = MongoClient("mongodb://127.0.0.1:27018/?replicaSet=rs0")
// school = client["school"]
//
// with client.start_session() as s:
//     s.start_transaction()
//     try:
//         school.fees.insert_one({"student": "Asha", "amount": 12000}, session=s)
//         school.students.update_one({"_id": "asha"},
//                                    {"$set": {"feePaid": True}}, session=s)
//         s.commit_transaction()
//     except Exception as err:
//         print("error:", err)
//         s.abort_transaction()
```

What happens:
- `start_session()` opens a session. Using it in a `with` block closes it automatically.
- `start_transaction()` begins the transaction.
- `insert_one()` and `update_one()` both get `session=s`, so they belong to the transaction.
- `commit_transaction()` saves both changes together.
- In `except`, `abort_transaction()` throws both changes away.

### Core API in mongosh: commit
In mongosh, the session gives you its own database handle: `session.getDatabase(name)`. Every operation through that handle is part of the transaction.

```javascript
// replset
db.accounts.drop();
db.transfers.drop();
db.accounts.insertMany([
  { _id: "asha", balance: 5000 },
  { _id: "ravi", balance: 1000 }
]);
db.createCollection("transfers");

const session = db.getMongo().startSession();
const sdb = session.getDatabase(db.getName());

session.startTransaction({
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" }
});
try {
  sdb.accounts.updateOne({ _id: "asha" }, { $inc: { balance: -1500 } });
  sdb.accounts.updateOne({ _id: "ravi" }, { $inc: { balance: 1500 } });
  sdb.transfers.insertOne({ _id: 1, from: "asha", to: "ravi", amount: 1500 });

  // inside the transaction we see our own change
  printjson(sdb.accounts.findOne({ _id: "asha" }));
  // result: { _id: 'asha', balance: 3500 }

  // outside the transaction, other readers still see the old value
  printjson(db.accounts.findOne({ _id: "asha" }));
  // result: { _id: 'asha', balance: 5000 }

  session.commitTransaction();
  print("committed");
  // result: committed
} catch (e) {
  session.abortTransaction();
  print("aborted: " + e.message);
} finally {
  session.endSession();
}

printjson(db.accounts.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'asha', balance: 3500 }, { _id: 'ravi', balance: 2500 } ]
print(db.transfers.countDocuments());
// result: 1
```

Notes:
- `readConcern: "snapshot"` means the transaction reads from one fixed point in time. `writeConcern: "majority"` means the commit waits until most members have it. (my addition)
- The two `findOne()` calls show **isolation**: until commit, only the transaction itself sees the new balance.

### Core API in mongosh: abort (rollback)
```javascript
// replset
db.stock.drop();
db.orders.drop();
db.stock.insertOne({ _id: "laptop", qty: 3 });
db.createCollection("orders");

const session = db.getMongo().startSession();
const sdb = session.getDatabase(db.getName());

session.startTransaction();
sdb.orders.insertOne({ _id: 101, customer: "Neha", item: "laptop", qty: 5 });
sdb.stock.updateOne({ _id: "laptop" }, { $inc: { qty: -5 } });

// business rule check: stock may not go below zero
const left = sdb.stock.findOne({ _id: "laptop" }).qty;
print("stock after order would be: " + left);
// result: stock after order would be: -2
if (left < 0) {
  session.abortTransaction();
  print("aborted: not enough stock");
  // result: aborted: not enough stock
} else {
  session.commitTransaction();
}
session.endSession();

printjson(db.stock.findOne({ _id: "laptop" }));
// result: { _id: 'laptop', qty: 3 }      <- unchanged
print(db.orders.countDocuments());
// result: 0                               <- the order was rolled back too
```

### Callback API: `withTransaction()`
`session.withTransaction(fn)` starts the transaction, runs `fn`, and:
- **commits** if `fn` finishes normally,
- **aborts** if `fn` throws an error,
- **retries** the whole function on temporary errors (like a write conflict). (the retry detail is my addition)

```javascript
// replset
db.accounts.drop();
db.accounts.insertMany([
  { _id: "neha", balance: 800 },
  { _id: "karan", balance: 200 }
]);

const session = db.getMongo().startSession();
const accts = session.getDatabase(db.getName()).accounts;

// 1) a transfer that breaks a rule -> the function throws -> automatic abort
try {
  session.withTransaction(() => {
    accts.updateOne({ _id: "karan" }, { $inc: { balance: 1000 } });
    const from = accts.findOne({ _id: "neha" });
    if (from.balance < 1000) {
      throw new Error("not enough balance");
    }
    accts.updateOne({ _id: "neha" }, { $inc: { balance: -1000 } });
  });
} catch (e) {
  print("rolled back: " + e.message);
  // result: rolled back: not enough balance
}

// 2) a valid transfer -> automatic commit; the return value is passed back
const msg = session.withTransaction(() => {
  accts.updateOne({ _id: "neha" }, { $inc: { balance: -300 } });
  accts.updateOne({ _id: "karan" }, { $inc: { balance: 300 } });
  return "transfer done";
});
print(msg);
// result: transfer done
session.endSession();

printjson(db.accounts.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'karan', balance: 500 }, { _id: 'neha', balance: 500 } ]
```
In case 1, Karan's `+1000` had already run inside the transaction, but it was thrown away by the abort. That is atomicity.

### Advantages (the ACID properties)
1. **Atomicity** — all or nothing. No half-done updates.
2. **Consistency** — each transaction moves the data from one **valid** state to another valid state. If a rule would be broken, the transaction is rolled back.
3. **Isolation** — transactions that run at the same time behave as if they ran **one after another**. Others never see half-finished work.
4. **Durability** — after commit, the change is on stable storage and survives a crash.

### Disadvantages
1. **Performance cost** — the server has to coordinate and lock, so write-heavy apps get slower.
2. **More complex code** — you must manage sessions, commits, aborts and retries; this grows with every collection you add.
3. **Often not needed** — if your data model keeps related data in one document, single-document atomicity is enough.

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB (mongosh) |
|---|---|
| `BEGIN;` / `START TRANSACTION;` | `session.startTransaction()` |
| `COMMIT;` | `session.commitTransaction()` |
| `ROLLBACK;` | `session.abortTransaction()` |
| one connection = one transaction context | one **session** = one transaction context |
| `SET TRANSACTION ISOLATION LEVEL ...` | `readConcern` / `writeConcern` options of `startTransaction()` |
| (no direct equivalent) | `session.withTransaction(fn)` — commit/abort/retry handled for you |

### One line to remember
A transaction = start a **session**, do every operation **through that session**, then **commit** (all saved) or **abort** (nothing saved); single-document writes never need one.

## ===== How ACID Transactions Work in MongoDB =====
An ACID transaction lets several operations run as one unit. It promises three big things:
- **all-or-nothing** execution,
- **consistent and isolated** changes across documents and collections,
- **durable** results after commit.

### The transaction workflow (states)
A transaction moves through these states:

```
                  all operations done
   ┌────────┐   ─────────────────────▶  ┌─────────────────────┐   saved    ┌───────────┐
   │ ACTIVE │                           │ PARTIALLY COMMITTED │ ─────────▶ │ COMMITTED │
   └────────┘                           └─────────────────────┘            └─────┬─────┘
       │                                          │                              │
       │ error                                    │ error before save            ▼
       ▼                                          ▼                        ┌────────────┐
   ┌────────┐            roll back          ┌─────────┐                    │ TERMINATED │
   │ FAILED │ ────────────────────────────▶ │ ABORTED │ ─────────────────▶ │  (ended)   │
   └────────┘                               └─────────┘                    └────────────┘
```

| State | What it means |
|---|---|
| **Active** | The transaction has started and is doing its reads and writes. |
| **Partially committed** | The last operation has run, but the results are **not yet permanent**. |
| **Committed** | The changes are now **saved** in the database. |
| **Terminated** | The transaction is **finished** (after commit or after abort). |
| **Failed** | Something went wrong while it was running. |
| **Aborted** | The changes were **rolled back**; the data is as it was before the transaction. |

### Atomicity
- The transaction is **one unit**: it fully finishes, or it is fully undone.
- A **partial** result is never stored. Rollback happens on an explicit abort or on any failure before commit.
- This stops the database from ending up in a broken state.

**Example (my own):** Asha sends ₹2,000 to Ravi. The debit from Asha works, then the server crashes before Ravi is credited. Because the commit never happened, **both** changes are discarded. Asha still has her money, and Ravi's balance is unchanged.

### Consistency
- Data moves from one **valid** state to another **valid** state.
- All rules (validation, unique indexes, your business checks) must still hold. An invalid change is **rejected**, and the transaction is aborted.

**Example (my own):** In a marks system, `grade` may only be `"A"`, `"B"`, `"C"`, `"D"` or `"F"`. A transaction that tries to set Karan's grade to `"Z"` fails validation, so the whole transaction is aborted. This example shows it running:

```javascript
// replset
db.marks.drop();
db.createCollection("marks", {
  validator: { $jsonSchema: {
    bsonType: "object",
    properties: { grade: { enum: ["A", "B", "C", "D", "F"] } }
  } }
});
db.marks.insertMany([
  { _id: "karan", grade: "B" },
  { _id: "neha",  grade: "C" }
]);

const session = db.getMongo().startSession();
const marks = session.getDatabase(db.getName()).marks;
try {
  session.withTransaction(() => {
    marks.updateOne({ _id: "neha" },  { $set: { grade: "A" } });   // valid
    marks.updateOne({ _id: "karan" }, { $set: { grade: "Z" } });   // invalid
  });
} catch (e) {
  print("aborted, code " + e.code + ": " + e.message);
  // result: aborted, code 121: Plan executor error during update :: caused by :: Document failed validation
}
session.endSession();

printjson(db.marks.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'karan', grade: 'B' }, { _id: 'neha', grade: 'C' } ]
// Neha's valid change was rolled back together with the invalid one.
```

### Isolation
- Transactions running at the same time **do not disturb** each other.
- Changes that are **not committed** are hidden from other sessions. So there are **no dirty reads** and nobody sees a half-finished state.

**Example (my own):** While transaction T1 is adding ₹500 to Neha's account, transaction T2 reads Neha's balance. T2 sees **either** the old balance **or** the final committed balance — never something in between. (The first commit example above shows this with two `findOne()` calls.)

### Durability
- After commit, changes are **permanent**. They survive crashes, restarts and power cuts.
- After a failure, MongoDB recovers using its journal and returns to the **last consistent state**. (the word "journal" is my addition)

**Example (my own):** Karan's fee payment commits, and one second later the server loses power. When it restarts, the payment is still there.

Tip (my addition): For the strongest durability on a replica set, commit with `writeConcern: { w: "majority" }`, so the commit is on most members before it is acknowledged.

### How a multi-document transaction works (step by step)
1. **Start** — open a session and begin a transaction.
2. **Define operations** — every insert, update, delete and read uses **that same session**.
3. **Execute** — run all the steps while the transaction is active.
4. **Isolation** — other sessions do not see the uncommitted changes.
5. **Consistency** — rules and constraints are checked so the data stays valid.
6. **Atomicity** — if any step fails, everything is rolled back.
7. **Commit** — when every step succeeds, the changes are saved for good.
8. **Rollback** — on an error or a failed business check, abort instead.
9. **Durability** — committed data stays after restarts and crashes.

### ACID vs BASE
| Point | ACID | BASE |
|---|---|---|
| **Consistency** | **Strong** — every read sees the latest committed data | **Eventual** — copies may disagree for a short time, then agree |
| **Transactions** | Complex multi-step transactions with rollback | Little or no transaction support |
| **Availability** | May give up some availability to stay consistent | Puts **high availability** first |
| **Durability** | Permanent as soon as committed | Durable "over time"; state settles eventually |
| **Typical uses** | Banking, finance, other critical systems | Huge distributed systems, web apps, caches |

BASE stands for **B**asically **A**vailable, **S**oft state, **E**ventually consistent. (my addition) MongoDB can behave in either style: transactions plus majority read/write concern give ACID behaviour, while reading from secondaries gives BASE-like behaviour. (my addition)

### One line to remember
ACID = **A**ll-or-nothing, **C**orrect rules kept, **I**nvisible until commit, **D**urable after commit.

## ===== Transactions in Mongoose =====
**Mongoose** is a Node.js library (an ODM — object document mapper) that adds models and schemas on top of MongoDB. Mongoose transactions are simply **MongoDB transactions used through Mongoose models**.

Key points:
- They are built on MongoDB transactions. The ACID guarantee depends on the **deployment** (replica set or sharded cluster — not a standalone server) and on the **read and write concern** settings.
- They use **sessions**.
- They work across **many documents and collections**.
- All changes are **committed together** or **rolled back together**.

All Mongoose code below is Node.js app code, so it is `// no-run`. After each part there is a runnable **mongosh equivalent**.

### 1. Setup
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

### 2. Transactions with Mongoose documents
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

### 3. Transactions with the aggregation framework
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

### 4. Manual control and rollbacks
#### 4.1 Manual transaction control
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

#### 4.2 Automatic rollback with `withTransaction()`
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

### Key ideas summary
| Idea | Mongoose | mongosh |
|---|---|---|
| open a session | `mongoose.startSession()` | `db.getMongo().startSession()` |
| run work in it | pass `{ session }` / `.session(session)` | use `session.getDatabase(name)` |
| auto commit/abort | `session.withTransaction()` or `connection.transaction()` | `session.withTransaction()` |
| manual | `startTransaction` / `commitTransaction` / `abortTransaction` | same names |
| document remembers session | `doc.$session()`, `doc.save()` | — |
| aggregation in a transaction | `Model.aggregate().session(s)` | `sdb.coll.aggregate()` |
| finish | `session.endSession()` | `session.endSession()` |

### One line to remember
In Mongoose, a transaction is only as good as the **session you pass**: an operation without `{ session }` runs **outside** the transaction.

## ===== Data Modeling in MongoDB =====
**Data modeling** means deciding how to shape your **documents and collections** so they match the way your app **reads and writes** data.

Goals:
- fast queries,
- room to **scale** later,
- good use of MongoDB's **flexible schema**.

What data modeling covers:
- Designing document and collection structures for **efficient storage and queries**.
- Using the **flexible schema** for data that changes shape over time.
- Optimizing for the app's **read and write patterns**.
- Better performance through **storage efficiency and indexing**.
- Planning for **scalability** and new requirements.

Big difference from SQL (my addition): in SQL you first normalize the data, then write queries. In MongoDB you first list the **queries**, then design documents that answer them cheaply.

### The two data model designs
There are two main strategies. Choose based on the situation.

```
  EMBEDDED (one document)                 NORMALIZED (references)
  ┌────────────────────────────┐          ┌──────────────┐
  │ student                    │          │ students     │◀──────────┐
  │  _id, studentId            │          │ _id, studId  │           │ stdRef
  │  personal: { ... }         │          └──────────────┘           │
  │  contact:  { ... }         │          ┌──────────────┐  ┌─────────┴────┐  ┌──────────────┐
  │  address:  { ... }         │          │ personal     │  │ contacts     │  │ addresses    │
  └────────────────────────────┘          │ stdRef, ...  │  │ stdRef, ...  │  │ stdRef, ...  │
                                          └──────────────┘  └──────────────┘  └──────────────┘
```

#### 1. Embedded data model
Related data is stored as **sub-documents inside one document**. You don't need joins.

```javascript
db.students.drop();
db.students.insertOne({
  _id: 1,
  studentId: "STU-2026-01",
  personal: { firstName: "Asha", lastName: "Verma", dob: ISODate("2005-08-14") },
  contact:  { email: "asha@college.test", phone: "98000 11111" },
  address:  { city: "Pune", state: "Maharashtra", pin: "411001" }
});

// one query returns everything about Asha
printjson(db.students.findOne({ studentId: "STU-2026-01" }, { _id: 0, "contact.email": 1, "address.city": 1 }));
// result: { contact: { email: 'asha@college.test' }, address: { city: 'Pune' } }

// one atomic update can change two sub-documents together
db.students.updateOne({ _id: 1 }, { $set: { "contact.phone": "98000 22222", "address.city": "Mumbai" } });
printjson(db.students.findOne({ _id: 1 }, { _id: 0, "contact.phone": 1, "address.city": 1 }));
// result: { contact: { phone: '98000 22222' }, address: { city: 'Mumbai' } }
```
In real apps `_id` is often `ObjectId()` (generated automatically). I use small numbers so the output is stable.

| Advantages | Disadvantages |
|---|---|
| **Faster reads** — one query gets all related data | **Duplicate data** — the same info may be copied into many documents, using more storage |
| **Atomic writes** — one document is updated all at once | **Size limit** — a document can be at most **16 MB** |

#### 2. Normalized data model
Related data lives in **separate collections**, linked by **references** (IDs). Good for big, shared or hierarchical data.

```javascript
db.students.drop();
db.personal.drop();
db.contacts.drop();
db.addresses.drop();

db.students.insertOne({ _id: 1, studentId: "STU-2026-01" });
db.personal.insertOne({ _id: 11, stdRef: 1, firstName: "Asha", lastName: "Verma" });
db.contacts.insertOne({ _id: 21, stdRef: 1, email: "asha@college.test" });
db.addresses.insertOne({ _id: 31, stdRef: 1, city: "Pune", pin: "411001" });

// to rebuild the full picture we must join (here with $lookup)
printjson(db.students.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "personal",  localField: "_id", foreignField: "stdRef", as: "personal" } },
  { $lookup: { from: "addresses", localField: "_id", foreignField: "stdRef", as: "address" } },
  { $project: { _id: 0, studentId: 1, name: { $first: "$personal.firstName" }, city: { $first: "$address.city" } } }
]).toArray());
// result: [ { studentId: 'STU-2026-01', name: 'Asha', city: 'Pune' } ]
```

| Advantages | Disadvantages |
|---|---|
| **Less duplication** — shared data is stored once | **Slower reads** — needs several queries or `$lookup` joins |
| Good for **many-to-many** relationships | Relationships across collections are **harder to manage** (no foreign keys) |

### Advantages of doing data modeling
- Better app **performance** from a schema built for the queries.
- **Faster development**, because documents map easily to objects in code.
- Clearer **understanding** of the data, plus agreed standards and validation.
- Easier **scaling and maintenance** over the long run.

### Best practices
1. **Design around the app's needs** — model data the way it is queried and updated.
2. **Separate collections by entity** — keep unrelated things (students vs. invoices) in different collections.
3. **Embed data that is read together** — put it in one document.
4. **Avoid heavy joins at read time** — it is better to do the "joining" work when you **write** (copy the needed fields in) than on every read.
5. **Use the aggregation framework** for complex queries and transformations.

### Embed or reference? A quick rule table (my addition)
| Situation | Choose |
|---|---|
| Child data is always read with the parent | **Embed** |
| One-to-few (a person's 2–3 addresses) | **Embed** (array) |
| One-to-many that can grow without limit (a product's reviews, log lines) | **Reference** (or bucket) |
| Many-to-many (students ↔ courses) | **Reference** (array of ids) |
| Child is updated often and on its own | **Reference** |
| Child is shared by many parents and must stay the same everywhere | **Reference** |

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| table | collection |
| row | document |
| normalize into many tables | **embed** or **reference**, chosen by query pattern |
| `FOREIGN KEY` | a reference field (not enforced by the server) |
| `JOIN` | `$lookup` (or no join at all, by embedding) |
| fixed columns | flexible fields + optional `$jsonSchema` validation |

### One line to remember
**Embed** what you read together, **reference** what grows without limit or is shared.

## ===== Creating Relationships in MongoDB =====
MongoDB gives three ways to connect related data:
1. **Embedded documents** — related data inside one document; fastest reads.
2. **References** (normalized model) — documents in separate collections linked by IDs.
3. **`$lookup`** (aggregation stage) — joins collections **at query time**; useful for complex cases like many-to-many.

The right choice is a balance between **performance**, **structure** and **query flexibility**.

### 1. Embedded document model
- Related data is stored as **sub-documents** in one document.
- **One query** returns the related data.
- Data that sits together is **faster to read**.
- Best when the data is **usually accessed together**.

#### 1a. One-to-one with embedded documents
**Scenario:** a student and their address.

**Before embedding** — two separate documents linked by the student's name. To show both you need two queries:
```
students:  { _id: 1, name: "Ravi", course: "BCA" }
addresses: { student: "Ravi", street: "12 MG Road", city: "Indore", pin: "452001" }
```

**After embedding** — the address becomes a sub-document:
```javascript
db.students.drop();
db.students.insertOne({
  _id: 1,
  name: "Ravi",
  course: "BCA",
  address: { street: "12 MG Road", city: "Indore", pin: "452001" }
});

// show only Ravi's address (dot notation reaches into the sub-document)
printjson(db.students.findOne({ name: "Ravi" }, { _id: 0, address: 1 }));
// result: { address: { street: '12 MG Road', city: 'Indore', pin: '452001' } }

printjson(db.students.findOne({ name: "Ravi" }, { _id: 0, "address.city": 1 }));
// result: { address: { city: 'Indore' } }
```

Advantages:
- **One query** gets everything.
- Better read speed and **data locality** (related data sits together on disk).
- **Atomic updates** inside one document.

Limitations:
- The document keeps **growing** as you embed more (academics, sports, hostel, ...).
- Very large documents make reads **slower**, because the whole document is loaded even when you need one field.

**The subset pattern** (the fix for growing documents):
- Keep the **frequently used** fields in the main document.
- Move **large or rarely used** data to a separate collection.
- Benefit: lighter main documents, faster common queries.
- Cost: more maintenance, and the data is spread over collections, so it is harder to keep track of.

(A full runnable subset-pattern example is in "Schema design patterns" below.)

#### 1b. One-to-many with embedded documents
**Scenario:** one student has **several** addresses (permanent and current).

**Before embedding** — each address is its own document with a `type` field:
```
{ student: "Neha", type: "permanent", street: "5 Lake View", city: "Bhopal", pin: "462001" }
{ student: "Neha", type: "current",   street: "B-204 Hostel", city: "Pune",  pin: "411007" }
```

**After embedding** — an **array** of address sub-documents:
```javascript
db.students.drop();
db.students.insertOne({
  _id: 2,
  name: "Neha",
  addresses: [
    { type: "permanent", street: "5 Lake View",  city: "Bhopal", pin: "462001" },
    { type: "current",   street: "B-204 Hostel", city: "Pune",   pin: "411007" }
  ]
});

// all addresses, one query
printjson(db.students.findOne({ name: "Neha" }, { _id: 0, "addresses.type": 1, "addresses.city": 1 }));
// result: { addresses: [ { type: 'permanent', city: 'Bhopal' }, { type: 'current', city: 'Pune' } ] }

// only the current address ($elemMatch in a projection returns the first matching element)
printjson(db.students.findOne({ name: "Neha" }, { _id: 0, addresses: { $elemMatch: { type: "current" } } }));
// result: { addresses: [ { type: 'current', street: 'B-204 Hostel', city: 'Pune', pin: '411007' } ] }
```

Advantages:
- All related data in **one query**.
- **Fewer reads** and simpler query code.
- **Arrays** fit one-to-many naturally.
- Data stays **together**.

Guidelines:
- Use a **bounded** array — one that stays small (a few addresses), not one that grows forever.
- Embed when the related items are **read together** with the parent.

#### SQL ↔ MongoDB for one-to-many (my addition)
| SQL | MongoDB (embedded) |
|---|---|
| `addresses` table with `student_id` foreign key | `addresses` array inside the student document |
| `SELECT ... FROM students JOIN addresses ...` | `findOne({ name: ... })` — no join |
| `WHERE a.type = 'current'` | `{ "addresses.type": "current" }` or `$elemMatch` |

### 2. Reference model (normalized)
- Related data sits in **separate collections**, linked by **IDs**.
- Each side can be **queried and updated on its own**.
- Fits normalized relationships and **large or shared** data.

#### One-to-many with document references
**Scenario:** one teacher teaches several classes.

**Before referencing** — each class stores the teacher's id; to list a teacher's classes you search the classes collection.

**After referencing** — the teacher document holds an **array of class ids**. The classes stay in their own collection and can grow without changing the teacher's shape.

```javascript
db.teachers.drop();
db.classes.drop();

db.classes.insertMany([
  { _id: "C101", subject: "DBMS",       room: "Lab 1" },
  { _id: "C102", subject: "SQL Basics", room: "R-204" },
  { _id: "C103", subject: "MongoDB",    room: "Lab 2" }
]);
db.teachers.insertOne({ _id: 1, name: "Mr. Iyer", classIds: ["C101", "C103"] });

// step 1: get the ids (projection on the array field)
const t = db.teachers.findOne({ name: "Mr. Iyer" }, { _id: 0, classIds: 1 });
printjson(t);
// result: { classIds: [ 'C101', 'C103' ] }

// step 2: fetch the classes with those ids
printjson(db.classes.find({ _id: { $in: t.classIds } }, { subject: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'C101', subject: 'DBMS' }, { _id: 'C103', subject: 'MongoDB' } ]
```

### 3. `$lookup` — joining at query time
`$lookup` is an aggregation stage that pulls matching documents from another collection into an array field. It does in one query what the two steps above did by hand. (The page names `$lookup` but gives no example; the examples below are my addition.)

```javascript
db.teachers.drop();
db.classes.drop();
db.classes.insertMany([
  { _id: "C101", subject: "DBMS" },
  { _id: "C102", subject: "SQL Basics" },
  { _id: "C103", subject: "MongoDB" }
]);
db.teachers.insertOne({ _id: 1, name: "Mr. Iyer", classIds: ["C101", "C103"] });

printjson(db.teachers.aggregate([
  { $match: { name: "Mr. Iyer" } },
  { $lookup: { from: "classes", localField: "classIds", foreignField: "_id", as: "classes" } },
  { $project: { _id: 0, name: 1, subjects: { $sortArray: { input: "$classes.subject", sortBy: 1 } } } }
]).toArray());
// result: [ { name: 'Mr. Iyer', subjects: [ 'DBMS', 'MongoDB' ] } ]
```
When `localField` is an array, `$lookup` matches **any** element of it. The joined array does not keep any fixed order, so I sort it with `$sortArray`. (my addition)

#### Many-to-many (my addition)
**Scenario:** a student takes many courses; a course has many students. Store an array of ids on **one** side (the side whose list stays small), and use `$lookup` when you need the other direction.

```javascript
db.students.drop();
db.courses.drop();
db.courses.insertMany([
  { _id: "DB1", title: "Databases" },
  { _id: "JV1", title: "Java" },
  { _id: "PY1", title: "Python" }
]);
db.students.insertMany([
  { _id: 1, name: "Asha",  courseIds: ["DB1", "JV1"] },
  { _id: 2, name: "Ravi",  courseIds: ["DB1"] },
  { _id: 3, name: "Karan", courseIds: ["JV1", "PY1"] }
]);

// direction 1: courses of each student
printjson(db.students.aggregate([
  { $lookup: { from: "courses", localField: "courseIds", foreignField: "_id", as: "c" } },
  { $project: { _id: 0, name: 1, courses: { $sortArray: { input: "$c.title", sortBy: 1 } } } }
]).toArray());
// result: [ { name: 'Asha', courses: [ 'Databases', 'Java' ] },
//           { name: 'Ravi', courses: [ 'Databases' ] },
//           { name: 'Karan', courses: [ 'Java', 'Python' ] } ]

// direction 2: students in each course
printjson(db.courses.aggregate([
  { $lookup: { from: "students", localField: "_id", foreignField: "courseIds", as: "s" } },
  { $project: { title: 1, students: { $sortArray: { input: "$s.name", sortBy: 1 } } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'DB1', title: 'Databases', students: [ 'Asha', 'Ravi' ] },
//           { _id: 'JV1', title: 'Java', students: [ 'Asha', 'Karan' ] },
//           { _id: 'PY1', title: 'Python', students: [ 'Karan' ] } ]
```

### SQL ↔ MongoDB relationships (my addition)
| Relationship | SQL | MongoDB |
|---|---|---|
| one-to-one | same table, or FK with `UNIQUE` | embedded sub-document |
| one-to-few | child table + FK | embedded array |
| one-to-many (big) | child table + FK | references (child stores parent id, or parent stores id array) |
| many-to-many | junction table | id array on one side + `$lookup` |
| `JOIN` | `JOIN ... ON` | `$lookup` |

### One line to remember
Three tools for relationships: **embed** (fast, one document), **reference** (ids, separate collections), **`$lookup`** (join when you read).

## ===== Embedded Documents in MongoDB =====
An **embedded document** (also called a **nested document** or sub-document) is a document stored **inside another document**, as the value of a field. This builds a **hierarchy** of data.

The main benefit: related data comes back in **one query**, which is great for **read-heavy** apps.

Key characteristics:
- Documents **inside** documents (a nested structure).
- Hierarchies (whole → part) are shown **naturally**.
- **One query** returns the related data.
- Fewer **joins between collections** are needed.

> **Limits:** nesting can go at most **100 levels** deep, and the whole document must stay within **16 MB**.

### Creating embedded documents
- Use **nested curly braces** `{ }` as a field's value.
- Related data becomes **sub-documents under a parent field**.
- You can nest at **several levels**.
- You read it all with **one query**.

#### Syntax
```javascript
// no-run
db.collection.insertOne({
  field1: value1,
  field2: value2,
  parentField: {                 // level 1: embedded document
    subField1: valueA,
    subField2: valueB,
    deeperField: {               // level 2: embedded inside embedded
      innerField1: valueC
    }
  }
});
```

#### Example 1: a name as an embedded document
```javascript
db.courses.drop();
db.courses.insertOne({
  _id: 1,
  instructor: { first: "Karan", middle: "Dev", last: "Malhotra" },
  title: "Intro to NoSQL"
});
printjson(db.courses.findOne({ _id: 1 }));
// result: { _id: 1, instructor: { first: 'Karan', middle: 'Dev', last: 'Malhotra' }, title: 'Intro to NoSQL' }
```

#### Example 2: course details with nested payment details (two levels)
```javascript
db.courses.drop();
db.courses.insertMany([
  { _id: 1, instructor: { first: "Karan", middle: "Dev", last: "Malhotra" }, title: "Intro to NoSQL" },
  {
    _id: 2,
    title: "MongoDB in Practice",
    details: {
      durationWeeks: 6,
      level: "intermediate",
      payment: {                     // embedded inside "details"
        fee: 4999,
        currency: "INR",
        emi: true
      }
    }
  }
]);

print(db.courses.countDocuments());
// result: 2

// dot notation goes through each level
printjson(db.courses.find({ "details.payment.emi": true }, { _id: 0, title: 1, "details.payment.fee": 1 }).toArray());
// result: [ { title: 'MongoDB in Practice', details: { payment: { fee: 4999 } } } ]
```
Now the `courses` collection has two documents, and both use nested documents.

### Querying and updating nested fields (my addition)
```javascript
db.courses.drop();
db.courses.insertOne({
  _id: 2,
  title: "MongoDB in Practice",
  details: { durationWeeks: 6, payment: { fee: 4999, currency: "INR" } }
});

// 1) dot notation for one nested field (most common)
print(db.courses.countDocuments({ "details.payment.fee": { $lt: 5000 } }));
// result: 1

// 2) matching the WHOLE sub-document needs the exact same fields in the exact same order
print(db.courses.countDocuments({ "details.payment": { currency: "INR", fee: 4999 } }));
// result: 0   (wrong field order)
print(db.courses.countDocuments({ "details.payment": { fee: 4999, currency: "INR" } }));
// result: 1

// 3) update one nested field without touching its neighbours
db.courses.updateOne({ _id: 2 }, { $set: { "details.payment.fee": 3999 } });
printjson(db.courses.findOne({ _id: 2 }, { _id: 0, details: 1 }));
// result: { details: { durationWeeks: 6, payment: { fee: 3999, currency: 'INR' } } }
```

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| separate `payment` table + join | `details.payment` sub-document |
| `SELECT p.fee FROM ... JOIN ...` | projection `{ "details.payment.fee": 1 }` |
| `UPDATE payment SET fee = ...` | `$set: { "details.payment.fee": ... }` |

### One line to remember
Embedded documents are **objects inside objects**; reach them with **dot notation**, and stay under **100 levels and 16 MB**.

## ===== JSON Schema Validation in MongoDB =====
MongoDB is schema-flexible, but you can still add **rules** for a collection. **JSON Schema validation** uses the **`$jsonSchema`** operator to say which fields are required, what type they must be, and what values are allowed. The server checks the rules on **every insert and update**.

What you can do with it:
- Set **field types** and **required fields** with `$jsonSchema`.
- Add constraints like **regex patterns**, **number ranges** (`minimum`/`maximum`) and **allowed values** (`enum`).
- The check runs on both **inserts** and **updates**.
- You get structure **without losing** the flexible schema (fields not mentioned are still free).

The three steps: **write the rules → attach them to a collection → test them.**

### Step 1: Create the JSON schema
A schema is an object. The common keywords:

| Keyword | Meaning |
|---|---|
| `bsonType: "object"` | the document must be an object |
| `required: [ ... ]` | these fields must exist |
| `properties: { ... }` | rules per field |
| `bsonType: "string" / "int" / "double" / "date" / "array" ...` | type of a field |
| `pattern` | the string must match this regular expression |
| `minimum` / `maximum` | number range (my addition) |
| `enum` | the value must be one of this list |
| `description` | text shown in the error details to explain the rule |

My schema for a `members` collection: four required fields, two strings, an integer age, and an email that must look like `name@domain.xx`.

```javascript
// no-run
{
  $jsonSchema: {
    bsonType: "object",
    required: ["first_name", "last_name", "age", "email"],
    properties: {
      first_name: { bsonType: "string", description: "first name, text, required" },
      last_name:  { bsonType: "string", description: "last name, text, required" },
      age:        { bsonType: "int",    minimum: 16, description: "whole number, 16 or more" },
      email:      { bsonType: "string",
                    pattern: "^[^@\\s]+@[^@\\s]+\\.[a-zA-Z]{2,}$",
                    description: "must look like an email address" }
    }
  }
}
```

### Step 2: Add the schema to a collection
Pass it as the **`validator`** option of `db.createCollection()`. From now on, bad inserts and updates are **rejected**.

### Step 3: Insert documents and test
This block does steps 1–3 together. Failing inserts are wrapped in `try/catch`, so the script keeps running and we can print the error.

```javascript
db.members.drop();
db.createCollection("members", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["first_name", "last_name", "age", "email"],
      properties: {
        first_name: { bsonType: "string" },
        last_name:  { bsonType: "string" },
        age:        { bsonType: "int", minimum: 16 },
        email:      { bsonType: "string", pattern: "^[^@\\s]+@[^@\\s]+\\.[a-zA-Z]{2,}$" }
      }
    }
  }
});

// A) invalid: the email has no "@"
try {
  db.members.insertOne({ _id: 1, first_name: "Ravi", last_name: "Kumar", age: 22, email: "ravi.kumar-at-mail" });
} catch (e) {
  print(e.code + " " + e.message);
  // result: 121 Document failed validation
  const why = e.errInfo.details.schemaRulesNotSatisfied[0].propertiesNotSatisfied[0];
  print(why.propertyName + ": " + why.details[0].reason);
  // result: email: regular expression did not match
}

// B) invalid: a required field is missing
try {
  db.members.insertOne({ _id: 2, first_name: "Neha", age: 20, email: "neha@mail.com" });
} catch (e) {
  printjson(e.errInfo.details.schemaRulesNotSatisfied[0]);
  // result: { operatorName: 'required', specifiedAs: { required: [ 'first_name', 'last_name', 'age', 'email' ] }, missingProperties: [ 'last_name' ] }
}

// C) valid: passes every rule
printjson(db.members.insertOne({ _id: 3, first_name: "Asha", last_name: "Verma", age: 21, email: "asha@mail.com" }));
// result: { acknowledged: true, insertedId: 3 }

// D) updates are checked too
try {
  db.members.updateOne({ _id: 3 }, { $set: { age: 12 } });
} catch (e) {
  print("update rejected: " + e.message);
  // result: update rejected: Plan executor error during update :: caused by :: Document failed validation
}

print(db.members.countDocuments());
// result: 1
```
Only Asha's document was stored. The invalid writes never reached the collection. For updates, the message has an extra prefix (`Plan executor error during update :: caused by ::`), but the code is still **121**.

Note (my addition): in mongosh, a whole number like `21` is sent as a 32-bit **int**, so it passes `bsonType: "int"`. From other drivers a number may arrive as a **double**; use `bsonType: ["int", "long"]` or `"number"` if you want to accept any numeric type.

### Extra validation options (my addition)
| Option | Values | Meaning |
|---|---|---|
| `validationLevel` | `"strict"` (default) | check every insert and update |
| | `"moderate"` | check inserts, and updates to documents that were already valid |
| `validationAction` | `"error"` (default) | reject invalid writes |
| | `"warn"` | allow the write, but write a warning to the server log |

Add or change rules on an **existing** collection with `collMod`:
```javascript
db.members.drop();
db.members.insertOne({ _id: 1, first_name: "Karan" });          // no rules yet

db.runCommand({
  collMod: "members",
  validator: { $jsonSchema: { required: ["first_name", "email"] } },
  validationLevel: "moderate",
  validationAction: "error"
});

try {
  db.members.insertOne({ _id: 2, first_name: "Meera" });         // missing email
} catch (e) {
  print(e.message);
  // result: Document failed validation
}
printjson(db.getCollectionInfos({ name: "members" })[0].options.validationLevel);
// result: 'moderate'
```

### Benefits of JSON Schema validation
- **Data integrity** — the structure rules are enforced by the server, so fewer bugs slip through from app code.
- **Consistency** — documents keep the same shape and types, which code that reads them depends on.
- **Stops bad data** — incomplete or wrong documents are blocked **before** they are stored.

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB `$jsonSchema` |
|---|---|
| `NOT NULL` | `required: [...]` |
| column type `INT`, `VARCHAR` | `bsonType: "int"`, `"string"` |
| `CHECK (age >= 16)` | `minimum: 16` |
| `CHECK (grade IN ('A','B'))` | `enum: ["A", "B"]` |
| `CHECK (email ~ '...')` | `pattern: "..."` |
| `ALTER TABLE ... ADD CONSTRAINT` | `collMod` with a new `validator` |

### One line to remember
`$jsonSchema` in the collection's `validator` gives MongoDB **NOT NULL, types and CHECK rules**; invalid writes fail with **code 121, "Document failed validation"**.

## ===== Schema Design Patterns (my addition) =====
These patterns are common answers to "how should I shape this data?". The subset pattern is named on the relationships page; the full examples here are my addition.

### Subset pattern (my addition)
Keep only the **most-used part** of a big list in the main document; keep the rest in another collection.

```javascript
db.products.drop();
db.reviews.drop();

db.reviews.insertMany([
  { _id: 1, productId: "P1", by: "Asha",  stars: 5, at: ISODate("2026-03-01") },
  { _id: 2, productId: "P1", by: "Ravi",  stars: 3, at: ISODate("2026-03-05") },
  { _id: 3, productId: "P1", by: "Neha",  stars: 4, at: ISODate("2026-03-09") },
  { _id: 4, productId: "P1", by: "Karan", stars: 2, at: ISODate("2026-03-12") }
]);

// product page needs only the 2 newest reviews -> embed just those
const latest = db.reviews.find({ productId: "P1" }, { _id: 0, by: 1, stars: 1 })
                         .sort({ at: -1 }).limit(2).toArray();
db.products.insertOne({ _id: "P1", name: "Desk Lamp", recentReviews: latest });

printjson(db.products.findOne({ _id: "P1" }));
// result: { _id: 'P1', name: 'Desk Lamp', recentReviews: [ { by: 'Karan', stars: 2 }, { by: 'Neha', stars: 4 } ] }
print(db.reviews.countDocuments({ productId: "P1" }));   // "see all reviews" page reads this
// result: 4
```

### Bucket pattern (my addition)
Group many small, time-based items (sensor readings, log lines) into **one document per time window**. Fewer, bigger documents; no unbounded arrays.

```javascript
db.readings.drop();

function addReading(sensor, at, temp) {
  const hour = new Date(at); hour.setUTCMinutes(0, 0, 0);
  db.readings.updateOne(
    { sensor: sensor, hour: hour, count: { $lt: 60 } },      // max 60 per bucket
    { $push: { values: { at: at, temp: temp } }, $inc: { count: 1, sum: temp } },
    { upsert: true }
  );
}
addReading("lab-1", ISODate("2026-03-15T10:05:00Z"), 24);
addReading("lab-1", ISODate("2026-03-15T10:20:00Z"), 26);
addReading("lab-1", ISODate("2026-03-15T11:02:00Z"), 25);

printjson(db.readings.find({}, { _id: 0, sensor: 1, hour: 1, count: 1, sum: 1 }).sort({ hour: 1 }).toArray());
// result: [ { hour: ISODate('2026-03-15T10:00:00.000Z'), sensor: 'lab-1', count: 2, sum: 50 },
//           { hour: ISODate('2026-03-15T11:00:00.000Z'), sensor: 'lab-1', count: 1, sum: 25 } ]
```
(MongoDB's built-in **time series collections** do this bucketing for you automatically.)

### Computed pattern
Store a value that is **expensive to calculate** (a total, an average, a count) and update it **when you write**, instead of computing it on every read.

```javascript
db.courseStats.drop();
db.courseStats.insertOne({ _id: "DB1", ratingsCount: 0, ratingsSum: 0, avgRating: 0 });

function rate(courseId, stars) {
  db.courseStats.updateOne({ _id: courseId }, [
    { $set: { ratingsCount: { $add: ["$ratingsCount", 1] }, ratingsSum: { $add: ["$ratingsSum", stars] } } },
    { $set: { avgRating: { $round: [{ $divide: ["$ratingsSum", "$ratingsCount"] }, 2] } } }
  ]);
}
rate("DB1", 5); rate("DB1", 4); rate("DB1", 4);

printjson(db.courseStats.findOne({ _id: "DB1" }));
// result: { _id: 'DB1', ratingsCount: 3, ratingsSum: 13, avgRating: 4.33 }
```

### Extended reference pattern
Keep the reference id **and** copy the few fields you **always show** with it. This removes most `$lookup`s. The copied fields should change rarely.

```javascript
db.customers.drop();
db.orders.drop();
db.customers.insertOne({ _id: "cust7", name: "Neha Sharma", city: "Pune", phone: "98000 33333", loyalty: "gold" });

const c = db.customers.findOne({ _id: "cust7" });
db.orders.insertOne({
  _id: 5001,
  customer: { id: c._id, name: c.name, city: c.city },   // extended reference
  items: [{ sku: "PEN", qty: 10 }],
  total: 150
});

// the order list shows name and city with no join
printjson(db.orders.find({}, { _id: 1, "customer.name": 1, "customer.city": 1, total: 1 }).toArray());
// result: [ { _id: 5001, customer: { name: 'Neha Sharma', city: 'Pune' }, total: 150 } ]
```

| Pattern | Problem it solves | Trade-off |
|---|---|---|
| **Subset** | main document too big | the rest needs a second query |
| **Bucket** | millions of tiny documents / unbounded arrays | more complex writes |
| **Computed** | the same heavy calculation on every read | extra work on every write |
| **Extended reference** | too many `$lookup`s | copied fields must be kept in sync |

### One line to remember
Patterns trade a little **write-time work or duplication** for much **cheaper reads**.

## ===== Scaling in MongoDB =====
**Scaling** means increasing a database's **capacity and performance** so it can handle more **data**, more **users** and heavier **processing**, while still working well.

Key points:
- Capacity is adjusted as data and workload **grow**.
- Performance stays **steady** as usage rises.
- Resources are used **efficiently** at large size.
- MongoDB has **built-in tools** (replica sets, sharding) for growth and traffic.

### Why scaling is needed
| Reason | How scaling helps |
|---|---|
| **More data** | spread data over several nodes so queries don't slow down |
| **More users** | handle more reads and writes at the same time and stay responsive |
| **Different workloads** | adapt as query patterns and processing needs change |
| **Fault tolerance** | data is spread out (and copied), so the system stays up when a server fails |
| **Cost control** | with horizontal scaling you add capacity **little by little** |

### Types of scaling
#### 1. Horizontal scaling (scaling out)
- Spread the data over **many servers**. Each piece is a **shard**.
- The database is cut into **smaller parts**; each part holds a **subset** of the data.
- A shard can be one server or a **replica set**.
- All shards together form a **sharded cluster**, which gives scalability and availability.

```
                    ┌────────────┐
   app ───────────▶ │   mongos   │  (router)
                    └─────┬──────┘
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │  Shard A   │  │  Shard B   │  │  Shard C   │
   │ ids 1-1000 │  │ 1001-2000  │  │ 2001-3000  │
   └────────────┘  └────────────┘  └────────────┘
         (each shard holds only part of the data)
```

**Sharding** is MongoDB's horizontal scaling method:
- It improves **performance, scalability and write throughput** for large data.
- Big data sets are split over shards to **balance the load**.
- A **shard key** (a field or fields) decides which shard each document goes to. Each shard (a server or replica set) stores a **subset**.

#### 2. Vertical scaling (scaling up)
Make **one server** stronger: more **CPU**, more **RAM**, faster or bigger **storage**.
- **Upgrading hardware** — a bigger machine, more cores, more memory, or SSD/NVMe disks.
- **More capacity** — one server handles more connections and heavier work.
- **Downtime risk** — swapping important parts may need the service to stop for a while.

```
   before                 after
  ┌────────┐          ┌──────────────┐
  │ 4 CPU  │   ───▶   │   16 CPU     │
  │ 8 GB   │          │   64 GB RAM  │
  │ HDD    │          │   NVMe SSD   │
  └────────┘          └──────────────┘
   (still one server, just bigger)
```

### Horizontal vs vertical scaling
| Point | Horizontal (out) | Vertical (up) |
|---|---|---|
| Approach | spread the work over many nodes | make one server stronger |
| How | **add machines** | upgrade CPU / RAM / disk |
| How far it goes | very far; handles big growth | limited; top hardware gets very expensive |
| Availability | replication keeps it up with little downtime | depends on backups; upgrades can cause downtime |
| Best for | unpredictable or fast growth | small or predictable growth |
| Example (my own) | a food-delivery app adds servers for the Diwali-night order rush | a school portal moves to a bigger server for its new video lectures |

### Replica sets
A **replica set** keeps **several synchronized copies** of the same data on different nodes. It gives **high availability** and **fault tolerance** during failures or maintenance.

```
                 writes + reads (default)
       app ───────────────────────────────▶ ┌───────────┐
        │                                   │  PRIMARY  │
        │                                   └─────┬─────┘
        │                    oplog (async copy)   │
        │                    ┌────────────────────┴───────────┐
        │  reads (optional)  ▼                                ▼
        └──────────────▶ ┌───────────┐                  ┌───────────┐
                         │ SECONDARY │                  │ SECONDARY │
                         └───────────┘                  └───────────┘
```

- **Primary node** — takes **all writes**, and serves reads by default. Only **one** primary at a time.
- **Secondary nodes** — copy the primary's data for redundancy. They can serve reads to spread read traffic, but those reads are **eventually consistent** (maybe a little behind).
- **Replication** — **asynchronous**: secondaries catch up shortly after the primary.
- **High availability** — the database keeps working if one or more nodes go down (a new primary is elected).

### Sharding vs replica sets
| Point | Sharding | Replica set |
|---|---|---|
| Main purpose | handle **huge data** and **heavy writes** | **redundancy** and **high availability** |
| Use it when | data size or write rate is too big for one server | you need to survive failures and maintenance |
| Data layout | data split into **chunks** by shard key; each shard has a **part** | every member has a **full copy**; no shard key |
| Writes | spread over shards, run **in parallel** | all go to the **primary** |
| Reads | sent through the **mongos** router, targeted by shard key | can be spread over members (read preference) |
| Fault tolerance | other shards keep working if one fails | a secondary takes over (new primary elected) |
| Consistency | eventual across shards (per the page) | strong on the primary; secondaries may lag |
| Failover | not by sharding itself — each shard is a replica set | **automatic** election |
| Metadata | **config servers** | the replica set's own config |
| Complexity | higher (config servers, shard key choice) | simpler |

In real production clusters you use **both**: every shard is itself a replica set. (my addition)

### One line to remember
**Scale up** = a bigger server; **scale out** = more servers (sharding); **replica sets** add copies for safety, **shards** add capacity.

### One line to remember
Use **transactions** only when one action must change several documents; most of the time a good **data model** (embed what you read together, reference what grows) plus **`$jsonSchema`** rules gives you speed and safety without them.

**Practice question 1:** Ravi's app must create an `orders` document **and** reduce `stock.qty` for the same item. How do you make sure both happen or neither happens? Write it in mongosh.
<details><summary>Answer</summary>

Use a transaction on a replica set (or change the model so both live in one document). With the callback API, throwing an error rolls everything back:

```javascript
// replset
db.stock.drop();
db.orders.drop();
db.stock.insertOne({ _id: "pen", qty: 10 });
db.createCollection("orders");

const s = db.getMongo().startSession();
const sdb = s.getDatabase(db.getName());
s.withTransaction(() => {
  sdb.orders.insertOne({ _id: 1, item: "pen", qty: 4 });
  const r = sdb.stock.updateOne({ _id: "pen", qty: { $gte: 4 } }, { $inc: { qty: -4 } });
  if (r.modifiedCount !== 1) { throw new Error("out of stock"); }
});
s.endSession();

printjson(db.stock.findOne());
// result: { _id: 'pen', qty: 6 }
print(db.orders.countDocuments());
// result: 1
```
</details>

**Practice question 2:** A blog post can get thousands of comments. Should you embed all comments in the post document? What would you do instead?
<details><summary>Answer</summary>

No. That is an **unbounded array**: the document keeps growing, reads get slow, and it could hit the **16 MB** limit. Store comments in their own collection with a `postId` reference, and (subset pattern) embed only the latest few comments in the post for the first page view.
</details>

**Practice question 3:** You add a `$jsonSchema` validator that requires `email`. An insert without `email` fails. What error code and message do you get, and how do you keep a mongosh script running after it?
<details><summary>Answer</summary>

Code **121**, message **"Document failed validation"**. Wrap the insert in `try { ... } catch (e) { print(e.code, e.message) }`. The details of which rule failed are in `e.errInfo.details.schemaRulesNotSatisfied`.
</details>

**Practice question 4:** Your single MongoDB server is at 95% disk and CPU, and traffic doubles every few months. Scale up or scale out?
<details><summary>Answer</summary>

**Scale out** (sharding). Fast, unpredictable growth soon passes what one machine can do, and bigger hardware gets very expensive. Make each shard a **replica set** so you also keep high availability. Scaling up can buy time, but it has a hard ceiling and may need downtime.
</details>
