# Ranged Sharding
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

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

## Core concepts
| Concept | Meaning |
|---|---|
| **Shard key** | should be an **ordered** field (date, number, string) so ranges make sense |
| **Range boundaries** | the intervals of key values that decide where a document goes |
| **Query routing** | `mongos` compares the query's conditions with the boundaries and asks only the matching shards |

## Advantages
- **Fine-grained control** — you can decide data placement with ranges (via **zones**).
- **Efficient range queries** — a date-window filter hits only the shards with those dates.
- **Data locality** — related, sequential data sits on one shard → faster scans.
- **Ordered access** — sorting on the shard key is efficient.
- **Less scatter-gather** when queries line up with the ranges.
- **Good fit** for time-series data and workloads driven by dates, ids or number ranges.

Warning (my addition): a **monotonically increasing** ranged key (timestamp, auto id, ObjectId) sends **every new insert to the last chunk** → one hot shard. Use a compound key (e.g. `{ campus: 1, admissionDate: 1 }`) or a hashed key in that case.

## Implementing ranged sharding (example)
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

## One line to remember
**Ranged** sharding keeps neighbouring key values together — perfect for range queries, dangerous for ever-increasing keys.

---
← [Hashed Sharding](07-hashed-sharding.md) | [Section overview](README.md) · [Quick view](notes.md) | [Replica Set Read and Write Semantics](09-replica-set-read-and-write-semantics.md) →
