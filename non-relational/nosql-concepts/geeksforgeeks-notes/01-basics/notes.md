# NoSQL Basics
> Source topics: GeeksforGeeks NoSQL tutorial, section 1. Notes are in my own words.

This section explains **what NoSQL is**, the **four types** of NoSQL databases, and **how NoSQL differs from a relational (SQL) database**. At the end there are two related topics: the **pros and cons** of SQL vs NoSQL, and the **main reasons** teams pick NoSQL.

| Topic | Main question it answers |
|---|---|
| Introduction to NoSQL | What is NoSQL, why does it exist, where is it used? |
| Types of NoSQL databases | What are document, key-value, column and graph stores? |
| Relational vs NoSQL | How are they different, and when do I pick which one? |
| Related: SQL vs NoSQL pros and cons | What does each side do well, and badly? |
| Related: Reasons to choose NoSQL | Why do modern apps move to NoSQL? |

## ===== Introduction to NoSQL =====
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

### Example: products with different attributes
Think of an online shop that sells a **kurta** and a **laptop**. They have very different attributes.

#### In a SQL table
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

#### As NoSQL documents
Each product is its **own document**, and it holds **only the fields it needs**:

```text
{ "product_id": "P1", "name": "Kurta",  "colour": "Blue", "size": "M" }
{ "product_id": "P2", "name": "Laptop", "ram_gb": 16,     "ssd_gb": 512 }
```

No empty cells, and a new product type just brings its own fields.

#### Runnable demo in MongoDB (my addition)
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

### Features of NoSQL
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

### Popular NoSQL databases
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

### Applications of NoSQL
- **Content management systems (CMS)**: articles, videos, images and their metadata. Each item can have a different structure.
- **Internet of Things (IoT)**: devices and sensors send readings very often; NoSQL takes in this fast stream.
- **Caching and session management**: very fast storage for **user sessions**, **login tokens** and data that is read again and again.
- **Big data processing**: storing and processing very large data sets from distributed apps and analytics platforms.

### Challenges of NoSQL
1. **No standard language**: each database has its **own query language** (MongoDB query API, CQL, Cypher, Redis commands). Skills do not move easily from one to another.
2. **Weak complex queries**: **joins** and complicated multi-table work are slower or not supported.
3. **Harder to manage**: a distributed cluster has more moving parts (nodes, replicas, shards) to watch and maintain.

**One line to remember:** NoSQL trades the fixed table for flexible models that scale out over many servers, at the cost of weaker joins and no single standard language.

## ===== Types of NoSQL Databases =====
NoSQL databases are grouped by **how they store and organise data**. Each type fits certain data shapes and access patterns, and has different strengths in scaling, speed and data access. The four types are common in **big data**, **real-time analytics**, **cloud computing** and **distributed systems**.

```text
                         NoSQL databases
        +-----------------+------+-----------+----------------+
        |                 |                  |                |
   Document          Key-value         Column-family         Graph
 (JSON/BSON docs)   (key -> value)   (row key + column     (nodes +
                                      families)            relationships)
   MongoDB            Redis            Cassandra            Neo4j
   CouchDB            DynamoDB         HBase                Neptune
```

### 1. Document-based database
- Stores data as **documents**, not table rows.
- Document formats: **JSON**, **BSON** (binary JSON) and **XML**.
- A document looks very much like an **object in your program code**, so there is little translation between code and storage.
- Related documents are grouped into **collections**.
- The schema is **flexible**: documents in the same collection do not need the same fields.

```text
collection: students
{ "_id": 1, "name": "Asha", "city": "Pune", "skills": ["SQL", "Java"] }
{ "_id": 2, "name": "Ravi", "email": "ravi@example.com" }      <- different fields, same collection
```

| Database | Good for |
|---|---|
| **MongoDB** | content management, product catalogues, user profiles |
| **CouchDB** | offline-first apps, syncing with mobile devices |
| **Firebase Firestore** | real-time apps, chat apps |

### 2. Key-value stores
- Stores simple **key → value pairs**, so a lookup by key is **very fast**.
- Each **key is unique** and points to exactly one value.
- The value can be **simple** (a string or number) or **complex** (a JSON blob, a list).
- There is **no enforced schema**, **no built-in relationships** and **no SQL-style querying**. You mostly ask "give me the value for this key".

```text
key                  value
"session:9f2a"   ->  "user=Neha; loggedIn=true"
"cart:Karan"     ->  ["pen", "notebook"]
"views:article7" ->  1532
```

