# Replication and Sharding
> Source topics: GeeksforGeeks MongoDB tutorial, section 10. Notes are in my own words.

This section is about running MongoDB on **more than one server**:

| Idea | What it gives you | Main parts |
|---|---|---|
| **Replication** | copies of the data → **high availability**, safety, read scaling | replica set: primary, secondaries, arbiter, oplog |
| **Sharding** | data split over servers → **horizontal scaling** for huge data and heavy writes | shards, config servers, `mongos` routers, shard key |
| **Change streams** | a live feed of changes → real-time apps | `watch()`, oplog |
| **Read/write semantics** | control over consistency vs speed | read preference, read concern, write concern |
| **Atlas** | all of the above as a managed cloud service | clusters, network access, database users |

Setup used in these notes (my addition):
- Blocks marked `// replset` run against a **single-node replica set** (`mongodb://127.0.0.1:27018/?replicaSet=rs0`). They only **read** its status; they never change its configuration.
- Sharding needs a real sharded cluster (config servers + shards + `mongos`), so all sharding commands are `// no-run`.
- Commands that change replica set membership (`rs.initiate`, `rs.add`, `rs.reconfig`, ...) are also `// no-run`.

## ===== Replication and Sharding: Overview =====
Replication and sharding work **together** to give **high availability**, **fault tolerance** and **scalability**.

- **Replication** = the same data **copied** to several servers → reliability.
- **Sharding** = the data **divided** across several servers → handles big data and heavy load.

Benefits:
1. **Redundancy** — replication keeps extra copies.
2. **Distribution** — sharding spreads the data.
3. **High availability** — the system keeps running when a node fails.
4. **Performance and scalability** — the load is shared by many machines.

### Replication in MongoDB
Replication keeps **several copies** of the data on **different servers**. The group of servers that hold the same data is a **replica set**.

- **Primary node** — receives **all writes** and passes them on to the secondaries.
- **Secondary nodes** — keep copies of the data; they can also answer **reads** to spread the load.

```
                   ┌──────────────┐
   client ───────▶ │   PRIMARY    │  all writes
                   │  (oplog)     │
                   └──────┬───────┘
            replicate     │      replicate
          ┌───────────────┴───────────────┐
          ▼                               ▼
   ┌──────────────┐                ┌──────────────┐
   │  SECONDARY 1 │◀── heartbeat ─▶│  SECONDARY 2 │
   └──────────────┘                └──────────────┘
```

#### Features of replication
| Feature | Meaning |
|---|---|
| **Replica set** | usually an **odd number** of nodes (3, 5, 7) that hold the same data; odd numbers make elections clear |
| **Read / write roles** | primary takes writes; secondaries can take reads |
| **Automatic failover** | if the primary dies, a secondary is **elected** as the new primary |
| **Oplog** | the **operations log**, a **capped collection** (fixed size, oldest entries overwritten) that records every change; secondaries replay it to stay in sync |

#### Setting up replication (4 steps)
**Step 1 — start each `mongod` with replication turned on.** `--replSet` gives the set's name.
```bash
# one terminal per member (ports and folders are examples)
mongod --port 27101 --dbpath /data/rs-a --replSet classRS --bind_ip localhost
mongod --port 27102 --dbpath /data/rs-b --replSet classRS --bind_ip localhost
mongod --port 27103 --dbpath /data/rs-c --replSet classRS --bind_ip localhost
```

**Step 2 — initiate the replica set.** Connect to one member with mongosh and run `rs.initiate()`. That member becomes the **primary**.
```javascript
// no-run
// mongosh --port 27101
rs.initiate();
```

**Step 3 — add the secondaries.** Run on the primary. Each new member copies the data from the primary **asynchronously**.
```javascript
// no-run
rs.add("localhost:27102");
rs.add("localhost:27103");
```

**Step 4 (optional) — automate it with a script.** A small shell script can create the data folders, start the `mongod` processes and initiate the set:
```bash
#!/bin/bash
# make-replset.sh  (my own version)
for p in 27101 27102 27103; do
  mkdir -p /data/rs-$p
  mongod --port $p --dbpath /data/rs-$p --replSet classRS --bind_ip localhost \
         --fork --logpath /data/rs-$p/mongod.log
done
mongosh --port 27101 --eval '
rs.initiate({ _id: "classRS", members: [
  { _id: 0, host: "localhost:27101" },
  { _id: 1, host: "localhost:27102" },
  { _id: 2, host: "localhost:27103" } ] })'
```
Run it with `bash make-replset.sh`. (`--fork` runs mongod in the background; it works on Linux/macOS, not Windows. — my addition)

**Takeaway:** replication protects against **data loss**, keeps the database **up** when a server fails, and lets you **scale reads** by sending some queries to secondaries.

### Looking at a replica set (read-only, runnable)
These helpers only **read** information, so they are safe. I print only the fields that do not change between runs. (my addition)

```javascript
// replset
// rs.status(): live state of every member
const st = rs.status();
print("set: " + st.set + ", ok: " + st.ok);
// result: set: rs0, ok: 1
st.members.forEach(m => print(m._id + " " + m.name + " " + m.stateStr + " health=" + m.health));
// result: 0 127.0.0.1:27018 PRIMARY health=1

// rs.conf(): the saved configuration
const cfg = rs.conf();
print("config _id: " + cfg._id);
// result: config _id: rs0
printjson(cfg.members.map(m => ({ _id: m._id, host: m.host, priority: m.priority, votes: m.votes,
                                   hidden: m.hidden, arbiterOnly: m.arbiterOnly })));
// result: [ { _id: 0, host: '127.0.0.1:27018', priority: 1, votes: 1, hidden: false, arbiterOnly: false } ]

// db.hello(): what this node is right now (drivers use this to find the primary)
const h = db.hello();
printjson({ setName: h.setName, isWritablePrimary: h.isWritablePrimary, secondary: h.secondary, hosts: h.hosts });
// result: { setName: 'rs0', isWritablePrimary: true, secondary: false, hosts: [ '127.0.0.1:27018' ] }
```
My test set has only **one** member, which is enough to learn the commands. A real set needs at least three. (my addition)

### Sharding in MongoDB
Sharding **splits** the data over several servers so that very large data sets and very high traffic can be handled.

Core components:
| Component | Job |
|---|---|
| **Shards** | each stores **a part** of the data |
| **Config servers** | store the cluster's **metadata**: which data is on which shard |
| **Query routers (`mongos`)** | receive client requests and send them to the right shard(s) |

#### Setting up sharding: the three parts
1. **Shard servers** — each shard runs as a **replica set**, so each shard is fault tolerant.
2. **Config servers** — hold the metadata and routing information (also a replica set).
3. **`mongos` routers** — the entry point for clients; they forward each request to the right shard.

