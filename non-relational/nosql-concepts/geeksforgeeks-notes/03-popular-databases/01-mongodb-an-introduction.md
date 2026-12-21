# MongoDB: An Introduction
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**MongoDB** is a **NoSQL document database**. It stores data as **documents** in **BSON**, a binary form of JSON, which is fast to store and read.

- **License**: MongoDB is released under the **SSPL** (Server Side Public License). The **Open Source Initiative does not accept SSPL** as an open-source license, because of its limits on offering MongoDB as a commercial service. (my addition: the code is still public; the limit mainly hits cloud providers that would sell "MongoDB as a service".)

## A sample document
One document can mix many data types and nested structures (my data):

```javascript
db.articles.drop()
db.articles.insertOne({
  _id: "A-17",                          // unique id of the document
  title: "Indexes in Plain English",    // string
  author: "Neha Rao",                   // string
  url: "https://example.com/indexes",   // string
  tags: ["database", "index", "guide"], // array of strings
  published: true,                      // boolean
  views: 1240                           // number
})

const doc = db.articles.findOne({ _id: "A-17" })
printjson(doc)
// result:
// {
//   _id: 'A-17', title: 'Indexes in Plain English', author: 'Neha Rao',
//   url: 'https://example.com/indexes', tags: [ 'database', 'index', 'guide' ],
//   published: true, views: 1240
// }

// the BSON type of each field (my addition)
printjson(db.articles.aggregate([
  { $project: { _id: 0, title: { $type: "$title" }, tags: { $type: "$tags" },
                published: { $type: "$published" }, views: { $type: "$views" } } }
]).toArray())
// result: [ { title: 'string', tags: 'array', published: 'bool', views: 'int' } ]
```

## How MongoDB works: a sharded cluster
For big data MongoDB runs as a **sharded cluster**. The parts work together like this:

| Part | Job |
|---|---|
| **Client application** | sends read and write requests (through a driver) |
| **Query router (`mongos`)** | receives each request and decides **which shard** must handle it |
| **Config servers** | store the cluster **metadata**: which data range lives on which shard |
| **Shards** | each shard holds **part of the data**; together they split the data horizontally; each shard is a **replica set** |
| **Primary node** | in each replica set, the **only node that takes writes** |
| **Secondary nodes** | **copy** the primary's data, give **high availability** (one becomes primary if the primary fails), and **can serve reads** |

```text
                     +---------------------+
                     |  Client application |
                     +----------+----------+
                                | requests
                         +------v------+        +-------------------------+
                         |   mongos    |<------>| Config servers (replica |
                         | query router|  "where| set): chunk -> shard map |
                         +--+-------+--+  is it"+-------------------------+
                            |       |
             +--------------+       +---------------+
             v                                      v
   +----------------------+              +----------------------+
   | Shard 1 (replica set)|              | Shard 2 (replica set)|
   |  [PRIMARY]  <- writes|              |  [PRIMARY]  <- writes|
   |   |  replicate       |              |   |  replicate       |
   |   v         v        |              |   v         v        |
   | [SECONDARY][SECONDARY]              | [SECONDARY][SECONDARY]
   |  students A-M        |              |  students N-Z        |
   +----------------------+              +----------------------+
```

### Looking at a replica set (my addition)
The local test replica set has only one member, so it is its own primary:

```javascript
// replset
const st = rs.status()
print("set name:", st.set)
// result: set name: rs0
printjson(st.members.map(m => m.stateStr))
// result: [ 'PRIMARY' ]
print("is writable primary:", db.hello().isWritablePrimary)
// result: is writable primary: true
```

## CRUD operations
The four basic operations:

| Letter | Meaning | MongoDB methods | SQL (my addition) |
|---|---|---|---|
| **C**reate | add new documents to a collection | `insertOne`, `insertMany` | `INSERT` |
| **R**ead | get documents that match a filter | `find`, `findOne` | `SELECT ... WHERE` |
| **U**pdate | change existing documents | `updateOne`, `updateMany`, `replaceOne` | `UPDATE` |
| **D**elete | remove documents | `deleteOne`, `deleteMany` | `DELETE` |

