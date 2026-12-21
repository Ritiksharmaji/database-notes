# NoSQL Tools and Ecosystem
> Source topics: GeeksforGeeks NoSQL tutorial, section 7. Notes are in my own words.

This section looks at the **world around** NoSQL databases: the tools we use to design them, the way they join data from many systems, how they solve **Big Data** problems, and the popular **open-source** NoSQL databases.

| Topic | Main question it answers |
|---|---|
| AWS DynamoDB and **NoSQL Workbench** | How do I design and test a DynamoDB table before I build it? |
| **Integration databases** | How do I bring data from many systems into one NoSQL store? |
| **NoSQL and Big Data** | Why can NoSQL handle huge, fast, messy data? |
| **Open-source NoSQL databases** | Which free databases exist, and what is each one good at? |

## ===== AWS DynamoDB: Introduction to NoSQL Workbench =====

### What it is
**NoSQL Workbench** is a free **desktop application** with a graphical screen. It runs on **Windows, macOS and Linux**. You use it to **design, see and manage data models for Amazon DynamoDB**, so that the model can grow to a very large scale.

**DynamoDB** itself is AWS's fully managed **key-value and document** database. (my addition)

### The key idea: design for access patterns
Designing a NoSQL table is **not** the same as designing a relational table.

| Relational (SQL) design | DynamoDB / NoSQL design |
|---|---|
| Start from the **entities** (students, courses) | Start from the **questions the app will ask** (access patterns) |
| **Normalize**: split data into many tables | **Denormalize**: put data that is read together in the same place |
| Join tables at query time | Avoid joins; one request should get the answer |
| Schema first, queries later | Queries first, then the keys and indexes that serve them |

An **access pattern** is one concrete read or write the app needs, for example "get all orders of customer Asha, newest first".

With NoSQL Workbench you build and **test this design before you write any code** and before you create anything in your AWS account.

### Why people use it
- **Visual design**: you can see the whole data model, including the **partition key** and **sort key** of each table.
- **Checking access patterns**: you can confirm that one table (a **single-table design**) can answer every query the app needs.
- **Code generation**: it writes ready code for operations in **Python, Node.js (JavaScript) and Java**.
- **Saving money**: you can test against **DynamoDB Local** (a version of DynamoDB that runs on your own computer), so you pay nothing to AWS while you develop.

### Key words (my addition)
| Term | Meaning |
|---|---|
| **Partition key (PK)** | The main key. DynamoDB hashes it to decide which storage partition holds the item. |
| **Sort key (SK)** | Optional second key. Items with the same PK are stored sorted by SK, so you can ask for ranges ("all SK starting with `ORDER#`"). |
| **Item** | One record (like a row or a document). |
| **GSI (Global Secondary Index)** | A second view of the table with a **different PK/SK**, for another access pattern. |
| **Single-table design** | Many entity types (customer, order, payment) stored in **one** table, told apart by key prefixes. |
| **Facet** | A saved "view" in the Workbench that shows the table as one entity type would see it. |

### Core features

#### 1. Data Modeler
Here you create and manage the **table schema** in a visual way.
- Give the **table name**, the **partition key** and the **sort key**.
- Add **Global Secondary Indexes (GSIs)** for extra query patterns.
- **Add or import sample data** so you can test with real-looking items.
- Shape the tables around the **access patterns** of the app.
- It fully supports **single-table design**.

#### 2. Visualizer
Here you **look at** the model with data in it.
- It shows how items are **grouped under each partition key**.
- You can **check your access patterns** against the sample data.
- You can create **facets** to act out a particular query.
- You can **switch between the base table and its GSIs** to see each view.
- It makes the unusual NoSQL layout **easier to understand**.

A picture of what the Visualizer shows for a single-table design (my own data):

```
Table: SchoolApp            PK               SK                    other attributes
-------------------------------------------------------------------------------------
partition STUDENT#S1   | STUDENT#S1  | PROFILE              | name=Asha, city=Pune
                       | STUDENT#S1  | ENROLL#2026-01#DB101 | course=Databases, fee=4000
                       | STUDENT#S1  | ENROLL#2026-02#JS201 | course=JavaScript, fee=3000
-------------------------------------------------------------------------------------
partition STUDENT#S2   | STUDENT#S2  | PROFILE              | name=Ravi, city=Delhi
                       | STUDENT#S2  | ENROLL#2026-01#DB101 | course=Databases, fee=4000
-------------------------------------------------------------------------------------
GSI1 (PK = course, SK = PK)  ->  "all students in Databases"
```

