# Replication and Sharding

GeeksforGeeks MongoDB tutorial — section 10. Notes are in my own words.

This section is about running MongoDB on **more than one server**:

| Idea | What it gives you | Main parts |
|---|---|---|
| **Replication** | copies of the data → **high availability**, safety, read scaling | replica set: primary, secondaries, arbiter, oplog |
| **Sharding** | data split over servers → **horizontal scaling** for huge data and heavy writes | shards, config servers, `mongos` routers, shard key |
| **Change streams** | a live feed of changes → real-time apps | `watch()`, oplog |
| **Read/write semantics** | control over consistency vs speed | read preference, read concern, write concern |
| **Atlas** | all of the above as a managed cloud service | clusters, network access, database users |

Setup used in these notes (my addition):
- Blocks marked `// replset` run against a **single-node replica set** (`mongodb://127.0.0.1:27018/?replicaSet=rs0`). They only **read** its status; they never change its configuration.
- Sharding needs a real sharded cluster (config servers + shards + `mongos`), so all sharding commands are `// no-run`.
- Commands that change replica set membership (`rs.initiate`, `rs.add`, `rs.reconfig`, ...) are also `// no-run`.

## Topics

- [x] Replication and Sharding: Overview → [`01-replication-and-sharding-overview.md`](01-replication-and-sharding-overview.md)
- [x] Listening for Changes to a Collection → [`02-listening-for-changes-to-a-collection.md`](02-listening-for-changes-to-a-collection.md)
- [x] Replica Set Members → [`03-replica-set-members.md`](03-replica-set-members.md)
- [x] Replica Set Deployment → [`04-replica-set-deployment.md`](04-replica-set-deployment.md)
- [x] Sharded Cluster Components → [`05-sharded-cluster-components.md`](05-sharded-cluster-components.md)
- [x] Shard Keys → [`06-shard-keys.md`](06-shard-keys.md)
- [x] Hashed Sharding → [`07-hashed-sharding.md`](07-hashed-sharding.md)
- [x] Ranged Sharding → [`08-ranged-sharding.md`](08-ranged-sharding.md)
- [x] Replica Set Read and Write Semantics → [`09-replica-set-read-and-write-semantics.md`](09-replica-set-read-and-write-semantics.md)
- [x] Creating and Deploying an Atlas Cluster → [`10-creating-and-deploying-an-atlas-cluster.md`](10-creating-and-deploying-an-atlas-cluster.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