```
                     client apps
                          │
                 ┌────────┴────────┐
                 ▼                 ▼
            ┌─────────┐       ┌─────────┐        ┌──────────────────┐
            │ mongos  │       │ mongos  │◀──────▶│ config servers   │
            └────┬────┘       └────┬────┘        │ (replica set)    │
                 └───────┬─────────┘             └──────────────────┘
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
   ┌──────────┐    ┌──────────┐    ┌──────────┐
   │ Shard 1  │    │ Shard 2  │    │ Shard 3  │
   │ (rs)     │    │ (rs)     │    │ (rs)     │
   └──────────┘    └──────────┘    └──────────┘
```

#### The shard key
- MongoDB decides **where each document goes** using the **shard key**.
- A field with **high cardinality** (many different values), like a user id or a timestamp, spreads the data **more evenly**.

### Replication vs sharding
| Point | Replication | Sharding |
|---|---|---|
| Purpose | redundancy, high availability | horizontal scaling for big data |
| Data placement | **copies** of all data on every member | data **split** across shards |
| Components | primary + secondaries (+ arbiter) | shards, config servers, `mongos` |
| Operations | primary writes; secondaries may read | each shard handles its part; queries routed to the right shards |
| Benefits | fault tolerance, backup copy, read scaling | performance, scalability, storage capacity |
| Focus | **reliability** and **availability** | **handling large data** efficiently |

### SQL ↔ MongoDB (my addition)
| PostgreSQL / MySQL world | MongoDB |
|---|---|
| primary + streaming replicas (WAL shipping) | replica set (oplog) |
| manual or tool-based failover (Patroni, etc.) | **built-in** automatic election |
| table partitioning / Citus sharding | built-in sharding with `mongos` |
| WAL | oplog (logical) + journal (on-disk) |

### One line to remember
**Replication copies** the data (safety, availability); **sharding splits** the data (size, speed). Production clusters use **both**.

## ===== Listening for Changes to a Collection =====
Apps often need to react the moment data changes (a new chat message, an order status update). Asking the database again and again ("polling") wastes work. MongoDB can instead **push** change events to you.

Key points:
- **Real-time** change tracking makes apps responsive.
- **Event-driven**, so no polling.
- **Change streams** are the main, high-level tool.
- **Oplog tailing** is the older, low-level tool.

### Tracking changes
- React to **events** instead of polling → less load on the server.
- Change streams deliver **inserts, updates, replaces and deletes**.
- The **`watch()`** method subscribes to changes on a **collection** (or a whole database / deployment).
- Oplog tailing reads the raw replication log.

### 1. Change streams
- Added in **MongoDB 3.6**.
- A **continuous feed** of change events — a live view of what changes.
- They need a **replica set** or sharded cluster, because they are built on the oplog. On a standalone server `watch()` fails. (my addition)

How to use them:
1. **Create** a change stream with `watch()` on a collection.
2. **Subscribe** to event types: `insert`, `update`, `replace`, `delete`, `invalidate` (the stream can no longer continue, e.g. the collection was dropped), and others.
3. **React** to each event — update app state, send a notification, and so on.

In Node.js you listen with an event handler:
```javascript
// no-run
// Node.js driver
const stream = db.collection("orders").watch();
stream.on("change", (event) => {
  console.log(event.operationType, event.documentKey);
  // if insert -> show new order; if update -> refresh status; if delete -> remove from screen
});
```

What this does:
- creates the stream,
- listens for every change,
- runs the callback once per event,
- lets the app react in real time.

#### Runnable change stream in mongosh
A mongosh **script** cannot sit and wait forever, so I open the stream, make some changes, then read the events with **`tryNext()`** (returns the next event, or `null` if none is ready yet) in a short loop. (my addition)

```javascript
// replset
db.orders.drop();
db.createCollection("orders");

const stream = db.orders.watch();          // 1) open the stream

db.orders.insertOne({ _id: 1, customer: "Asha", status: "placed" });   // 2) make changes
db.orders.updateOne({ _id: 1 }, { $set: { status: "shipped" } });
db.orders.deleteOne({ _id: 1 });

let seen = 0;                               // 3) read up to 3 events
for (let i = 0; i < 50 && seen < 3; i++) {
  const ev = stream.tryNext();
  if (ev === null) { sleep(100); continue; }
  seen++;
  print(ev.operationType + " _id=" + ev.documentKey._id);
  if (ev.operationType === "insert") printjson(ev.fullDocument);
  if (ev.operationType === "update") printjson(ev.updateDescription.updatedFields);
}
stream.close();
// result:
// insert _id=1
// { _id: 1, customer: 'Asha', status: 'placed' }
// update _id=1
// { status: 'shipped' }
// delete _id=1
```

### 2. The `watch()` method
`watch()` opens a change stream and gives real-time notifications. Useful to start actions or alerts when data changes.

```javascript
// no-run
collection.watch(pipeline, options)
```
| Part | Meaning |
|---|---|
| `collection` | the collection to watch (also `db.watch()` for a database, `db.getMongo().watch()` for everything — my addition) |
| `pipeline` | optional aggregation stages (`$match`, `$project`, ...) to **filter or reshape** events |
| `options` | optional settings, e.g. `fullDocument: "updateLookup"` (include the whole updated document) or `resumeAfter` (continue after a saved token — my addition) |

**Example: a chat app watching new messages** (Node.js):
```javascript
// no-run
// Node.js driver
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://127.0.0.1:27018/?replicaSet=rs0");
await client.connect();
const messages = client.db("chatapp").collection("messages");

const stream = messages.watch([{ $match: { operationType: "insert" } }]);
stream.on("change", (ev) => console.log("new message:", ev.fullDocument));
// Example event:
// { operationType: 'insert',
//   fullDocument: { _id: ..., text: 'hi Ravi', from: 'Neha', sentAt: ... },
//   ns: { db: 'chatapp', coll: 'messages' },
//   documentKey: { _id: ... } }
```

The main fields of a change event:
| Field | Meaning |
|---|---|
| `operationType` | `insert`, `update`, `replace`, `delete`, `drop`, `invalidate`, ... |
| `fullDocument` | the whole new document (for inserts; for updates only with `updateLookup`) |
| `ns` | namespace: `{ db, coll }` |
| `documentKey` | the `_id` (and shard key) of the changed document |
| `updateDescription` | for updates: `updatedFields` and `removedFields` (my addition) |
| `_id` | the **resume token** — save it to continue later (my addition) |

Runnable version with a pipeline filter and `updateLookup` (my addition):
```javascript
// replset
db.messages.drop();
db.createCollection("messages");

const stream = db.messages.watch(
  [ { $match: { operationType: { $in: ["insert", "update"] } } },
    { $project: { operationType: 1, "fullDocument.text": 1, ns: 1 } } ],
  { fullDocument: "updateLookup" }
);

db.messages.insertOne({ _id: 1, from: "Neha", text: "hi Ravi" });
db.messages.insertOne({ _id: 2, from: "Ravi", text: "hello" });
db.messages.updateOne({ _id: 1 }, { $set: { text: "hi Ravi!" } });
db.messages.deleteOne({ _id: 2 });          // filtered out by $match

let seen = 0;
for (let i = 0; i < 50 && seen < 3; i++) {
  const ev = stream.tryNext();
  if (ev === null) { sleep(100); continue; }
  seen++;
  print(ev.operationType + " | " + ev.ns.coll + " | " + ev.fullDocument.text);
}
stream.close();
// result:
// insert | messages | hi Ravi
// insert | messages | hello
// update | messages | hi Ravi!
```
With `updateLookup`, the update event carries the **current** full document, looked up when the event is read. If that document was deleted in the meantime, `fullDocument` is `null`. (my addition)