#### 3. Operation Builder
Here you **build real requests** with a form instead of typing code.
- Supported operations include **PutItem** (insert), **UpdateItem** (change), **Query** (read by key) and **Scan** (read the whole table).
- It **generates SDK code** for **Python, Node.js and Java** that you can paste into your app.
- It makes writing and testing queries **simpler**.
- It cuts down **hand-written code** and makes development **faster**.

| Operation | SQL idea (my addition) | MongoDB idea (my addition) |
|---|---|---|
| `PutItem` | `INSERT` (or replace) | `insertOne()` / `replaceOne({..}, {..}, {upsert:true})` |
| `UpdateItem` | `UPDATE ... WHERE pk = ?` | `updateOne()` |
| `Query` | `SELECT ... WHERE pk = ? AND sk BETWEEN ...` | `find({pk: ..., sk: {$gte: .., $lt: ..}})` |
| `Scan` | `SELECT *` with no index | `find({})` (full collection scan) |

The code the Operation Builder gives you looks roughly like this (my own example, Python + boto3):

```python
# no-run  (example of generated SDK code; needs AWS credentials or DynamoDB Local)
import boto3
from boto3.dynamodb.conditions import Key

table = boto3.resource("dynamodb", endpoint_url="http://localhost:8000").Table("SchoolApp")
resp = table.query(
    KeyConditionExpression=Key("PK").eq("STUDENT#S1") & Key("SK").begins_with("ENROLL#")
)
print(resp["Items"])
```

### Running DynamoDB Local (my addition)
DynamoDB Local is how the Workbench lets you test for free. It ships as a Docker image.

```bash
# run DynamoDB Local on port 8000 (needs Docker)
docker run -p 8000:8000 amazon/dynamodb-local

# create a table against the local endpoint with the AWS CLI
aws dynamodb create-table --table-name SchoolApp \
  --attribute-definitions AttributeName=PK,AttributeType=S AttributeName=SK,AttributeType=S \
  --key-schema AttributeName=PK,KeyType=HASH AttributeName=SK,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --endpoint-url http://localhost:8000
```

### Accessing the DynamoDB console
When the design is ready, you create the real table in AWS.

1. **Find DynamoDB**: sign in to the **AWS Management Console**, then type **DynamoDB** in the services search box.
2. **Open the dashboard**: open the **DynamoDB dashboard**. From here you can **create tables** and use the other DynamoDB features (indexes, backups, streams and so on).

**Cost warning**: AWS charges for resources that keep running. **Delete every table and service you created** before you leave, if you were only practising.

### Benefits of NoSQL Workbench
- Makes database design **less complex**.
- **Saves development time**.
- Finds **schema problems early**, before they reach production.
- Makes DynamoDB **friendlier for beginners**.
- Helps you **really understand** NoSQL design thinking.
- **Lowers AWS cost**, because testing happens locally.

### The same single-table idea in MongoDB (my addition)
MongoDB does not need PK/SK, but you can copy the idea to see how a "Query by PK + SK prefix" works. A compound index on `{pk: 1, sk: 1}` plays the role of DynamoDB's key.

```javascript
db.school_app.drop();
db.school_app.insertMany([
  { _id: 1, pk: "STUDENT#S1", sk: "PROFILE",              name: "Asha", city: "Pune" },
  { _id: 2, pk: "STUDENT#S1", sk: "ENROLL#2026-01#DB101", course: "Databases",  fee: 4000 },
  { _id: 3, pk: "STUDENT#S1", sk: "ENROLL#2026-02#JS201", course: "JavaScript", fee: 3000 },
  { _id: 4, pk: "STUDENT#S2", sk: "PROFILE",              name: "Ravi", city: "Delhi" },
  { _id: 5, pk: "STUDENT#S2", sk: "ENROLL#2026-01#DB101", course: "Databases",  fee: 4000 }
]);
db.school_app.createIndex({ pk: 1, sk: 1 });

// Access pattern: "all enrollments of student S1, oldest first"
printjson(
  db.school_app.find(
    { pk: "STUDENT#S1", sk: { $regex: "^ENROLL#" } },
    { _id: 0, sk: 1, course: 1 }
  ).sort({ sk: 1 }).toArray()
);
// result: [
//   { sk: 'ENROLL#2026-01#DB101', course: 'Databases' },
//   { sk: 'ENROLL#2026-02#JS201', course: 'JavaScript' }
// ]

// The index is used (IXSCAN), just like a DynamoDB Query uses the key
const plan = db.school_app.find({ pk: "STUDENT#S1", sk: { $regex: "^ENROLL#" } }).explain();
print(JSON.stringify(plan.queryPlanner.winningPlan).includes("IXSCAN"));
// result: true
```