| Database | Good for |
|---|---|
| **Redis** | caching, real-time leaderboards, session storage |
| **Memcached** | very fast in-memory caching |
| **Amazon DynamoDB** | scalable cloud applications |

### 3. Column-oriented (column-family) databases
- Stores data **by column**, not by row.
- A query can read **only the columns it needs**, so it uses less memory and disk reading.
- Very good for **read-heavy analytical queries** and **large-scale processing**.
- Built for **big data** and **distributed systems**.

```text
Row store (SQL)                    Column store
row 1: Asha | 21 | Pune            name: Asha  | Ravi | Neha
row 2: Ravi | 22 | Delhi           age : 21    | 22   | 20
row 3: Neha | 20 | Pune            city: Pune  | Delhi| Pune
                                   "average age" reads only the age column
```

(my addition) Careful: "column-family" stores like Cassandra and HBase group columns into **families** per row key. Pure **columnar** analytics engines (like ClickHouse or Parquet files) store every column separately. Both ideas get called "column-oriented" in many tutorials.

| Database | Good for |
|---|---|
| **Apache Cassandra** | real-time analytics, IoT apps |
| **Google Bigtable** | large-scale machine learning, time-series data |
| **HBase** | the Hadoop ecosystem, distributed storage |

### 4. Graph-based databases
- Data is stored as **nodes** (things) and **relationships** (links between things).
- Best when data is **highly connected** and the links matter: **social networks**, **fraud detection**.
- The schema is **flexible or optional** (it is not totally missing; you can still add rules).
- You **walk along relationships** instead of doing costly joins.

```text
 (Asha) --FRIEND_OF--> (Ravi) --FRIEND_OF--> (Neha)
    |
    +--ENROLLED_IN--> (Databases course)
```

| Database | Good for |
|---|---|
| **Neo4j** | fraud detection, social networks |
| **Amazon Neptune** | knowledge graphs, AI recommendations |
| **ArangoDB** | multi-model use, cybersecurity |

### Quick summary table (my addition)
| Type | Unit of data | Best question to ask it | Weak at |
|---|---|---|---|
| Document | JSON/BSON document | "Give me everything about order 42" | many-to-many links |
| Key-value | key → value | "Value for key X?" | searching by value |
| Column-family | row key + column families | "Readings for sensor S in March" | ad-hoc joins |
| Graph | nodes + edges | "Friends of friends of Asha?" | simple bulk transactions |

**One line to remember:** document = JSON objects, key-value = dictionary, column-family = rows split into column groups, graph = nodes and links.

## ===== Relational Database vs NoSQL =====
Choosing between an **RDBMS** and a **NoSQL** database is a big **architecture decision**. It affects **scalability**, **performance** and how **flexible** development can be.

- **RDBMS** focuses on **structured data**, a **fixed schema** and **strong consistency**.
- **NoSQL** focuses on **horizontal scaling**, a **flexible schema** and **high performance** in large distributed apps.

```text
        Relational database                         NoSQL database
  +---------------------------+          +-------------------------------+
  | students    | enrolments  |          | { _id: 1, name: "Asha",       |
  |-------------|-------------|  JOIN    |   courses: ["DBMS", "OS"] }   |
  | 1 Asha      | 1  DBMS     | <------> | { _id: 2, name: "Ravi",       |
  | 2 Ravi      | 1  OS       |          |   courses: ["DBMS"] }         |
  |             | 2  DBMS     |          |  (related data kept together) |
  +---------------------------+          +-------------------------------+
   fixed schema, one server (scale up)    flexible schema, many servers (scale out)
```

### Comparison table
| Point | Relational (RDBMS) | NoSQL |
|---|---|---|
| **Data structure** | tables of rows and columns | documents, key-value pairs, column families or graphs; often called unstructured/semi-structured |
| **Schema** | **rigid**, defined before you insert data | **flexible** and dynamic |
| **Query language** | standard **SQL** | varies: JSON-style queries, APIs, UnQL, CQL, Cypher |
| **Scaling** | mostly **vertical** (a bigger server) | mostly **horizontal** (more servers) |
| **Relationships** | **joins** across tables | limited; data is often **denormalised** (copied together) |
| **Transactions** | **ACID**, strong consistency | usually **BASE**, eventual consistency |
| **Best for** | complex queries, financial systems | high throughput, huge data volumes, fast-changing apps |

#### ACID vs BASE (my addition: the page names them but does not explain)
| ACID (SQL) | BASE (many NoSQL systems) |
|---|---|
| **A**tomicity: all or nothing | **B**asically **A**vailable: the system always answers |
| **C**onsistency: rules are always kept | **S**oft state: data may be changing while copies sync |
| **I**solation: transactions do not see each other's half work | **E**ventual consistency: all copies agree **after a short time** |
| **D**urability: committed data survives a crash | |

