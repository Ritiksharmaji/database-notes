# NoSQL Transactions and Scaling — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 5. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable MongoDB examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Transactions in NoSQL](01-transactions-in-nosql.md) | All-or-nothing changes: one-document writes are always atomic; several documents need a session on a replica set. |
| 02 | [Eventual consistency in MongoDB](02-eventual-consistency-in-mongodb.md) | Writes hit the primary first and reach secondaries a little later; concerns and read preference tune this. |
| 03 | [ACID vs BASE](03-acid-model-vs-base-model.md) | ACID = strict correctness, scales up; BASE = always available, eventually correct, scales out. |
| 04 | [The CAP theorem](04-the-cap-theorem.md) | During a network partition a distributed database must pick Consistency or Availability. |
| 05 | [Horizontal scaling in MongoDB](05-horizontal-scaling-in-mongodb.md) | Sharding spreads data over many servers using shards, config servers, mongos and a shard key. |

## Key definitions

| Term | Meaning |
|---|---|
| **Transaction** | a group of operations that all succeed (**commit**) or are all undone (**rollback**) |
| **Atomicity / Consistency / Isolation / Durability** | all-or-nothing / valid state to valid state / no interference between parallel transactions / committed data survives crashes |
| **Replication lag** | how far a secondary is behind the primary |
| **Write concern (`w`)** | how many members must confirm a write (`1`, `"majority"` = default since 5.0) |
| **Read concern** | how safe the data you read must be (`local`, `majority`, `linearizable`, `snapshot`) |
| **Read preference** | which member serves the read (`primary` default, `secondary`, `nearest`, ...) |
| **BASE** | Basically Available, Soft state, Eventually consistent |
| **Partition** | the network splits the nodes into groups that cannot talk |
| **Shard key** | the field(s) that decide which shard a document lives on |
| **Chunk / balancer** | a range of shard-key values / the process that moves chunks to even out the shards |

## Transactions in MongoDB, step by step

```
SQL                    MongoDB (mongosh)
BEGIN TRANSACTION  ->  s = db.getMongo().startSession(); s.startTransaction()
INSERT/UPDATE/...  ->  insertOne / updateOne ... on a collection taken FROM the session
COMMIT             ->  s.commitTransaction()
ROLLBACK           ->  s.abortTransaction()
                       s.endSession()   (always, in finally)
```

- **Single document:** always atomic, even on a stand-alone server and even when one update changes several fields or arrays. A good **embedded** design often needs no transaction at all.
- **Multi-document:** MongoDB 4.0+ on **replica sets**, 4.2+ on sharded clusters. Not on a stand-alone server.
- Use a filter like `{ balance: { $gte: amount } }` so an update matches nothing when the rule would break.

## ACID vs BASE vs CAP

| | ACID | BASE |
|---|---|---|
| Focus | correctness, reliable transactions | availability, scalability |
| Consistency | **strong** | **eventual** (soft state) |
| Scaling | usually **vertical** | usually **horizontal** |
| Fits | banking, payments, inventory | big distributed and real-time apps (feeds, likes) |
| Examples | Oracle, MySQL, SQL Server | DynamoDB, Cassandra, CouchDB |

| CAP choice | Behaviour during a partition | Examples |
|---|---|---|
| **CP** | always correct, may **refuse or delay** requests | MongoDB, HBase, Google Cloud Spanner |
| **AP** | always answers, may return **stale** data | DynamoDB, Cassandra, CouchDB |
| **CA** | only possible with no network, i.e. one server | stand-alone MySQL / PostgreSQL |

MongoDB counts as **CP** with default settings: only the primary takes writes, and a primary cut off from the majority **steps down**. Reading from secondaries trades some consistency back for availability.

## Sharded cluster at a glance

```
          app
           |
        mongos  (query router, can run several)
        /  |  \             config servers (replica set of 3)
   shard1 shard2 shard3  <- hold the map: which chunk is where
   (each shard = a replica set holding part of the data)
```

