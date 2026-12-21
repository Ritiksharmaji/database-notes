# Transactions in NoSQL
> Part of **NoSQL Transactions and Scaling** (GeeksforGeeks NoSQL tutorial, section 5). Notes are in my own words.

A **transaction** is a group of one or more operations that the database treats as **one unit of work**. Either **every** operation is saved, or **none** is. This keeps the data correct even if something fails halfway (a crash, a network error, a rule violation).

Many modern NoSQL databases support transactions. Two main benefits:
- Several operations **all succeed together**, or they are **all rolled back**.
- **Related** documents/records stay **consistent** with each other.

## Transaction commands
The page explains the classic transaction commands (they come from SQL):

| Command | What it does |
|---|---|
| **BEGIN TRANSACTION** | starts a transaction; every operation after it belongs to it |
| **INSERT** | adds a new record |
| **UPDATE** | changes an existing record |
| **DELETE** | removes a record |
| **COMMIT** | saves **all** the changes for good |
| **ROLLBACK** | cancels **all** the changes and goes back to the state before the transaction |

A complete example in SQL style, using my own `employees` table:

```sql
-- no-run
BEGIN TRANSACTION;
INSERT INTO employees (emp_id, name, department) VALUES (7, 'Neha', 'HR');
UPDATE employees SET department = 'Finance' WHERE emp_id = 3;
DELETE FROM employees WHERE emp_id = 5;
COMMIT;        -- all three changes are saved together
-- or: ROLLBACK;  -- none of the three changes is kept
```

The same idea in MongoDB (my addition):

| SQL | MongoDB (mongosh) |
|---|---|
| `BEGIN TRANSACTION` | `session = db.getMongo().startSession(); session.startTransaction()` |
| `INSERT` / `UPDATE` / `DELETE` | `insertOne` / `updateOne` / `deleteOne` on a collection taken **from the session** |
| `COMMIT` | `session.commitTransaction()` |
| `ROLLBACK` | `session.abortTransaction()` |

```javascript
// replset
db.employees.drop();
db.employees.insertMany([
  { _id: 3, name: "Ravi",  department: "Sales" },
  { _id: 5, name: "Karan", department: "IT" }
]);

const session = db.getMongo().startSession();
const emp = session.getDatabase(db.getName()).employees;   // collection bound to the session

session.startTransaction();                                 // BEGIN TRANSACTION
emp.insertOne({ _id: 7, name: "Neha", department: "HR" });  // INSERT
emp.updateOne({ _id: 3 }, { $set: { department: "Finance" } }); // UPDATE
emp.deleteOne({ _id: 5 });                                  // DELETE

// Inside the transaction the session sees its own changes; others do not yet
print(emp.countDocuments({}), db.employees.countDocuments({}));
// result: 2 2   (session: Ravi + Neha; outside: still Ravi + Karan)

session.commitTransaction();                                // COMMIT
session.endSession();

printjson(db.employees.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 3, name: 'Ravi', department: 'Finance' }, { _id: 7, name: 'Neha', department: 'HR' } ]
```

## ACID properties
Transactions are judged by four properties, **ACID**:

| Property | Meaning | Everyday example |
|---|---|---|
| **Atomicity** | all operations finish, or the whole transaction is undone | moving money: the debit and the credit both happen, or neither |
| **Consistency** | the database goes from one **valid** state to another; all rules hold | two accounts hold ₹8,000 together before a transfer and still ₹8,000 after |
| **Isolation** | transactions running at the same time do not disturb each other | Asha and Ravi update the same account at once; the result is still right |
| **Durability** | once committed, the change survives crashes | a paid order stays recorded even if the server dies a second later |

## How an ACID transaction works (worked example)
Move **50** from account **S1** (balance A = 100) to account **S2** (balance B = 50).

```
 Before                      Transaction T                       After
+-----------+        +--------------------------+         +-----------+
| S1: A=100 |        | 1. read A                |         | S1: A=50  |
| S2: B=50  |  --->  | 2. A = A - 50, write A   |  --->   | S2: B=100 |
| total=150 |        | 3. read B                |         | total=150 |
+-----------+        | 4. B = B + 50, write B   |         +-----------+
                     | 5. commit                |
                     +--------------------------+
```

- **Atomicity**: steps 2 and 4 happen together. If the system fails after step 2, the debit is undone.
- **Consistency**: total before = 100 + 50 = **150**; total after = 50 + 100 = **150**.
- **Isolation**: no other transaction can see or change A and B between steps 2 and 4.
- **Durability**: after the commit, the new balances stay even after a crash.

## Single-document transactions
Many NoSQL databases guarantee that a write to **one document** is **atomic**: all the fields in it change together, or nothing changes. In MongoDB this is always true, even without a replica set, and even when one update changes several fields or embedded arrays. (my addition: the "always", "several fields")

