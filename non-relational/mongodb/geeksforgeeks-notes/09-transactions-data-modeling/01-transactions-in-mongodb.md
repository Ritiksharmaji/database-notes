# Transactions in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

A **transaction** is a group of read and write operations that MongoDB treats as **one unit**. Either every operation in the group is saved, or none of them is.

Before version 4.0, MongoDB was atomic only for **one document** at a time. **MongoDB 4.0** added **multi-document ACID transactions** (for replica sets). **MongoDB 4.2** extended them to **sharded clusters** (distributed transactions). (the 4.2 detail is my addition)

Key points:
- One transaction can touch **many documents**, in **many collections**, and even in **many databases**.
- It gives **ACID** guarantees, so the data stays correct even when something fails in the middle.
- It makes **multi-step** jobs (like "take money from A, give it to B, write a log") simple and safe.
- It protects **data integrity** in distributed apps, where many clients write at the same time.

## Why we need it: a single document is already atomic
A write to **one** document is always atomic in MongoDB, even if it changes many fields or array items. So if all the data for one action lives in one document, you do **not** need a transaction. (my addition)

You need a transaction when one business action must change **two or more documents**. Classic examples:
- **Banking**: debit one account, credit another.
- **Order processing / e-commerce**: create the order, reduce the stock, write a payment record.
- **Supply chain and shipping**: move goods from one warehouse record to another.

## ACID transactions in MongoDB
- Several operations are grouped into **one atomic unit**.
- If the transaction is **aborted** on purpose, or **fails before it commits**, MongoDB **rolls back** all its changes.
- Both **multi-document** transactions (one replica set) and **distributed** transactions (across shards) are supported.
- They matter most in critical flows such as **orders and payments**, used by enterprise apps in banking, supply chain, shipping and e-commerce.

## Features of transactions
| Feature | Meaning |
|---|---|
| **Atomic unit** | All operations commit together, or all roll back together. |
| **Consistency across scopes** | Works across documents, collections and databases. |
| **Use cases** | "System of record" apps (the official source of truth, like a bank ledger) and "line of business" apps (the main apps a company runs on, like billing or HR). |
| **Two APIs** | **Core API**: you call start, commit and abort yourself. **Callback API** (`withTransaction`): you give a function; the driver commits if it succeeds and aborts if it throws. |
| **Session-based** | Every transaction runs inside a **client session**. |
| **Time limit** | A transaction that runs longer than **60 seconds** is aborted automatically. (The server setting is `transactionLifetimeLimitSeconds`, default 60 — the setting name is my addition.) |

## How a transaction is written (the steps)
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

## Core API in mongosh: commit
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

## Core API in mongosh: abort (rollback)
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

## Callback API: `withTransaction()`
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

## Advantages (the ACID properties)
1. **Atomicity** — all or nothing. No half-done updates.
2. **Consistency** — each transaction moves the data from one **valid** state to another valid state. If a rule would be broken, the transaction is rolled back.
3. **Isolation** — transactions that run at the same time behave as if they ran **one after another**. Others never see half-finished work.
4. **Durability** — after commit, the change is on stable storage and survives a crash.

## Disadvantages
1. **Performance cost** — the server has to coordinate and lock, so write-heavy apps get slower.
2. **More complex code** — you must manage sessions, commits, aborts and retries; this grows with every collection you add.
3. **Often not needed** — if your data model keeps related data in one document, single-document atomicity is enough.

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB (mongosh) |
|---|---|
| `BEGIN;` / `START TRANSACTION;` | `session.startTransaction()` |
| `COMMIT;` | `session.commitTransaction()` |
| `ROLLBACK;` | `session.abortTransaction()` |
| one connection = one transaction context | one **session** = one transaction context |
| `SET TRANSACTION ISOLATION LEVEL ...` | `readConcern` / `writeConcern` options of `startTransaction()` |
| (no direct equivalent) | `session.withTransaction(fn)` — commit/abort/retry handled for you |

## One line to remember
A transaction = start a **session**, do every operation **through that session**, then **commit** (all saved) or **abort** (nothing saved); single-document writes never need one.

---
[Section overview](README.md) · [Quick view](notes.md) | [How ACID Transactions Work in MongoDB](02-how-acid-transactions-work-in-mongodb.md) →