Note: this is not black and white. MongoDB has multi-document ACID transactions (since 4.0), and Cassandra lets you tune consistency per query. (my addition)

#### Joins vs denormalised data (my addition)
The same "students and their courses" question, both ways.

```sql
-- no-run
SELECT s.name, c.title
FROM students s
JOIN enrolments e ON e.student_id = s.id
JOIN courses c    ON c.id = e.course_id
WHERE s.name = 'Asha';
```

In MongoDB you can **embed** the course titles (no join at all), or keep two collections and use **`$lookup`** (a join stage) when you really need it:

```javascript
db.students.drop()
db.courses.drop()

// style 1: denormalised (embedded) - one read, no join
db.students.insertMany([
  { _id: 1, name: "Asha", courses: ["DBMS", "Operating Systems"] },
  { _id: 2, name: "Ravi", courses: ["DBMS"] }
])
printjson(db.students.findOne({ name: "Asha" }, { _id: 0, name: 1, courses: 1 }))
// result: { name: 'Asha', courses: [ 'DBMS', 'Operating Systems' ] }

// style 2: referenced - needs $lookup, like a SQL JOIN
db.courses.insertMany([
  { _id: "C1", title: "DBMS" },
  { _id: "C2", title: "Operating Systems" }
])
db.students.drop()
db.students.insertMany([
  { _id: 1, name: "Asha", course_ids: ["C1", "C2"] },
  { _id: 2, name: "Ravi", course_ids: ["C1"] }
])
printjson(db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "courses", localField: "course_ids", foreignField: "_id", as: "courses" } },
  { $project: { _id: 0, name: 1, titles: "$courses.title" } }
]).toArray())
// result: [ { name: 'Asha', titles: [ 'DBMS', 'Operating Systems' ] } ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `JOIN ... ON` | `$lookup` stage, or simply embed the data |
| `WHERE name = 'Asha'` | `{ $match: { name: "Asha" } }` or `find({ name: "Asha" })` |
| `SELECT name, title` | `$project` / projection `{ name: 1 }` |

### Choosing the right database for your use case

#### Choose an RDBMS (SQL) if:
1. **Data integrity is critical.** Money transfers, stock (inventory) counts, accounting. "Eventually correct" is not acceptable here.
2. **The structure will not change much.** You know the schema clearly and it is stable.
3. **Relationships are complex.** You need many joins across many tables, for example for reports.

#### Choose NoSQL if:
1. **Speed and scale are critical.** You need very low latency (a few milliseconds) and very high throughput, for example in **gaming** or **IoT**.
2. **The data is unstructured or keeps changing.** Data streams, logs, social media feeds, where the format changes often.
3. **You are prototyping fast.** A startup app whose data model changes every day.

```text
Decision sketch (my addition)
  Is strict correctness of every write the top need (money, stock)?
        yes -> RDBMS
        no  -> Does the data shape change often, or must it scale to many servers?
                  yes -> NoSQL (pick the type by access pattern)
                  no  -> either works; RDBMS is the safe default
