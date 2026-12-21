# Popular NoSQL Databases — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 3. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams and runnable MongoDB examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [MongoDB: an introduction](01-mongodb-an-introduction.md) | BSON documents + indexes + aggregation, scaled out with **sharding** and kept safe with **replica sets**. |
| 02 | [Apache Cassandra](02-apache-cassandra.md) | A **masterless ring** of equal nodes for massive writes, with consistency chosen per query. |
| 03 | [Redis](03-redis.md) | An **in-memory** key-value server with rich data types: cache, sessions, counters, leaderboards. |
| 04 | [CouchDB](04-couchdb.md) | A JSON document store you use over **HTTP**, built for multi-master replication and offline sync. |
| 05 | [Neo4j](05-neo4j.md) | A native graph database queried with **Cypher** patterns instead of joins. |
| 06 | [Firebase](06-firebase.md) | Google's serverless backend; Firestore and Realtime Database **sync live** to every client. |
| 07 | [Top NoSQL databases for data science](07-top-nosql-databases-for-data-science.md) | MongoDB, Cassandra, Redis, DynamoDB, Neo4j and HBase, and the data-science job each suits. |
| 08 | [Comparison of the six databases](08-comparison-of-the-six-databases.md) | One big table: type, query language, architecture, CAP lean, transactions, scaling, licence. |

## Key definitions

| Term | Meaning |
|---|---|
| **Replica set** (MongoDB) | one **primary** takes writes; **secondaries** copy it, can serve reads and take over on failure. |
| **Sharding** (MongoDB) | data split across **shards**; `mongos` routes each request; **config servers** hold the map. |
| **Keyspace / RF** (Cassandra) | top-level container / **replication factor** = number of copies of each row. |
| **Partition key** (Cassandra) | its hash decides which nodes store the row. |
| **Consistency level** (Cassandra) | `ONE`, `QUORUM`, `ALL` ... — how many replicas must answer, chosen per query. |
| **TTL** (Redis) | how long a key lives before it expires. |
| **Eviction policy** (Redis) | what to remove when memory is full: LRU, LFU, random, `volatile-ttl`, or `noeviction` (reject writes). |
| **RDB / AOF** (Redis) | point-in-time snapshots / a log of every write replayed on restart. |
| **`_rev`** (CouchDB) | revision id; an update must send the current one or gets **409 Conflict**. |
| **Cypher** (Neo4j) | pattern language, e.g. `(a)-[:FRIEND_OF*2]->(b)`. |
| **BaaS** (Firebase) | Backend-as-a-Service: auth, database, functions and hosting as APIs, no servers to run. |

## The six at a glance

| | Type | Architecture | CAP lean | Transactions | Best for |
|---|---|---|---|---|---|
| **MongoDB** | document | replica sets + sharding | CP (default) | multi-document ACID | catalogues, profiles, CMS |
| **Cassandra** | wide-column | masterless peer-to-peer ring | AP, tunable | per partition only | IoT, time series, huge writes |
| **Redis** | key-value, in memory | primary + replicas; Redis Cluster | not built around CAP | `MULTI`/`EXEC` (no rollback) | cache, sessions, leaderboards, queues |
| **CouchDB** | document | multi-master replication | AP | single document | offline-first, sync |
| **Neo4j** | graph | primary + read replicas | CP | full ACID | fraud, recommendations, social |
| **Firebase** | document (BaaS) | fully managed by Google | managed | ACID transactions, batched writes | mobile/web apps with live sync |

## Core rules

```text
Cassandra ring (RF = 3):  hash("S1") -> N2, copies on N2, N3, N4
                          any node can be the coordinator for a write
Strong reads in Cassandra:  R + W > RF   (RF 3: QUORUM 2 + QUORUM 2 > 3)

MongoDB sharded cluster:  client -> mongos -> config servers (map)
                                         -> shard 1 (replica set) | shard 2 (replica set)
```

- **Redis is fast** because data lives in **RAM**, commands run mostly on **one thread** (no locks), and **pipelining** saves round trips.
- **Redis types:** string (counters), hash (profiles), list (queues), set (membership), sorted set (leaderboards), stream (events).
- **Redis caching** usually follows **cache-aside**: read the cache, on a miss read the database and store the result with a TTL.
- **Firebase** is **event-driven**: new data can trigger Cloud Functions; changes reach all clients instantly.

## Common confusions

- **MongoDB's SSPL** is not accepted as open source by the OSI.
- **Cassandra `INSERT` is always an upsert**; MongoDB `insertOne` errors on a duplicate `_id`.
- **Cassandra has no multi-partition ACID transactions** — only lightweight transactions (`IF NOT EXISTS`).
- **Redis `MULTI`/`EXEC` has no rollback**, and async replication can lose recent writes on failover.
- **Redis is not only a cache** — but data bigger than RAM is expensive, and bad invalidation serves stale data.
- **CouchDB queries** use views (map/reduce) and Mango, not SQL.
- **Firestore vs Realtime Database:** collections of documents vs one JSON tree.

### One line to remember
MongoDB for flexible documents, Cassandra for massive always-on writes, Redis for in-memory speed, CouchDB for offline sync, Neo4j for relationships, and Firebase for a ready-made real-time backend.

**Practice question 1:** In a MongoDB sharded cluster, what do `mongos`, the config servers and the primary of a shard each do when a client inserts a document?
<details><summary>Answer</summary>

1. **`mongos`** receives the insert and looks up which shard owns that **shard-key range**.
2. The **config servers** hold that metadata (the chunk → shard map) that `mongos` uses.
3. The **primary** of the chosen shard's replica set **writes** the document; its **secondaries** then copy it.
</details>

**Practice question 2:** A Cassandra keyspace has RF = 3. You write with consistency `QUORUM` and read with `QUORUM`. Will the read always see the write? Why?
<details><summary>Answer</summary>

**Yes.** `QUORUM` with RF = 3 means **2** replicas. Write 2 + read 2 = 4 > 3, so the read set and the write set always **overlap** in at least one replica that has the newest value.
</details>

**Practice question 3:** Explain the cache-aside pattern and name one risk.
<details><summary>Answer</summary>

The app **checks the cache first**. On a **hit** it returns the cached value. On a **miss** it reads the main database, **stores the result in the cache** (often with a TTL) and returns it. Risk: **stale data** if the database changes and the cache entry is not invalidated or has not expired yet.
</details>

**Practice question 4:** Which database from this section would you choose for (a) a mobile field app that must work without internet and sync later, (b) detecting rings of accounts sharing the same phone number, (c) a game's top-10 leaderboard, (d) a product catalogue whose fields differ per category?
<details><summary>Answer</summary>

(a) **CouchDB** (with PouchDB on the device), or Firebase with offline persistence.
(b) **Neo4j**: accounts and phones as nodes, shared links as relationships.
(c) **Redis** sorted set (`ZADD` / `ZREVRANGE`).
(d) **MongoDB**: each product is a document with its own fields.
</details>
