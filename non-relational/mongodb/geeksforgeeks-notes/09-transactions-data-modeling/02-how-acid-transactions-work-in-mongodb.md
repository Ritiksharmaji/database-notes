# How ACID Transactions Work in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

An ACID transaction lets several operations run as one unit. It promises three big things:
- **all-or-nothing** execution,
- **consistent and isolated** changes across documents and collections,
- **durable** results after commit.

## The transaction workflow (states)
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

## Atomicity
- The transaction is **one unit**: it fully finishes, or it is fully undone.
- A **partial** result is never stored. Rollback happens on an explicit abort or on any failure before commit.
- This stops the database from ending up in a broken state.

**Example (my own):** Asha sends ₹2,000 to Ravi. The debit from Asha works, then the server crashes before Ravi is credited. Because the commit never happened, **both** changes are discarded. Asha still has her money, and Ravi's balance is unchanged.

## Consistency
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

## Isolation
- Transactions running at the same time **do not disturb** each other.
- Changes that are **not committed** are hidden from other sessions. So there are **no dirty reads** and nobody sees a half-finished state.

**Example (my own):** While transaction T1 is adding ₹500 to Neha's account, transaction T2 reads Neha's balance. T2 sees **either** the old balance **or** the final committed balance — never something in between. (The first commit example above shows this with two `findOne()` calls.)

## Durability
- After commit, changes are **permanent**. They survive crashes, restarts and power cuts.
- After a failure, MongoDB recovers using its journal and returns to the **last consistent state**. (the word "journal" is my addition)

**Example (my own):** Karan's fee payment commits, and one second later the server loses power. When it restarts, the payment is still there.

Tip (my addition): For the strongest durability on a replica set, commit with `writeConcern: { w: "majority" }`, so the commit is on most members before it is acknowledged.

## How a multi-document transaction works (step by step)
1. **Start** — open a session and begin a transaction.
2. **Define operations** — every insert, update, delete and read uses **that same session**.
3. **Execute** — run all the steps while the transaction is active.
4. **Isolation** — other sessions do not see the uncommitted changes.
5. **Consistency** — rules and constraints are checked so the data stays valid.
6. **Atomicity** — if any step fails, everything is rolled back.
7. **Commit** — when every step succeeds, the changes are saved for good.
8. **Rollback** — on an error or a failed business check, abort instead.
9. **Durability** — committed data stays after restarts and crashes.

## ACID vs BASE
| Point | ACID | BASE |
|---|---|---|
| **Consistency** | **Strong** — every read sees the latest committed data | **Eventual** — copies may disagree for a short time, then agree |
| **Transactions** | Complex multi-step transactions with rollback | Little or no transaction support |
| **Availability** | May give up some availability to stay consistent | Puts **high availability** first |
| **Durability** | Permanent as soon as committed | Durable "over time"; state settles eventually |
| **Typical uses** | Banking, finance, other critical systems | Huge distributed systems, web apps, caches |

BASE stands for **B**asically **A**vailable, **S**oft state, **E**ventually consistent. (my addition) MongoDB can behave in either style: transactions plus majority read/write concern give ACID behaviour, while reading from secondaries gives BASE-like behaviour. (my addition)

## One line to remember
ACID = **A**ll-or-nothing, **C**orrect rules kept, **I**nvisible until commit, **D**urable after commit.

---
← [Transactions in MongoDB](01-transactions-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Transactions in Mongoose](03-transactions-in-mongoose.md) →
