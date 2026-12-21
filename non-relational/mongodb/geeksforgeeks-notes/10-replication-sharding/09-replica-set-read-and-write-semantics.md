# Replica Set Read and Write Semantics
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

A replica set gives **high availability**, **redundancy** and **automatic failover**. This topic is about **where** reads and writes go and **how sure** you can be about them.

- **Primary** — all writes; sends them to secondaries.
- **Secondaries** — copies; can serve reads.
- **Arbiter** (optional) — votes, stores no data.
- **High availability** — automatic failover keeps downtime short.
- **Fault tolerance** — copies protect against hardware and network problems.

## Write semantics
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

## Read semantics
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

### Read preference modes
| Mode | Reads from | Note |
|---|---|---|
| **primary** (default) | primary only | strongest consistency; fails if no primary |
| **primaryPreferred** | primary, else a secondary | keeps reading during failover |
| **secondary** | secondaries only | may be stale; takes load off the primary |
| **secondaryPreferred** | secondaries, else the primary | good for reports and analytics |
| **nearest** | the member with the **lowest network latency** (primary or secondary) | good for multi-region apps |

## Read concern and write concern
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

## Consistency choices at a glance (my addition)
| You want | Use |
|---|---|
| fastest, can tolerate rare rollback | `w: 1`, read concern `local` |
| no lost writes after failover | `w: "majority"` |
| never read data that may be rolled back | read concern `majority` |
| read-your-own-writes across members | **causally consistent session** + majority read/write concern |
| absolutely latest value of one document | read concern `linearizable` on the primary |

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `synchronous_commit = on` + sync standbys | `w: "majority"` |
| `synchronous_commit = off` | `w: 1` / `j: false` |
| reading from a hot standby | read preference `secondary` |
| `READ COMMITTED` | read concern `local` / `majority` (closest) |

## One line to remember
**Read preference** = **which member** you read from; **read concern** = **how committed** the data must be; **write concern** = **how many members** must confirm a write.

---
← [Ranged Sharding](08-ranged-sharding.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating and Deploying an Atlas Cluster](10-creating-and-deploying-an-atlas-cluster.md) →
