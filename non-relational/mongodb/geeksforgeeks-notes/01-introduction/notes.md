# Introduction to NoSQL and MongoDB — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 1. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Hello World in MongoDB (my addition)](01-hello-world-in-mongodb.md) | One `insertOne()` and one `findOne()`; the collection appears on the first insert. |
| 02 | [Introduction to NoSQL](02-introduction-to-nosql.md) | NoSQL gives up fixed tables and easy joins for flexible models and easy scale-out. |
| 03 | [Types of NoSQL databases](03-types-of-nosql-databases.md) | Four shapes: document, key-value, column-family, graph, each with its best use. |
| 04 | [MongoDB: an introduction](04-mongodb-an-introduction.md) | BSON documents in collections, with indexes, aggregation, replica sets and sharding. |
| 05 | [How MongoDB works](05-how-mongodb-works.md) | App → driver → mongod → WiredTiger storage engine (RAM + disk) → back again. |
| 06 | [RDBMS vs MongoDB](06-difference-between-rdbms-and-mongodb.md) | Fixed tables, joins, scale up vs flexible documents, embedding, scale out. |
| 07 | [MongoDB vs MySQL](07-mongodb-vs-mysql.md) | MySQL for strict, related, transactional data; MongoDB for flexible, large-scale data. |

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
use school                                              // switch db (created on first insert)
db.students.insertOne({ _id: 1, name: "Asha", city: "Pune" })
db.students.insertMany([{ ... }, { ... }])
db.students.findOne({ name: "Asha" })
db.students.find({ city: "Pune" })                      // SELECT * ... WHERE city = 'Pune'
db.students.find({}, { name: 1, _id: 0 })               // SELECT name
db.students.updateOne({ _id: 1 }, { $set: { city: "Delhi" } })
db.students.deleteOne({ _id: 1 })
db.items.find({ author: { $exists: true } })            // documents that have this field
db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "enrollments", localField: "_id",
               foreignField: "student_id", as: "enrolled" } }   // SQL JOIN
])
```

| SQL / RDBMS | MongoDB |
|---|---|
| database / table / row / column | database / **collection** / **document** / **field** |
| primary key | `_id` |
| `INSERT` / `SELECT` / `UPDATE` / `DELETE` | `insertOne` / `find` / `updateOne` / `deleteOne` |
| `GROUP BY` | `$group` |
| `JOIN` | `$lookup`, or embed the data |

## The four NoSQL types

| Type | Stores data as | Examples | Best for | Weak at |
|---|---|---|---|---|
| **Document** | JSON/BSON documents | MongoDB, CouchDB, Firestore | most apps, catalogues, profiles | very join-heavy data |
| **Key-value** | key → value | Redis, Memcached, DynamoDB | cache, sessions, counters | searching by value |
| **Column-family** | rows with column families | Cassandra, Bigtable, HBase | huge writes, time series, analytics | ad-hoc queries, joins |
| **Graph** | nodes + edges | Neo4j, Neptune, ArangoDB | relationships, fraud rings | bulk aggregation |

## How MongoDB is built

```
 user -> frontend -> backend --driver/mongosh--> mongod --> storage engine (WiredTiger)
                                                              |  RAM cache  (hot data)
                                                              |  disk       (long term)
 sharded cluster:  app -> mongos (router) -> shards (each a replica set: 1 primary + secondaries)
                            ^ config servers hold the map of which shard owns which data
```

- **Drivers** = client libraries for each language (Node.js, Java, Python, C#, Go, ...).
- **WiredTiger** = default engine: document-level concurrency and compression. **In-Memory** = all data in RAM, lost on restart.
- **Primary** takes all writes; **secondaries** keep copies, can serve reads and can take over.

## Which database when

| Need | Pick |
|---|---|
| money, stock, bookings across many related tables | MySQL / PostgreSQL |
| data whose shape changes often (catalogue, CMS, profiles) | MongoDB |
| scaling writes across many servers | MongoDB (sharding) |
| heavy reporting with many joins | MySQL / PostgreSQL |
| events, logs, IoT readings | MongoDB (or a time-series store) |

| Point | RDBMS / MySQL | MongoDB |
|---|---|---|
| Schema | fixed, defined first (`ALTER TABLE` to change) | flexible; just write the new field |
| Scaling | mostly **vertical** | **horizontal** (sharding) |
| Joins | full SQL joins | `$lookup`, or embedding |
| Transactions | ACID everywhere | single-document always; multi-document since 4.0 |
| Consistency | strong | **tunable**: strong on the primary, secondaries may lag |

## Traps to remember

- **"No schema" is not "no rules":** MongoDB does not force a schema, but you can add **schema validation**.
- **"MongoDB has no transactions" is false:** single-document writes are atomic; multi-document ACID came in 4.0 (replica sets) and 4.2 (sharded).
- **Databases and collections are created lazily**, on the first insert, not by `use`.
- **NoSQL challenges:** no standard query language, weaker complex queries and joins, and harder cluster operations.
- **`$lookup` is weaker than SQL joins:** for data read together, embedding is usually the better design.

### One line to remember
**NoSQL comes in four shapes (document, key-value, column, graph); MongoDB is the leading document database: BSON documents in collections, read through drivers or mongosh, stored by WiredTiger, made safe by replica sets and made big by sharding — while SQL databases still win on fixed structure and joins.**

**Practice question 1:** An app stores books and laptops in one product list. Books have `author` and `pages`; laptops have `ram` and `cpu`. Why is a document database a good fit, and how would you list only the books?
<details><summary>Answer</summary>

In a single SQL table, half the columns would be `NULL` for every row (or you would need extra tables). In MongoDB each document keeps **only its own fields**. List books by checking for a book-only field:

```javascript
db.items.drop();
db.items.insertMany([
  { _id: 1, title: "Clean Code", author: "R. Martin", pages: 464 },
  { _id: 2, title: "Laptop X", ram: "16 GB", cpu: "M3" }
]);
printjson(db.items.find({ author: { $exists: true } }, { title: 1 }).toArray());
// result: [ { _id: 1, title: 'Clean Code' } ]
```
</details>

**Practice question 2:** In a sharded cluster, what does `mongos` do, and what do the config servers do?
<details><summary>Answer</summary>

`mongos` is the **query router**: the app connects to it, and it sends each request to the right shard(s) and merges the answers. **Config servers** store the **metadata** — which shard holds which range of data — that `mongos` uses to route.
</details>

**Practice question 3:** Name the four NoSQL types and one database for each.
<details><summary>Answer</summary>

Document — MongoDB; key-value — Redis; column-family — Cassandra; graph — Neo4j.
</details>

**Practice question 4:** "MongoDB has no transactions and is only eventually consistent." Is this true?
<details><summary>Answer</summary>

No. Every single-document write is **atomic**, and since version 4.0 MongoDB supports **multi-document ACID transactions**. Consistency is **tunable**: reads from the primary with `readConcern: "majority"` / `w: "majority"` are strongly consistent. Only reads from secondaries can be slightly behind.
</details>
