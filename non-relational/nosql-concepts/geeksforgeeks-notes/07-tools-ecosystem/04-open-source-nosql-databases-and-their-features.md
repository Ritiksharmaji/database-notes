# Open-Source NoSQL Databases and Their Features
> Part of **NoSQL Tools and Ecosystem** (GeeksforGeeks NoSQL tutorial, section 7). Notes are in my own words.


**Open-source** NoSQL databases are free databases (the code is public) built for **flexible and scalable** storage. Common traits:
- They support **large, high-performance** workloads.
- They store **structured, semi-structured and unstructured** data.
- They come in several **models**: **document**, **key-value**, **graph** and **column-family** (wide-column).
- They are popular in **Big Data**, **real-time** and **distributed** systems.

You pick one according to your **needs**. Here are ten well-known ones.

## Quick map
| # | Database | Model | One-word strength |
|---|---|---|---|
| 1 | Apache Cassandra | wide-column | write scale, no master |
| 2 | Apache HBase | wide-column (on Hadoop) | huge tables |
| 3 | MongoDB | document | general purpose |
| 4 | Neo4j | graph | relationships |
| 5 | Apache CouchDB | document (HTTP/JSON) | offline-first sync |
| 6 | OrientDB | multi-model | many models in one |
| 7 | Riak | key-value | availability |
| 8 | Redis | in-memory key-value | speed |
| 9 | RavenDB | document (ACID) | transactions |
| 10 | Hypertable | wide-column (Bigtable style) | efficiency |

```
                 NoSQL data models
   +-------------+------------+--------------+-----------+
   |  Document   | Key-value  | Wide-column  |   Graph   |
   +-------------+------------+--------------+-----------+
   | MongoDB     | Redis      | Cassandra    | Neo4j     |
   | CouchDB     | Riak       | HBase        |           |
   | RavenDB     |            | Hypertable   |           |
   +-------------+------------+--------------+-----------+
   multi-model: OrientDB (graph + document + object + key-value)
```

## 1. Apache Cassandra
- Built for **high scalability**, **fault tolerance** and **distributed storage**.
- **Peer-to-peer** design: every node is equal, there is **no master/slave**, so there is no single point of failure.
- **Copies data automatically** to several nodes.
- Keeps working when **some nodes fail**.
- Supports both **synchronous and asynchronous replication** (you choose per request with **tunable consistency** levels such as `ONE`, `QUORUM`, `ALL`; my addition).
- Query language: **CQL**, which looks like SQL (my addition).

```sql
-- no-run  (CQL, my own example)
CREATE TABLE school.marks_by_student (
  student_id text, exam_date date, subject text, score int,
  PRIMARY KEY ((student_id), exam_date, subject)
);
SELECT * FROM school.marks_by_student WHERE student_id = 'S1';
```

## 2. Apache HBase
- A distributed NoSQL database that sits on top of **Hadoop** (it stores files in HDFS).
- Handles **billions of rows and millions of columns** on clusters of cheap (commodity) machines.
- Follows Google's **Bigtable** design.
- **Splits tables automatically** into regions (auto-sharding).
- Gives **consistent reads and writes** (strong consistency for a row).
- **Survives failures** of individual servers.

## 3. MongoDB
- A **general-purpose, document** database for modern apps.
- Stores data in flexible **JSON-like documents** (BSON on disk).
- Supports advanced queries: **text search**, **geospatial** queries, aggregation and more.
- Built for **scaling** and **cloud** apps (replica sets, sharding, Atlas).
- Security: **TLS/SSL**, network/firewall rules, **encryption**, plus users and roles.
- Connects to **analytics and BI** tools.

A taste of the text and geo features mentioned above (my own data):

```javascript
db.colleges.drop();
db.colleges.insertMany([
  { _id: 1, name: "Pune Tech Institute",   about: "database and cloud courses",  loc: { type: "Point", coordinates: [73.85, 18.52] } },
  { _id: 2, name: "Delhi Data School",     about: "data science and databases",   loc: { type: "Point", coordinates: [77.21, 28.61] } },
  { _id: 3, name: "Mumbai Design Academy", about: "graphic design and animation",  loc: { type: "Point", coordinates: [72.88, 19.07] } }
]);
db.colleges.createIndex({ about: "text" });
db.colleges.createIndex({ loc: "2dsphere" });

// text search: stemming makes "database" match "databases"
printjson(db.colleges.find({ $text: { $search: "database" } }, { _id: 0, name: 1 }).sort({ name: 1 }).toArray());
// result: [ { name: 'Delhi Data School' }, { name: 'Pune Tech Institute' } ]

// geo: colleges within 200 km of a point near Pune
printjson(db.colleges.find({
  loc: { $near: { $geometry: { type: "Point", coordinates: [73.80, 18.60] }, $maxDistance: 200000 } }
}, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Pune Tech Institute' }, { name: 'Mumbai Design Academy' } ]
```

## 4. Neo4j
- A **graph** database for **highly connected** data, where the **links matter as much as the data**.
- Stores data as **nodes** (things) and **relationships** (links between things).
- Each record keeps **direct pointers** to its neighbours, so **walking the graph is fast** (index-free adjacency; my addition).
- Uses the **Cypher** query language.
- No need for heavy **joins**: you just follow relationships.
- Has official **drivers** for many languages, such as Java, .NET, JavaScript, Python, Go (and community drivers for Ruby, PHP, R, C/C++).

```
(Asha:Student) -[:ENROLLED_IN]-> (DB101:Course) <-[:TEACHES]- (Karan:Teacher)
       |
   [:FRIEND_OF]
       v
(Ravi:Student) -[:ENROLLED_IN]-> (DB101:Course)
```