### 3. Oplog tailing
- The **oplog** (`local.oplog.rs`) is a **capped collection** that records every write that changes data.
- **Tailing** = keep reading the oplog for new entries and react to them.

Steps:
1. **Connect** to the oplog in the **`local`** database.
2. **Query** it continuously for new entries (using a **tailable** cursor, which stays open and waits for new data — my addition).
3. **React** to each entry based on its operation type (`op`: `i` insert, `u` update, `d` delete).

```javascript
// no-run
// Reads the internal "local" database. Shown only as a concept.
const oplog = db.getSiblingDB("local").oplog.rs;

// the newest entry
printjson(oplog.find().sort({ $natural: -1 }).limit(1).toArray());

// a tailable cursor waits for new entries (Node.js driver style):
// const cursor = oplog.find({ ts: { $gt: lastTs } }, { tailable: true, awaitData: true });
// for await (const entry of cursor) { console.log(entry.op, entry.ns, entry.o); }
```
Note (my addition): a normal `find()` cursor does **not** emit "change" events; you need a **tailable** cursor. The oplog format is internal and can change between versions, and reading it needs extra privileges. **Prefer change streams**: they are documented, filterable, resumable and work across shards.

| | Change streams | Oplog tailing |
|---|---|---|
| Level | high-level API | low-level, internal format |
| Filtering | aggregation pipeline | your own code |
| Resume after crash | resume token | track `ts` yourself |
| Sharded clusters | yes, one stream | must tail every shard |

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `LISTEN` / `NOTIFY`, triggers | change streams (`watch()`) |
| logical decoding of the WAL | oplog tailing |

### One line to remember
`collection.watch()` gives a **live, resumable feed** of changes; it needs a **replica set** and replaces fragile oplog tailing.

## ===== Replica Set Members =====
A **replica set** is a group of `mongod` instances that keep **the same data**. Each member has a **role**.

Benefits:
- **Redundancy** — several copies, so more reliable.
- **Automatic failover** — a secondary becomes primary if the primary fails.
- **Read scaling** — more secondaries can share read traffic.

### How the members work together
```
   client app ──── reads/writes ────▶ PRIMARY ──── records change in ────▶ oplog
                                         │
                       secondaries copy the oplog and apply it
                     ┌───────────────────┴───────────────────┐
                     ▼                                       ▼
                SECONDARY                                SECONDARY            ARBITER
            (can serve reads)                         (can serve reads)     (no data,
                                                                            votes only)
   failover: primary down ──▶ voting members elect a new primary ──▶ clients reconnect to it
```

| Element | Role |
|---|---|
| **Client application** | sends reads and writes |
| **Primary** | receives and applies all writes |
| **Replication** | the primary writes changes to the **oplog**; secondaries copy them |
| **Secondaries** | apply the oplog to stay in sync; can serve reads if configured |
| **Arbiter** | holds **no data**; only **votes** in elections |
| **Failover** | when the primary is down, the remaining voting members elect a new one, and clients switch to it |

### 1. Primary member
- **One** primary is elected at startup, or when the old one fails.
- Handles **every write** (insert, update, delete).
- Records changes in the **oplog** for the secondaries.
- Reads go to the primary **by default**; **read preference** can send them to secondaries.
- There is **only one** primary at a time.

### 2. Secondary member
- Copies data by **applying the primary's oplog**.
- Can be **elected primary** if the primary becomes unavailable.
- Can serve reads (via read preference) to **scale reads**.
- Replication is **continuous and automatic**.

### 3. Arbiter
- Stores **no data**, so it needs very little CPU, RAM and disk.
- **Votes** in elections.
- Helps keep an **odd number of voters**, so there is always a clear majority (quorum).
- A **cheap** option when you don't want another full data copy.

Note (my addition): MongoDB now advises **against** arbiters when you can afford a real third data-bearing member, because with an arbiter a `w: "majority"` write may not be possible while one data node is down.

### Adding members
General steps:
1. Connect to the **primary** with mongosh.
2. If the set is new, run `rs.initiate()` first.

All of these change the set's configuration, so they are `// no-run` here.

#### Add a normal member
```javascript
// no-run
rs.add("db2.college.test:27017");
```

#### Add an arbiter
```javascript
// no-run
rs.addArb("arb1.college.test:27017");
```

#### Add a hidden member
A **hidden** member keeps a full copy but is **invisible to clients**: it never serves app reads and can never become primary (`priority: 0`). Typical use: **backups** or reporting. (A hidden member **can still vote**, unless you also set `votes: 0` — my correction/addition.)
```javascript
// no-run
const cfg = rs.conf();
cfg.members.push({ _id: 3, host: "backup1.college.test:27017", priority: 0, hidden: true });
rs.reconfig(cfg);
```

#### Add a delayed member
A **delayed** member stays **behind the primary on purpose** (for example one hour). If someone deletes data by mistake, you can still recover it from the delayed copy — a "rolling backup" for **disaster recovery**. It must be `priority: 0` and should be `hidden: true`.

The page uses the option `slaveDelay`. That name was **removed**; since MongoDB 5.0 it is **`secondaryDelaySecs`**. (my addition)
```javascript
// no-run
// OLD (does not work in MongoDB 5.0+ / 9.0):
// cfg.members.push({ _id: 4, host: "delayed1.college.test:27017", priority: 0, hidden: true, slaveDelay: 3600 });

// CURRENT:
const cfg = rs.conf();
cfg.members.push({ _id: 4, host: "delayed1.college.test:27017",
                   priority: 0, hidden: true, secondaryDelaySecs: 3600 });
rs.reconfig(cfg);
```

#### Add a non-voting member
It **copies data** but has **no vote** in elections (`votes: 0`, which also needs `priority: 0`). Useful because a replica set can have up to 50 members but only **7 voters**. (the limits are my addition)
```javascript
// no-run
const cfg = rs.conf();
cfg.members.push({ _id: 5, host: "reader9.college.test:27017", priority: 0, votes: 0 });
rs.reconfig(cfg);
```

#### Summary of member types (my addition)
| Type | Has data | Votes | Can be primary | Serves reads |
|---|---|---|---|---|
| primary | yes | yes | is primary | yes |
| secondary | yes | yes | yes | yes (with read pref) |
| arbiter | **no** | yes | no | no |
| hidden | yes | yes (default) | no (`priority: 0`) | no |
| delayed | yes (old) | yes (default) | no | no (should be hidden) |
| non-voting | yes | **no** | no | yes |

