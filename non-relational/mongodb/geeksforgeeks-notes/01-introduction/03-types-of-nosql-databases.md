# Types of NoSQL Databases
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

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

## 1. Document-based databases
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

## 2. Key-value stores
A **key-value store** keeps simple **key → value** pairs. You give the key and get the value back, very fast.

- Every **key is unique** and points to exactly one value.
- The **value** can be simple (a number, a string) or a complex object (a JSON blob).
- There is **no enforced schema**, no relationships and no SQL-style querying. You usually read **by key only**.

| Database | Typical use |
|---|---|
| **Redis** | caching, real-time leaderboards, session storage |
| **Memcached** | very fast in-memory cache |
| **Amazon DynamoDB** | scalable cloud applications |

## 3. Column-oriented (column-family) databases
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

## 4. Graph-based databases
A **graph database** stores data as **nodes** (things) and **relationships / edges** (links between things). It is the best fit when the **connections** matter most.

- Used where relationships are the main question: **social networks**, **fraud detection**, recommendations.
- The schema is **flexible or optional**. It is not completely schema-less: nodes have labels and edges have types.
- It **walks (traverses) relationships** directly instead of doing joins.

| Database | Typical use |
|---|---|
| **Neo4j** | fraud detection, social networks |
| **Amazon Neptune** | knowledge graphs, AI recommendations |
| **ArangoDB** | multi-model database, cybersecurity |

## Demo: MongoDB can imitate two other types (my addition)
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

## Summary table (my addition)
| Type | Stores data as | Best for | Weak at |
|---|---|---|---|
| Document | JSON/BSON documents | most apps, catalogues, profiles | very join-heavy data |
| Key-value | key → value | cache, sessions, counters | searching by value |
| Column-family | rows with column families | huge write volume, time series, analytics | ad-hoc queries, joins |
| Graph | nodes + edges | relationships, paths, fraud rings | bulk aggregation over everything |

Each type has its own advantages, which is why NoSQL is popular for **big data**, **real-time analytics**, **cloud computing** and **distributed systems**.

One line to remember: **document = objects, key-value = lookup by key, column = read few columns of huge data, graph = follow relationships.**

---
← [Introduction to NoSQL](02-introduction-to-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [MongoDB: An Introduction](04-mongodb-an-introduction.md) →
