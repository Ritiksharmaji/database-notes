# NoSQL Transactions and Scaling
> Source topics: GeeksforGeeks NoSQL tutorial, section 5. Notes are in my own words.

This section is about **keeping data correct** and **growing the database** when it runs on many servers:

| Topic | Main question |
|---|---|
| **Transactions in NoSQL** | How do I make several changes "all or nothing"? |
| **Eventual consistency in MongoDB** | When I write to one server, when do the other copies see it? |
| **ACID vs BASE** | Strict correctness or high availability: which model fits my app? |
| **CAP theorem** | What must a distributed database give up when the network breaks? |
| **Horizontal scaling in MongoDB** | How do I spread data over many servers (sharding)? |

Runnable examples use **MongoDB**. Blocks marked `// replset` need a **replica set** (transactions, read/write concerns), because MongoDB transactions do not work on a stand-alone server. Sharding commands are `// no-run`, because they need a full sharded cluster.

## ===== Transactions in NoSQL =====
A **transaction** is a group of one or more operations that the database treats as **one unit of work**. Either **every** operation is saved, or **none** is. This keeps the data correct even if something fails halfway (a crash, a network error, a rule violation).

Many modern NoSQL databases support transactions. Two main benefits:
- Several operations **all succeed together**, or they are **all rolled back**.
- **Related** documents/records stay **consistent** with each other.

### Transaction commands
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

### ACID properties
Transactions are judged by four properties, **ACID**:

| Property | Meaning | Everyday example |
|---|---|---|
| **Atomicity** | all operations finish, or the whole transaction is undone | moving money: the debit and the credit both happen, or neither |
| **Consistency** | the database goes from one **valid** state to another; all rules hold | two accounts hold ₹8,000 together before a transfer and still ₹8,000 after |
| **Isolation** | transactions running at the same time do not disturb each other | Asha and Ravi update the same account at once; the result is still right |
| **Durability** | once committed, the change survives crashes | a paid order stays recorded even if the server dies a second later |

### How an ACID transaction works (worked example)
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

### Single-document transactions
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

### Multi-document transactions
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

### Distributed transactions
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

### Applications of transactions in NoSQL
- **Banking**: safe transfers between accounts.
- **E-commerce**: orders, payments and stock updated together.
- **Inventory management**: stock counts stay accurate.
- **Reservation systems**: no double booking of seats or rooms.
- **Financial apps**: correct payment and transaction records.
- **Healthcare**: reliable patient records.

### One line to remember
One-document writes are always atomic in MongoDB; for several documents or collections, use a session with `startTransaction` → `commitTransaction` / `abortTransaction` (on a replica set).

## ===== Eventual Consistency in MongoDB =====
In a **replica set**, MongoDB keeps several copies of the data:

```
            writes + reads (default)
 App  ───────────────────────────────►  PRIMARY
  │                                       │  oplog (log of changes)
  │  reads with readPreference            │  copied asynchronously
  │  "secondary" may be a bit old         ▼
  └────────────────────────────►  SECONDARY 1     SECONDARY 2
                                  (lag: ms..s)     (lag: ms..s)
```

- **Writes** always go to the **primary** first. The primary then copies them to the **secondaries** in the background (**asynchronous replication**).
- **Reads from the primary** return the **latest** data.
- **Reads from a secondary** can be **slightly old**, depending on the **replication lag**.
- In the end every copy reaches the same state. That is **eventual consistency**: high availability and good speed, at the cost of possibly stale secondary reads.

Example: Ravi changes his profile photo. The primary has the new photo at once. A secondary gets it a moment later. If Neha's app reads from that secondary in that moment, she still sees the old photo. Soon all copies agree.

Important nuance (my addition): MongoDB is **strongly consistent by default**, because by default all reads go to the primary. You get **eventual** consistency only when you **choose** to read from secondaries, or use weak read/write concerns. MongoDB lets you tune this per operation:

| Setting | Controls | Common values |
|---|---|---|
| **Write concern** (`w`) | how many members must confirm a write before it counts as done | `1` (primary only), `"majority"` (default since 5.0), a number |
| **Read concern** | how "safe" the data you read must be | `"local"` (newest on this node, may be rolled back), `"majority"` (acknowledged by most members, never rolled back), `"linearizable"` (latest majority write, primary only), `"snapshot"` (transactions) |
| **Read preference** | which member serves the read | `primary` (default), `primaryPreferred`, `secondary`, `secondaryPreferred`, `nearest` |