You can check each member's settings with the read-only `rs.conf()` block shown earlier.

### Configuration and troubleshooting
| Problem | What to check |
|---|---|
| **No primary gets elected** | enough voting members must be up to form a **majority**, and they must be able to **reach each other** on the network |
| **Replication lag** (secondaries behind) | watch the **oplog size** and the **network**; big lag hurts consistency of secondary reads. `rs.printSecondaryReplicationInfo()` shows the lag (my addition) |
| **Arbiter confusion** | never send reads to an arbiter — it has **no data** |

### One line to remember
Primary **writes**, secondaries **copy and may read**, arbiters **only vote**; hidden, delayed and non-voting members are special secondaries set up with `rs.reconfig()`.

## ===== Replica Set Deployment =====
A replica set is a group of servers with the same data. It gives **high availability** and **fault tolerance**, with **automatic failover** and synced copies.

Benefits:
- **High availability** — a new primary is chosen automatically if the current one fails.
- **Fault tolerance** — several copies keep the data reachable during failures.
- **Scalability** — secondaries can serve reads; only the primary writes.
- **Consistency** — replication is **asynchronous**, so secondaries **eventually** match the primary (eventual consistency).

### Architecture
- **Primary** — handles all writes and records them for replication.
- **Secondaries** — copy the primary, keep identical data, can serve reads.
- **Arbiter** — no data; votes in elections to help form a quorum.

### Deployment steps
**Step 1 — prepare servers.** Get several physical or virtual machines that can **reach each other** over the network.

**Step 2 — install MongoDB** on every server, following the steps for its operating system.

**Step 3 — plan the configuration.** Decide the **replica set name**, the **role** of each member, and every member's **network address**.
```bash
# three members on one machine for practice (names/paths are my own)
mongod --replSet collegeRS --port 27201 --dbpath /data/college-1 --bind_ip localhost
mongod --replSet collegeRS --port 27202 --dbpath /data/college-2 --bind_ip localhost
mongod --replSet collegeRS --port 27203 --dbpath /data/college-arb --bind_ip localhost
```
All three are started the same way. The arbiter becomes an arbiter only in the **configuration** in step 5, not by the start command.

**Step 4 — start every instance** with `--replSet`, a port and a data path, so they can find each other. In a config file the same settings look like this (my addition):
```yaml
# /etc/mongod.conf (one per member)
net:
  port: 27201
  bindIp: localhost
storage:
  dbPath: /data/college-1
replication:
  replSetName: collegeRS
```

**Step 5 — initiate the set.** Connect to the first member with mongosh and pass a configuration document:
```javascript
// no-run
// mongosh --port 27201
rs.initiate({
  _id: "collegeRS",                       // must equal --replSet
  members: [
    { _id: 0, host: "localhost:27201" },
    { _id: 1, host: "localhost:27202" },
    { _id: 2, host: "localhost:27203", arbiterOnly: true }
  ]
});
// result: { ok: 1, '$clusterTime': {...}, operationTime: Timestamp(...) }
```
`ok: 1` means the set was created with those members. Wait a few seconds, then `rs.status()` shows one `PRIMARY`, one `SECONDARY` and one `ARBITER`.

Notes (my addition):
- Host names in `members` must be **resolvable and reachable** from every member (use real DNS names or IPs in production, not `localhost`).
- The old `mongo` shell is replaced by **`mongosh`**.

### Handling failures
- **Automatic failover** — when the primary fails, a secondary is **promoted**, and work continues (usually within about 10–12 seconds — my addition).
- **Automatic recovery** — a member that dropped out (network issue, maintenance) **rejoins** on its own and catches up from the oplog.
- **Data synchronization** — all members copy from the primary, keeping the data consistent.

### Connecting to a replica set (my addition)
List several members and the set name in the URI. The driver finds the current primary by itself and follows failovers.
```bash
mongosh "mongodb://localhost:27201,localhost:27202/college?replicaSet=collegeRS"
```

### One line to remember
Deploy = **start each mongod with `--replSet`**, then **`rs.initiate()` once** with the member list; failover and recovery are automatic after that.

## ===== Sharded Cluster Components =====
A **sharded cluster** spreads data over many servers for **performance, scalability and reliability**. It has three main parts working together: **shards**, **config servers**, and **`mongos` routers**.

```
   app ──▶ mongos ──(asks: where is the data?)──▶ config servers (metadata)
             │
             ├──▶ Shard A (primary shard of db "college": holds unsharded collections)
             ├──▶ Shard B
             └──▶ Shard C
             ▲
             └── merges results and returns them to the app
```

### 1. Shards
- Each shard is a database (a replica set) holding **a portion** of the data.
- Add shards to **scale horizontally** as data grows.
- MongoDB's **balancer** moves data between shards to keep the load even. (the word "balancer" is my addition)
- The **shard key** decides how data is split, which affects query speed.
- Shards can be **added while the cluster runs**, without downtime.

### 2. Primary shard
- Every database in the cluster has **one primary shard**.
- It holds that database's **unsharded collections** (collections you never sharded).
- MongoDB picks it when the database is created (the shard with the least data); an admin can change it with `movePrimary`. (the command name is my addition)
- Because each shard is a replica set, if the primary shard's **primary node** fails, that shard elects a new primary node and the database stays available. (my clarification — failover happens *inside* the shard)
- Watch its load: if many unsharded collections live on it, it can become a **bottleneck**.
- `sh.status()` shows shards, databases, their primary shards and chunk distribution.

```javascript
// no-run
// needs a connection to mongos
sh.status();
db.adminCommand({ movePrimary: "college", to: "shardB" });
```

### 3. Config servers
- Store the **metadata**: which chunks exist, which shard has which chunk, and how the cluster is organized.
- Give every node the **same view** of the cluster.
- Also hold data used for **authentication/authorization** settings and **distributed locks**, protecting integrity.
- Deployed as a **replica set** (the "CSRS") for high availability.

Read/write behaviour:
- **Writes** to config data (for example after a chunk migration) use **write concern "majority"**.
- **Reads** of config data (for migrations and routing) use **read concern "majority"**.
- `mongos` routers read the config servers to learn the metadata and route requests.

### 4. `mongos` instances (query routers)
`mongos` is the **router** between your app and the cluster. The app connects to `mongos` as if it were one normal MongoDB server.

Responsibilities:
- **Query routing** — send each query to the right shard(s), using the shard key.
- **Result merging** — collect partial results from several shards and combine them into one answer.
- **Routing choice** — a **targeted** query goes to one or a few shards; a query without the shard key is **broadcast** to all shards (scatter-gather). The page also mentions round-robin load balancing; in practice that applies to apps spreading connections over **several `mongos`** instances, while each `mongos` routes by shard key metadata. (my clarification)

