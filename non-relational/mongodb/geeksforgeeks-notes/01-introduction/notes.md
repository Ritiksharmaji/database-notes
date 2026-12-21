# Introduction to NoSQL and MongoDB
> Source topics: GeeksforGeeks MongoDB tutorial, section 1. Notes are in my own words.

This section answers three questions: **what NoSQL is**, **what MongoDB is and how it works inside**, and **how MongoDB compares with a relational database** (RDBMS in general, and MySQL in particular).

| Topic | What you learn |
|---|---|
| Hello World + why MongoDB | your first document, and reasons to learn it (my addition) |
| Introduction to NoSQL | the idea, features, popular databases, applications, challenges |
| Types of NoSQL databases | document, key-value, column, graph |
| MongoDB introduction | document structure, sharded cluster, CRUD, features, uses, drivers |
| How MongoDB works | drivers, shell, storage engine, application layer, data layer, data flow |
| RDBMS vs MongoDB | features of each, trade-off, 16-point comparison |
| MongoDB vs MySQL | features, use cases, 11-point comparison |

**How to read the examples.** Every ```javascript block is a mongosh script. It drops its own collections, inserts its own data and prints the results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed. I write documents on one line to save space; `printjson()` spreads them over several lines, but the values are the same. (my addition)

## ===== Hello World in MongoDB (my addition) =====
In SQL, the first program is usually `SELECT 'Hello World';`. In MongoDB, the "hello world" is: **put one document in a collection and read it back**.

```javascript
db.greetings.drop();

// 1. insert one document (the collection is created automatically)
db.greetings.insertOne({ _id: 1, message: "Hello World", from: "Asha" });

// 2. read it back
printjson(db.greetings.findOne({ _id: 1 }));
// result: { _id: 1, message: 'Hello World', from: 'Asha' }

// 3. read only the message
print(db.greetings.findOne({ _id: 1 }).message);
// result: Hello World
```

What happened:
1. `db` is the **current database**. `greetings` is a **collection** (like a table).
2. `insertOne()` stored one **document** (like a row, but written as a JSON-like object).
3. We never ran `CREATE TABLE`. MongoDB **creates the collection on the first insert**.
4. `findOne()` returns one matching document as a normal JavaScript object, so `.message` works.

### Why learn MongoDB? (my addition)
- **Most popular document database.** It is used in many job descriptions, especially for **MERN / MEAN** stacks (MongoDB, Express, React/Angular, Node).
- **Data looks like your code.** A document is basically a JSON object, so a JavaScript or Java object maps to it directly, with no ORM table mapping.
- **Flexible schema.** You can add a new field tomorrow without an `ALTER TABLE` on millions of rows.
- **Scales out.** Replication (copies) and sharding (splitting data across servers) are built in.
- **Rich queries.** Filters, indexes, a powerful aggregation pipeline, text search, geospatial queries, and ACID transactions.
- **Free to start.** Community Server runs locally, and MongoDB Atlas has a free cloud tier (M0).
- **Good contrast with SQL.** Learning both helps you choose the right tool and answer "SQL vs NoSQL" interview questions.

One line to remember: **a MongoDB "hello world" is one `insertOne()` and one `findOne()`; collections appear on the first insert.**

## ===== Introduction to NoSQL =====
**NoSQL** means "**Not only SQL**". A NoSQL database stores data **without the classic table model** of rows and fixed columns. Instead it uses other models: documents, key-value pairs, wide columns or graphs.

Main ideas:
- It handles **big amounts** of data of every shape: **structured** (fixed fields), **semi-structured** (JSON, XML) and **unstructured** (text, logs, media metadata).
- It is built for **cloud** and **distributed** systems: many servers work together. It is often run with container tools like **Docker** and **Kubernetes**, and some NoSQL systems (for example **Apache Cassandra**) are distributed by design.
- Busy applications with **many users at the same time** use it: social media, online shops, games, real-time analytics.
- It is often **faster for common reads** because related data is stored **together**, so the database does fewer or no expensive **JOINs**.

There are **four main types** of NoSQL databases: **key-value**, **document**, **column-family** (wide-column) and **graph**. Each one fits a different way of storing and reading data. They are covered in the next topic.

```
              Databases
             /         \
     Relational (SQL)    NoSQL ("not only SQL")
     tables, rows,        /     |       |      \
     fixed schema    Document Key-Value Column  Graph
                     MongoDB   Redis   Cassandra Neo4j
```

### Example: products with different attributes
An online shop sells a **T-shirt** and a **laptop**. A T-shirt has a colour and a size. A laptop has RAM and storage.

**In one SQL table**, every product must have every column, so many cells stay empty (`NULL`):

| product_id | name | colour | size | ram | storage |
|---|---|---|---|---|---|
| 201 | Cotton T-shirt | Black | L | NULL | NULL |
| 202 | Laptop | NULL | NULL | 16 GB | 512 GB |

**In a document database**, each product stores **only the fields it needs**:

```javascript
db.products.drop();