**One line to remember:** NoSQL Workbench lets you design a DynamoDB table **around your queries**, see it with sample data, and generate code, all on your own computer before paying AWS.

## ===== Integration Databases in NoSQL =====

### What it is
An **integration database** is a database that **collects data from many different sources** and keeps it in **one combined system**. In the NoSQL world, it lets many applications and services **share, process and analyse** the same data.

Main traits:
- It **pulls data from many sources** (other databases, apps, APIs, devices).
- It gives **one unified view** of all that data.
- It accepts **many data formats**, because the NoSQL schema is **flexible**.
- It makes **sharing and processing** of data more efficient.

Example (my own): a college has a **CRM** (admissions), an **LMS** (courses and marks) and a **payments app**. An integration database pulls all three into one `students` store, so the dean's dashboard sees the full picture of Asha in one place.

```
  CRM (SQL)       LMS (JSON API)      Payments (CSV)      IoT door sensors
      |                 |                   |                    |
      +-----------------+---------+---------+--------------------+
                                  |
                       1. extract   (collect)
                       2. transform (clean, same format)
                       3. integrate (merge, remove duplicates)
                                  |
                                  v
                    +-----------------------------+
                    |   NoSQL integration store   |   4. store (scaled out)
                    +-----------------------------+
                         |          |          |
                    5. access: queries / APIs / dashboards
                         |
                    6. analysis and reports
```

### How it works (six steps)
1. **Data extraction**: gather the raw data from its sources: databases, web apps, cloud services, APIs and IoT devices.
2. **Data transformation**: **clean** the data, **filter** out bad rows and **convert** everything to one common format, so it can be processed together.
3. **Data integration**: **combine and link** the cleaned data into a single dataset. This step must deal with **duplicate** and **conflicting** records (for example the same student with two spellings).
4. **Data storage**: save the integrated data in a NoSQL database that can be **managed and scaled** as it grows.
5. **Data access**: apps, services and users read the data through **queries, APIs or dashboards**.
6. **Data analysis and reporting**: analyse the data to make **reports and insights** that help people make decisions.

Steps 1 to 3 are often called **ETL** (Extract, Transform, Load). (my addition)

### Features
| Feature | What it means |
|---|---|
| **Schema flexibility** | Data with different shapes can live together; no fixed table layout is needed. |
| **Real-time synchronization** | Changes in the connected systems flow in continuously, so data stays up to date. |
| **Distributed storage** | Data is spread over several servers, which improves speed. |
| **High availability** | Data stays reachable even when some machines fail. |
| **Horizontal scalability** | When data grows, you add more servers instead of buying a bigger one. |

### Challenges (disadvantages)
- **Data quality problems**: wrong or missing values in a source give wrong results after merging.
- **Data duplication**: the same fact may end up stored in more than one place, and the copies can disagree.
- **Security and privacy**: one store that holds *everything* is a valuable target, so protecting it (access control, encryption, masking personal data) is harder.

A classic design warning (my addition): when **many applications write directly** into one shared integration database, every app depends on the same schema, and changing it becomes risky. Many teams prefer each service to own its database and share data through **APIs or events**, and use the integration store mainly for **reading and analytics**.

### Demo: a tiny integration pipeline in MongoDB (my addition)
Two "source systems" store students in different shapes. We transform both into one shape, merge them, remove the duplicate, and write the result into a unified collection with `$merge`.

