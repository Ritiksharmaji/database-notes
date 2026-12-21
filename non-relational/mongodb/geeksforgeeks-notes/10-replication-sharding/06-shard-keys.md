# Shard Keys
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

The **shard key** is the field (or fields) MongoDB uses to **split and place** documents across shards. It decides how well the cluster scales.

- A shard key is **one field** or a **combination** of fields.
- Sharding spreads data over machines → **horizontal scaling**.
- Data is cut into **chunks** (ranges of shard key values); each chunk lives on one shard.
- A good or bad shard key makes a **huge difference** to performance and balance.

## Why shard keys matter
| Reason | Meaning |
|---|---|
| **Scalability** | the key lets data spread across shards |
| **Query efficiency** | a query that includes the key goes only to the shard(s) that have the data |
| **Load balancing** | a good key avoids **hotspots** (one shard doing all the work) |

## Shard key specification
- **Single or compound** — `{ studentId: 1 }` or `{ country: 1, studentId: 1 }`.
- **Cardinality** — **high** cardinality (many distinct values) spreads data evenly; **low** cardinality creates hotspots.
- **Index** — the shard key needs a supporting **index**. When you shard an empty collection, MongoDB creates it for you; for a collection with data you must create it first. (the empty/non-empty detail is my addition)
- **Read/write performance** — a good key lets operations go to **specific shards** instead of **all** shards.

## Changing a document's shard key value
You **can** change the shard key value of a document, but with rules, because the document may have to **move to another shard**. Rules (my addition — the page only says constraints apply):
- Since MongoDB 4.2 you can update the shard key value (unless the field is `_id`).
- The update must be run **in a transaction** or as a **retryable write**, and must target one document (include the full shard key or `_id` in the filter).
- Since MongoDB 5.0 you can even change the shard **key itself** for a collection with `reshardCollection`, and since 4.4 add suffix fields with `refineCollectionShardKey`.

## Shard key indexes
- The index on the shard key is central to performance.
- It makes cluster operations faster.
- It lets `mongos` route and run queries efficiently.

## Choosing a shard key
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

## Shard key cardinality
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

## Shard key frequency
**Frequency** = how **often** each value appears. Even with many values, if one value is very common, the shard holding it becomes a hotspot.

```
 shard key X = "city"; 70% of students are from "Pune"
 ┌──────────────────┐  ┌──────────┐  ┌──────────┐
 │ Shard 1: "Pune"  │  │ Shard 2  │  │ Shard 3  │
 │ ███████████████  │  │ ███      │  │ ███      │
 └──────────────────┘  └──────────┘  └──────────┘
   most inserts land here → hotspot
```

## Implementing a shard key (worked example)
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

## One line to remember
A good shard key has **high cardinality**, **low frequency**, is **not monotonic** (or is hashed), and appears in your **common queries**.

---
← [Sharded Cluster Components](05-sharded-cluster-components.md) | [Section overview](README.md) · [Quick view](notes.md) | [Hashed Sharding](07-hashed-sharding.md) →
