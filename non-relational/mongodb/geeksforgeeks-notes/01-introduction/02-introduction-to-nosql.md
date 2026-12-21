# Introduction to NoSQL
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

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

## Example: products with different attributes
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

## Features of NoSQL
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

## Popular NoSQL databases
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

## Applications of NoSQL
- **Content management systems (CMS)** — articles, images, videos and their metadata. Every content type has different fields, so a flexible model fits.
- **Internet of Things (IoT)** — thousands of sensors send readings every second. NoSQL can absorb this **high write rate**.
- **Caching and session management** — very fast (low-latency) storage for login sessions, auth tokens and data that is read again and again.
- **Big data processing** — store and process huge data sets coming from distributed apps and analytics platforms.

## Challenges of NoSQL
- **No standard language.** SQL works (mostly) the same in every RDBMS. Each NoSQL database has its **own query language/API**, so skills do not transfer directly.
- **Complex queries are weaker.** Joins and multi-table style queries are **less efficient** or less powerful than in SQL.
- **Harder to manage.** A distributed cluster (many nodes, replication, sharding) is more complex to run and debug than a single server.

One line to remember: **NoSQL trades the fixed table schema and easy joins for flexible models and easy horizontal scaling.**

---
← [Hello World in MongoDB (my addition)](01-hello-world-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Types of NoSQL Databases](03-types-of-nosql-databases.md) →