db.products.insertMany([
  { _id: 201, name: "Cotton T-shirt", colour: "Black", size: "L" },
  { _id: 202, name: "Laptop", ram: "16 GB", storage: "512 GB" }
]);

printjson(db.products.find().toArray());
// result: [
//   { _id: 201, name: 'Cotton T-shirt', colour: 'Black', size: 'L' },
//   { _id: 202, name: 'Laptop', ram: '16 GB', storage: '512 GB' }
// ]

// find only products that HAVE a ram field
printjson(db.products.find({ ram: { $exists: true } }, { name: 1 }).toArray());
// result: [ { _id: 202, name: 'Laptop' } ]
```

No empty columns and no schema change. Each document is shaped like the real thing it describes. That is the **flexibility** NoSQL is known for.

### Features of NoSQL
1. **Horizontal scalability** — to handle more data or traffic, you **add more servers** (scale **out**), instead of buying one bigger server (scale **up**).
2. **Distributed data storage** — data is spread over a **cluster** of machines, so the system stays available even when it is very large.
3. **Multiple data models** — document, key-value, column-family and graph. You choose the model that fits the data.
4. **High availability** — data is **replicated** (copied) to several nodes. If one node dies, another takes over automatically (**automatic failover**).
5. **Fault tolerance** — the system **detects** a failed node and keeps answering requests from the **copies** on other nodes.

```
 Scale UP (vertical, typical RDBMS)      Scale OUT (horizontal, typical NoSQL)

   +--------+       +============+        +----+   +----+   +----+   +----+
   | server | --->  | BIG server |        | S1 | + | S2 | + | S3 | + | S4 | ...
   +--------+       +============+        +----+   +----+   +----+   +----+
   more CPU / RAM in one box              more boxes, data split between them
```

### Popular NoSQL databases
| Database | Type |
|---|---|
| **MongoDB** | document |
| **CouchDB** | document |
| **Couchbase** | document (with key-value features) |
| **Redis** | key-value (in-memory) |
| **Amazon DynamoDB** | key-value / document (cloud) |
| **Apache Cassandra** | wide-column |
| **Apache HBase** | wide-column (Hadoop) |
| **Google Cloud Bigtable** | wide-column (cloud) |
| **Neo4j** | graph |
| **Azure Cosmos DB** | multi-model (cloud) |

(The "Type" column is my addition; the page only lists the names.)

### Applications of NoSQL
- **Content management systems (CMS)** — articles, images, videos and their metadata. Every content type has different fields, so a flexible model fits.
- **Internet of Things (IoT)** — thousands of sensors send readings every second. NoSQL can absorb this **high write rate**.
- **Caching and session management** — very fast (low-latency) storage for login sessions, auth tokens and data that is read again and again.
- **Big data processing** — store and process huge data sets coming from distributed apps and analytics platforms.

### Challenges of NoSQL
- **No standard language.** SQL works (mostly) the same in every RDBMS. Each NoSQL database has its **own query language/API**, so skills do not transfer directly.
- **Complex queries are weaker.** Joins and multi-table style queries are **less efficient** or less powerful than in SQL.
- **Harder to manage.** A distributed cluster (many nodes, replication, sharding) is more complex to run and debug than a single server.

One line to remember: **NoSQL trades the fixed table schema and easy joins for flexible models and easy horizontal scaling.**

## ===== Types of NoSQL Databases =====
NoSQL databases are grouped by **how they store and organise data**. Each type fits certain data shapes and access patterns, and each has different strengths in scalability, speed and the way you read data. There are **four main types**.

```
 1. DOCUMENT                       2. KEY-VALUE
 { _id: 1,                          "session:asha"  -> "{cart:[...]}"
   name: "Asha",                    "rank:game1"    -> 9850
   skills: ["SQL","Java"] }         "otp:ravi"      -> "482911"

 3. COLUMN-FAMILY (wide column)     4. GRAPH
 row key | profile:name | stats:..   (Asha)--FOLLOWS-->(Ravi)
 asha    | Asha         | 120          |                 |
 ravi    | Ravi         | 98         LIKES            FRIEND_OF
 (columns grouped in families,         v                 v
  stored and read by column)        (Post 7)          (Neha)
