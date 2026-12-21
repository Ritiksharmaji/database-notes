# Top NoSQL Databases for Data Science
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

NoSQL databases hold **large** amounts of **structured, semi-structured and unstructured** data with **flexible models**, which is why data scientists use them for big, messy data sets.
- They handle **large data volumes** efficiently.
- They **scale** for data-heavy applications.
- They support **real-time analytics** and **distributed processing**.

## 1. MongoDB
- **Overview**: document database storing **BSON** documents (JSON-like); related information can live in one document.
- **Features**:
  - **embedded documents and arrays** for complex data,
  - the **aggregation pipeline** for transforming and analysing data,
  - **indexes on any field** for fast queries.
- **Use cases**: content management, e-commerce, **customer data platforms**, apps whose data shape keeps changing.

A small analytics pipeline, the kind a data scientist runs (my data):

```javascript
db.sales.drop()
db.sales.insertMany([
  { _id: 1, city: "Pune",  item: "pen",      qty: 10, price: 20,  day: ISODate("2026-03-14") },
  { _id: 2, city: "Pune",  item: "notebook", qty: 4,  price: 60,  day: ISODate("2026-03-15") },
  { _id: 3, city: "Delhi", item: "pen",      qty: 25, price: 20,  day: ISODate("2026-03-15") },
  { _id: 4, city: "Delhi", item: "bag",      qty: 1,  price: 900, day: ISODate("2026-03-16") }
])

printjson(db.sales.aggregate([
  { $match: { day: { $gte: ISODate("2026-03-15") } } },
  { $group: { _id: "$city", revenue: { $sum: { $multiply: ["$qty", "$price"] } }, orders: { $sum: 1 } } },
  { $sort: { revenue: -1 } }
]).toArray())
// result:
// [
//   { _id: 'Delhi', revenue: 1400, orders: 2 },
//   { _id: 'Pune', revenue: 240, orders: 1 }
// ]
```

## 2. Apache Cassandra
- **Overview**: **wide-column** database spread over a **cluster**; data stays reachable when nodes fail.
- **Features**: a **partition key** decides where data goes; **replication** keeps copies; **consistency levels** are set **per operation**.
- **Use cases**: **IoT** platforms, **event tracking**, **messaging**, **time-series** apps.

```sql
-- no-run (Cassandra CQL): time-series table, newest reading first (my example)
CREATE TABLE readings (
  sensor_id text, ts timestamp, temp double,
  PRIMARY KEY ((sensor_id), ts)
) WITH CLUSTERING ORDER BY (ts DESC);
SELECT ts, temp FROM readings WHERE sensor_id = 'LAB-2' LIMIT 10;
```

## 3. Redis
- **Overview**: **in-memory key-value** store with several data structures; great for fast access to hot data.
- **Features**: strings, lists, sets, hashes and **sorted sets**; **Pub/Sub** for real-time messages; **transactions** (`MULTI`/`EXEC`) to run commands together.
- **Use cases**: caching, sessions, **leaderboards**, **real-time dashboards**, **message queues**.

```bash
# no-run (redis-cli): a live quiz leaderboard and a pub/sub channel
ZADD quiz 91 Neha 82 Asha 67 Ravi
ZREVRANGE quiz 0 1 WITHSCORES      # Neha 91, Asha 82
PUBLISH scores "Neha scored 91"    # every SUBSCRIBEd client gets it at once
MULTI
INCR visits
INCR visits:today
EXEC
```

## 4. Amazon DynamoDB
- **Overview**: AWS's **fully managed** NoSQL service. Data is organised into **tables**, **items** (records) and **attributes** (fields), without a fixed relational schema.
- **Features**: a **primary key** (partition key, optionally plus sort key) identifies each item; **secondary indexes** let you query by other attributes; **DynamoDB Streams** capture every change to items.
- **Use cases**: **serverless** apps, **gaming**, **mobile** apps, online services.

```text
DynamoDB table "Enrolments" (my example)
 partition key  | sort key   | other attributes (free shape per item)
 student_id     | course_id  |
----------------+------------+----------------------------------
 S1             | C1         | grade: "A", title: "DBMS"
 S1             | C2         | grade: "B"
 S3             | C3         | grade: "B", retake: true
 GSI "by_course": partition key course_id -> "who takes C1?"
```

```bash
# no-run (AWS CLI, needs an AWS account)
aws dynamodb query --table-name Enrolments \
  --key-condition-expression "student_id = :s" \
  --expression-attribute-values '{":s":{"S":"S1"}}'
```

## 5. Neo4j
- **Overview**: **graph** database: entities are **nodes**, links are **relationships**; built for analysing complex connections.
- **Features**: nodes, relationships and properties; **Cypher** for queries; **graph algorithms** (shortest path, PageRank, community detection, my examples) for connected data.
- **Use cases**: **fraud detection**, **recommendation engines**, **social network analysis**, **knowledge graphs**.

```text
// no-run (Cypher): "students who took the same course as Asha also took..."
MATCH (a:Student {name:"Asha"})-[:ENROLLED_IN]->(c)<-[:ENROLLED_IN]-(other)-[:ENROLLED_IN]->(rec)
WHERE NOT (a)-[:ENROLLED_IN]->(rec)
RETURN rec.title, count(*) AS score ORDER BY score DESC;
```

## 6. Apache HBase
- **Overview**: **column-family** database for **very large** data sets on distributed systems; works closely with **Hadoop** (it stores data on **HDFS**).
- **Features**: data grouped into **column families**; **row keys** identify records; **timestamps** keep **versions** of cells.
- **Use cases**: **sensor readings**, **logs**, **scientific data** and other apps that need random access to massive data.

```bash
# no-run (HBase shell)
create 'students', 'personal', 'academic'
put 'students', 'S1', 'personal:name', 'Asha'
put 'students', 'S1', 'academic:course', 'DBMS'
get 'students', 'S1'
```

## Others worth knowing
**CouchDB**, **Couchbase**, **ArangoDB** (multi-model: document + graph + key-value), **RavenDB** (.NET-friendly document DB) and **Firebase Realtime Database** serve specific needs: distributed systems, real-time apps, graph processing and document management.

**One line to remember:** for data science, MongoDB and HBase hold big flexible data, Cassandra and DynamoDB take huge write streams, Redis serves hot results, and Neo4j analyses connections.

---
← [Firebase](06-firebase.md) | [Section overview](README.md) · [Quick view](notes.md) | [Comparison of the Six Databases (my addition)](08-comparison-of-the-six-databases.md) →