```javascript
db.crm_students.drop();
db.lms_users.drop();
db.students_unified.drop();

// Source 1: CRM uses full_name and email_id
db.crm_students.insertMany([
  { _id: "c1", full_name: "Asha Rao",  email_id: "ASHA@example.com", city: "Pune" },
  { _id: "c2", full_name: "Ravi Kumar", email_id: "ravi@example.com", city: "Delhi" }
]);
// Source 2: LMS uses name, mail and has course data
db.lms_users.insertMany([
  { _id: 101, name: "Asha Rao",  mail: "asha@example.com", courses: ["DB101"] },
  { _id: 102, name: "Neha Shah", mail: "neha@example.com", courses: ["JS201", "DB101"] }
]);

// 1 extract + 2 transform: same field names, lower-case emails
db.crm_students.aggregate([
  { $project: { _id: 0, email: { $toLower: "$email_id" }, name: "$full_name", city: 1 } },
  { $unionWith: {
      coll: "lms_users",
      pipeline: [ { $project: { _id: 0, email: { $toLower: "$mail" }, name: 1, courses: 1 } } ]
  } },
  // 3 integrate: one document per email (removes the duplicate Asha)
  { $group: {
      _id: "$email",
      name:    { $first: "$name" },
      city:    { $max: "$city" },
      courses: { $push: "$courses" }
  } },
  { $project: {
      name: 1, city: 1,
      courses: { $reduce: { input: "$courses", initialValue: [],
                            in: { $setUnion: ["$$value", "$$this"] } } }
  } },
  // 4 store
  { $merge: { into: "students_unified", whenMatched: "replace" } }
]);

// 5 access
printjson(db.students_unified.find().sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'asha@example.com', name: 'Asha Rao', city: 'Pune', courses: [ 'DB101' ] },
//   { _id: 'neha@example.com', name: 'Neha Shah', city: null, courses: [ 'DB101', 'JS201' ] },
//   { _id: 'ravi@example.com', name: 'Ravi Kumar', city: 'Delhi', courses: [] }
// ]
```

Notice the challenges in action: Neha has no city (a **data quality** gap), and Asha appeared **twice** in the sources (**duplication**), which the `$group` step removed.

**One line to remember:** An integration database **extracts, cleans, merges and stores** data from many systems so everyone reads one unified view; watch out for bad data, duplicates and security.

## ===== How NoSQL Systems Handle Big Data Problems =====

NoSQL databases were built for **Big Data**. They offer **scale, flexibility and speed**.

The usual Big Data challenges are:
- **Storing** a huge amount of data.
- **Processing** data that arrives at high speed (streams).
- **Managing** many different data formats.
- **Staying available** and **fault tolerant** when machines fail.

These match the famous "**V**s" of Big Data (my addition): **Volume** (size), **Velocity** (speed), **Variety** (formats), and often **Veracity** (trust) and **Value**.

NoSQL answers these with seven techniques.

### 1. Horizontal scalability
Data is spread across **many servers**. To get more storage and more processing power, you **add servers** (scale out) instead of buying one bigger machine (scale up). Performance stays good as the data grows.

Example: one server's disk is almost full. New servers join the cluster and take part of the load.

```
Scale UP (vertical)                Scale OUT (horizontal)
+-----------+                      +-----+  +-----+  +-----+  +-----+
|  BIGGER   |                      | S1  |  | S2  |  | S3  |  | S4  |  <- just add one more
|  SERVER   |                      +-----+  +-----+  +-----+  +-----+
+-----------+
 limit: one machine's max size      limit: almost none
```

### 2. Distributed data storage
The data lives on **many nodes**, not on one machine. This gives:
- **Faster access** (many machines answer in parallel),
- **Better fault tolerance** (one dead node does not lose everything),
- **Less load** on each server.

### 3. Flexible schema design
No schema has to be declared in advance, unlike a relational table. Records in the same collection can have **different fields**. Structured, semi-structured and unstructured data all fit.

