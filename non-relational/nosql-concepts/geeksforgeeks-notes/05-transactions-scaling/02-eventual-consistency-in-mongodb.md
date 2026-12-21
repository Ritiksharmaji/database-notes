# Eventual Consistency in MongoDB
> Part of **NoSQL Transactions and Scaling** (GeeksforGeeks NoSQL tutorial, section 5). Notes are in my own words.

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

## Benefits of eventual consistency
- **Higher availability**: the system keeps working while some replicas or links are down.
- **Low latency**: a write can finish locally without waiting for every copy.
- **Scalability**: replicas can work fairly independently.
- **Better performance**: less coordination between nodes means more throughput.
- **Lower cost**: less synchronization means a simpler, cheaper system.
- **Balanced trade-off** between consistency, availability and partition tolerance.

## Challenges
- **Stale reads**: a replica that has not caught up returns old data.
- **Conflict resolution**: two nodes may accept different updates to the same item; they must be reconciled. (In MongoDB only the primary accepts writes, so this mostly shows up as **rollback** of un-replicated writes after a failover. (my addition))
- **More complex application code** to cope with temporary inconsistency.
- **Delayed sync**: how long it takes depends on the network.

## Use cases
- **Social media**: likes, comments and posts can spread a little later.
- **E-commerce**: product catalogs and recommendations can be a few seconds behind.
- **CDNs** (content delivery networks): content reaches edge servers gradually.
- **Distributed databases**: MongoDB and Cassandra use it for scale and fault tolerance.

## Advantages (summary)
- Stays **available** during failures.
- **Lower write latency** and faster responses.
- Supports **horizontal scaling**.
- Better **overall performance**.

## One line to remember
MongoDB writes go to the primary and reach secondaries a little later; reading from the primary (default) is strong, reading from secondaries is eventually consistent, and write/read concerns let you choose per operation.

---
← [Transactions in NoSQL](01-transactions-in-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [ACID Model vs BASE Model](03-acid-model-vs-base-model.md) →