```

**One line to remember:** pick SQL for strict consistency and complex joins; pick NoSQL for flexible shape, huge scale and very fast simple access.

## ===== Related topic: Advantages and Disadvantages of SQL vs NoSQL =====
SQL and NoSQL are two different ways to manage data. Each has strong and weak points, so each fits different use cases.

### What is a SQL database?
- A **relational** database: data lives in **tables** with **rows and columns**, under a **predefined schema**.
- You query it with **SQL** (Structured Query Language).
- For a long time it was the **default choice**: enterprise systems, banks, online shops.
- Examples: **MySQL**, **PostgreSQL**, **Oracle**, **Microsoft SQL Server**, **SQLite**.

### What is a NoSQL database?
- A **broad family** of databases that store and fetch data differently from relational tables.
- Built for **unstructured**, **semi-structured** or **fast-changing** data, with more flexibility and scaling for modern apps.
- Examples: **MongoDB**, **Cassandra**, **Redis**, **Couchbase**, **Amazon DynamoDB**.

### Comparison table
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

### Advantages of SQL databases
1. **Structured data management**: clear schemas; **primary keys**, **foreign keys** and **data types** keep data correct.
2. **ACID compliance**: atomicity, consistency, isolation and durability, which is why banks and shops trust it.
3. **Mature ecosystem**: lots of tools, documentation, frameworks, libraries and community help.
4. **Standard language**: SQL is an **ANSI** and **ISO** standard, so queries move between products fairly easily.
5. **Strong data integrity**: **constraints**, **triggers** and **stored procedures** stop bad data and reduce mistakes.

### Disadvantages of SQL databases
1. **Hard to scale**: a bigger server is **expensive** and has a ceiling. Splitting data over servers (**sharding**) is complex and may need a redesign.
2. **Rigid schema**: adding or changing columns can need **migrations** or even **downtime**. Bad for a data model that keeps changing.
3. **Performance bottlenecks**: complex queries on big tables can get slow, and you need tuning and **indexing** skills.
4. **High overhead**: structured storage and indexes use more **memory** and **disk**, which raises cost.
5. **Weaker semi-structured support**: native **JSON/XML** handling is weaker and may need extra work. (my addition: PostgreSQL's `jsonb` is a strong exception.)

### Advantages of NoSQL databases
1. **Flexible schema**: store dynamic or unstructured data without designing a schema first, so you can change things quickly.
2. **Scalability**: built for **horizontal scaling** across distributed, cloud-native, web-scale systems.
3. **High performance**: **low-latency reads and writes**, tuned through models like key-value, document and column-family.
4. **Semi-structured data support**: handles **JSON**, **XML** and **binary blobs** natively; good for social feeds, IoT readings and real-time analytics.
5. **Scaling without downtime**: data is spread over nodes, and you can add nodes while running. This fits **cloud** and **microservices** designs.

### Disadvantages of NoSQL databases
1. **Consistency trade-offs**: many systems give up **strong consistency** to gain **availability** and **partition tolerance** (the **CAP theorem**). Developers may need to handle **conflicts** or **stale data**.
2. **Limited ACID support**: not every NoSQL system has full ACID; transaction support differs a lot. This matters for critical systems.
3. **Data modelling is harder**: you must design around your **queries** (access patterns). Hard without experience.
4. **Less mature tooling**: fewer libraries, integrations and community resources, which makes debugging, monitoring and maintenance harder.
5. **Learning curve**: new concepts, models and query languages for people used to SQL.

#### CAP theorem in one picture (my addition)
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

#### Eventual consistency, shown with MongoDB read concern (my addition)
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

### Use cases for SQL databases
- **Transactional apps**: banking, e-commerce orders, **ERP** systems that need strong consistency and ACID.
- **Reporting and analytics**: complex queries, aggregations and joins over structured data.

### Use cases for NoSQL databases
- **Big data and real-time analytics**: apps that must scale to very large volumes of data arriving quickly.
- **Content management and personalisation**: CMS, **recommendation engines**, personalisation platforms that store user profiles, preferences and clicks.

### What to consider when choosing
| Question | Leans SQL | Leans NoSQL |
|---|---|---|
| **Data model complexity**: does the data fit a fixed structure? | yes, fixed | no, flexible |
| **Scalability needs**: how will you grow? | scale up one server | scale out many servers |
| **Consistency vs availability** (CAP) | consistency first | availability first |
| **Development and running cost**: modelling, query tuning, monitoring, maintenance | team knows SQL well | team ready for new models |

### Conclusion
- **SQL** is best for **structured data** that needs **strong consistency** and **ACID**: transactions and analytical reports.
- **NoSQL** is best for **flexible schemas**, **horizontal scaling** and **high performance** on varied data: big data, real-time analytics, content management.
- The right pick depends on data model complexity, scaling needs, consistency trade-offs and development cost, weighed against your business and technical goals.

(my addition) Many real systems use **both**: PostgreSQL for orders and payments, Redis for the cache, MongoDB for the product catalogue. This is called **polyglot persistence**.

**One line to remember:** SQL wins on integrity, standards and complex queries; NoSQL wins on flexibility, scale-out and raw speed; neither wins everywhere.

## ===== Related topic: Top Reasons to Choose NoSQL =====
Relational databases are the traditional choice for storing data and running reliable transactions. But modern apps handle **huge volumes of real-time data** and **many user requests**, and big platforms produce so much data and so many queries that a traditional database struggles to stay fast, mostly around **scaling**. NoSQL is offered as an answer.

Why NoSQL is preferred for many modern apps:
- **high-speed** operations
- **flexible** data storage
- **easy horizontal scaling**
- **distributed** data storage
- **better handling** of unstructured data that grows fast

NoSQL suits **large volumes of unstructured data** whose **requirements change over time**.

### Reason 1: Multi-model (flexible schema)
A relational database needs a **fixed schema** of tables and columns. When requirements change, you must **restructure**. NoSQL needs **no predefined schema** and can keep different kinds of data side by side.
- **Flexible schema**: the structure grows with the app.
- **Agile development**: good for fast projects that must ship quickly.
- **Varied data types**: add new kinds of data without restructuring the whole database.

### Reason 2: Easily scalable
**Scalability is the main reason** people choose NoSQL. Scaling a relational database is complicated and costly.
- **Effortless scaling**: many NoSQL systems use a **masterless, peer-to-peer** design (every node is equal, like Cassandra).
- **Easy expansion**: add new servers to the cluster quickly, with little or no downtime.
- **Performance boost**: more servers means more read and write capacity.

(my addition) Not every NoSQL system is masterless. MongoDB uses a **primary + secondaries** replica set, and scales out by **sharding**.

### Reason 3: Distributed
NoSQL spreads data over many places (data centres, cloud regions) to work at **global scale**.
- **Global distribution**: better reliability, and users read from a nearby copy.
- **Continuous availability**: the system keeps running when a node fails.

### Reason 4: Redundancy and zero downtime
NoSQL handles **hardware failure in its design**, so the app stays available.
- **Multiple copies**: data is stored on **several nodes**, so it stays reachable when one fails.
- **Zero downtime**: the app keeps working during hardware failures.
- **Built-in redundancy**: developers do not have to build their own copy/failover system.

```text
Redundancy with 3 copies (replication factor 3)  (my addition)
   write "order 42"
        |
   +----+----+---------+
   v         v         v
 node A    node B    node C      node B dies -> reads/writes go to A and C
 copy 1    copy 2    copy 3      the app does not notice