```javascript
db.sensor_readings.drop();
// three devices, three different shapes, one collection
db.sensor_readings.insertMany([
  { _id: 1, device: "door-1",  type: "door",  open: true,  at: ISODate("2026-03-15T09:00:00Z") },
  { _id: 2, device: "temp-7",  type: "temp",  celsius: 31.5, humidity: 60, at: ISODate("2026-03-15T09:00:05Z") },
  { _id: 3, device: "cam-2",   type: "camera", tags: ["person", "bag"], frame: { w: 1280, h: 720 },
    at: ISODate("2026-03-15T09:00:07Z") }
]);

// query a field that only some documents have
printjson(db.sensor_readings.find({ celsius: { $gt: 30 } }, { _id: 0, device: 1, celsius: 1 }).toArray());
// result: [ { device: 'temp-7', celsius: 31.5 } ]

// count readings per type
printjson(db.sensor_readings.aggregate([
  { $group: { _id: "$type", n: { $sum: 1 } } }, { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'camera', n: 1 }, { _id: 'door', n: 1 }, { _id: 'temp', n: 1 } ]
```

### 4. High-speed data processing
NoSQL stores are tuned for **fast reads and writes**, and can take in large amounts of **real-time** data. Typical users: **social media**, **online games** and **IoT** systems.

One common trick is to send many writes in **one batch** and let the server apply them without waiting for order (my addition):

```javascript
db.clicks.drop();
const ops = [];
for (let i = 1; i <= 1000; i++) {
  ops.push({ insertOne: { document: { _id: i, user: "u" + (i % 4), page: "/course/" + (i % 3) } } });
}
const res = db.clicks.bulkWrite(ops, { ordered: false });
print(res.insertedCount);
// result: 1000
printjson(db.clicks.aggregate([
  { $group: { _id: "$page", hits: { $sum: 1 } } }, { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: '/course/0', hits: 333 }, { _id: '/course/1', hits: 334 }, { _id: '/course/2', hits: 333 } ]
```

### 5. Replication for high availability
**Several copies** of the data are kept on **different servers**. If one server fails, a **replica** keeps answering requests.

Benefits:
- **Less downtime**,
- **More reliability**,
- **Better disaster recovery**.

```
           writes
   app ------------> PRIMARY ----copy----> SECONDARY 1
                        |
                        +-------copy----> SECONDARY 2

   PRIMARY dies  ->  the secondaries vote  ->  one becomes the new PRIMARY
```

In MongoDB this is a **replica set** (my addition). The block below reads the status of our practice replica set (it has only one member).

```javascript
// replset
const st = rs.status();
print(st.set);
// result: rs0
printjson(st.members.map(m => m.stateStr));
// result: [ 'PRIMARY' ]
```

### 6. Partitioning (sharding)
A large dataset is cut into **smaller pieces called shards**. Each shard lives on a **different server**.

Benefits:
- **Faster queries** (each server searches less data),
- **Better scalability**,
- **Better load balancing**.

```
              customers (10 million documents)
                         |
              shard key = customerId (hashed)
         +---------------+----------------+
         v               v                v
     Shard A          Shard B          Shard C
   ~3.3 million     ~3.3 million     ~3.3 million
```

A quick simulation of hash-style spreading, without a real sharded cluster (my addition):

```javascript
db.customers.drop();
const docs = [];
for (let id = 1; id <= 9; id++) docs.push({ _id: id, name: "cust" + id });
db.customers.insertMany(docs);

// pretend shard number = id mod 3
printjson(db.customers.aggregate([
  { $group: { _id: { $mod: ["$_id", 3] }, ids: { $push: "$_id" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 0, ids: [ 3, 6, 9 ] }, { _id: 1, ids: [ 1, 4, 7 ] }, { _id: 2, ids: [ 2, 5, 8 ] } ]
```

In real MongoDB you would run `sh.shardCollection("shop.customers", { customerId: "hashed" })` on a sharded cluster (my addition).

### 7. Support for many data types
NoSQL handles **structured** (fixed fields), **semi-structured** (JSON, XML) and **unstructured** (text, images, logs) data. This variety is exactly what Big Data apps produce, so NoSQL handles **data-heavy** applications efficiently.

| Data kind | Example (my own) | Good NoSQL fit |
|---|---|---|
| Structured | marks table: student, subject, score | wide-column, document |
| Semi-structured | JSON order with nested items | document |
| Unstructured | lecture video metadata + transcript text | document / object store + search |

### Where this is used
| Area | What NoSQL stores there |
|---|---|
| **Social media** | posts, comments, likes, follows |
| **E-commerce** | product catalog, orders, customer profiles, carts |
| **Real-time analytics** | events processed and summarised as they arrive |
| **IoT** | readings from connected devices |
| **Online gaming** | player profiles, scores, game state |

