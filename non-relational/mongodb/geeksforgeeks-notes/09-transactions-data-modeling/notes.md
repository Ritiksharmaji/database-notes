# Transactions and Data Modeling — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 9. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Transactions in MongoDB](01-transactions-in-mongodb.md) | Many operations as one all-or-nothing unit; multi-document since 4.0, inside a session. |
| 02 | [How ACID transactions work](02-how-acid-transactions-work-in-mongodb.md) | Atomicity, consistency, isolation, durability step by step, and ACID vs BASE. |
| 03 | [Transactions in Mongoose](03-transactions-in-mongoose.md) | The same MongoDB transactions, used through Mongoose sessions and models. |
| 04 | [Data modeling](04-data-modeling-in-mongodb.md) | Shape documents for how the app reads and writes: embedded vs normalized. |
| 05 | [Creating relationships](05-creating-relationships-in-mongodb.md) | Three ways to link data: embed, reference by id, or join with `$lookup`. |
| 06 | [Embedded documents](06-embedded-documents-in-mongodb.md) | A document inside a document: one query reads it all (max 100 levels, 16 MB). |
| 07 | [JSON Schema validation](07-json-schema-validation-in-mongodb.md) | `$jsonSchema` rules on a collection: required fields, types, ranges, enums. |
| 08 | [Schema design patterns](08-schema-design-patterns.md) | Subset, bucket, computed and extended reference patterns. |
| 09 | [Scaling](09-scaling-in-mongodb.md) | Scale up (bigger server) vs scale out (more servers); replica sets vs sharding. |

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
// --- Core API: you start, commit and abort ---
const session = db.getMongo().startSession();
const sdb = session.getDatabase(db.getName());     // every op through sdb is in the txn
session.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
try {
  sdb.accounts.updateOne({ _id: "asha" }, { $inc: { balance: -1500 } });
  sdb.accounts.updateOne({ _id: "ravi" }, { $inc: { balance: 1500 } });
  session.commitTransaction();
} catch (e) {
  session.abortTransaction();                       // roll back
} finally {
  session.endSession();
}

// --- Callback API: commits if the function succeeds, aborts if it throws ---
session.withTransaction(() => { /* writes through sdb */ });

// --- JSON Schema validation ---
db.createCollection("members", { validator: { $jsonSchema: {
  bsonType: "object", required: ["name", "age"],
  properties: { name: { bsonType: "string" },
                age:  { bsonType: "int", minimum: 0, maximum: 120 },
                plan: { enum: ["free", "pro"] } } } },
  validationLevel: "strict", validationAction: "error" })
db.runCommand({ collMod: "members", validator: {...}, validationLevel: "moderate" })
```

## Embed or reference?

| Situation | Choose |
|---|---|
| child is always read with the parent | **embed** |
| one-to-few (2–3 addresses) | **embed** (array) |
| one-to-many that can grow without limit (reviews, logs) | **reference** (or bucket) |
| many-to-many (students ↔ courses) | **reference** (array of ids) |
| child updated often and on its own | **reference** |
| child shared by many parents | **reference** |

| Pattern | Idea |
|---|---|
| **Subset** | keep the most-used part of a big list in the main doc, the rest elsewhere |
| **Bucket** | one document per time window for many small readings |
| **Computed** | store an expensive total/average and update it on write |
| **Extended reference** | store the id **plus** a few always-shown fields to avoid `$lookup` |

## Key definitions

| Term | Meaning |
|---|---|
| **Atomicity** | all operations commit, or all roll back |
| **Isolation** | others do not see uncommitted changes (snapshot read) |
| **Durability** | after commit, the change survives failures |
| **BASE** | Basically Available, Soft state, Eventually consistent |
| **Scale up / vertical** | bigger CPU, RAM, disk on one server; has a ceiling |
| **Scale out / horizontal** | add machines; sharding splits data by shard key |
| **Replica set** | full copies on several members, automatic failover |

## Traps to remember

- **A single document write is already atomic.** Use a transaction only when one action must change several documents.
- **Transactions need a replica set or sharded cluster**, not a standalone server.
- **60-second limit:** a longer transaction is aborted automatically.
- **Transactions cost** speed (coordination, locks) and add code (sessions, retries).
- **Use the session handle** (`sdb`); writes through plain `db` are outside the transaction.
- **Unbounded arrays** break the 16 MB document limit — reference or bucket them.
- **`validationAction: "warn"`** lets bad writes through and only logs them; `"moderate"` skips old invalid documents.
- **Sharding is for size and write load, replica sets for availability**; production uses both (each shard is a replica set).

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
