# Introduction to NoSQL
> Part of **NoSQL Basics** (GeeksforGeeks NoSQL tutorial, section 1). Notes are in my own words.

**NoSQL** means "**Not only SQL**". A NoSQL database stores data in some shape **other than** the classic relational table of rows and columns. (my addition: the name is read as "not only SQL", because many NoSQL systems now have SQL-like query languages too)

Key points:
- It can hold **structured**, **semi-structured** and **unstructured** data.
  - Structured: fixed fields, like a bank row (account_no, balance).
  - Semi-structured: has fields, but they can change per record, like JSON. (my addition: examples)
  - Unstructured: no fixed fields at all, like log text, images, sensor bursts. (my addition: examples)
- It is built for **distributed systems** and **cloud platforms**. It fits well with container tools such as **Docker** and **Kubernetes**, and Apache **Cassandra** is a well-known example.
- Busy domains use it: **social media**, **e-commerce**, **gaming** and **real-time analytics**. These have huge data and many users at the same time.
- It is often faster because it **avoids heavy JOINs**. Related data is usually kept together, so one read gets everything.

The **four main types** are:
1. **Key-value** stores
2. **Document** stores
3. **Column-family** (wide-column) stores
4. **Graph** databases

Each type is good for a different storage and access need (details in the next topic).

## Example: products with different attributes
Think of an online shop that sells a **kurta** and a **laptop**. They have very different attributes.

### In a SQL table
All products share **one table**, so the table needs a column for every possible attribute:

```text
products
+-----------+---------+--------+------+--------+---------+
| product_id| name    | colour | size | ram_gb | ssd_gb  |
+-----------+---------+--------+------+--------+---------+
| P1        | Kurta   | Blue   | M    | NULL   | NULL    |
| P2        | Laptop  | NULL   | NULL | 16     | 512     |
+-----------+---------+--------+------+--------+---------+
```

Problem: many cells are **empty (NULL)**. Every new kind of product (books? shoes?) needs **new columns** for every row.

### As NoSQL documents
Each product is its **own document**, and it holds **only the fields it needs**:

```text
{ "product_id": "P1", "name": "Kurta",  "colour": "Blue", "size": "M" }
{ "product_id": "P2", "name": "Laptop", "ram_gb": 16,     "ssd_gb": 512 }
```

No empty cells, and a new product type just brings its own fields.

### Runnable demo in MongoDB (my addition)
Both products live in the **same collection**, with different fields. A query on a field only matches documents that have it.

```javascript
db.products.drop()
db.products.insertMany([
  { _id: "P1", name: "Kurta",  colour: "Blue", size: "M" },
  { _id: "P2", name: "Laptop", ram_gb: 16, ssd_gb: 512 }
])

// all products, each with its own shape
printjson(db.products.find().toArray())
// result:
// [
//   { _id: 'P1', name: 'Kurta', colour: 'Blue', size: 'M' },
//   { _id: 'P2', name: 'Laptop', ram_gb: 16, ssd_gb: 512 }
// ]

// only documents that HAVE ram_gb, with at least 8 GB
printjson(db.products.find({ ram_gb: { $gte: 8 } }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Laptop' } ]

// adding a new product type needs no ALTER TABLE
db.products.insertOne({ _id: "P3", name: "Novel", author: "R. K. Narayan", pages: 220 })
print(db.products.countDocuments())
// result: 3
```

| SQL idea | MongoDB idea (my addition) |
|---|---|
| table | collection |
| row | document |
| column | field |
| `ALTER TABLE ... ADD COLUMN` | not needed, just insert a document with the new field |
| `SELECT name FROM products WHERE ram_gb >= 8` | `db.products.find({ ram_gb: { $gte: 8 } }, { name: 1 })` |

## Features of NoSQL
| Feature | Simple meaning |
|---|---|
| **Horizontal scalability** | To grow, you **add more servers** (scale out). The data load is shared among them. |
| **Distributed data storage** | Data is spread over a **cluster** of machines. This helps availability and very large setups. |
| **Multiple data models** | You can choose document, key-value, column-family or graph, whichever fits the use case. |
| **High availability** | Data is **replicated** (copied) and there is **automatic failover**, so data stays reachable when one node dies. |
| **Fault tolerance** | Failed nodes are **detected**, and requests are still served from the other copies. |

```text
Horizontal scaling (scale out)          Vertical scaling (scale up)  (my addition)
+------+  +------+  +------+            +------------------+
|node 1|  |node 2|  |node 3| + node 4   |  one big server   |  -> buy a bigger
| 1/3  |  | 1/3  |  | 1/3  |   ...      |  more CPU / RAM   |     machine
+------+  +------+  +------+            +------------------+
 data is split across many machines      all data on one machine
```

## Popular NoSQL databases
| Database | Type (my addition) |
|---|---|
| **MongoDB** | document |
| **Apache Cassandra** | wide-column |
| **Redis** | key-value (in memory) |
| **Apache HBase** | wide-column (on Hadoop) |
| **Neo4j** | graph |
| **CouchDB** | document |
| **Couchbase** | document / key-value |
| **Amazon DynamoDB** | key-value / document (managed by AWS) |
| **Azure Cosmos DB** | multi-model (managed by Microsoft) |
| **Google Cloud Bigtable** | wide-column (managed by Google) |

## Applications of NoSQL
- **Content management systems (CMS)**: articles, videos, images and their metadata. Each item can have a different structure.
- **Internet of Things (IoT)**: devices and sensors send readings very often; NoSQL takes in this fast stream.
- **Caching and session management**: very fast storage for **user sessions**, **login tokens** and data that is read again and again.
- **Big data processing**: storing and processing very large data sets from distributed apps and analytics platforms.

## Challenges of NoSQL
1. **No standard language**: each database has its **own query language** (MongoDB query API, CQL, Cypher, Redis commands). Skills do not move easily from one to another.
2. **Weak complex queries**: **joins** and complicated multi-table work are slower or not supported.
3. **Harder to manage**: a distributed cluster has more moving parts (nodes, replicas, shards) to watch and maintain.

**One line to remember:** NoSQL trades the fixed table for flexible models that scale out over many servers, at the cost of weaker joins and no single standard language.

---
[Section overview](README.md) · [Quick view](notes.md) | [Types of NoSQL Databases](02-types-of-nosql-databases.md) →