```

### 1. Document-based databases
A **document database** stores each record as a **document** (JSON, **BSON** or **XML**). The schema is flexible, and the way you query matches the way your application already thinks about its data.

- Data is stored as **JSON / BSON / XML documents**, not in tables.
- A document looks like an **object in your program**, so there is little translation between code and database.
- Related documents are grouped into **collections**.
- The schema is **flexible**: documents in the same collection may have different fields.

| Database | Typical use |
|---|---|
| **MongoDB** | content management, product catalogues, user profiles |
| **CouchDB** | apps that work offline, syncing data with mobile devices |
| **Firebase Firestore** | real-time apps, chat apps |

### 2. Key-value stores
A **key-value store** keeps simple **key → value** pairs. You give the key and get the value back, very fast.

- Every **key is unique** and points to exactly one value.
- The **value** can be simple (a number, a string) or a complex object (a JSON blob).
- There is **no enforced schema**, no relationships and no SQL-style querying. You usually read **by key only**.

| Database | Typical use |
|---|---|
| **Redis** | caching, real-time leaderboards, session storage |
| **Memcached** | very fast in-memory cache |
| **Amazon DynamoDB** | scalable cloud applications |

### 3. Column-oriented (column-family) databases
A **column-oriented** database stores data **by column** instead of by row. This makes analytics and large scans fast.

- A query reads **only the columns it needs**, so it uses less memory and disk I/O.
- It is optimised for **read-heavy analytical queries** and large-scale processing.
- It fits **big data** and **distributed** systems.

| Database | Typical use |
|---|---|
| **Apache Cassandra** | real-time analytics, IoT |
| **Google Bigtable** | large-scale machine learning, time-series data |
| **HBase** | the Hadoop ecosystem, distributed storage |

Small note (my addition): "column-family / wide-column" stores (Cassandra, HBase, Bigtable) and "columnar analytics" engines (like ClickHouse or Redshift) are related but not the same. Both group data by column, but wide-column stores are mainly about **flexible rows with many columns** spread over a cluster.

### 4. Graph-based databases
A **graph database** stores data as **nodes** (things) and **relationships / edges** (links between things). It is the best fit when the **connections** matter most.

- Used where relationships are the main question: **social networks**, **fraud detection**, recommendations.
- The schema is **flexible or optional**. It is not completely schema-less: nodes have labels and edges have types.
- It **walks (traverses) relationships** directly instead of doing joins.

| Database | Typical use |
|---|---|
| **Neo4j** | fraud detection, social networks |
| **Amazon Neptune** | knowledge graphs, AI recommendations |
| **ArangoDB** | multi-model database, cybersecurity |

### Demo: MongoDB can imitate two other types (my addition)
MongoDB is a document database, but it can behave like a **key-value store** (read by `_id`) and can walk simple **graphs** with `$graphLookup`.

```javascript
db.sessions.drop();
db.follows.drop();

// --- key-value style: the key is _id, the value is the rest ---
db.sessions.insertOne({ _id: "session:asha", cart: ["pen", "notebook"], loggedIn: true });
printjson(db.sessions.findOne({ _id: "session:asha" }));
// result: { _id: 'session:asha', cart: [ 'pen', 'notebook' ], loggedIn: true }

// --- graph style: who can Asha reach through "follows" links? ---
db.follows.insertMany([
  { _id: "Asha",  follows: "Ravi" },
  { _id: "Ravi",  follows: "Neha" },
  { _id: "Neha",  follows: "Karan" },
  { _id: "Karan", follows: null }
]);
printjson(db.follows.aggregate([
  { $match: { _id: "Asha" } },
  { $graphLookup: {
      from: "follows", startWith: "$follows",
      connectFromField: "follows", connectToField: "_id",
      as: "chain", depthField: "hops"
  } },
  { $project: { reach: { $sortArray: { input: { $map: { input: "$chain", in: { who: "$$this._id", hops: "$$this.hops" } } }, sortBy: { hops: 1 } } } } }
]).toArray());
// result: [ { _id: 'Asha', reach: [ { who: 'Ravi', hops: Long('0') }, { who: 'Neha', hops: Long('1') }, { who: 'Karan', hops: Long('2') } ] } ]
```

For deep or heavy graph work, a real graph database (Neo4j) is still the better tool.

### Summary table (my addition)
| Type | Stores data as | Best for | Weak at |
|---|---|---|---|
| Document | JSON/BSON documents | most apps, catalogues, profiles | very join-heavy data |
| Key-value | key → value | cache, sessions, counters | searching by value |
| Column-family | rows with column families | huge write volume, time series, analytics | ad-hoc queries, joins |
| Graph | nodes + edges | relationships, paths, fraud rings | bulk aggregation over everything |

Each type has its own advantages, which is why NoSQL is popular for **big data**, **real-time analytics**, **cloud computing** and **distributed systems**.

One line to remember: **document = objects, key-value = lookup by key, column = read few columns of huge data, graph = follow relationships.**

## ===== MongoDB: An Introduction =====
**MongoDB** is a **document-oriented NoSQL database**. It stores data as flexible documents in **BSON** (Binary JSON) format, which makes saving and reading data fast.

**Licence note:** MongoDB Community Server uses the **SSPL** (Server Side Public License). The **Open Source Initiative (OSI)** does **not** accept SSPL as an open-source licence, because it puts extra conditions on companies that offer MongoDB as a cloud service. So people call it "source-available" rather than strictly "open source".

```
   MongoDB world, from big to small

   Server (mongod)
     └── Database          e.g. school
           └── Collection  e.g. courses        (like a table)
                 └── Document { ... }           (like a row)
                       └── Field: value         (like a column + its value)