How it works:
1. **Parse** the query to see which shards are involved.
2. **Execute** efficiently using the cached config metadata.
3. **Transparency** — the app treats the whole cluster like **one** instance.

### 5. Routing and query handling
1. `mongos` finds the relevant shards using config server metadata.
2. The query runs on those shards.
3. `mongos` **merges** the results, applies `sort`, `limit` and similar modifiers, and returns them.
4. The app never sees the distributed structure.

### Starting the components (my addition)
```bash
# config server replica set member
mongod --configsvr --replSet cfgRS --port 27301 --dbpath /data/cfg1
# shard replica set member
mongod --shardsvr  --replSet shardA --port 27401 --dbpath /data/shardA1
# router (no data of its own)
mongos --configdb cfgRS/localhost:27301 --port 27500
```
```javascript
// no-run
// on mongos
sh.addShard("shardA/localhost:27401");
sh.addShard("shardB/localhost:27402");
```

### One line to remember
**Shards hold data, config servers hold the map, `mongos` reads the map and routes**; each database has one **primary shard** for its unsharded collections.

## ===== Shard Keys =====
The **shard key** is the field (or fields) MongoDB uses to **split and place** documents across shards. It decides how well the cluster scales.

- A shard key is **one field** or a **combination** of fields.
- Sharding spreads data over machines → **horizontal scaling**.
- Data is cut into **chunks** (ranges of shard key values); each chunk lives on one shard.
- A good or bad shard key makes a **huge difference** to performance and balance.

### Why shard keys matter
| Reason | Meaning |
|---|---|
| **Scalability** | the key lets data spread across shards |
| **Query efficiency** | a query that includes the key goes only to the shard(s) that have the data |
| **Load balancing** | a good key avoids **hotspots** (one shard doing all the work) |

### Shard key specification
- **Single or compound** — `{ studentId: 1 }` or `{ country: 1, studentId: 1 }`.
- **Cardinality** — **high** cardinality (many distinct values) spreads data evenly; **low** cardinality creates hotspots.
- **Index** — the shard key needs a supporting **index**. When you shard an empty collection, MongoDB creates it for you; for a collection with data you must create it first. (the empty/non-empty detail is my addition)
- **Read/write performance** — a good key lets operations go to **specific shards** instead of **all** shards.

### Changing a document's shard key value
You **can** change the shard key value of a document, but with rules, because the document may have to **move to another shard**. Rules (my addition — the page only says constraints apply):
- Since MongoDB 4.2 you can update the shard key value (unless the field is `_id`).
- The update must be run **in a transaction** or as a **retryable write**, and must target one document (include the full shard key or `_id` in the filter).
- Since MongoDB 5.0 you can even change the shard **key itself** for a collection with `reshardCollection`, and since 4.4 add suffix fields with `refineCollectionShardKey`.

### Shard key indexes
- The index on the shard key is central to performance.
- It makes cluster operations faster.
- It lets `mongos` route and run queries efficiently.

### Choosing a shard key
Choosing the key is one of the most important sharding decisions. A good key:
- avoids **hotspots**,
- spreads data **evenly**,
- matches your **most common queries**.

My checklist (my addition):
| Property | Want |
|---|---|
| cardinality | high |
| frequency of each value | low and even |
| monotonic (always increasing, like time or ObjectId)? | avoid for ranged keys (all inserts hit the last chunk) — or hash it |
| present in common queries | yes, so queries are targeted |

### Shard key cardinality
**Cardinality** = how many **different values** the key can have. It limits how many chunks you can make, which affects balance and routing.

```
 shard key X = "section" (only 3 values: A, B, C)   → LOW cardinality
 ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
 │ Shard 1  │  │ Shard 2  │  │ Shard 3  │  │ Shard 4  │
 │ all "A"  │  │ all "B"  │  │ all "C"  │  │  empty!  │
 │ (huge)   │  │          │  │          │  │          │
 └──────────┘  └──────────┘  └──────────┘  └──────────┘
 One value can never be split into two chunks, so shard 4 stays empty
 and the "A" chunk can grow without limit (a "jumbo chunk").
```

### Shard key frequency
**Frequency** = how **often** each value appears. Even with many values, if one value is very common, the shard holding it becomes a hotspot.

```
 shard key X = "city"; 70% of students are from "Pune"
 ┌──────────────────┐  ┌──────────┐  ┌──────────┐
 │ Shard 1: "Pune"  │  │ Shard 2  │  │ Shard 3  │
 │ ███████████████  │  │ ███      │  │ ███      │
 └──────────────────┘  └──────────┘  └──────────┘
   most inserts land here → hotspot
```

### Implementing a shard key (worked example)
Needs a `mongos` connection, so it is `// no-run`. My example shards a `students` collection in a `college` database by `rollNo`.

```javascript
// no-run
// connected to mongos
use college

// Step 1: create the collection and the index that will support the shard key
db.createCollection("students");
db.students.createIndex({ rollNo: 1 });

// Step 2: enable sharding for the database
// (optional since MongoDB 6.0: shardCollection enables it automatically — my addition)
sh.enableSharding("college");

// Step 3: shard the collection on rollNo
sh.shardCollection("college.students", { rollNo: 1 });

// Step 4: insert data; mongos places each document by its rollNo
db.students.insertOne({ rollNo: "R-1001", name: "Asha",  email: "asha@college.test" });
db.students.insertOne({ rollNo: "R-1002", name: "Karan", email: "karan@college.test" });

// Step 5: a query with the shard key is sent to ONE shard (targeted)
db.students.find({ rollNo: "R-1001" });
// a query without it goes to ALL shards (broadcast)
db.students.find({ name: "Karan" });

// check how the data is spread (my addition)
db.students.getShardDistribution();
```

The **index part** of step 1 can be tried on a normal server (my addition):
```javascript
db.students.drop();
db.createCollection("students");
db.students.createIndex({ rollNo: 1 });
db.students.insertMany([
  { _id: 1, rollNo: "R-1001", name: "Asha" },
  { _id: 2, rollNo: "R-1002", name: "Karan" }
]);
printjson(db.students.getIndexes().map(i => i.name));
// result: [ '_id_', 'rollNo_1' ]
printjson(db.students.find({ rollNo: "R-1001" }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: 'IXSCAN'
```

### One line to remember
A good shard key has **high cardinality**, **low frequency**, is **not monotonic** (or is hashed), and appears in your **common queries**.

## ===== Hashed Sharding =====
**Hashed sharding** places documents using a **hash** of the shard key value instead of the value itself. Similar values (like 1001, 1002, 1003) get very different hashes, so they land on different shards.

Benefits:
- Data and queries spread **evenly**; no hotspots from skewed or **sequential** values.
- Better read and write performance at scale because the load is balanced.
- Data is still stored as **chunks**, spread across the shards.

```
 value:      1001        1002        1003        1004
   │           │           │           │           │
   ▼ hash()    ▼           ▼           ▼           ▼
 -8812…       4021…      -1290…       7733…
   │           │           │           │
 Shard C     Shard B     Shard A     Shard C      ← neighbours end up far apart
```

