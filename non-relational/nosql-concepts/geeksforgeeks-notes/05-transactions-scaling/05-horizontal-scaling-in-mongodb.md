# Horizontal Scaling in MongoDB
> Part of **NoSQL Transactions and Scaling** (GeeksforGeeks NoSQL tutorial, section 5). Notes are in my own words.

**Horizontal scaling** (**scaling out**) means adding **more servers** and spreading the data over them, instead of buying a bigger server (**vertical scaling**, scaling up). In MongoDB this is done with **sharding**.

- Data is **split across servers** (shards).
- It handles **growing data** and **growing traffic**.
- Combined with replica sets, it improves **availability** and **fault tolerance**.

## Parts of a sharded cluster

```
                     +-----------+     +-----------+
   Application ────► |  mongos   | ... |  mongos   |   query routers
                     +-----+-----+     +-----+-----+
                           │  asks "which shard has this key?"
                           ▼
                 +---------------------+
                 | config servers (RS) |   metadata: chunk → shard map
                 +---------------------+
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
  +-----------+      +-----------+      +-----------+
  |  shard1   |      |  shard2   |      |  shard3   |    each shard is a replica set
  | (RS, 3x)  |      | (RS, 3x)  |      | (RS, 3x)  |    holding part of the data
  +-----------+      +-----------+      +-----------+
  customerId A-H     customerId I-P     customerId Q-Z   (example ranges / chunks)
```

| Part | Job |
|---|---|
| **Shard** | stores a **subset** of the data; in production each shard is a **replica set** |
| **Config servers** | store the **metadata**: which chunk of data lives on which shard. Must be a **replica set** (3 members recommended) |
| **mongos** | the **query router**; apps connect to it, not to shards. It sends each query to the right shard(s) |
| **Shard key** | the field(s) used to split the data; decides which shard a document goes to |

## Steps to build a sharded cluster
The steps below follow the page's order, with ports and names fixed so they do not clash. (The page reuses port 27019 for both a config server and a shard, and starts only one config server while pointing mongos at three; I use clean, separate ports. My lab ports are all different from the servers used elsewhere in these notes.)

**Step 1: Start the shard servers.** Each shard is started with `--shardsvr`. Since MongoDB 3.6 a shard must be a **replica set**, so it also needs `--replSet`. Repeat for every shard.

```bash
# no-run
mongod --shardsvr --replSet shard1 --port 28101 --dbpath /data/shard1 --logpath /var/log/mongodb/shard1.log --fork
mongod --shardsvr --replSet shard2 --port 28102 --dbpath /data/shard2 --logpath /var/log/mongodb/shard2.log --fork
mongod --shardsvr --replSet shard3 --port 28103 --dbpath /data/shard3 --logpath /var/log/mongodb/shard3.log --fork
# then, once per shard (my addition):
mongosh --port 28101 --eval 'rs.initiate({ _id: "shard1", members: [ { _id: 0, host: "localhost:28101" } ] })'
```

**Step 2: Start the config servers.** Use `--configsvr`. Run **three** for redundancy, as one replica set.

```bash
# no-run
mongod --configsvr --replSet cfgRS --port 28001 --dbpath /data/cfg1 --logpath /var/log/mongodb/cfg1.log --fork
mongod --configsvr --replSet cfgRS --port 28002 --dbpath /data/cfg2 --logpath /var/log/mongodb/cfg2.log --fork
mongod --configsvr --replSet cfgRS --port 28003 --dbpath /data/cfg3 --logpath /var/log/mongodb/cfg3.log --fork
# initiate the config replica set (my addition - the page skips this):
mongosh --port 28001 --eval 'rs.initiate({ _id: "cfgRS", configsvr: true,
  members: [ { _id: 0, host: "localhost:28001" }, { _id: 1, host: "localhost:28002" }, { _id: 2, host: "localhost:28003" } ] })'
```

**Step 3: Start the query router (mongos)** and point it at the config replica set with `--configdb <replSetName>/<host:port,...>`. You can run several mongos processes for load and redundancy.

```bash
# no-run
mongos --configdb cfgRS/localhost:28001,localhost:28002,localhost:28003 --port 28000 --logpath /var/log/mongodb/mongos.log --fork
```

**Step 4: Connect to mongos.** The page uses the old `mongo` shell; it was removed in MongoDB 6.0, so use **`mongosh`**.

```bash
# no-run
mongosh --port 28000
```

**Step 5: Add the shards** (format `"<replSetName>/<host:port>"`):

```javascript
// no-run
sh.addShard("shard1/localhost:28101")
sh.addShard("shard2/localhost:28102")
sh.addShard("shard3/localhost:28103")
sh.status()            // lists shards, databases and chunk distribution
```

**Step 6: Enable sharding for a database.**

```javascript
// no-run
sh.enableSharding("school")
// Since MongoDB 6.0 this step is optional: shardCollection enables it automatically. (my addition)
```

**Step 7: Shard a collection with a shard key.** After this, MongoDB splits the collection into **chunks** and the **balancer** spreads them across shards.

```javascript
// no-run
// ranged shard key (good for range queries on studentId)
sh.shardCollection("school.students", { studentId: 1 })

// hashed shard key (my addition): spreads inserts evenly, avoids a "hot" last shard
sh.shardCollection("school.events", { eventId: "hashed" })

db.getSiblingDB("school").students.getShardDistribution()   // how much data is on each shard
```

## Choosing a shard key (my addition)
| Good shard key | Bad shard key |
|---|---|
| **high cardinality** (many distinct values), e.g. `customerId` | low cardinality, e.g. `country` with 5 values |
| values **spread evenly** | one value far more common than others (hotspot) |
| used in most **queries** (so mongos can target one shard) | never used in queries → every query hits all shards ("scatter-gather") |
| not always increasing, or **hashed** | a plain increasing value like a timestamp or ObjectId → all new inserts hit one shard |

You can **change** a shard key later with `reshardCollection` (MongoDB 5.0+), but it is heavy; choose carefully. (my addition)

## Vertical vs horizontal scaling (my addition)

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | bigger CPU/RAM/disk on one server | more servers, data split by shard key |
| Limit | hardware ceiling, gets very expensive | almost no ceiling |
| Complexity | low | higher (shard key, balancer, mongos) |
| Failure | one big server = one big risk | a shard (replica set) can fail over alone |

## Benefits of horizontal scaling
- Handles **very large** data sets and **high traffic**.
- Avoids **bottlenecks** by spreading data and queries.
- Better **read and write performance** because the load is shared.
- More **availability** and **fault tolerance** when each shard is a replica set.

---
← [The CAP Theorem](04-the-cap-theorem.md) | [Section overview](README.md) · [Quick view](notes.md)
