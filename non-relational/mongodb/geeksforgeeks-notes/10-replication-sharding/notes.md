# Replication and Sharding — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 10. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Overview](01-replication-and-sharding-overview.md) | Replication **copies** data for availability; sharding **splits** it for scale. |
| 02 | [Listening for changes](02-listening-for-changes-to-a-collection.md) | Change streams (`watch()`) push events in real time; oplog tailing is the old way. |
| 03 | [Replica set members](03-replica-set-members.md) | Primary, secondaries, arbiter, plus hidden, delayed and non-voting members. |
| 04 | [Replica set deployment](04-replica-set-deployment.md) | Start each `mongod` with `--replSet`, run `rs.initiate()` once; failover is automatic. |
| 05 | [Sharded cluster components](05-sharded-cluster-components.md) | Shards hold data, config servers hold metadata, `mongos` routes queries. |
| 06 | [Shard keys](06-shard-keys.md) | The field(s) that split data into chunks; want high cardinality and low frequency. |
| 07 | [Hashed sharding](07-hashed-sharding.md) | Places documents by hash of the key: even spread, weak range queries. |
| 08 | [Ranged sharding](08-ranged-sharding.md) | Places documents by key ranges: good range queries, risk of hotspots. |
| 09 | [Read and write semantics](09-replica-set-read-and-write-semantics.md) | Writes go to the primary; read preference, read concern and write concern tune safety. |
| 10 | [Atlas cluster](10-creating-and-deploying-an-atlas-cluster.md) | Managed cloud MongoDB: create cluster → allow IP → add user → connect. |

## The two pictures

```
 REPLICA SET (copies)                        SHARDED CLUSTER (splits)
 app ──writes──▶ PRIMARY ──oplog──┐          app ──▶ mongos ──asks──▶ config servers
                    │             ▼                   │
              SECONDARY      SECONDARY                ├──▶ shard A (itself a replica set)
   if primary fails → election → new primary          ├──▶ shard B
                                                      └──▶ shard C   (chunks by shard key)
```

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
rs.initiate({ _id: "rs0", members: [ { _id: 0, host: "db1:27017" }, { _id: 1, host: "db2:27017" } ] })
rs.status();  rs.conf();  rs.add("db3:27017");  rs.addArb("arb1:27017")
// hidden / delayed member: priority: 0, hidden: true, secondaryDelaySecs: 3600

sh.addShard("shardA/localhost:27401")
sh.enableSharding("college")
sh.shardCollection("college.students", { rollNo: 1 })       // ranged
sh.shardCollection("shop.orders", { orderId: "hashed" })    // hashed
sh.status()

const stream = db.orders.watch([ { $match: { operationType: "insert" } } ],
                               { fullDocument: "updateLookup" })

db.c.insertOne(doc, { writeConcern: { w: "majority" } })
db.c.find(q).readPref("secondaryPreferred")
db.c.find(q).readConcern("majority")
```

## Comparison tables

| Member | Has data | Votes | Can be primary | Serves reads |
|---|---|---|---|---|
| primary | yes | yes | is primary | yes |
| secondary | yes | yes | yes | yes (with read pref) |
| arbiter | **no** | yes | no | no |
| hidden | yes | yes | no (`priority: 0`) | no |
| delayed | yes (old copy) | yes | no | no |
| non-voting | yes | **no** | no | yes |

| Point | Hashed | Ranged |
|---|---|---|
| placement | hash of the key | ranges of key values |
| balance | even | can be uneven |
| strong at | equality lookups, heavy inserts | range and ordered reads |
| range queries | go to all shards | targeted |

| Read preference | Reads from |
|---|---|
| `primary` (default) | primary only |
| `primaryPreferred` | primary, else a secondary |
| `secondary` | secondaries only (may be stale) |
| `secondaryPreferred` | secondaries, else primary |
| `nearest` | lowest-latency member |

| You want | Use |
|---|---|
| fastest, can tolerate rare rollback | `w: 1`, read concern `local` |
| no lost writes after failover | `w: "majority"` |
| never read data that may be rolled back | read concern `majority` |
| latest value of one document | read concern `linearizable` on the primary |

## Traps to remember

- **Replication is asynchronous:** secondaries may lag, so secondary reads can be stale.
- **Change streams need a replica set** or sharded cluster; `watch()` fails on a standalone server.
- **Low-cardinality shard key** (only a few values) cannot be split: empty shards and jumbo chunks.
- **Monotonic keys** (time, ObjectId) with ranged sharding send every insert to the last chunk — hash them.
- **Arbiter stores no data**; a hidden member still votes unless `votes: 0`.
- **`slaveDelay` is gone;** since 5.0 it is `secondaryDelaySecs`.
- **Sharding does not give failover by itself** — each shard must be a replica set.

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
