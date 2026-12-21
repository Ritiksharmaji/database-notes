# Part D: One-Page NoSQL Cheat Sheet
> Part of **NoSQL Interview Questions and Practice** (GeeksforGeeks NoSQL tutorial, section 8). Notes are in my own words.


```
+============================== NoSQL ON ONE PAGE ===============================+
| WHY NoSQL      scale OUT | flexible schema | high availability | huge, fast data |
|--------------------------------------------------------------------------------|
| 4 MODELS       Document  -> MongoDB, CouchDB   (JSON docs, query any field)      |
|                Key-Value -> Redis, DynamoDB    (get/put by key, fastest)         |
|                Column    -> Cassandra, HBase   (partition key + sorted rows)     |
|                Graph     -> Neo4j              (nodes + relationships)           |
|--------------------------------------------------------------------------------|
| CAP            on a Partition choose C (refuse) or A (answer, maybe stale)       |
|                CP: MongoDB, HBase      AP: Cassandra, DynamoDB(default), Riak    |
| PACELC         else (no partition): Latency vs Consistency                       |
| ACID vs BASE   strict & immediate  vs  Basically Available, Soft state, Eventual |
| QUORUM         R + W > N  => reads see latest write   (N=3, W=2, R=2)          |
|--------------------------------------------------------------------------------|
| SCALE          Replication = same data, many nodes  -> availability, reads      |
|                Sharding    = split data, many nodes -> storage, writes           |
| SHARD KEY      high cardinality, even writes, used by queries; no plain counter |
|--------------------------------------------------------------------------------|
| MODELING       design for ACCESS PATTERNS | denormalize | embed if read together |
|                & bounded | reference if shared / unbounded | doc max 16 MB      |
| PATTERNS       bucket, subset, computed, extended reference, outlier, versioning|
+================================================================================+
```

## MongoDB commands in one table
| Task | Command |
|---|---|
| Insert | `insertOne({..})`, `insertMany([..])` |
| Read | `find(filter, projection).sort().skip().limit()`, `findOne()` |
| Count | `countDocuments(filter)`, `estimatedDocumentCount()` |
| Update | `updateOne/updateMany(filter, {$set, $inc, $push, $pull, $unset})`, `{upsert:true}` |
| Replace | `replaceOne(filter, doc)` |
| Delete | `deleteOne/deleteMany(filter)` |
| Batch | `bulkWrite([...], {ordered:false})` |
| Operators | `$eq $ne $gt $gte $lt $lte $in $nin $and $or $not $exists $type $regex $elemMatch $size $all` |
| Aggregate | `$match $project $group $sort $limit $skip $unwind $lookup $addFields $facet $bucket $merge $out` |
| Index | `createIndex({a:1,b:-1})`, `{unique:true}`, `{expireAfterSeconds:N}`, text, 2dsphere, hashed |
| Explain | `.explain("executionStats")`: look for `IXSCAN` vs `COLLSCAN`, docs examined |
| Validation | `createCollection(name, {validator:{$jsonSchema:{..}}})` |
| Transaction | `s=db.getMongo().startSession(); s.startTransaction(); ... s.commitTransaction()` |
| Replica set | `rs.status()`, `rs.conf()`, `rs.stepDown()`; `w:"majority"` default write concern |
| Backup | `mongodump` / `mongorestore`, `mongoexport` / `mongoimport` |

## Pick-a-database guide
| Need | Pick |
|---|---|
| flexible app objects, rich queries | MongoDB |
| cache, sessions, counters, leaderboard, queue | Redis |
| massive writes, time series, multi-region always-on | Cassandra |
| relationships, paths, recommendations, fraud | Neo4j |
| serverless key-value on AWS | DynamoDB |
| strict money transactions, ad-hoc joins, reports | PostgreSQL / SQL |

## Numbers worth remembering
| Fact | Value |
|---|---|
| MongoDB max document size | 16 MB |
| MongoDB replica set | up to 50 members, max 7 voting |
| Multi-document transactions | MongoDB 4.0 (replica set), 4.2 (sharded) |
| Duplicate key error code | 11000 |
| Validation error code | 121 |
| Redis Cluster hash slots | 16384 |

## Backup in one look
```bash
# dump one database to a folder, then restore it into another database
mongodump    --uri="mongodb://127.0.0.1:27017" --db=school --out=./backup
mongorestore --uri="mongodb://127.0.0.1:27017" --nsFrom='school.*' --nsTo='school_copy.*' ./backup
# export / import one collection as JSON
mongoexport --db=school --collection=students --out=students.json
mongoimport --db=school_copy --collection=students --file=students.json
```

---
← [Part C: 15 MongoDB Hands-on Tasks](03-part-c-15-mongodb-hands-on-tasks.md) | [Section overview](README.md) · [Quick view](notes.md)