```javascript
db.students.drop()

// Create
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",  marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi", marks: 67 },
  { _id: 3, name: "Neha",  city: "Pune",  marks: 91 },
  { _id: 4, name: "Karan", city: "Delhi", marks: 48 }
])

// Read: students from Pune with marks above 80
printjson(db.students.find({ city: "Pune", marks: { $gt: 80 } }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Update: give Karan 5 grace marks
db.students.updateOne({ name: "Karan" }, { $inc: { marks: 5 } })
print(db.students.findOne({ name: "Karan" }).marks)
// result: 53

// Delete: remove students below 60
printjson(db.students.deleteMany({ marks: { $lt: 60 } }))
// result: { acknowledged: true, deletedCount: 1 }
print(db.students.countDocuments())
// result: 3
```

## Key features
1. **Document-oriented**: related data stays together in one flexible document, not split across tables.
2. **Indexing**: indexes avoid **full collection scans**, which matters a lot for big collections.
3. **Scalability**: **sharding** spreads data over many servers; add machines to grow.
4. **Replication and high availability**: copies on several servers give **redundancy** and **fault tolerance**.
5. **Aggregation**: summarise data like SQL `GROUP BY`, with `$sum`, `$avg`, `$min`, `$max` and more.

```javascript
db.students.drop()
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",  marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi", marks: 67 },
  { _id: 3, name: "Neha",  city: "Pune",  marks: 91 },
  { _id: 4, name: "Karan", city: "Delhi", marks: 48 }
])

// Indexing: with an index on city, the query uses IXSCAN instead of COLLSCAN
db.students.createIndex({ city: 1 })
const stage = db.students.find({ city: "Pune" }).explain().queryPlanner.winningPlan
print(JSON.stringify(stage).includes("IXSCAN") ? "index used" : "full scan")
// result: index used

// Aggregation: like SELECT city, COUNT(*), AVG(marks), MIN(marks), MAX(marks) ... GROUP BY city
printjson(db.students.aggregate([
  { $group: { _id: "$city", count: { $sum: 1 }, avg: { $avg: "$marks" },
              min: { $min: "$marks" }, max: { $max: "$marks" } } },
  { $sort: { _id: 1 } }
]).toArray())
// result:
// [
//   { _id: 'Delhi', count: 2, avg: 57.5, min: 48, max: 67 },
//   { _id: 'Pune', count: 2, avg: 86.5, min: 82, max: 91 }
// ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `SELECT name FROM students WHERE city='Pune' AND marks > 80` | `find({ city: "Pune", marks: { $gt: 80 } }, { name: 1 })` |
| `CREATE INDEX ON students(city)` | `createIndex({ city: 1 })` |
| `SELECT city, AVG(marks) FROM students GROUP BY city` | `aggregate([{ $group: { _id: "$city", avg: { $avg: "$marks" } } }])` |

## Real-world applications
- **Websites and apps**: online shops keep **product catalogues**, **user profiles** and **order history**.
- **Real-time analytics**: track activity and sales as they happen, for example top-selling products during a festival sale.
- **Content management and personalisation**: manage changing content and give **recommendations** (for example films based on what you watched).
- **Big data and IoT**: large amounts of unstructured data from sensors, logs and social media.

## Language support
MongoDB has **official drivers** for many languages, so it is easy to use from any app: **C**, **C++**, **Rust**, **C#**, **Java**, **Node.js**, **Perl**, **PHP**, **Python**, **Ruby**, **Scala**, **Go** and **Erlang** (the list on the page; my addition: some of these, like Perl and Erlang, are now community-maintained rather than official, and **Kotlin** and **Swift** have official drivers).

```javascript
// no-run (Node.js app code, needs the "mongodb" npm package)
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://127.0.0.1:27017");
await client.connect();
const top = await client.db("school").collection("students")
  .find({ marks: { $gt: 80 } }).toArray();
console.log(top);
await client.close();
```

## No fixed schema
Unlike a relational database, MongoDB **does not force a schema**, so the app can change as requirements change. (my addition: you **can** add rules when you want them, with **schema validation**.)

```javascript
db.students.drop()
db.createCollection("students", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "marks"],
    properties: { marks: { bsonType: "int", minimum: 0, maximum: 100 } }
  } }
})
db.students.insertOne({ name: "Asha", marks: 82 })          // ok
try {
  db.students.insertOne({ name: "Ravi", marks: 140 })       // breaks the rule
} catch (e) {
  print(e.errmsg)
}
// result: Document failed validation
print(db.students.countDocuments())
// result: 1
```

**One line to remember:** MongoDB = BSON documents + indexes + aggregation, scaled out with sharding and kept safe with replica sets.

---
[Section overview](README.md) · [Quick view](notes.md) | [Apache Cassandra](02-apache-cassandra.md) →