Demo on the replica set (my addition). The test replica set has **one** member, so secondary reads fall back to the primary; in a real 3-member set they could return older data.

```javascript
// replset
db.profiles.drop();

// Who is in the replica set?
printjson(rs.status().members.map(m => ({ name: m.name, state: m.stateStr })));
// result: [ { name: '127.0.0.1:27018', state: 'PRIMARY' } ]

// Strong write: wait until a majority of members have it
printjson(db.profiles.insertOne(
  { _id: "ravi", photo: "v1.png" },
  { writeConcern: { w: "majority", wtimeout: 5000 } }
));
// result: { acknowledged: true, insertedId: 'ravi' }

// Strong read: only data a majority has confirmed
printjson(db.profiles.find({ _id: "ravi" }).readConcern("majority").toArray());
// result: [ { _id: 'ravi', photo: 'v1.png' } ]

// "Fast but possibly stale" read: allow a secondary to answer
db.getMongo().setReadPref("secondaryPreferred");
print(db.getMongo().getReadPrefMode());
// result: secondaryPreferred
printjson(db.profiles.find({ _id: "ravi" }).toArray());
// result: [ { _id: 'ravi', photo: 'v1.png' } ]   (no secondary here, so the primary answers)
db.getMongo().setReadPref("primary");
```

A write concern that cannot be met. I asked for `w: 2` on this one-member set and got the error below. Note: **the document was still written on the primary**. A write-concern error means "not confirmed by enough members", **not** "rolled back". (my addition)

```javascript
// no-run
db.profiles.insertOne({ _id: "asha" }, { writeConcern: { w: 2, wtimeout: 2000 } })
// MongoWriteConcernError: Not enough data-bearing nodes
//   (code 100, codeName 'UnsatisfiableWriteConcern')
db.profiles.countDocuments({ _id: "asha" })
// 1
```

To read **your own writes** even from secondaries, use a **causally consistent session** (`startSession({ causalConsistency: true })`) with `majority` read and write concern. (my addition)

### Benefits of eventual consistency
- **Higher availability**: the system keeps working while some replicas or links are down.
- **Low latency**: a write can finish locally without waiting for every copy.
- **Scalability**: replicas can work fairly independently.
- **Better performance**: less coordination between nodes means more throughput.
- **Lower cost**: less synchronization means a simpler, cheaper system.
- **Balanced trade-off** between consistency, availability and partition tolerance.

### Challenges
- **Stale reads**: a replica that has not caught up returns old data.
- **Conflict resolution**: two nodes may accept different updates to the same item; they must be reconciled. (In MongoDB only the primary accepts writes, so this mostly shows up as **rollback** of un-replicated writes after a failover. (my addition))
- **More complex application code** to cope with temporary inconsistency.
- **Delayed sync**: how long it takes depends on the network.

### Use cases
- **Social media**: likes, comments and posts can spread a little later.
- **E-commerce**: product catalogs and recommendations can be a few seconds behind.
- **CDNs** (content delivery networks): content reaches edge servers gradually.
- **Distributed databases**: MongoDB and Cassandra use it for scale and fault tolerance.

### Advantages (summary)
- Stays **available** during failures.
- **Lower write latency** and faster responses.
- Supports **horizontal scaling**.
- Better **overall performance**.

### One line to remember
MongoDB writes go to the primary and reach secondaries a little later; reading from the primary (default) is strong, reading from secondaries is eventually consistent, and write/read concerns let you choose per operation.

## ===== ACID Model vs BASE Model =====
Databases follow different models for transactions, consistency, availability and scale:

- **ACID** (Atomicity, Consistency, Isolation, Durability) puts **strong consistency** and **reliable transactions** first.
- **BASE** puts **availability** and **scalability** first and usually accepts **eventual consistency**:
  - **B**asically **A**vailable: the system always answers, even if part of it is down.
  - **S**oft state: the data may change over time even without new input, while copies sync.
  - **E**ventually consistent: all copies agree after a while.

```
        ACID                                  BASE
  "correct first"                       "available first"
  +----------------+                    +-------------------+
  | one valid state|                    | copies may differ |
  | at all times   |                    | for a short time  |
  | scale UP       |                    | scale OUT         |
  | bank ledger    |                    | social feed       |
  +----------------+                    +-------------------+
```