```

### A simple MongoDB document
Here is one document that describes an online course:

```javascript
db.courses.drop();

db.courses.insertOne({
  _id: 1,
  title: "MongoDB for Beginners",
  instructor: "Ravi Kumar",
  url: "https://example.com/courses/mongodb",
  tags: ["NoSQL", "Database", "Beginner"],
  published: true,
  enrolled: 1250
});

printjson(db.courses.findOne({ _id: 1 }));
// result: { _id: 1, title: 'MongoDB for Beginners', instructor: 'Ravi Kumar', url: 'https://example.com/courses/mongodb',
//           tags: [ 'NoSQL', 'Database', 'Beginner' ], published: true, enrolled: 1250 }
```

| Field | Type | Meaning |
|---|---|---|
| `_id` | number here | the **unique identifier** of the document (primary key) |
| `title`, `instructor`, `url` | string | text values |
| `tags` | array of strings | several values in one field |
| `published` | boolean | `true` / `false` |
| `enrolled` | number | a count (how many students joined) |

### Working of MongoDB (sharded cluster)
When MongoDB runs as a **sharded cluster** (data split across many servers), these parts work together:

```
            +---------------------+
            | Client application  |   (your Node/Java/Python app)
            +----------+----------+
                       | read / write requests
                       v
            +---------------------+        +---------------------------+
            |  mongos (router)    | <----> | Config servers            |
            |  decides which shard|        | (metadata: which shard    |
            +----+-----------+----+        |  holds which data range)  |
                 |           |             +---------------------------+
        +--------v---+   +---v--------+
        |  Shard A   |   |  Shard B   |     each shard = a replica set
        | +--------+ |   | +--------+ |
        | |PRIMARY | |   | |PRIMARY | |  <- all writes go here
        | +---+----+ |   | +---+----+ |
        |   copy|    |   |   copy|    |
        | +---v----+ |   | +---v----+ |
        | |SECONDARY| |  | |SECONDARY| | <- copies; can serve reads
        | +--------+ |   | +--------+ |
        +------------+   +------------+
```

- **Client application** — sends read and write requests.
- **Query router (`mongos`)** — receives each request and works out **which shard(s)** must handle it.
- **Config servers** — store the cluster **metadata**, such as which shard owns which range of data.
- **Shards** — the data is split **horizontally** across shards. Each shard is a **replica set**.
- **Primary node** — inside a replica set, the primary accepts **all writes**.
- **Secondary nodes** — keep **copies** of the primary's data. They give **high availability** (one can become primary if the primary fails) and can serve **reads**.

You can see a real (one-member) replica set on my machine (my addition):

```javascript
// replset
const s = rs.status();
print("set name:", s.set, "| members:", s.members.length, "| this node:", s.members[0].stateStr);
// result: set name: rs0 | members: 1 | this node: PRIMARY
print(db.hello().isWritablePrimary);
// result: true
```

### CRUD operations
**CRUD** = the four basic things you do with data:

| Letter | Operation | MongoDB methods | SQL (my addition) |
|---|---|---|---|
| C | **Create** (insert) | `insertOne()`, `insertMany()` | `INSERT` |
| R | **Read** (find) | `find()`, `findOne()` | `SELECT` |
| U | **Update** | `updateOne()`, `updateMany()`, `replaceOne()` | `UPDATE` |
| D | **Delete** | `deleteOne()`, `deleteMany()` | `DELETE` |

```javascript
db.students.drop();

// Create
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 74 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 91 }
]);

