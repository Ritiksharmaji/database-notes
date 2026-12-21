# Part 3: Cheat Sheet
> Part of **MongoDB Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks MongoDB tutorial, section 12). Notes are in my own words.


## mongosh basics
```javascript
// no-run
mongosh "mongodb://127.0.0.1:27017"          // connect (run from a terminal)
show dbs                                       // list databases
use shop                                       // switch / create database
show collections                               // list collections in current db
db                                             // name of current db
db.orders.help()                               // methods on a collection
cls                                            // clear screen
exit                                           // leave mongosh
load("script.js")                              // run a file inside mongosh
```

## CRUD at a glance
```javascript
// no-run
// CREATE
db.c.insertOne({ name: "Asha" })
db.c.insertMany([{ ... }, { ... }], { ordered: false })
// READ
db.c.find(filter, projection).sort({ f: 1 }).skip(10).limit(5)
db.c.findOne(filter)
db.c.countDocuments(filter)        // exact
db.c.estimatedDocumentCount()      // fast, from metadata
db.c.distinct("city", filter)
// UPDATE
db.c.updateOne(filter, { $set: { ... } }, { upsert: true })
db.c.updateMany(filter, { $inc: { n: 1 } })
db.c.replaceOne(filter, newDoc)
db.c.findOneAndUpdate(filter, update, { returnDocument: "after" })
// DELETE
db.c.deleteOne(filter)
db.c.deleteMany(filter)
db.c.findOneAndDelete(filter)
// BULK
db.c.bulkWrite([ { insertOne: { document: {...} } }, { updateOne: { filter: {...}, update: {...} } } ])
// Removed/legacy in current mongosh -> use the methods above:
// insert(), update(), remove(), save(), count()
```

## Query operators
| Group | Operators | Example |
|---|---|---|
| Comparison | `$eq $ne $gt $gte $lt $lte $in $nin` | `{ marks: { $gte: 60, $lt: 80 } }` |
| Logical | `$and $or $nor $not` | `{ $or: [ { a: 1 }, { b: 2 } ] }` |
| Element | `$exists $type` | `{ phone: { $exists: false } }` |
| Evaluation | `$regex $expr $mod $jsonSchema $text` | `{ $expr: { $gt: ["$spent", "$budget"] } }` |
| Array | `$all $elemMatch $size` | `{ tags: { $all: ["a", "b"] } }` |
| Geo | `$near $geoWithin $geoIntersects` | needs a `2dsphere` index |

## Update operators
| Group | Operators | Example |
|---|---|---|
| Field | `$set $unset $inc $mul $rename $min $max $currentDate $setOnInsert` | `{ $inc: { stock: -1 } }` |
| Array | `$push $addToSet $pop $pull $pullAll` | `{ $push: { log: { $each: [...], $slice: -10 } } }` |
| Array position | `$` / `$[]` / `$[id]` + `arrayFilters` | `{ $set: { "items.$.qty": 3 } }` |

## Aggregation stages
| Stage | Does | SQL idea |
|---|---|---|
| `$match` | filter | `WHERE` / `HAVING` |
| `$project` / `$set` / `$addFields` / `$unset` | shape fields | `SELECT` list |
| `$group` | group + accumulators (`$sum $avg $min $max $push $addToSet $first $last $topN`) | `GROUP BY` |
| `$sort`, `$limit`, `$skip` | order and page | `ORDER BY`, `LIMIT`, `OFFSET` |
| `$count` | count documents | `COUNT(*)` |
| `$unwind` | one doc per array element | — |
| `$lookup` | join another collection | `LEFT JOIN` |
| `$facet` | several pipelines at once | several queries |
| `$bucket`, `$bucketAuto`, `$sortByCount` | histograms and counts | `CASE` + `GROUP BY` |
| `$unionWith` | append another collection | `UNION ALL` |
| `$out`, `$merge` | write result to a collection | `CREATE TABLE AS` / `MERGE` |
| `$setWindowFields` | running totals, ranks | window functions `OVER()` |

## Indexes
```javascript
// no-run
db.c.createIndex({ email: 1 }, { unique: true })                 // unique
db.c.createIndex({ city: 1, marks: -1 })                         // compound (ESR)
db.c.createIndex({ tags: 1 })                                    // multikey (array field)
db.c.createIndex({ title: "text", body: "text" })                // text search
db.c.createIndex({ location: "2dsphere" })                       // geo
db.c.createIndex({ userId: "hashed" })                           // hashed
db.c.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }) // TTL
db.c.createIndex({ email: 1 }, { partialFilterExpression: { active: true } }) // partial
db.c.getIndexes()
db.c.dropIndex("email_1")
db.c.find({ ... }).explain("executionStats")
db.c.find({ ... }).hint({ city: 1, marks: -1 })                  // force an index
```

