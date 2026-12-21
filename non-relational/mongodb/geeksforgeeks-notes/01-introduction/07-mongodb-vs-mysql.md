# MongoDB vs MySQL
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

**MongoDB** is designed for **flexibility and scale**. **MySQL** is designed for **structured data and relational integrity**.
1. MongoDB is **NoSQL**, schema-flexible and highly scalable. It suits **unstructured or semi-structured** data.
2. MySQL is **relational** and schema-based. It suits **structured** data with complex relationships.
3. Both are used in modern applications. The right choice depends on the **use case** and on how much you need to **scale**.

## 1. MongoDB
MongoDB is a NoSQL **document database** that stores flexible, JSON-like **BSON** data. It is built for large applications whose schema keeps changing.

### Features of MongoDB
1. **Flexible schema** — the structure can change without breaking existing data.
2. **Scalability** — horizontal scaling with **sharding**.
3. **High availability** — **replica sets** give fault tolerance.
4. **Document-oriented** — data is stored as **BSON documents**.
5. **Indexing** — many index types: **compound**, **text**, **geospatial**, **hashed** (and more).
6. **Aggregation** — the aggregation pipeline processes and transforms data.
7. **ACID transactions** — **multi-document ACID transactions** in modern versions (4.0+ on replica sets, 4.2+ on sharded clusters — my addition).

### Use cases of MongoDB
- real-time analytics
- big data applications
- content management systems
- IoT applications
- mobile apps that must scale quickly

## 2. MySQL
**MySQL** is an open-source **relational database** (RDBMS). It uses **SQL** to manage structured data in **tables** with a **predefined schema**.

### Features of MySQL
1. **Structured data** — rows and columns with a fixed schema.
2. **ACID compliance** — transactions are atomic, consistent, isolated and durable (with the InnoDB engine — my addition).
3. **Joins** — complex queries that combine many tables.
4. **Replication** — **source-replica** replication for high availability and read scaling.
5. **Indexing** — **primary**, **secondary** (normal) and **full-text** indexes.
6. **SQL queries** — familiar to every developer who knows relational databases.

### Use cases of MySQL
- e-commerce platforms
- banking and financial applications
- **CRM** systems (customer relationship management)
- **ERP** systems (enterprise resource planning)

## 3. Difference between MongoDB and MySQL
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

## Which one should I pick? (my addition)
| If your app… | Pick |
|---|---|
| has money, stock, bookings with many related tables | MySQL / PostgreSQL |
| has data whose shape changes often (catalogue, CMS, profiles) | MongoDB |
| must scale writes across many servers | MongoDB (sharding) |
| needs heavy reporting with many joins | MySQL / PostgreSQL |
| stores events, logs, IoT readings | MongoDB (or a time-series store) |

One line to remember: **MySQL for strict, related, transactional data; MongoDB for flexible, fast-changing, large-scale data.**

---
← [Difference between RDBMS and MongoDB](06-difference-between-rdbms-and-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md)