// Read: students from Pune
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Update: Ravi's marks become 79
printjson(db.students.updateOne({ name: "Ravi" }, { $set: { marks: 79 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Delete: remove Neha
printjson(db.students.deleteOne({ name: "Neha" }));
// result: { acknowledged: true, deletedCount: 1 }

printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', city: 'Pune', marks: 82 }, { _id: 2, name: 'Ravi', city: 'Delhi', marks: 79 } ]
```

### Features of the MongoDB database
- **Document oriented** — related data lives **together in one document** (for example an order and its items), instead of being split into many tables.
- **Indexing** — indexes let MongoDB find matching documents **without scanning the whole collection**. This matters a lot when the collection is large.
- **Scalability** — **sharding** spreads data over many servers, and you can add new machines when you need more capacity.
- **Replication and high availability** — several **copies** of the data on different servers give **redundancy** and **fault tolerance**.
- **Aggregation** — summarise data, like SQL `GROUP BY`, with operators such as `$sum`, `$avg`, `$min` and `$max`.

Indexing and aggregation in action (my addition):

```javascript
db.orders.drop();

db.orders.insertMany([
  { _id: 1, customer: "Asha",  amount: 500 },
  { _id: 2, customer: "Ravi",  amount: 300 },
  { _id: 3, customer: "Asha",  amount: 700 },
  { _id: 4, customer: "Karan", amount: 200 }
]);

// Aggregation: total, average, min and max per customer (like GROUP BY)
printjson(db.orders.aggregate([
  { $group: { _id: "$customer", total: { $sum: "$amount" }, avg: { $avg: "$amount" },
              min: { $min: "$amount" }, max: { $max: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [
//   { _id: 'Asha',  total: 1200, avg: 600, min: 500, max: 700 },
//   { _id: 'Karan', total: 200,  avg: 200, min: 200, max: 200 },
//   { _id: 'Ravi',  total: 300,  avg: 300, min: 300, max: 300 }
// ]

// Indexing: without an index the plan is a collection scan; with one it is an index scan
print(db.orders.find({ customer: "Asha" }).explain().queryPlanner.winningPlan.stage);
// result: COLLSCAN
db.orders.createIndex({ customer: 1 });
const plan = db.orders.find({ customer: "Asha" }).explain().queryPlanner.winningPlan;
print(plan.stage, "->", plan.inputStage.stage);
// result: FETCH -> IXSCAN
```

`COLLSCAN` = read every document. `IXSCAN` = use the index to jump to the matching ones.

### Real-world applications of MongoDB
- **Websites and apps** — online shops keep **product catalogues**, **user profiles** and **order history**.
- **Real-time analytics** — companies watch user activity and sales **as they happen**, for example which product is selling most during a festival sale.
- **Content management and personalisation** — manage changing content and give **personal suggestions**, for example recommending films based on what a user watched.
- **Big data and IoT** — store large amounts of loosely structured data from **sensors**, **logs** and **social feeds**.

### Language support (official drivers)
MongoDB has official **drivers** (client libraries) for many languages, including:
**C, C++, C#, Go, Java, Node.js, Perl, PHP, Python, Ruby, Rust, Scala** and **Erlang**. (Some older ones, like Perl, are now community-maintained rather than official. — my addition)

**Note:** unlike a relational database, MongoDB **does not force a fixed schema**. This makes it easy to change the data shape as the application changes. (You can still add rules with **schema validation** if you want them. — my addition)

One line to remember: **MongoDB = BSON documents in collections, with indexes, aggregation, replica sets for safety and sharding for scale.**

## ===== How MongoDB Works =====
MongoDB is a **document-oriented NoSQL** database. It stores data as **BSON** documents with a **flexible schema**.
- It uses a **document model** instead of tables.
- The schema can change with the data (**dynamic** data).
- It can handle **large volumes** of data and **scale** well.

### 1. Components of MongoDB
Several parts work together to store, manage and fetch data, even across many machines.

#### 1.1 Drivers
**Drivers** are **client libraries**. Your application uses a driver to **connect** to MongoDB and talk to it through an API in your own language.
- They give you classes and methods to send queries and receive results.
- There are drivers for many languages, and they are easy to plug into an application.
- Popular drivers: **C, C++, C#, .NET, Go, Java, Node.js, PHP, Python, Ruby, Scala, Swift**, and **Mongoid** (a Ruby ODM built on the Ruby driver).

Example: the same query from a Node.js app (my addition; app code, not a mongosh script):

```javascript
// no-run
// Node.js app code using the official "mongodb" driver
const { MongoClient } = require("mongodb");

async function main() {
  const client = new MongoClient("mongodb://127.0.0.1:27017");
  await client.connect();
  const students = client.db("school").collection("students");
  const asha = await students.findOne({ name: "Asha" });
  console.log(asha);
  await client.close();
}
main();
```

#### 1.2 MongoDB Shell
The **MongoDB Shell (`mongosh`)** is an **interactive command-line tool** that understands **JavaScript**.
- You type queries and updates and see the answer immediately.
- You also do **admin work** with it: check server status, create users, manage indexes. Backups and restores are done with companion tools such as `mongodump` / `mongorestore` that you run from the terminal. (my addition — clarifies which tool does what)
- A shell is a **CLI** (command-line interface); **Compass** is the **GUI** (graphical) alternative.

#### 1.3 Storage engine
The **storage engine** is the part that decides **how data is written to and read from memory and disk**.
- It does the **low-level reads and writes**. It does **not** parse queries or run business logic. That is the server's job.
- The **default** storage engine is **WiredTiger**.
- MongoDB mainly uses WiredTiger. Other engines exist only for special cases.

| Storage engine | What it does | Use it for |
|---|---|---|
| **WiredTiger** | default engine; **document-level concurrency** (two writers can change different documents at the same time) and **compression** | almost every application, including high-performance and write-heavy ones |
| **In-Memory** | keeps all data **in RAM** for very fast access; data is **lost on restart** | caching, real-time low-latency apps (Enterprise edition — my addition) |

Check which engine your server uses (my addition):

```javascript
print(db.serverStatus().storageEngine.name);
// result: wiredTiger
```

### 2. Working of MongoDB: two layers
MongoDB work happens in two layers: the **application layer** and the **data layer**.

```
 +------------------------- APPLICATION LAYER (abstraction layer) ---------------+
 |                                                                               |
 |   Frontend (web page / mobile app)  ---request--->  Backend (server code)     |
 |   what the user sees and clicks      <--response---  business logic + driver  |
 |                                                                               |
 +---------------------------------------------|---------------------------------+
                                               | driver / mongosh sends query
 +------------------------------ DATA LAYER ---v---------------------------------+
 |                                                                               |
 |    MongoDB server (mongod)  --->  Storage engine (WiredTiger)                 |
 |    understands the query          reads/writes:  RAM (cache, fast)           |
 |                                                  Disk (data files, durable)   |
 +-------------------------------------------------------------------------------+
```

#### 2.1 Application layer
Also called the **abstraction layer**. It sits between the **user** and MongoDB.
- **Frontend** — the web or mobile app that users see and use.
- **Backend** — the server that runs the **business logic** and talks to MongoDB using **drivers** or the **shell**.
- The frontend sends a request to the backend; the backend processes it and talks to the MongoDB server.

#### 2.2 Data layer
This layer **stores and processes** the data.
- **MongoDB server** — receives queries from the application layer and passes the work to the storage engine.
- **Storage engine** — does the actual **reading and writing** in **memory** and on **disk**.
- **Note:** reading from **RAM is much faster** than reading from disk. So MongoDB keeps **frequently used data in memory** (the WiredTiger cache) and uses the disk for **long-term** storage.

### 3. MongoDB data flow
1. **User interaction** — the user does something in the frontend (for example clicks "My orders").
2. **Backend processing** — the backend receives the request and sends a query to MongoDB through a driver (or the shell).
3. **MongoDB server** — the server analyses the query and decides what data operations are needed (which index, which documents).
4. **Storage engine** — the engine reads or writes the data in memory or on disk.
5. **Response** — the result goes back: MongoDB → backend → frontend → user.

```
 User --1--> Frontend --2--> Backend --(driver)--> mongod --3--> Storage engine
  ^                                                                  | 4
  +-----------5---- Frontend <------- Backend <------- mongod <------+
```

One line to remember: **app → driver → mongod (query) → WiredTiger (RAM + disk) → back the same way.**

## ===== Difference between RDBMS and MongoDB =====
**RDBMS** (MySQL, PostgreSQL, Oracle) and **MongoDB** are both very popular, but they differ in their **data model** and in **how they scale**.
- RDBMS uses **tables** (relational model).
- MongoDB uses **documents** (NoSQL document model).
- RDBMS focuses on a **fixed schema** and **relationships** between tables.
- MongoDB focuses on a **flexible schema** and **horizontal scaling**.

### 1. MongoDB
MongoDB is a **document-oriented NoSQL database** (source-available, see the licence note above) built for **scalable, high-volume** storage in modern applications.
- Stores data in **BSON** (Binary JSON).
- Uses a **non-relational**, document-based model.
- Supports a **schema-less / flexible** structure.
- **Scales horizontally** to handle large data.
- Fits **distributed** and modern applications.

#### 1.1 Features of MongoDB
1. **Multiple servers** — it can run on several servers (a replica set) for **high availability** and **fault tolerance**.
2. **Schema-flexible** — no schema needs to be defined first.
3. **Indexing** — **any field** in a document can be indexed to speed up queries.
4. **Rich object model** — handles complex data: nested objects, arrays, many data types.
5. **High scalability** — scales **horizontally** as data and traffic grow.
6. **Distributed database** — spreads data across machines for large data sets and redundancy.

### 2. RDBMS
An **RDBMS** (Relational Database Management System) stores data in **structured tables** with a **fixed schema**. It is known for **consistency**, **integrity** and **security**.
- Data is in **tables** of **rows** and **columns**.
- A **strict, predefined schema** is enforced.
- Supports **complex relationships** (foreign keys, joins).
- Gives **strong consistency** and **integrity**.
- Examples: **MySQL**, **PostgreSQL**, **Oracle**.
- Ideal for **structured data** with **transactions** (banking, billing).

#### 2.1 Features of RDBMS
1. **Data security** — strong security and access control.
2. **Data integrity** — accuracy and consistency through **constraints** (PRIMARY KEY, FOREIGN KEY, CHECK) and **normalisation**.
3. **ACID compliance** — **A**tomicity, **C**onsistency, **I**solation, **D**urability for every transaction.
4. **Fixed schema** — the structure must be defined **before** inserting data.
5. **Scalability** — usually **vertical** (a bigger server). Horizontal scaling is harder.
6. **Query language** — **SQL**, a standard and very powerful language.

### 3. The trade-off
Each one is strong where the other is weaker:
- **RDBMS** — great for **structured data** with **complex relationships**. It protects **integrity** and offers powerful **SQL** queries.
- **MongoDB** — great **performance**, **scalability** and **flexibility** for modern, **data-heavy** applications.

### 3.1 Comparison picture
The source shows a performance graph. Here is the same idea as a plain-text chart (my own rough summary, not measured numbers):

```
                         RDBMS              MongoDB
 Fixed structure        [##########]       [#####     ]
 Complex joins          [##########]       [#####     ]   ($lookup)
 Schema flexibility     [###       ]       [##########]
 Horizontal scaling     [####      ]       [##########]   (sharding built in)
 Multi-row ACID         [##########]       [########  ]   (since 4.0, with cost)
```

### 4. RDBMS vs MongoDB (detailed table)
| # | Feature | RDBMS | MongoDB |
|---|---|---|---|
| 1 | Database type | relational | non-relational, document-oriented |
| 2 | Data format | tables of rows and columns | JSON-like documents (BSON) |
| 3 | Schema | fixed, defined first | flexible, dynamic |
| 4 | Scaling | **vertical** (more CPU/RAM) | **horizontal** (more servers) |
| 5 | ACID | strong, everywhere | single-document always; **multi-document transactions** since 4.0 |
| 6 | Joins | full, complex joins | `$lookup` (less powerful than SQL joins) |
| 7 | Storage model | row-based | document-based |
| 8 | Very large distributed data | usually slower to spread out | built to spread out, so usually faster at this |
| 9 | Security | strong | strong (auth, roles, TLS, encryption) |
| 10 | Query language | SQL | MongoDB Query Language (JSON-like) |
| 11 | Schema changes | harder (`ALTER TABLE`) | easy (just write the new field) |
| 12 | Indexing | B-tree and other types on columns | indexes on **any field**, including nested fields and arrays |
| 13 | Best for | structured data, clear relationships | semi-structured or unstructured data |
| 14 | Backup and recovery | often set up by hand | automated options (especially in Atlas) |
| 15 | Deployment | on-premises or cloud | cloud-native, multi-cloud (Atlas) |
| 16 | Ideal use case | transactional systems | high scale and big data |

A fair note (my addition): rows 12 and 14 in the source are too one-sided. Modern RDBMSs also have many index types (PostgreSQL has B-tree, hash, GIN, GiST, BRIN), and managed cloud RDBMSs (RDS, Cloud SQL) have automated backups too.

### SQL ↔ MongoDB words and queries (my addition)
| SQL / RDBMS | MongoDB |
|---|---|
| database | database |
| table | collection |
| row | document |
| column | field |
| primary key | `_id` |
| `SELECT * FROM students WHERE city = 'Pune'` | `db.students.find({ city: "Pune" })` |
| `SELECT name FROM students` | `db.students.find({}, { name: 1, _id: 0 })` |
| `GROUP BY` | `$group` |
| `JOIN` | `$lookup` (or embed the data) |
| `INSERT` / `UPDATE` / `DELETE` | `insertOne` / `updateOne` / `deleteOne` |

A `JOIN` in SQL and the same thing with `$lookup`:

```sql
-- no-run
SELECT s.name, c.title
FROM enrollments e
JOIN students s ON s.id = e.student_id
JOIN courses  c ON c.id = e.course_id
WHERE s.name = 'Asha';
```

```javascript
db.students.drop();
db.enrollments.drop();

db.students.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.enrollments.insertMany([
  { _id: 10, student_id: 1, course: "Java" },
  { _id: 11, student_id: 1, course: "MongoDB" },
  { _id: 12, student_id: 2, course: "SQL" }
]);

printjson(db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "enrollments", localField: "_id", foreignField: "student_id", as: "enrolled" } },
  { $project: { _id: 0, name: 1, courses: "$enrolled.course" } }
]).toArray());
// result: [ { name: 'Asha', courses: [ 'Java', 'MongoDB' ] } ]
```

One line to remember: **RDBMS = fixed tables, joins, scale up; MongoDB = flexible documents, embedding, scale out.**

## ===== MongoDB vs MySQL =====
**MongoDB** is designed for **flexibility and scale**. **MySQL** is designed for **structured data and relational integrity**.
1. MongoDB is **NoSQL**, schema-flexible and highly scalable. It suits **unstructured or semi-structured** data.
2. MySQL is **relational** and schema-based. It suits **structured** data with complex relationships.
3. Both are used in modern applications. The right choice depends on the **use case** and on how much you need to **scale**.

### 1. MongoDB
MongoDB is a NoSQL **document database** that stores flexible, JSON-like **BSON** data. It is built for large applications whose schema keeps changing.

#### Features of MongoDB
1. **Flexible schema** — the structure can change without breaking existing data.
2. **Scalability** — horizontal scaling with **sharding**.
3. **High availability** — **replica sets** give fault tolerance.
4. **Document-oriented** — data is stored as **BSON documents**.
5. **Indexing** — many index types: **compound**, **text**, **geospatial**, **hashed** (and more).
6. **Aggregation** — the aggregation pipeline processes and transforms data.
7. **ACID transactions** — **multi-document ACID transactions** in modern versions (4.0+ on replica sets, 4.2+ on sharded clusters — my addition).

#### Use cases of MongoDB
- real-time analytics
- big data applications
- content management systems
- IoT applications
- mobile apps that must scale quickly

### 2. MySQL
**MySQL** is an open-source **relational database** (RDBMS). It uses **SQL** to manage structured data in **tables** with a **predefined schema**.

#### Features of MySQL
1. **Structured data** — rows and columns with a fixed schema.
2. **ACID compliance** — transactions are atomic, consistent, isolated and durable (with the InnoDB engine — my addition).
3. **Joins** — complex queries that combine many tables.
4. **Replication** — **source-replica** replication for high availability and read scaling.
5. **Indexing** — **primary**, **secondary** (normal) and **full-text** indexes.
6. **SQL queries** — familiar to every developer who knows relational databases.

#### Use cases of MySQL
- e-commerce platforms
- banking and financial applications
- **CRM** systems (customer relationship management)
- **ERP** systems (enterprise resource planning)

### 3. Difference between MongoDB and MySQL
| Point | MongoDB | MySQL |
|---|---|---|
| Type | document-oriented NoSQL | relational SQL |
| Data model | collections of documents, flexible schema | tables of rows |
| Query language | **MQL** (MongoDB Query Language) | **SQL** |
| Scaling | horizontal, by **sharding** | mainly vertical (read replicas for reads) |
| Performance | strong for large, simple-access data sets | excellent for complex queries and joins |
| Consistency | **tunable**: strong on the primary by default; reads from secondaries can be **eventually consistent** | strong consistency, ACID |
| Schema | dynamic, schema-less | fixed, predefined tables |
| Transactions | multi-document ACID transactions | full ACID multi-row transactions |
| Best fit | big data, real-time analytics | enterprise and transactional systems |
| Index types | single, compound, multikey, text, geospatial, **hashed**, wildcard | primary, unique, normal, **full-text**, spatial |
| Data | unstructured / semi-structured | structured |

Note on the "Consistency" row (my addition): the source simply says MongoDB is "eventually consistent". That is only half true. Reads and writes on the **primary** are strongly consistent by default. You choose how strict to be with **read concern** and **write concern**. Only reads from **secondaries** may see slightly old data.

Seeing "tunable consistency" with read and write concern on the replica set (my addition):

```javascript
// replset
db.accounts.drop();

// write concern "majority": wait until most members have the write
printjson(db.accounts.insertOne({ _id: 1, owner: "Karan", balance: 1000 }, { writeConcern: { w: "majority" } }));
// result: { acknowledged: true, insertedId: 1 }

// read concern "majority": only return data that most members have
printjson(db.accounts.find({ _id: 1 }).readConcern("majority").toArray());
// result: [ { _id: 1, owner: 'Karan', balance: 1000 } ]
```

### Which one should I pick? (my addition)
| If your app… | Pick |
|---|---|
| has money, stock, bookings with many related tables | MySQL / PostgreSQL |
| has data whose shape changes often (catalogue, CMS, profiles) | MongoDB |
| must scale writes across many servers | MongoDB (sharding) |
| needs heavy reporting with many joins | MySQL / PostgreSQL |
| stores events, logs, IoT readings | MongoDB (or a time-series store) |

One line to remember: **MySQL for strict, related, transactional data; MongoDB for flexible, fast-changing, large-scale data.**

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
