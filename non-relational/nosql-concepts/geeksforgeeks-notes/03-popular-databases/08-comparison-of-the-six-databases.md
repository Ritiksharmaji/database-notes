# Comparison of the Six Databases (my addition)
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

| | **MongoDB** | **Cassandra** | **Redis** | **CouchDB** | **Neo4j** | **Firebase (Firestore)** |
|---|---|---|---|---|---|---|
| **Type** | document | wide-column | key-value, in memory | document | graph | document (BaaS) |
| **Data unit** | BSON document | row in a partition | key → typed value | JSON document with `_rev` | node / relationship | document in a collection |
| **Query language** | MongoDB Query API, aggregation pipeline | CQL (SQL-like) | commands (`GET`, `ZADD` ...) | HTTP REST, Mango, map/reduce views | Cypher | SDK calls (`where`, `orderBy`) |
| **Architecture** | replica sets (primary + secondaries), sharding with `mongos` | masterless peer-to-peer ring | single primary + replicas; Redis Cluster for sharding | multi-master replication | primary + read replicas (cluster) | fully managed by Google, serverless |
| **CAP lean** | CP (by default) | AP, tunable | not built around CAP; async replication can lose recent writes on failover | AP | CP | managed; strongly consistent reads |
| **Transactions** | multi-document ACID (replica set / sharded) | per-partition only; lightweight transactions | `MULTI`/`EXEC` (no rollback) | single-document only | full ACID | ACID transactions and batched writes |
| **Joins** | `$lookup`, `$graphLookup` | none (denormalise) | none | none | native (traversal) | none (denormalise) |
| **Schema** | flexible; optional `$jsonSchema` validation | table schema per query | none | none | optional constraints | none; enforced by security rules |
| **Storage** | disk (WiredTiger) + RAM cache | disk (LSM tree, SSTables) | RAM (+ RDB/AOF to disk) | disk (append-only B-tree) | disk (native graph store) | Google Cloud |
| **Scaling** | horizontal (sharding) | horizontal, add nodes to the ring | vertical, or Redis Cluster | replication; limited sharding | mainly vertical + read replicas | automatic |
| **Best for** | catalogues, profiles, CMS, general apps | IoT, time-series, huge writes | cache, sessions, leaderboards, queues | offline-first and sync | fraud, recommendations, social graphs | mobile/web apps with live sync |
| **Weak at** | very complex joins | ad-hoc queries, joins | data bigger than RAM, complex queries | complex queries | bulk OLAP, simple high-volume transactions | complex queries, vendor lock-in |
| **License** | SSPL (Community) | Apache 2.0 | RSALv2/SSPLv1, or AGPLv3 (from Redis 8) | Apache 2.0 | GPLv3 (Community) / commercial | proprietary cloud service |

---
← [Top NoSQL Databases for Data Science](07-top-nosql-databases-for-data-science.md) | [Section overview](README.md) · [Quick view](notes.md)
