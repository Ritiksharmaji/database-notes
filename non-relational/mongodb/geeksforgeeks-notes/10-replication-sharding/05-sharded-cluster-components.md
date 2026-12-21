# Sharded Cluster Components
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

A **sharded cluster** spreads data over many servers for **performance, scalability and reliability**. It has three main parts working together: **shards**, **config servers**, and **`mongos` routers**.

```
   app ──▶ mongos ──(asks: where is the data?)──▶ config servers (metadata)
             │
             ├──▶ Shard A (primary shard of db "college": holds unsharded collections)
             ├──▶ Shard B
             └──▶ Shard C
             ▲
             └── merges results and returns them to the app
```

## 1. Shards
- Each shard is a database (a replica set) holding **a portion** of the data.
- Add shards to **scale horizontally** as data grows.
- MongoDB's **balancer** moves data between shards to keep the load even. (the word "balancer" is my addition)
- The **shard key** decides how data is split, which affects query speed.
- Shards can be **added while the cluster runs**, without downtime.

## 2. Primary shard
- Every database in the cluster has **one primary shard**.
- It holds that database's **unsharded collections** (collections you never sharded).
- MongoDB picks it when the database is created (the shard with the least data); an admin can change it with `movePrimary`. (the command name is my addition)
- Because each shard is a replica set, if the primary shard's **primary node** fails, that shard elects a new primary node and the database stays available. (my clarification — failover happens *inside* the shard)
- Watch its load: if many unsharded collections live on it, it can become a **bottleneck**.
- `sh.status()` shows shards, databases, their primary shards and chunk distribution.

```javascript
// no-run
// needs a connection to mongos
sh.status();
db.adminCommand({ movePrimary: "college", to: "shardB" });
```

## 3. Config servers
- Store the **metadata**: which chunks exist, which shard has which chunk, and how the cluster is organized.
- Give every node the **same view** of the cluster.
- Also hold data used for **authentication/authorization** settings and **distributed locks**, protecting integrity.
- Deployed as a **replica set** (the "CSRS") for high availability.

Read/write behaviour:
- **Writes** to config data (for example after a chunk migration) use **write concern "majority"**.
- **Reads** of config data (for migrations and routing) use **read concern "majority"**.
- `mongos` routers read the config servers to learn the metadata and route requests.

## 4. `mongos` instances (query routers)
`mongos` is the **router** between your app and the cluster. The app connects to `mongos` as if it were one normal MongoDB server.

Responsibilities:
- **Query routing** — send each query to the right shard(s), using the shard key.
- **Result merging** — collect partial results from several shards and combine them into one answer.
- **Routing choice** — a **targeted** query goes to one or a few shards; a query without the shard key is **broadcast** to all shards (scatter-gather). The page also mentions round-robin load balancing; in practice that applies to apps spreading connections over **several `mongos`** instances, while each `mongos` routes by shard key metadata. (my clarification)

How it works:
1. **Parse** the query to see which shards are involved.
2. **Execute** efficiently using the cached config metadata.
3. **Transparency** — the app treats the whole cluster like **one** instance.

## 5. Routing and query handling
1. `mongos` finds the relevant shards using config server metadata.
2. The query runs on those shards.
3. `mongos` **merges** the results, applies `sort`, `limit` and similar modifiers, and returns them.
4. The app never sees the distributed structure.

## Starting the components (my addition)
```bash
# config server replica set member
mongod --configsvr --replSet cfgRS --port 27301 --dbpath /data/cfg1
# shard replica set member
mongod --shardsvr  --replSet shardA --port 27401 --dbpath /data/shardA1
# router (no data of its own)
mongos --configdb cfgRS/localhost:27301 --port 27500
```
```javascript
// no-run
// on mongos
sh.addShard("shardA/localhost:27401");
sh.addShard("shardB/localhost:27402");
```

## One line to remember
**Shards hold data, config servers hold the map, `mongos` reads the map and routes**; each database has one **primary shard** for its unsharded collections.

---
← [Replica Set Deployment](04-replica-set-deployment.md) | [Section overview](README.md) · [Quick view](notes.md) | [Shard Keys](06-shard-keys.md) →