## Admin commands (runnable check)
This block uses only safe, read-only admin helpers plus its own collection.

```javascript
db.notes.drop();
db.notes.insertMany([{ _id: 1, t: "a" }, { _id: 2, t: "b" }]);
db.notes.createIndex({ t: 1 });
printjson(db.notes.getIndexes().map(i => i.name));
// result: [ '_id_', 't_1' ]
print(db.notes.estimatedDocumentCount());
// result: 2
const cs = db.notes.aggregate([{ $collStats: { storageStats: {} } }]).toArray()[0];
print(cs.storageStats.count);                // collection statistics
// result: 2
print(typeof db.stats().dataSize);           // database statistics
// result: number
print(db.version().split(".")[0]);           // server major version
// result: 9
print(db.serverStatus().ok);                 // server health
// result: 1
db.notes.dropIndex("t_1");
printjson(db.notes.getIndexes().map(i => i.name));
// result: [ '_id_' ]
```

Other admin commands (need extra rights or a replica set / cluster):
```javascript
// no-run
db.currentOp({ secs_running: { $gt: 5 } })   // long-running operations
db.killOp(opId)                              // stop one
db.setProfilingLevel(1, { slowms: 100 })     // log slow queries to system.profile
db.system.profile.find().sort({ ts: -1 }).limit(5)
rs.status()   rs.conf()   rs.stepDown()       // replica set
sh.status()   sh.shardCollection("shop.orders", { customerId: "hashed" })  // sharding
db.createUser({ user: "app", pwd: passwordPrompt(), roles: [{ role: "readWrite", db: "shop" }] })
db.getUsers()   db.dropUser("app")
db.runCommand({ collMod: "orders", validator: { ... } })
db.c.renameCollection("c_old")
db.dropDatabase()
```

Shell tools:
```bash
mongodump   --uri="mongodb://127.0.0.1:27017" --db=shop --out=./backup
mongorestore --uri="mongodb://127.0.0.1:27017" ./backup
mongoexport --uri="mongodb://127.0.0.1:27017/shop" --collection=orders --type=json --out=orders.json
mongoimport --uri="mongodb://127.0.0.1:27017/shop" --collection=orders --file=orders.json
```

## SQL ↔ MongoDB
| SQL | MongoDB |
|---|---|
| database / table / row / column | database / collection / document / field |
| `CREATE TABLE t (...)` | `db.createCollection("t")` (or just insert) |
| `INSERT INTO t VALUES (...)` | `db.t.insertOne({...})` |
| `SELECT * FROM t` | `db.t.find()` |
| `SELECT a, b FROM t WHERE x = 1` | `db.t.find({ x: 1 }, { a: 1, b: 1 })` |
| `WHERE x > 5 AND y = 'A'` | `{ x: { $gt: 5 }, y: "A" }` |
| `WHERE x = 1 OR y = 2` | `{ $or: [ { x: 1 }, { y: 2 } ] }` |
| `WHERE x IN (1, 2)` | `{ x: { $in: [1, 2] } }` |
| `WHERE name LIKE 'A%'` | `{ name: /^A/ }` |
| `WHERE x IS NULL` | `{ x: null }` |
| `ORDER BY x DESC LIMIT 10 OFFSET 20` | `.sort({ x: -1 }).skip(20).limit(10)` |
| `SELECT COUNT(*) FROM t WHERE ...` | `db.t.countDocuments({...})` |
| `SELECT DISTINCT city FROM t` | `db.t.distinct("city")` |
| `GROUP BY city` + `SUM(amount)` | `$group: { _id: "$city", total: { $sum: "$amount" } }` |
| `HAVING SUM(amount) > 100` | `$match` after `$group` |
| `LEFT JOIN b ON a.id = b.a_id` | `$lookup` |
| `UPDATE t SET x = 1 WHERE ...` | `db.t.updateMany({...}, { $set: { x: 1 } })` |
| `DELETE FROM t WHERE ...` | `db.t.deleteMany({...})` |
| `ALTER TABLE ADD COLUMN` | not needed; or `updateMany({}, { $set: { newField: default } })` |
| `CREATE INDEX i ON t(a, b)` | `db.t.createIndex({ a: 1, b: 1 })` |
| `PRIMARY KEY` | `_id` |
| `UNIQUE` | `createIndex(..., { unique: true })` |
| `CHECK` / `NOT NULL` | `$jsonSchema` validator |
| `BEGIN ... COMMIT` | `session.withTransaction(...)` |
| `EXPLAIN` | `.explain("executionStats")` |

---
← [Part 2: Interview Questions](02-part-2-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md)