**One line to remember:** NoSQL beats Big Data with **scale-out, distribution, flexible schema, fast writes, replication and sharding**.

## ===== Open-Source NoSQL Databases and Their Features =====

**Open-source** NoSQL databases are free databases (the code is public) built for **flexible and scalable** storage. Common traits:
- They support **large, high-performance** workloads.
- They store **structured, semi-structured and unstructured** data.
- They come in several **models**: **document**, **key-value**, **graph** and **column-family** (wide-column).
- They are popular in **Big Data**, **real-time** and **distributed** systems.

You pick one according to your **needs**. Here are ten well-known ones.

### Quick map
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

### 1. Apache Cassandra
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

### 2. Apache HBase
- A distributed NoSQL database that sits on top of **Hadoop** (it stores files in HDFS).
- Handles **billions of rows and millions of columns** on clusters of cheap (commodity) machines.
- Follows Google's **Bigtable** design.
- **Splits tables automatically** into regions (auto-sharding).
- Gives **consistent reads and writes** (strong consistency for a row).
- **Survives failures** of individual servers.

### 3. MongoDB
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

### 4. Neo4j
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

### 5. Apache CouchDB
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

### 6. OrientDB
- A **multi-model** database: **graph, document, object and key-value** in one engine.
- Several models can be **used together in one database**.
- Written in **Java**; records are linked **directly** to each other (like a graph).
- Comes with tools for **security**, **reliability**, **querying** and **graph visualisation**.

### 7. Riak (Riak KV)
- A **distributed key-value** database focused on **high availability** and **resilience**.
- Uses a **key-value** model for large data.
- Keeps data **available** even when hardware fails (Dynamo-style design; my addition).
- Aims for **easy scaling** and **simple operations**, and still offers richer querying (secondary indexes, search).
- Can connect to **Apache Spark** for real-time analysis.

### 8. Redis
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

### 9. RavenDB
- A **document** database that mixes NoSQL flexibility with **relational-style** guarantees.
- Supports **ACID transactions** and can **run beside existing SQL databases**.
- **Scales by adding nodes** as traffic grows.
- Runs **on-premises** or as a **cloud service** on **AWS and Azure**.

### 10. Hypertable
- An open-source database modelled on Google's **Bigtable**, aimed at **massive scale**.
- Written in **C++**.
- Runs on **Linux and macOS**.
- Keeps data **sorted by primary key** (not hashed), which makes range scans fast.
- Focuses on **efficiency, scalability and low cost** per query.
- Note (my addition): the project is no longer actively developed; today people use HBase, Cassandra or ScyllaDB for this role.

### How to choose (my addition)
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

### One line to remember
Design NoSQL **around your queries** (Workbench), **merge many sources** carefully (integration DBs), beat Big Data with **scale-out, replication and sharding**, and choose the open-source engine whose **data model fits the problem**.

### Practice questions
1. Why does NoSQL Workbench ask you to list access patterns before you create keys?
<details><summary>Answer</summary>

In DynamoDB the partition key and sort key decide which queries are cheap. A `Query` can only use the key (or a GSI key). If you choose keys before you know the questions, some questions will need a slow, costly `Scan`. So you list the access patterns first, then pick PK, SK and GSIs that serve each one.
</details>

2. Name the six steps of an integration database and one challenge it faces.
<details><summary>Answer</summary>

Extract, transform, integrate, store, access, analyse and report. Challenges: data quality problems, duplicate data, and security/privacy of one big shared store.
</details>

3. How do replication and sharding help with different Big Data problems?
<details><summary>Answer</summary>

**Replication** copies the same data to several servers. It gives availability and fault tolerance, and can spread reads. **Sharding** splits different data across servers. It gives storage and write capacity beyond one machine. Real clusters use both: every shard is itself a replica set.
</details>

4. Which open-source database would you choose for a friend-recommendation feature, and why?
<details><summary>Answer</summary>

**Neo4j** (or another graph DB). Friend-of-friend queries are paths through relationships. A graph database stores direct links between nodes, so it follows them quickly without the many self-joins a relational database would need.
</details>
