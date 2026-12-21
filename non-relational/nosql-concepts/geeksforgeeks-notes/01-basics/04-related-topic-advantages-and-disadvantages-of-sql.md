# Related topic: Advantages and Disadvantages of SQL vs NoSQL
> Part of **NoSQL Basics** (GeeksforGeeks NoSQL tutorial, section 1). Notes are in my own words.

SQL and NoSQL are two different ways to manage data. Each has strong and weak points, so each fits different use cases.

## What is a SQL database?
- A **relational** database: data lives in **tables** with **rows and columns**, under a **predefined schema**.
- You query it with **SQL** (Structured Query Language).
- For a long time it was the **default choice**: enterprise systems, banks, online shops.
- Examples: **MySQL**, **PostgreSQL**, **Oracle**, **Microsoft SQL Server**, **SQLite**.

## What is a NoSQL database?
- A **broad family** of databases that store and fetch data differently from relational tables.
- Built for **unstructured**, **semi-structured** or **fast-changing** data, with more flexibility and scaling for modern apps.
- Examples: **MongoDB**, **Cassandra**, **Redis**, **Couchbase**, **Amazon DynamoDB**.

## Comparison table
| Feature | SQL | NoSQL |
|---|---|---|
| **Data structure** | structured tables, fixed schema | unstructured or semi-structured, flexible schema |
| **Scalability** | vertical (**scale up**) | horizontal (**scale out**) |
| **Complex queries** | excellent: joins, subqueries, grouping | limited support |
| **Transactions** | **ACID**, very reliable | **BASE**; full ACID may be missing |
| **Consistency** | high (strong) | eventual; a read may not see the latest write at once |
| **Speed** | fast on structured, smaller data sets | fast on large data sets in distributed setups |
| **Flexibility** | a schema change means altering the database | the shape can change on the fly, no downtime |
| **Examples** | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Cassandra, CouchDB, DynamoDB |

## Advantages of SQL databases
1. **Structured data management**: clear schemas; **primary keys**, **foreign keys** and **data types** keep data correct.
2. **ACID compliance**: atomicity, consistency, isolation and durability, which is why banks and shops trust it.
3. **Mature ecosystem**: lots of tools, documentation, frameworks, libraries and community help.
4. **Standard language**: SQL is an **ANSI** and **ISO** standard, so queries move between products fairly easily.
5. **Strong data integrity**: **constraints**, **triggers** and **stored procedures** stop bad data and reduce mistakes.

## Disadvantages of SQL databases
1. **Hard to scale**: a bigger server is **expensive** and has a ceiling. Splitting data over servers (**sharding**) is complex and may need a redesign.
2. **Rigid schema**: adding or changing columns can need **migrations** or even **downtime**. Bad for a data model that keeps changing.
3. **Performance bottlenecks**: complex queries on big tables can get slow, and you need tuning and **indexing** skills.
4. **High overhead**: structured storage and indexes use more **memory** and **disk**, which raises cost.
5. **Weaker semi-structured support**: native **JSON/XML** handling is weaker and may need extra work. (my addition: PostgreSQL's `jsonb` is a strong exception.)

## Advantages of NoSQL databases
1. **Flexible schema**: store dynamic or unstructured data without designing a schema first, so you can change things quickly.
2. **Scalability**: built for **horizontal scaling** across distributed, cloud-native, web-scale systems.
3. **High performance**: **low-latency reads and writes**, tuned through models like key-value, document and column-family.
4. **Semi-structured data support**: handles **JSON**, **XML** and **binary blobs** natively; good for social feeds, IoT readings and real-time analytics.
5. **Scaling without downtime**: data is spread over nodes, and you can add nodes while running. This fits **cloud** and **microservices** designs.

## Disadvantages of NoSQL databases
1. **Consistency trade-offs**: many systems give up **strong consistency** to gain **availability** and **partition tolerance** (the **CAP theorem**). Developers may need to handle **conflicts** or **stale data**.
2. **Limited ACID support**: not every NoSQL system has full ACID; transaction support differs a lot. This matters for critical systems.
3. **Data modelling is harder**: you must design around your **queries** (access patterns). Hard without experience.
4. **Less mature tooling**: fewer libraries, integrations and community resources, which makes debugging, monitoring and maintenance harder.
5. **Learning curve**: new concepts, models and query languages for people used to SQL.

### CAP theorem in one picture (my addition)
```text
                 Consistency (C)
                  every read sees
                  the latest write
                       /\
                      /  \
                CA   /    \  CP
       (single-node /      \ (MongoDB default,
        SQL)       /        \  HBase)
                  /__________\
     Availability (A)   AP    Partition tolerance (P)
     every request      (Cassandra,  system keeps working when
     gets an answer      CouchDB)    the network splits
```
In a real network, partitions **will** happen, so a distributed database must choose **C or A** while a partition lasts.

### Eventual consistency, shown with MongoDB read concern (my addition)
On a replica set, `readConcern: "local"` returns the node's newest data, even if it is not yet on most nodes. `"majority"` returns only data that most nodes have confirmed. This block runs on a single-node replica set, so both give the same answer here; on a real cluster with lag, a secondary could return an older value.

```javascript
// replset
db.accounts.drop()
db.accounts.insertOne({ _id: "Asha", balance: 500 }, { writeConcern: { w: "majority" } })
db.accounts.updateOne({ _id: "Asha" }, { $inc: { balance: 100 } }, { writeConcern: { w: "majority" } })

printjson(db.accounts.find({ _id: "Asha" }).readConcern("local").toArray())
// result: [ { _id: 'Asha', balance: 600 } ]
printjson(db.accounts.find({ _id: "Asha" }).readConcern("majority").toArray())
// result: [ { _id: 'Asha', balance: 600 } ]
```

## Use cases for SQL databases
- **Transactional apps**: banking, e-commerce orders, **ERP** systems that need strong consistency and ACID.
- **Reporting and analytics**: complex queries, aggregations and joins over structured data.

## Use cases for NoSQL databases
- **Big data and real-time analytics**: apps that must scale to very large volumes of data arriving quickly.
- **Content management and personalisation**: CMS, **recommendation engines**, personalisation platforms that store user profiles, preferences and clicks.

## What to consider when choosing
| Question | Leans SQL | Leans NoSQL |
|---|---|---|
| **Data model complexity**: does the data fit a fixed structure? | yes, fixed | no, flexible |
| **Scalability needs**: how will you grow? | scale up one server | scale out many servers |
| **Consistency vs availability** (CAP) | consistency first | availability first |
| **Development and running cost**: modelling, query tuning, monitoring, maintenance | team knows SQL well | team ready for new models |

## Conclusion
- **SQL** is best for **structured data** that needs **strong consistency** and **ACID**: transactions and analytical reports.
- **NoSQL** is best for **flexible schemas**, **horizontal scaling** and **high performance** on varied data: big data, real-time analytics, content management.
- The right pick depends on data model complexity, scaling needs, consistency trade-offs and development cost, weighed against your business and technical goals.

(my addition) Many real systems use **both**: PostgreSQL for orders and payments, Redis for the cache, MongoDB for the product catalogue. This is called **polyglot persistence**.

**One line to remember:** SQL wins on integrity, standards and complex queries; NoSQL wins on flexibility, scale-out and raw speed; neither wins everywhere.

---
← [Relational Database vs NoSQL](03-relational-database-vs-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Related topic: Top Reasons to Choose NoSQL](05-related-topic-top-reasons-to-choose-nosql.md) →