### Comparison

| Point | ACID | BASE |
|---|---|---|
| Main focus | consistency and reliable transactions | availability and scalability |
| Consistency | **strong** | **eventual** |
| Availability | not the first goal | a **key** goal |
| State | always **consistent** | **soft** state |
| Transactions | strong guarantees | relaxed guarantees |
| Scaling | often **vertical** (bigger server) | usually **horizontal** (more servers) |
| Data integrity | very strict | may give up instant consistency for availability |
| Best for | banking, payments, inventory | large distributed and real-time apps |
| Examples | Oracle, MySQL, SQL Server (and PostgreSQL (my addition)) | DynamoDB, Cassandra, CouchDB |

### Choosing between ACID and BASE
Choose **per application**, based on how much consistency it really needs, not because a technology is popular.

**Prefer ACID when:**
- strong consistency is **critical**,
- transactions must be **reliable**,
- data integrity **cannot** be compromised,
- the app is banking, finance, payments (for example an online payment service like PayPal) or inventory.

**Prefer BASE when:**
- high availability and scale matter most,
- eventual consistency is **acceptable**,
- the app handles **large distributed** data,
- developers can handle consistency in the **application** layer,
- the app is social media, e-commerce browsing or a real-time web service.

Note (my addition): the line is blurry today. **MongoDB** gives ACID transactions plus tunable consistency; **DynamoDB** and **Cassandra** offer transactions or "lightweight transactions" too. Many real systems mix both: ACID for the **order and payment**, BASE for the **product views counter**.

### One line to remember
ACID = always correct, scales up (banks); BASE = always available, eventually correct, scales out (social feeds).

## ===== The CAP Theorem =====
The **CAP theorem** says a distributed data system cannot be perfect: when a **network partition** happens, it must choose between **consistency** and **availability**. It cannot keep both.

```
                  C  Consistency
                     /\
                    /  \
                   / CA \        CA: only possible without partitions
                  /  (single     (one server)
                 /   server)\
                /____________\
               /\            /\
              /  \   none   /  \
             / CP \ of all /  AP\
            /______\  3   /_____\
  P Partition                    A Availability
    tolerance
   CP: HBase, MongoDB, Spanner     AP: DynamoDB, Cassandra, CouchDB
```

### The three properties

#### Consistency (C)
All nodes hold the **same** copy of the data. Every read, on any node, returns the **most recent successful write**, so all clients see the same data. (There are several consistency **models**; CAP means the strongest, "linearizable" one. (my addition))

Example: Karan has ₹800 and spends ₹300, so the balance should be ₹500. Both copies (DB1 and DB2) started at ₹800. After the spend, DB1 shows ₹500 but DB2 still shows ₹800. That is **inconsistent**. A consistent system must make both show ₹500.

```
 Karan spends 300
        │
        ▼
 +-----------+    sync?     +-----------+
 | DB1: 500  | ──── X ────► | DB2: 800  |   ← a read here is wrong (not consistent)
 +-----------+              +-----------+
```

#### Availability (A)
Every request to a **working** node gets a **response** (not an error), within a reasonable time, **even if the data might be old**. This holds for nodes on **both sides** of a partition.

Example: a YouTuber, Asha, has 2,000 subscribers. A viewer far away subscribes.
- **Available**: the subscribe works and the count shows 2,001, even if other replicas still show 2,000.
- **Not available**: the request fails ("try again later") and the count stays 2,000.
Refusing the write to protect consistency means giving up availability.

#### Partition tolerance (P)
The system **keeps working** when the network splits the nodes into groups that can only talk inside their own group. Network faults **will** happen, so real distributed systems must tolerate them, and they recover (re-sync) after the partition heals. Whether the system then acts as CP or AP depends on its design.

Example: the link between DB1 (primary) and DB2 (replica) breaks. A user reading from DB2 gets the last copied value (2,000 subscribers). Both sides keep running on their own. That is partition tolerance.

**Key idea:** a distributed database can have at most **two** of the three at the same time (during a partition), so each system chooses which two matter most.

### CAP consistency vs ACID consistency