```javascript
// no-run  (templates)
sh.addShard("shard1/localhost:28101")
sh.enableSharding("school")                               // optional since 6.0
sh.shardCollection("school.students", { studentId: 1 })   // ranged key
sh.shardCollection("school.events", { eventId: "hashed" })// hashed key, even inserts
sh.status()
db.getSiblingDB("school").students.getShardDistribution()
```

| Good shard key | Bad shard key |
|---|---|
| many distinct values (`customerId`) | few values (`country`) |
| evenly spread | one value much more common (hotspot) |
| used in most queries (targets one shard) | never queried (scatter-gather to all shards) |
| hashed, or not always increasing | timestamp / ObjectId alone (all inserts hit one shard) |

## Common confusions

- **CAP "C" is not ACID "C":** CAP = every replica has the same latest value; ACID = data obeys all rules and constraints.
- **Eventual consistency is not "wrong data":** reads from the primary are still strong; only secondary reads may be stale.
- **`w: 1` + secondary reads** can show a user their own old data; read from the primary or use a causally consistent session with majority concerns.
- **Vertical vs horizontal:** a bigger server hits a hardware ceiling; more servers have almost no ceiling but add complexity (shard key, balancer, mongos).
- The old `mongo` shell is gone since 6.0; connect to mongos with **`mongosh`**.

### One line to remember
Sharding = shards (replica sets holding parts of the data) + config servers (the map) + mongos (the router); the **shard key** decides everything, so pick one with many, evenly spread, query-friendly values.

## ===== Section summary =====

| Topic | Key idea |
|---|---|
| Transactions | all-or-nothing; one-document writes always atomic; multi-document via sessions on a replica set |
| Eventual consistency | primary first, secondaries later; tune with write concern, read concern, read preference |
| ACID vs BASE | strict correctness vs availability and scale |
| CAP | during a partition pick C or A; CP (MongoDB, HBase) vs AP (Cassandra, DynamoDB) |
| Horizontal scaling | sharding with shards, config servers, mongos and a good shard key |

### One line to remember
Correctness and scale pull against each other: MongoDB starts strong (primary reads, majority writes, ACID transactions) and lets you loosen consistency per operation, and grows by **sharding** on a well-chosen key.

**Practice question 1:** Why does this "transfer" need a multi-document transaction, and how could you redesign it so a single-document update is enough?
`db.accounts.updateOne({_id:"A"},{$inc:{balance:-500}}); db.accounts.updateOne({_id:"B"},{$inc:{balance:500}});`
<details><summary>Answer</summary>

The two updates touch **two documents**. If the server fails between them, A loses 500 and B never gets it, so they must be in **one transaction** (`startTransaction` … `commitTransaction`, on a replica set). Alternative: record the transfer as **one document** in a `transfers` (ledger) collection, e.g. `{ from: "A", to: "B", amount: 500 }`, and compute balances from the ledger. A single insert is always atomic.
</details>

**Practice question 2:** An app writes with `w: 1` and reads with `readPreference: "secondary"`. A user updates her bio and the page reloads with the **old** bio. Explain and give a fix.
<details><summary>Answer</summary>

The write was confirmed by the **primary only**, and the read went to a **secondary** that had not yet replicated it (replication lag), which is eventual consistency. Fixes: read from the **primary** for the user's own data, or use a **causally consistent session** with `w: "majority"` writes and `readConcern: "majority"` so the session always sees its own writes.
</details>

**Practice question 3:** Classify each as CP or AP and say why: (a) a seat-booking service that refuses bookings while it cannot reach the master node; (b) a "likes" counter that always accepts likes and syncs later.
<details><summary>Answer</summary>

(a) **CP**: it gives up availability (refuses requests) to avoid wrong data like double bookings. (b) **AP**: it always answers and accepts some temporary inconsistency between replicas.
</details>

**Practice question 4:** Why is `{ createdAt: 1 }` a poor shard key for an orders collection with heavy inserts, and what is a better option?
<details><summary>Answer</summary>

`createdAt` always **increases**, so every new order falls in the **last chunk** on **one shard** (a hotspot), and the other shards sit idle for inserts. Better: a **hashed** key such as `{ orderId: "hashed" }`, or a compound key like `{ customerId: 1, createdAt: 1 }` that has many values and matches common queries.
</details>