### The hashed shard key
- A hash function is applied to the shard key → data is spread evenly.
- Reads and writes are spread → fewer hotspots.
- Still, choosing the field matters a lot for balance and speed.
- First study your **access patterns**, **query types** and **data**.

#### 1. Single-field hashed index
- The hash of **one** field is the shard key, e.g. `{ orderId: "hashed" }`.
- Spreads data evenly; great for **write-heavy** loads (especially with ever-increasing ids).
- Better write scaling and load balance.
- **Simple** to set up.
- **Weakness:** **range queries** (`$gt`, `$lt`) and **sorting** by the key cannot be targeted — they go to all shards, because the order is lost by hashing.

#### 2. Compound hashed index
- **One** hashed field combined with one or more **normal** fields, e.g. `{ country: 1, customerId: "hashed" }` (supported since MongoDB 4.4 — my addition).
- Supports more complex, multi-condition queries (e.g. all orders of one country go to a known set of shards, while customers inside a country are spread by hash).
- Keeps related data balanced over the shards.
- **Careful:** if the non-hashed field has low cardinality or skewed values, the distribution can still become uneven.

### Implementing hashed sharding (example)
```javascript
// no-run
// connected to mongos
// Step 1: enable sharding and shard with a hashed key
sh.enableSharding("shop");
sh.shardCollection("shop.orders", { orderId: "hashed" });
// compound version (my addition):
// sh.shardCollection("shop.orders", { country: 1, orderId: "hashed" });

// Step 2: insert; mongos hashes orderId and picks the shard
use shop
db.orders.insertOne({ orderId: 50017, customer: "Ravi", amount: 820 });

// Step 3: equality on the shard key is targeted to one shard
db.orders.find({ orderId: 50017 });
// result: [ { _id: ObjectId('...'), orderId: 50017, customer: 'Ravi', amount: 820 } ]
```

The hashed index itself works on a normal server, so you can see what "hashing" looks like (my addition):
```javascript
db.orders.drop();
db.orders.createIndex({ orderId: "hashed" });
db.orders.insertMany([
  { _id: 1, orderId: 50017, customer: "Ravi" },
  { _id: 2, orderId: 50018, customer: "Neha" }
]);

// equality can use the hashed index
printjson(db.orders.find({ orderId: 50017 }, { _id: 0, customer: 1 }).toArray());
// result: [ { customer: 'Ravi' } ]
print(db.orders.find({ orderId: 50017 }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN

// the hashed value stored in the index for 50017
print(convertShardKeyToHashed(50017));
// result: Long('-6428243442859305767')

// neighbouring values give far-apart hashes
print(convertShardKeyToHashed(50017).toString() !== convertShardKeyToHashed(50018).toString());
// result: true

// a range query cannot use the hashed index -> collection scan
print(db.orders.find({ orderId: { $gt: 50000 } }).explain().queryPlanner.winningPlan.stage);
// result: COLLSCAN
```

### Advantages of hashed sharding
- **Even distribution** — hashing spreads the data; no skewed load.
- **Predictable placement** — the same key value always hashes to the same value, so it always maps to the same chunk.
- **Write scalability** — inserts go to all shards, raising throughput.
- **Balanced read/write load** across the cluster.
- **Fewer hotspots** — sequential or skewed keys don't overload one shard.

### Hashed vs ranged sharding
| Point | Hashed | Ranged |
|---|---|---|
| How data is placed | by **hash** of the key | by **ranges** of key values |
| Balance | uniform, few hotspots | can be uneven if ranges/keys are poorly chosen |
| Strong at | **equality** lookups and **high-volume inserts** | **range** queries that match shard ranges |
| Range queries | weak — results spread over all shards | good — ordered data within shards |
| Flexibility for ranges | limited | more flexible |
| Management | simpler | more work to manage ranges |
| Best for | unpredictable access, write-heavy apps | frequent range or ordered reads |

### One line to remember
**Hash** the key to spread writes evenly; you pay with **untargeted range queries**.

## ===== Ranged Sharding =====
**Sharding** splits data over several servers using a **shard key**, for horizontal scaling, better performance and fault tolerance.
- Data and query load are **spread** over shards.
- Each shard keeps only a **subset**, so huge data becomes manageable.
- Better **fault tolerance** and **parallel** query processing.
- Grows with data volume and workload.
- Works well only with a **good shard key** and a well-configured cluster.

**Ranged sharding** splits data into **ranges of shard key values**. It is the **default** type when the key is not hashed. (the "default" detail is my addition) It suits **range queries** and **ordered access**.

Characteristics:
- Data is divided by key **ranges**: dates, numbers, or alphabetical values.
- Each shard (chunk) stores a specific **range**.
- **Range queries** are routed efficiently.
- **Sequential data stays together** (data locality).
- **Range scans and sorted queries** are faster.

```
 shard key: admissionDate
 ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
 │ Shard A             │  │ Shard B             │  │ Shard C             │
 │ MinKey → 2024-01-01 │  │ 2024-01-01 → 2025-  │  │ 2025-01-01 → MaxKey │
 └─────────────────────┘  └─────────────────────┘  └─────────────────────┘
 query: admissionDate in 2024  →  only Shard B is asked
```

### Core concepts
| Concept | Meaning |
|---|---|
| **Shard key** | should be an **ordered** field (date, number, string) so ranges make sense |
| **Range boundaries** | the intervals of key values that decide where a document goes |
| **Query routing** | `mongos` compares the query's conditions with the boundaries and asks only the matching shards |

### Advantages
- **Fine-grained control** — you can decide data placement with ranges (via **zones**).
- **Efficient range queries** — a date-window filter hits only the shards with those dates.
- **Data locality** — related, sequential data sits on one shard → faster scans.
- **Ordered access** — sorting on the shard key is efficient.
- **Less scatter-gather** when queries line up with the ranges.
- **Good fit** for time-series data and workloads driven by dates, ids or number ranges.

Warning (my addition): a **monotonically increasing** ranged key (timestamp, auto id, ObjectId) sends **every new insert to the last chunk** → one hot shard. Use a compound key (e.g. `{ campus: 1, admissionDate: 1 }`) or a hashed key in that case.

### Implementing ranged sharding (example)
The page "defines ranges" by **tagging shards**. Tags are now called **zones**. `sh.addShardTag()` still exists in mongosh as an old alias of **`sh.addShardToZone()`**, but tagging a shard alone does **not** set a range. You also need **`sh.updateZoneKeyRange()`** (old name `sh.addTagRange()`). (my addition)