| | Meaning of "C" |
|---|---|
| **CAP** | every **replica** has the **same, latest value** |
| **ACID** | a transaction keeps the data **valid** under all **rules/constraints** (no negative stock, foreign keys hold) |

### Trade-offs

#### CA: Consistency + Availability
- Always answers, and every node has the same data.
- **Not realistic in a distributed system**: during a partition it must either return possibly old data (choosing A) or refuse (choosing C).
- Works only when there is **no network between nodes**, i.e. a **single server**.
- Examples: a **stand-alone** MySQL or PostgreSQL server.

#### AP: Availability + Partition tolerance
- Keeps accepting **reads and writes** during a partition, even if some answers are **stale** until the partition heals.
- Used where being **always up** matters more than being instantly correct: social media, blogs, news sites.
- Traits:
  - short-term inconsistency is acceptable,
  - stays reachable during partitions,
  - data is spread over nodes for reliability and fault tolerance.
- Examples: **Amazon DynamoDB**, **Apache Cassandra**, **CouchDB**.

#### CP: Consistency + Partition tolerance
- Every answer is **correct and up to date**, even during a partition; some requests may be **delayed or refused** to keep it that way.
- The system will not let users read important data from a replica that was copied **before** the partition.
- Example: train booking with **one seat left**. If a user on the cut-off side could read the old replica, they might see "1 seat free" and book a seat that someone on the other side already took. A CP system refuses that read/booking instead.
- Traits:
  - used where correctness is critical: ticket booking, stock trading,
  - prevents problems like **double-booking the last seat**,
  - every user sees **accurate** data.
- Examples: **Apache HBase**, **MongoDB**, **Google Cloud Spanner**.

Why MongoDB is "CP" (my addition): only the **primary** accepts writes. If the primary is cut off from the majority, it **steps down** and that side stops taking writes until a new primary is elected on the majority side. With default settings it chooses consistency. If you read from secondaries (`readPreference: secondary`), you trade some consistency back for availability.

Also (my addition): the **PACELC** extension says: if **P**artition, choose **A** or **C**; **E**lse (normal running), choose **L**atency or **C**onsistency. That second half is exactly what MongoDB's write/read concerns tune.

### One line to remember
Partitions will happen, so a distributed database picks **CP** (correct, may refuse) or **AP** (always answers, may be stale); **CA** exists only on a single server.

## ===== Horizontal Scaling in MongoDB =====
**Horizontal scaling** (**scaling out**) means adding **more servers** and spreading the data over them, instead of buying a bigger server (**vertical scaling**, scaling up). In MongoDB this is done with **sharding**.

- Data is **split across servers** (shards).
- It handles **growing data** and **growing traffic**.
- Combined with replica sets, it improves **availability** and **fault tolerance**.

### Parts of a sharded cluster

```
                     +-----------+     +-----------+
   Application ────► |  mongos   | ... |  mongos   |   query routers
                     +-----+-----+     +-----+-----+
                           │  asks "which shard has this key?"
                           ▼
                 +---------------------+
                 | config servers (RS) |   metadata: chunk → shard map
                 +---------------------+
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
  +-----------+      +-----------+      +-----------+
  |  shard1   |      |  shard2   |      |  shard3   |    each shard is a replica set
  | (RS, 3x)  |      | (RS, 3x)  |      | (RS, 3x)  |    holding part of the data
  +-----------+      +-----------+      +-----------+
  customerId A-H     customerId I-P     customerId Q-Z   (example ranges / chunks)
```

| Part | Job |
|---|---|
| **Shard** | stores a **subset** of the data; in production each shard is a **replica set** |
| **Config servers** | store the **metadata**: which chunk of data lives on which shard. Must be a **replica set** (3 members recommended) |
| **mongos** | the **query router**; apps connect to it, not to shards. It sends each query to the right shard(s) |
| **Shard key** | the field(s) used to split the data; decides which shard a document goes to |

### Steps to build a sharded cluster
The steps below follow the page's order, with ports and names fixed so they do not clash. (The page reuses port 27019 for both a config server and a shard, and starts only one config server while pointing mongos at three; I use clean, separate ports. My lab ports are all different from the servers used elsewhere in these notes.)

**Step 1: Start the shard servers.** Each shard is started with `--shardsvr`. Since MongoDB 3.6 a shard must be a **replica set**, so it also needs `--replSet`. Repeat for every shard.