```

### Reason 5: Big data applications
NoSQL is tuned for **handling large volumes quickly**, which suits big data.
- **Massive data handling**: built to scale and process very large data sets.
- **Optimised performance**: avoids bottlenecks in fast, high-volume environments.

### When to use NoSQL vs SQL
NoSQL is **not right for every app**; SQL can be better for some data.
- **Transactional data**: **SQL** is the ideal choice. It is designed to process and manage transactions well.
- **Analytical data**: the source says **NoSQL** is usually a better fit for large analytical workloads, and that SQL was not designed for analytics and may struggle with large data sets.

(my addition) This last claim is too strong. Analytical **SQL** engines (data warehouses such as BigQuery, Redshift, Snowflake, or PostgreSQL with good indexes) are excellent at analytics. A fairer rule: pick by **data shape and access pattern**, not by "SQL = transactions, NoSQL = analytics".

**One line to remember:** teams pick NoSQL mainly for easy scale-out, flexible schema and built-in redundancy, and keep SQL for strict transactional work.

### One line to remember
NoSQL is a family of four non-table models (document, key-value, column-family, graph) that scale out and bend to changing data, while SQL stays the best tool for strict, highly related, transactional data.

**Practice question 1:** An app stores products where a phone has `ram_gb` and a shirt has `size`. Why is a document store a natural fit, and what problem appears in one SQL table?
<details><summary>Answer</summary>

In a document store each product is its own document with **only its own fields**, and new product types add new fields without any schema change. In one SQL table you need a column for every possible attribute, so most cells are **NULL**, and every new product type needs an `ALTER TABLE`.
</details>

**Practice question 2:** Which NoSQL type would you choose for (a) login sessions, (b) "friends of friends" suggestions, (c) sensor readings per device over time, (d) a blog with posts and comments?
<details><summary>Answer</summary>

(a) **Key-value** (e.g. Redis): look up a session by its key, fast, with expiry.
(b) **Graph** (e.g. Neo4j): walk relationships two hops away.
(c) **Column-family** (e.g. Cassandra): row key = device, columns = time-ordered readings, huge write volume.
(d) **Document** (e.g. MongoDB): a post document with its comments embedded or referenced.
</details>

**Practice question 3:** What does "eventual consistency" mean, and in which ACID/BASE letter does it appear?
<details><summary>Answer</summary>

It means that after a write, **copies on different nodes may differ for a short time**, but if no new writes arrive they will **all become equal**. A read during that window may return old data. It is the **E** in **BASE** (Basically Available, Soft state, Eventual consistency).
</details>

**Practice question 4:** A bank wants to move money between two accounts so that both changes happen or neither does. SQL or NoSQL, and why?
<details><summary>Answer</summary>

**SQL (RDBMS)** is the classic choice, because it gives full **ACID transactions** and strong consistency, and "eventually correct" balances are not acceptable. (Some NoSQL systems, like MongoDB with multi-document transactions, can also do it, but relational databases are the default for money.)
</details>