```javascript
db.accounts.drop();
db.accounts.insertOne({ _id: 101, owner: "Asha", balance: 5000, history: [] });

// One update changes the balance AND appends to history - atomically
db.accounts.updateOne(
  { _id: 101, balance: { $gte: 700 } },          // only if there is enough money
  { $inc: { balance: -700 }, $push: { history: { type: "debit", amount: 700 } } }
);
printjson(db.accounts.findOne({ _id: 101 }));
// result: { _id: 101, owner: 'Asha', balance: 4300, history: [ { type: 'debit', amount: 700 } ] }

// Not enough money: the filter does not match, so NOTHING changes
const r = db.accounts.updateOne(
  { _id: 101, balance: { $gte: 9000 } },
  { $inc: { balance: -9000 }, $push: { history: { type: "debit", amount: 9000 } } }
);
print(r.matchedCount, db.accounts.findOne({ _id: 101 }).balance);
// result: 0 4300
```

Because of this, a good **embedded** design often needs **no** multi-document transaction at all. (my addition)

## Multi-document transactions
Some NoSQL databases (MongoDB since 4.0 on replica sets, 4.2 on sharded clusters (my addition)) support transactions across **several documents**.

Example: account A has 5000, account B has 3000; transfer **1000** from A to B.
1. Subtract 1000 from A.
2. Add 1000 to B.
3. Commit.
If any step fails, **all** changes are rolled back.

```javascript
// replset
db.accounts.drop();
db.accounts.insertMany([
  { _id: "A", owner: "Asha", balance: 5000 },
  { _id: "B", owner: "Ravi", balance: 3000 }
]);

function transfer(from, to, amount) {
  const s = db.getMongo().startSession();
  const acc = s.getDatabase(db.getName()).accounts;
  s.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
  try {
    acc.updateOne({ _id: from }, { $inc: { balance: -amount } });
    if (acc.findOne({ _id: from }).balance < 0) throw new Error("insufficient funds");
    acc.updateOne({ _id: to }, { $inc: { balance: amount } });
    s.commitTransaction();
    print("committed " + amount);
  } catch (e) {
    s.abortTransaction();                        // ROLLBACK
    print("rolled back: " + e.message);
  } finally {
    s.endSession();
  }
}

transfer("A", "B", 1000);
// result: committed 1000
printjson(db.accounts.find({}, { owner: 0 }).toArray());
// result: [ { _id: 'A', balance: 4000 }, { _id: 'B', balance: 4000 } ]

transfer("A", "B", 9000);                        // A would go negative
// result: rolled back: insufficient funds
printjson(db.accounts.find({}, { owner: 0 }).toArray());
// result: [ { _id: 'A', balance: 4000 }, { _id: 'B', balance: 4000 } ]   (the -9000 was undone)
```

Tips (my addition):
- Keep transactions **short**. MongoDB aborts a transaction that runs longer than **60 seconds** by default (`transactionLifetimeLimitSeconds`).
- In application code, use the driver's **`withTransaction()`** helper. It retries on temporary errors (`TransientTransactionError`) for you.
- Transactions cost more than single-document writes. Model the data so most writes touch **one** document.

## Distributed transactions
A **distributed transaction** spans **several databases, collections or nodes** in a distributed system, and still must succeed or fail as **one** unit.

Example: online order processing. Start: **50** units in stock, a **₹1000** payment to take, order status **Pending**.
1. Reduce stock by 1.
2. Record the payment.
3. Set the order status to **Confirmed**.
4. Commit.

In MongoDB, one transaction can touch **several collections** (and, on a sharded cluster, several shards). (my addition)

```javascript
// replset
db.inventory.drop(); db.payments.drop(); db.orders.drop();
db.inventory.insertOne({ _id: "BOOK-1", stock: 50 });
db.orders.insertOne({ _id: 9001, customer: "Neha", item: "BOOK-1", amount: 1000, status: "Pending" });

const s = db.getMongo().startSession();
const sdb = s.getDatabase(db.getName());
s.startTransaction();
sdb.inventory.updateOne({ _id: "BOOK-1", stock: { $gt: 0 } }, { $inc: { stock: -1 } });
sdb.payments.insertOne({ _id: "PAY-9001", order: 9001, amount: 1000, status: "Captured" });
sdb.orders.updateOne({ _id: 9001 }, { $set: { status: "Confirmed" } });
s.commitTransaction();
s.endSession();

printjson({
  stock:   db.inventory.findOne().stock,
  payment: db.payments.findOne().status,
  order:   db.orders.findOne().status
});
// result: { stock: 49, payment: 'Captured', order: 'Confirmed' }
```

In large microservice systems, where each service has its own database, a single transaction is often not possible. Teams use the **Saga pattern** instead: a chain of local transactions, each with a **compensating** action ("refund the payment") if a later step fails. (my addition)

## Applications of transactions in NoSQL
- **Banking**: safe transfers between accounts.
- **E-commerce**: orders, payments and stock updated together.
- **Inventory management**: stock counts stay accurate.
- **Reservation systems**: no double booking of seats or rooms.
- **Financial apps**: correct payment and transaction records.
- **Healthcare**: reliable patient records.

## One line to remember
One-document writes are always atomic in MongoDB; for several documents or collections, use a session with `startTransaction` → `commitTransaction` / `abortTransaction` (on a replica set).

---
[Section overview](README.md) · [Quick view](notes.md) | [Eventual Consistency in MongoDB](02-eventual-consistency-in-mongodb.md) →