```javascript
// no-run
// connected to mongos
// Step 1: enable sharding and shard on an ordered key (ascending = ranged)
sh.enableSharding("college");
sh.shardCollection("college.admissions", { admissionNo: 1 });

// Step 2: define range boundaries with zones
sh.addShardToZone("shardA", "older");        // old form: sh.addShardTag("shardA", "older")
sh.addShardToZone("shardB", "newer");
sh.updateZoneKeyRange("college.admissions", { admissionNo: MinKey }, { admissionNo: 5000 },   "older");
sh.updateZoneKeyRange("college.admissions", { admissionNo: 5000 },   { admissionNo: MaxKey }, "newer");
// (lower bound included, upper bound excluded)

// Step 3: insert; documents are placed by admissionNo
use college
db.admissions.insertOne({ admissionNo: 1200, name: "Meera", age: 19 });   // -> shardA
db.admissions.insertOne({ admissionNo: 7300, name: "Karan", age: 18 });   // -> shardB

// Step 4: range query is targeted to the shard(s) holding that range
db.admissions.find({ admissionNo: { $gte: 1000, $lt: 2000 } });
// result: [ { _id: ObjectId('...'), admissionNo: 1200, name: 'Meera', age: 19 } ]
```

A ranged key uses a normal ascending index, so on a normal server you can see that range queries use it (my addition):
```javascript
db.admissions.drop();
db.admissions.createIndex({ admissionNo: 1 });
db.admissions.insertMany([
  { _id: 1, admissionNo: 1200, name: "Meera" },
  { _id: 2, admissionNo: 1850, name: "Ravi" },
  { _id: 3, admissionNo: 7300, name: "Karan" }
]);
printjson(db.admissions.find({ admissionNo: { $gte: 1000, $lt: 2000 } }, { _id: 0, name: 1 }).sort({ admissionNo: 1 }).toArray());
// result: [ { name: 'Meera' }, { name: 'Ravi' } ]
print(db.admissions.find({ admissionNo: { $gte: 1000, $lt: 2000 } }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN
```

### One line to remember
**Ranged** sharding keeps neighbouring key values together — perfect for range queries, dangerous for ever-increasing keys.

## ===== Replica Set Read and Write Semantics =====
A replica set gives **high availability**, **redundancy** and **automatic failover**. This topic is about **where** reads and writes go and **how sure** you can be about them.

- **Primary** — all writes; sends them to secondaries.
- **Secondaries** — copies; can serve reads.
- **Arbiter** (optional) — votes, stores no data.
- **High availability** — automatic failover keeps downtime short.
- **Fault tolerance** — copies protect against hardware and network problems.

### Write semantics
All writes go to the **primary**. It records them in its **oplog**; secondaries **pull** and apply them **asynchronously**.

- **Primary-only writes** — insert, update and delete are accepted only by the primary.
- **Asynchronous replication** — secondaries copy from the primary's oplog a little later.
- **Write acknowledgment** — by default (`w: 1` in older versions) the primary confirms after applying the write; a **write concern** can ask for more. (Since MongoDB 5.0 the default is actually `w: "majority"` — my addition.)
- **High availability** — if the primary fails, a secondary is elected and takes over writes.

```javascript
// replset
db.students.drop();
printjson(db.students.insertOne({ _id: 1, name: "Asha", age: 21 }));
// result: { acknowledged: true, insertedId: 1 }
```
`acknowledged: true` means the write was accepted.

### Read semantics
- **Default**: reads go to the **primary** → you always see the latest data.
- **Read preference** can send reads to **secondaries** to raise read throughput.
- **Trade-off**: a secondary may be a little **behind** (stale data).
- **Fault tolerance**: secondaries can still answer reads when the primary is down (with `primaryPreferred`/`secondary...` modes).

In mongosh the cursor method is **`readPref()`** (the page writes `readPreference()`, which is not the mongosh method name — my correction).

```javascript
// replset
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", age: 21 },
  { _id: 2, name: "Ravi", age: 23 }
]);

// prefer a secondary; my test set has only a primary, so it falls back to the primary
printjson(db.students.find({ age: { $gt: 22 } }).readPref("secondaryPreferred").toArray());
// result: [ { _id: 2, name: 'Ravi', age: 23 } ]

// read preference for the whole connection
db.getMongo().setReadPref("primaryPreferred");
print(db.getMongo().getReadPrefMode());
// result: primaryPreferred
db.getMongo().setReadPref("primary");
```
With a real 3-member set, `readPref("secondary")` would run the query on a secondary, and the result might lag slightly behind the primary.

#### Read preference modes
| Mode | Reads from | Note |
|---|---|---|
| **primary** (default) | primary only | strongest consistency; fails if no primary |
| **primaryPreferred** | primary, else a secondary | keeps reading during failover |
| **secondary** | secondaries only | may be stale; takes load off the primary |
| **secondaryPreferred** | secondaries, else the primary | good for reports and analytics |
| **nearest** | the member with the **lowest network latency** (primary or secondary) | good for multi-region apps |

### Read concern and write concern
**Read concern** = how **committed/durable** the data you read must be.

| Level | You read... |
|---|---|
| `local` | the newest data on that node, even if it might later be **rolled back** (default for most reads) |
| `available` | like local; on sharded clusters may even return orphaned data (my addition) |
| `majority` | only data that **a majority** of members have — it cannot be rolled back |
| `linearizable` | majority data **and** reflects every write acknowledged before the read started; primary only, slowest |
| `snapshot` | a consistent point-in-time view (used in transactions) (my addition) |

**Write concern** = how many members must **confirm** a write before it counts as done.

| Setting | Meaning |
|---|---|
| `w: 0` | no acknowledgment at all (fire and forget) (my addition) |
| `w: 1` | **acknowledged** by the primary |
| `w: "majority"` | confirmed by a **majority** of voting members — survives a failover |
| `j: true` | also written to the on-disk **journal** (my addition) |
| `wtimeout` | how long (ms) to **wait** for the confirmations before returning an error (the write is **not** undone) |

```javascript
// replset
db.payments.drop();

// write that must reach a majority, waiting at most 5 seconds
printjson(db.payments.insertOne(
  { _id: 1, student: "Neha", amount: 15000 },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
));
// result: { acknowledged: true, insertedId: 1 }

// read only majority-committed data
printjson(db.payments.find({ student: "Neha" }).readConcern("majority").toArray());
// result: [ { _id: 1, student: 'Neha', amount: 15000 } ]

// linearizable read (must target the primary and a single document)
const r = db.runCommand({
  find: "payments", filter: { _id: 1 },
  readConcern: { level: "linearizable" }, maxTimeMS: 10000
});
printjson(r.cursor.firstBatch);
// result: [ { _id: 1, student: 'Neha', amount: 15000 } ]

// local read (default)
printjson(db.payments.find().readConcern("local").toArray());
// result: [ { _id: 1, student: 'Neha', amount: 15000 } ]
```