```bash
# no-run
mongod --shardsvr --replSet shard1 --port 28101 --dbpath /data/shard1 --logpath /var/log/mongodb/shard1.log --fork
mongod --shardsvr --replSet shard2 --port 28102 --dbpath /data/shard2 --logpath /var/log/mongodb/shard2.log --fork
mongod --shardsvr --replSet shard3 --port 28103 --dbpath /data/shard3 --logpath /var/log/mongodb/shard3.log --fork
# then, once per shard (my addition):
mongosh --port 28101 --eval 'rs.initiate({ _id: "shard1", members: [ { _id: 0, host: "localhost:28101" } ] })'
```

**Step 2: Start the config servers.** Use `--configsvr`. Run **three** for redundancy, as one replica set.

```bash
# no-run
mongod --configsvr --replSet cfgRS --port 28001 --dbpath /data/cfg1 --logpath /var/log/mongodb/cfg1.log --fork
mongod --configsvr --replSet cfgRS --port 28002 --dbpath /data/cfg2 --logpath /var/log/mongodb/cfg2.log --fork
mongod --configsvr --replSet cfgRS --port 28003 --dbpath /data/cfg3 --logpath /var/log/mongodb/cfg3.log --fork
# initiate the config replica set (my addition - the page skips this):
mongosh --port 28001 --eval 'rs.initiate({ _id: "cfgRS", configsvr: true,
  members: [ { _id: 0, host: "localhost:28001" }, { _id: 1, host: "localhost:28002" }, { _id: 2, host: "localhost:28003" } ] })'
```

**Step 3: Start the query router (mongos)** and point it at the config replica set with `--configdb <replSetName>/<host:port,...>`. You can run several mongos processes for load and redundancy.

```bash
# no-run
mongos --configdb cfgRS/localhost:28001,localhost:28002,localhost:28003 --port 28000 --logpath /var/log/mongodb/mongos.log --fork
```

**Step 4: Connect to mongos.** The page uses the old `mongo` shell; it was removed in MongoDB 6.0, so use **`mongosh`**.

```bash
# no-run
mongosh --port 28000
```

**Step 5: Add the shards** (format `"<replSetName>/<host:port>"`):

```javascript
// no-run
sh.addShard("shard1/localhost:28101")
sh.addShard("shard2/localhost:28102")
sh.addShard("shard3/localhost:28103")
sh.status()            // lists shards, databases and chunk distribution
```

**Step 6: Enable sharding for a database.**

```javascript
// no-run
sh.enableSharding("school")
// Since MongoDB 6.0 this step is optional: shardCollection enables it automatically. (my addition)
```

**Step 7: Shard a collection with a shard key.** After this, MongoDB splits the collection into **chunks** and the **balancer** spreads them across shards.

```javascript
// no-run
// ranged shard key (good for range queries on studentId)
sh.shardCollection("school.students", { studentId: 1 })

// hashed shard key (my addition): spreads inserts evenly, avoids a "hot" last shard
sh.shardCollection("school.events", { eventId: "hashed" })

db.getSiblingDB("school").students.getShardDistribution()   // how much data is on each shard
```

### Choosing a shard key (my addition)
| Good shard key | Bad shard key |
|---|---|
| **high cardinality** (many distinct values), e.g. `customerId` | low cardinality, e.g. `country` with 5 values |
| values **spread evenly** | one value far more common than others (hotspot) |
| used in most **queries** (so mongos can target one shard) | never used in queries → every query hits all shards ("scatter-gather") |
| not always increasing, or **hashed** | a plain increasing value like a timestamp or ObjectId → all new inserts hit one shard |

You can **change** a shard key later with `reshardCollection` (MongoDB 5.0+), but it is heavy; choose carefully. (my addition)

### Vertical vs horizontal scaling (my addition)

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | bigger CPU/RAM/disk on one server | more servers, data split by shard key |
| Limit | hardware ceiling, gets very expensive | almost no ceiling |
| Complexity | low | higher (shard key, balancer, mongos) |
| Failure | one big server = one big risk | a shard (replica set) can fail over alone |

### Benefits of horizontal scaling
- Handles **very large** data sets and **high traffic**.
- Avoids **bottlenecks** by spreading data and queries.
- Better **read and write performance** because the load is shared.
- More **availability** and **fault tolerance** when each shard is a replica set.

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
