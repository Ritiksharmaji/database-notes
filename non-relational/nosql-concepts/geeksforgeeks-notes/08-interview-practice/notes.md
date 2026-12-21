# NoSQL Interview Questions and Practice — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 8. Notes are in my own words.

A one-page guide to this revision section. The questions, scenarios and runnable tasks are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Part A: 40 interview questions](01-part-a-40-interview-questions.md) | Short answers in 9 groups: basics, models, CAP/BASE, scaling, replication, schema design, transactions, SQL vs NoSQL, engine comparison. |
| 02 | [Part B: 15 scenario questions](02-part-b-15-scenario-questions.md) | "Which database would you pick and why?" for real situations (leaderboard, ledger, IoT, fraud, offline sync). |
| 03 | [Part C: 15 MongoDB hands-on tasks](03-part-c-15-mongodb-hands-on-tasks.md) | Try-then-check tasks from CRUD and upserts to `$lookup`, indexes, validators, `bulkWrite` and a transaction. |
| 04 | [Part D: one-page NoSQL cheat sheet](04-part-d-one-page-nosql-cheat-sheet.md) | The whole subject on one page: models, CAP, quorum, scaling, modeling, MongoDB commands, key numbers. |

**How to use it:** read a question, answer **out loud**, then compare. In Parts B and C try first, then open the answer.

## Topic map

| Theme | Part A | Part B scenarios | Part C tasks |
|---|---|---|---|
| NoSQL basics and the four models | Q1–Q10 | S1, S7 | — |
| CAP, BASE, consistency, quorum | Q11–Q15 | S11 | — |
| Scaling, sharding, replication | Q16–Q24 | S3, S11 | — |
| Schema design (embed vs reference) | Q25–Q29 | S14 | T6 |
| Transactions, concurrency | Q30–Q33 | S4 | T15 |
| SQL vs NoSQL, caching with Redis | Q34–Q36 | S2, S6, S10, S13 | — |
| Engine comparison (MongoDB, Cassandra, Redis, Neo4j) | Q37–Q40 | S5, S8, S9, S12, S15 | — |
| CRUD, operators, upsert, pagination | — | — | T1–T5, T7 |
| Aggregation, top-N, `$lookup`, `$unwind` | Q40 | — | T8–T10 |
| Indexes, unique, validation, bulk writes | — | — | T11–T14 |

## Pick-a-database in one table

| Need | Pick |
|---|---|
| flexible objects, rich queries | **MongoDB** |
| cache, sessions, counters, leaderboards | **Redis** |
| massive writes, time series, multi-region always-on | **Cassandra** |
| relationships, paths, recommendations, fraud rings | **Neo4j** |
| serverless key-value on AWS | **DynamoDB** |
| strict money transactions, ad-hoc joins and reports | **PostgreSQL / SQL** |
| offline-first two-way sync | **CouchDB + PouchDB** |

## SQL to MongoDB at a glance

```javascript
// no-run  (templates)
db.c.find({ city: "Pune" }, { _id: 0, name: 1 }).sort({ name: 1 })   // SELECT ... WHERE ... ORDER BY
db.c.find().sort({ marks: -1 }).skip(3).limit(3)                       // LIMIT / OFFSET, page 2
db.c.updateOne({ _id: 1 }, { $set: { a: 1 }, $inc: { n: 5 } }, { upsert: true })
db.c.deleteMany({ status: "cancelled" })
db.c.aggregate([{ $group: { _id: "$x", t: { $sum: "$y" } } }, { $sort: { t: -1 } }])  // GROUP BY
db.orders.aggregate([{ $lookup: { from: "customers", localField: "customerId",
                                   foreignField: "_id", as: "cust" } }])            // JOIN
db.c.createIndex({ dept: 1, salary: -1 }); db.c.createIndex({ email: 1 }, { unique: true })
db.c.find({ dept: "IT" }).explain("executionStats")   // want IXSCAN, not COLLSCAN
```

## The 10 points to revise first

1. **Four models:** document (MongoDB), key-value (Redis, DynamoDB), wide-column (Cassandra, HBase), graph (Neo4j).
2. **CAP:** during a partition choose C (refuse) or A (answer, maybe stale). MongoDB and HBase are CP; Cassandra and DynamoDB are AP.
3. **BASE** = Basically Available, Soft state, Eventually consistent; **ACID** = strict and immediate.
4. **Quorum:** if **R + W > N**, every read overlaps the latest write (N=3, W=2, R=2).
5. **Replication vs sharding:** same data on many nodes (availability, reads) vs split data (storage, writes).
6. **Shard key:** high cardinality, even writes, used by queries; never a plain increasing value like a timestamp.
7. **Replica sets** need a **majority** to elect a primary, so use an odd number of voting members.
8. **Design for access patterns:** embed when read together and bounded; reference when shared or unbounded; one document max **16 MB**.
9. **Transactions:** single-document writes are always atomic; multi-document ACID since 4.0 (replica set) and 4.2 (sharded).
10. **Performance:** check `explain("executionStats")` for `IXSCAN` vs `COLLSCAN`; cache hot reads with **Redis cache-aside** and a TTL.

### One line to remember
**Know the four models, CAP/BASE and quorums, replication vs sharding, and "design for your queries", then practise CRUD, aggregation, indexes and transactions until you can write them without looking.**

### Practice questions
1. Your MongoDB query on `orders` by `customerId` is slow, and `explain()` shows `COLLSCAN`. What do you do?
<details><summary>Answer</summary>

Create an index on `customerId` (or a compound index such as `{customerId: 1, createdAt: -1}` if you also sort by date). Run `explain("executionStats")` again and check that the stage is `IXSCAN` and that `totalDocsExamined` is close to the number of results.
</details>

2. Why is a timestamp alone a bad shard key?
<details><summary>Answer</summary>

It always increases, so every new insert goes to the chunk with the highest values, which lives on one shard. That shard becomes a write **hot spot**. Use a hashed key, or a compound key such as `{deviceId: 1, ts: 1}`.
</details>

3. In a 3-node replica set, two nodes go down. Can the app still write? Why?
<details><summary>Answer</summary>

No. The one remaining node is not a **majority** (1 of 3), so it steps down to secondary and no primary can be elected. Reads with `readPreference: "secondaryPreferred"` can still work, but writes wait until a majority is back.
</details>