Asking for more members than exist shows how `wtimeout` works (my addition). My test set has 1 member, so `w: 2` can never be satisfied:
```javascript
// replset
db.payments.drop();
try {
  db.payments.insertOne({ _id: 2, student: "Karan", amount: 9000 },
                        { writeConcern: { w: 2, wtimeout: 1000 } });
} catch (e) {
  print(e.codeName);
  // result: UnsatisfiableWriteConcern
}
print(db.payments.countDocuments());
// result: 1
```
The insert **was applied** on the primary; only the **confirmation** failed. A write concern error (or a `wtimeout`) does **not** undo the write — your code must check and decide what to do. (my addition)

### Consistency choices at a glance (my addition)
| You want | Use |
|---|---|
| fastest, can tolerate rare rollback | `w: 1`, read concern `local` |
| no lost writes after failover | `w: "majority"` |
| never read data that may be rolled back | read concern `majority` |
| read-your-own-writes across members | **causally consistent session** + majority read/write concern |
| absolutely latest value of one document | read concern `linearizable` on the primary |

### SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `synchronous_commit = on` + sync standbys | `w: "majority"` |
| `synchronous_commit = off` | `w: 1` / `j: false` |
| reading from a hot standby | read preference `secondary` |
| `READ COMMITTED` | read concern `local` / `majority` (closest) |

### One line to remember
**Read preference** = **which member** you read from; **read concern** = **how committed** the data must be; **write concern** = **how many members** must confirm a write.

## ===== Creating and Deploying an Atlas Cluster =====
**MongoDB Atlas** is MongoDB's **fully managed cloud database**. You get replica sets and sharded clusters without running servers yourself.

- **Fully managed** — MongoDB takes care of provisioning, scaling, backups and maintenance.
- **Cloud providers** — runs on **AWS**, **Google Cloud** and **Microsoft Azure**.
- **Developer-friendly** — you focus on your app, not on servers.

### Types of clusters
| Type | What it is |
|---|---|
| **Replica set** | a group of nodes holding copies of the same data → high availability and redundancy (every Atlas cluster is at least a 3-member replica set — my addition) |
| **Sharded cluster** | data split over several shards → bigger data and better performance |

### Setup overview
1. Create the cluster.
2. Allow your IP address (network access).
3. Create a database user.
4. Connect your app or tool with the connection string.

### Step 1: Create an Atlas cluster
1. **Sign up** or log in at the Atlas website.
2. Fill in your profile and **project** details, and accept the terms.
3. Choose a **cluster tier** — the free **M0** tier is enough for learning.
4. Choose a **cloud provider and region** close to you (for example an Indian region such as Mumbai).
5. Optionally rename the cluster (default name `Cluster0`), then click **Create**.

### Step 2: Allow your IP address (IP access list)
1. On the Atlas home page, open the **Database** (clusters) area in the left menu and find your cluster.
2. Open the network access settings and choose **add your current IP address**; Atlas detects it automatically.
3. Confirm with **Add IP Address**.

Tip (my addition): avoid `0.0.0.0/0` (allow everyone) except for short tests — it exposes the cluster to the whole internet.

### Step 3: Create a database user
1. Click **Connect** next to the cluster.
2. Choose to create a **database user**.
3. Enter a **username and password**, or use **Autogenerate Secure Password**.
4. Save the password somewhere safe — Atlas will **not show it again** — then create the user.

### Step 4: Connect with MongoDB Compass
**Compass** is MongoDB's GUI tool. Download and install it.
1. In Atlas, open the cluster → **Connect** → choose **Compass**.
2. **Copy the connection string**, and replace the password placeholder with your user's password.
3. Open Compass, **paste** the string, click **Connect**.
4. Compass now shows your cloud databases and collections.

The same string works in mongosh and in app code (my addition):
```bash
# the SRV string looks up all replica set members through DNS
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/college" --username studentApp
# mongosh asks for the password, so it is not saved in your shell history
```
```javascript
// no-run
// Node.js driver
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);   // keep the URI in an env variable
await client.connect();
```

### Conclusion
Your app is now connected to a cloud database through Atlas. For more, read the official MongoDB documentation.

### Self-hosted vs Atlas (my addition)
| Task | Self-hosted | Atlas |
|---|---|---|
| start `mongod`, `rs.initiate()` | you | automatic |
| backups | you (`mongodump`, snapshots) | built in |
| scaling | add servers, shard by hand | change tier / enable sharding in the UI |
| security (TLS, auth, IP list) | you configure it | on by default; you add IPs and users |
| cost | servers + your time | pay per cluster tier (free M0 to learn) |

### One line to remember
Atlas = **create cluster → allow IP → add user → paste connection string**; replication, backups and failover are handled for you.

### One line to remember
A replica set **copies** the data for availability, sharding **splits** it for scale, change streams **watch** it live, and read/write concerns let you choose **how safe vs how fast** each operation is.

**Practice question 1:** Your app writes orders with the default settings. The primary crashes one second after a write was acknowledged, and a secondary becomes primary. Can the order be lost? How do you prevent that?
<details><summary>Answer</summary>

With `w: 1` it **can** be lost: the old primary may have had the write before any secondary copied it, and the write is **rolled back** when the old primary rejoins. Use **`w: "majority"`** (the default since MongoDB 5.0, unless overridden), so the write is acknowledged only after a majority of members have it — such a write survives any failover.

```javascript
// replset
db.orders.drop();
printjson(db.orders.insertOne({ _id: 1, item: "book" }, { writeConcern: { w: "majority" } }));
// result: { acknowledged: true, insertedId: 1 }
```
</details>

**Practice question 2:** You shard an `events` collection on `{ createdAt: 1 }`. Inserts become slow and one shard is at 100% CPU. Why, and what are two fixes?
<details><summary>Answer</summary>

`createdAt` always **increases**, so with ranged sharding every new document goes into the **last chunk** on **one shard** — a hotspot. Fixes: (1) a **hashed** key `{ createdAt: "hashed" }` or hashed id, which spreads inserts; (2) a **compound** key that starts with a well-spread field, e.g. `{ deviceId: 1, createdAt: 1 }`, which also keeps each device's events in time order.
</details>

**Practice question 3:** Why does `db.orders.watch()` fail on a standalone server, and how would you print the type of the next change in a mongosh script?
<details><summary>Answer</summary>

Change streams read from the **oplog**, and only replica sets and sharded clusters have one. On a replica set:

```javascript
// replset
db.orders.drop();
db.createCollection("orders");
const cs = db.orders.watch();
db.orders.insertOne({ _id: 9, item: "pen" });
let ev = null;
for (let i = 0; i < 50 && ev === null; i++) { ev = cs.tryNext(); if (ev === null) sleep(100); }
print(ev.operationType);
// result: insert
cs.close();
```
</details>

**Practice question 4:** What is the difference between a hidden member, a delayed member and an arbiter?
<details><summary>Answer</summary>

- **Hidden**: has a full, current copy; `priority: 0`, invisible to clients — used for backups/reporting.
- **Delayed**: a hidden, `priority: 0` member that applies changes **late on purpose** (`secondaryDelaySecs`) — a safety net against mistakes.
- **Arbiter**: holds **no data** at all; only **votes** to break ties in elections.
</details>
