# NoSQL Tools and Ecosystem — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 7. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with examples and demos, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [AWS DynamoDB: NoSQL Workbench](01-aws-dynamodb-introduction-to-nosql-workbench.md) | A free desktop tool to design a DynamoDB table around its queries, test it with sample data, and generate code. |
| 02 | [Integration databases](02-integration-databases-in-nosql.md) | One NoSQL store that pulls data from many systems, cleans and merges it, and gives one unified view. |
| 03 | [NoSQL and Big Data](03-how-nosql-systems-handle-big-data-problems.md) | NoSQL handles huge, fast, mixed data with scale-out, distribution, flexible schema, replication and sharding. |
| 04 | [Open-source NoSQL databases](04-open-source-nosql-databases-and-their-features.md) | Ten free engines (Cassandra, MongoDB, Neo4j, Redis, ...) and what each data model is good at. |

## Key definitions

| Term | Meaning |
|---|---|
| **Access pattern** | a question the app will ask; NoSQL design starts from these |
| **Partition key (PK)** | main DynamoDB key; hashed to choose the storage partition |
| **Sort key (SK)** | optional second key; items with one PK are stored sorted by SK (range queries) |
| **GSI** | Global Secondary Index: another view of the table with a different PK/SK |
| **Single-table design** | many entity types in one table, told apart by key prefixes |
| **Facet** | a saved Workbench view of the table as one entity type sees it |
| **DynamoDB Local** | DynamoDB running on your own machine, so testing costs nothing |
| **Replication / sharding** | same data on many servers (availability) / different data on different servers (capacity) |

## SQL design vs DynamoDB design

| Relational | DynamoDB / NoSQL |
|---|---|
| start from **entities** | start from **access patterns** |
| **normalize** into many tables | **denormalize**: keep data read together in one place |
| join at query time | avoid joins; one request answers the question |
| schema first, queries later | queries first, then keys and indexes |

| DynamoDB operation | SQL idea | MongoDB idea |
|---|---|---|
| `PutItem` | `INSERT` (or replace) | `insertOne()` |
| `UpdateItem` | `UPDATE ... WHERE pk = ?` | `updateOne()` |
| `Query` | `WHERE pk = ? AND sk BETWEEN ...` | `find({ pk, sk: { $gte, $lt } })` |
| `Scan` | `SELECT *` with no index | `find({})`, full scan |

Workbench has three parts: **Data Modeler** (tables, keys, GSIs, sample data), **Visualizer** (items per partition, facets, base table vs GSI), **Operation Builder** (build operations and generate Python / Node.js / Java code).

## Integration pipeline and Big Data

```
sources (DBs, apps, APIs, IoT)
   -> 1 extract -> 2 transform (clean, filter, convert)
   -> 3 integrate (merge, fix duplicates/conflicts)
   -> 4 store (NoSQL) -> 5 access (queries, APIs, dashboards)
   -> 6 analyse and report
```

| Big Data problem | NoSQL answer |
|---|---|
| too much data for one machine | **horizontal scaling**, **sharding** |
| data arriving very fast | fast writes, batch writes (`bulkWrite`, unordered) |
| many formats | **flexible schema**, many data types |
| machines fail | **replication**, distributed storage |

## Which open-source database when

| Need | Database | Model |
|---|---|---|
| flexible all-rounder for app data | **MongoDB** (also RavenDB, CouchDB) | document |
| very high writes, no master | **Cassandra** (CQL, tunable consistency) | wide-column |
| huge tables on Hadoop | **HBase** (Bigtable design) | wide-column |
| relationships, path queries | **Neo4j** (Cypher), OrientDB | graph / multi-model |
| caching, sessions, leaderboards | **Redis** (in RAM) | key-value |
| always-on key-value | **Riak**, Cassandra | key-value |
| offline-first sync over HTTP | **CouchDB** | document |
| ACID on documents | **RavenDB** | document |

## Common confusions

- **Query vs Scan:** a `Query` uses the key and is cheap; a `Scan` reads the whole table. Pick keys so every access pattern is a `Query`.
- **Replication is not sharding:** copies of the same data vs pieces of different data. Real clusters use both (each shard is a replica set).
- **An integration DB is a big target:** one store with everything needs access control, encryption and masking.
- **Cost:** delete practice DynamoDB tables in AWS; prefer DynamoDB Local while learning.
- **Hypertable** is no longer actively developed; Redis changed its license, and **Valkey** is the BSD-licensed fork.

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