```cypher
// no-run  (Cypher, my own example): friends of Asha who share a course with her
MATCH (a:Student {name:'Asha'})-[:FRIEND_OF]->(f:Student)-[:ENROLLED_IN]->(c:Course)<-[:ENROLLED_IN]-(a)
RETURN f.name, c.code;
```

MongoDB can do a simple graph walk with `$graphLookup` (my addition):

```javascript
db.people.drop();
db.people.insertMany([
  { _id: "Asha",  friends: ["Ravi"] },
  { _id: "Ravi",  friends: ["Neha"] },
  { _id: "Neha",  friends: ["Karan"] },
  { _id: "Karan", friends: [] }
]);
printjson(db.people.aggregate([
  { $match: { _id: "Asha" } },
  { $graphLookup: { from: "people", startWith: "$friends", connectFromField: "friends",
                    connectToField: "_id", as: "network", maxDepth: 1, depthField: "hops" } },
  { $project: { reach: { $sortArray: { input: "$network._id", sortBy: 1 } } } }
]).toArray());
// result: [ { _id: 'Asha', reach: [ 'Neha', 'Ravi' ] } ]
```

## 5. Apache CouchDB
- Stores **JSON documents** and you talk to it over **HTTP** (a REST API).
- Designed for **reliability**, **scalability** and **offline-first** apps.
- Works well **through HTTP proxy servers** (it is just HTTP).
- Grows from **one node** to a **multi-node cluster**.
- **Crash-resistant** design: it uses append-only storage, so a crash does not corrupt data.
- Supports **offline-first** use and **redundant** storage, thanks to its **replication/sync** protocol (PouchDB in the browser can sync with it; my addition).

```bash
# CouchDB is used through plain HTTP (my own example, needs a local CouchDB)
curl -X PUT http://admin:pass@127.0.0.1:5984/students
curl -X PUT http://admin:pass@127.0.0.1:5984/students/s1 -H 'Content-Type: application/json' -d '{"name":"Asha","city":"Pune"}'
curl http://admin:pass@127.0.0.1:5984/students/s1
```

## 6. OrientDB
- A **multi-model** database: **graph, document, object and key-value** in one engine.
- Several models can be **used together in one database**.
- Written in **Java**; records are linked **directly** to each other (like a graph).
- Comes with tools for **security**, **reliability**, **querying** and **graph visualisation**.

## 7. Riak (Riak KV)
- A **distributed key-value** database focused on **high availability** and **resilience**.
- Uses a **key-value** model for large data.
- Keeps data **available** even when hardware fails (Dynamo-style design; my addition).
- Aims for **easy scaling** and **simple operations**, and still offers richer querying (secondary indexes, search).
- Can connect to **Apache Spark** for real-time analysis.

## 8. Redis
- An open-source, **in-memory** database, famous for **speed** and its many **data structures**.
- Data structures: **strings, lists, hashes, sets, sorted sets** (plus streams, bitmaps, HyperLogLog; my addition).
- Keeps data **in RAM**, so reads and writes take well under a millisecond; written in **ANSI C**.
- Works with **many programming languages** and **operating systems**.
- Commonly used as a **cache**, **session store**, **leaderboard** or **message queue** (my addition).

```bash
# my own example, needs redis-server running
redis-cli SET session:asha "logged-in" EX 1800     # key with 30-minute expiry
redis-cli ZADD leaderboard 92 Asha 85 Ravi 97 Neha # sorted set
redis-cli ZREVRANGE leaderboard 0 1 WITHSCORES     # top 2: Neha 97, Asha 92
```

Note (my addition): since 2024 the main Redis license changed (Redis 7.4 went source-available; Redis 8 added AGPL as an option), and the community fork **Valkey** stays under the BSD license.

## 9. RavenDB
- A **document** database that mixes NoSQL flexibility with **relational-style** guarantees.
- Supports **ACID transactions** and can **run beside existing SQL databases**.
- **Scales by adding nodes** as traffic grows.
- Runs **on-premises** or as a **cloud service** on **AWS and Azure**.

## 10. Hypertable
- An open-source database modelled on Google's **Bigtable**, aimed at **massive scale**.
- Written in **C++**.
- Runs on **Linux and macOS**.
- Keeps data **sorted by primary key** (not hashed), which makes range scans fast.
- Focuses on **efficiency, scalability and low cost** per query.
- Note (my addition): the project is no longer actively developed; today people use HBase, Cassandra or ScyllaDB for this role.

## How to choose (my addition)
| If you need... | Look at |
|---|---|
| a flexible all-rounder for app data | MongoDB, RavenDB, CouchDB |
| very high write rates across data centres | Cassandra |
| huge tables inside a Hadoop setup | HBase |
| relationships and path queries | Neo4j, OrientDB |
| microsecond caching, counters, leaderboards | Redis |
| always-on key-value storage | Riak, Cassandra |
| offline-first mobile/web sync | CouchDB |

Further topics worth reading next: reasons to choose NoSQL, **SQL vs NoSQL** (when to use which), and the NoSQL databases data scientists use most. These are covered in other sections of these notes.

**One line to remember:** Pick the open-source NoSQL database by **data model and workload**: document (MongoDB/CouchDB/RavenDB), key-value (Redis/Riak), wide-column (Cassandra/HBase/Hypertable), graph (Neo4j), multi-model (OrientDB).

---
← [How NoSQL Systems Handle Big Data Problems](03-how-nosql-systems-handle-big-data-problems.md) | [Section overview](README.md) · [Quick view](notes.md)
