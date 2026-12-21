# Replication and Sharding: Overview
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

Replication and sharding work **together** to give **high availability**, **fault tolerance** and **scalability**.

- **Replication** = the same data **copied** to several servers → reliability.
- **Sharding** = the data **divided** across several servers → handles big data and heavy load.

Benefits:
1. **Redundancy** — replication keeps extra copies.
2. **Distribution** — sharding spreads the data.
3. **High availability** — the system keeps running when a node fails.
4. **Performance and scalability** — the load is shared by many machines.

## Replication in MongoDB
Replication keeps **several copies** of the data on **different servers**. The group of servers that hold the same data is a **replica set**.

- **Primary node** — receives **all writes** and passes them on to the secondaries.
- **Secondary nodes** — keep copies of the data; they can also answer **reads** to spread the load.

```
                   ┌──────────────┐
   client ───────▶ │   PRIMARY    │  all writes
                   │  (oplog)     │
                   └──────┬───────┘
            replicate     │      replicate
          ┌───────────────┴───────────────┐
          ▼                               ▼
   ┌──────────────┐                ┌──────────────┐
   │  SECONDARY 1 │◀── heartbeat ─▶│  SECONDARY 2 │
   └──────────────┘                └──────────────┘
```

### Features of replication
| Feature | Meaning |
|---|---|
| **Replica set** | usually an **odd number** of nodes (3, 5, 7) that hold the same data; odd numbers make elections clear |
| **Read / write roles** | primary takes writes; secondaries can take reads |
| **Automatic failover** | if the primary dies, a secondary is **elected** as the new primary |
| **Oplog** | the **operations log**, a **capped collection** (fixed size, oldest entries overwritten) that records every change; secondaries replay it to stay in sync |

### Setting up replication (4 steps)
**Step 1 — start each `mongod` with replication turned on.** `--replSet` gives the set's name.
```bash
# one terminal per member (ports and folders are examples)
mongod --port 27101 --dbpath /data/rs-a --replSet classRS --bind_ip localhost
mongod --port 27102 --dbpath /data/rs-b --replSet classRS --bind_ip localhost
mongod --port 27103 --dbpath /data/rs-c --replSet classRS --bind_ip localhost
```

**Step 2 — initiate the replica set.** Connect to one member with mongosh and run `rs.initiate()`. That member becomes the **primary**.
```javascript
// no-run
// mongosh --port 27101
rs.initiate();
```

**Step 3 — add the secondaries.** Run on the primary. Each new member copies the data from the primary **asynchronously**.
```javascript
// no-run
rs.add("localhost:27102");
rs.add("localhost:27103");
```

**Step 4 (optional) — automate it with a script.** A small shell script can create the data folders, start the `mongod` processes and initiate the set:
```bash
#!/bin/bash
# make-replset.sh  (my own version)
for p in 27101 27102 27103; do
  mkdir -p /data/rs-$p
  mongod --port $p --dbpath /data/rs-$p --replSet classRS --bind_ip localhost \
         --fork --logpath /data/rs-$p/mongod.log
done
mongosh --port 27101 --eval '
rs.initiate({ _id: "classRS", members: [
  { _id: 0, host: "localhost:27101" },
  { _id: 1, host: "localhost:27102" },
  { _id: 2, host: "localhost:27103" } ] })'
```
Run it with `bash make-replset.sh`. (`--fork` runs mongod in the background; it works on Linux/macOS, not Windows. — my addition)

**Takeaway:** replication protects against **data loss**, keeps the database **up** when a server fails, and lets you **scale reads** by sending some queries to secondaries.

## Looking at a replica set (read-only, runnable)
These helpers only **read** information, so they are safe. I print only the fields that do not change between runs. (my addition)

```javascript
// replset
// rs.status(): live state of every member
const st = rs.status();
print("set: " + st.set + ", ok: " + st.ok);
// result: set: rs0, ok: 1
st.members.forEach(m => print(m._id + " " + m.name + " " + m.stateStr + " health=" + m.health));
// result: 0 127.0.0.1:27018 PRIMARY health=1

// rs.conf(): the saved configuration
const cfg = rs.conf();
print("config _id: " + cfg._id);
// result: config _id: rs0
printjson(cfg.members.map(m => ({ _id: m._id, host: m.host, priority: m.priority, votes: m.votes,
                                   hidden: m.hidden, arbiterOnly: m.arbiterOnly })));
// result: [ { _id: 0, host: '127.0.0.1:27018', priority: 1, votes: 1, hidden: false, arbiterOnly: false } ]

// db.hello(): what this node is right now (drivers use this to find the primary)
const h = db.hello();
printjson({ setName: h.setName, isWritablePrimary: h.isWritablePrimary, secondary: h.secondary, hosts: h.hosts });
// result: { setName: 'rs0', isWritablePrimary: true, secondary: false, hosts: [ '127.0.0.1:27018' ] }
```
My test set has only **one** member, which is enough to learn the commands. A real set needs at least three. (my addition)

## Sharding in MongoDB
Sharding **splits** the data over several servers so that very large data sets and very high traffic can be handled.

Core components:
| Component | Job |
|---|---|
| **Shards** | each stores **a part** of the data |
| **Config servers** | store the cluster's **metadata**: which data is on which shard |
| **Query routers (`mongos`)** | receive client requests and send them to the right shard(s) |

### Setting up sharding: the three parts
1. **Shard servers** — each shard runs as a **replica set**, so each shard is fault tolerant.
2. **Config servers** — hold the metadata and routing information (also a replica set).
3. **`mongos` routers** — the entry point for clients; they forward each request to the right shard.

```
                     client apps
                          │
                 ┌────────┴────────┐
                 ▼                 ▼
            ┌─────────┐       ┌─────────┐        ┌──────────────────┐
            │ mongos  │       │ mongos  │◀──────▶│ config servers   │
            └────┬────┘       └────┬────┘        │ (replica set)    │
                 └───────┬─────────┘             └──────────────────┘
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
   ┌──────────┐    ┌──────────┐    ┌──────────┐
   │ Shard 1  │    │ Shard 2  │    │ Shard 3  │
   │ (rs)     │    │ (rs)     │    │ (rs)     │
   └──────────┘    └──────────┘    └──────────┘
```

### The shard key
- MongoDB decides **where each document goes** using the **shard key**.
- A field with **high cardinality** (many different values), like a user id or a timestamp, spreads the data **more evenly**.

## Replication vs sharding
| Point | Replication | Sharding |
|---|---|---|
| Purpose | redundancy, high availability | horizontal scaling for big data |
| Data placement | **copies** of all data on every member | data **split** across shards |
| Components | primary + secondaries (+ arbiter) | shards, config servers, `mongos` |
| Operations | primary writes; secondaries may read | each shard handles its part; queries routed to the right shards |
| Benefits | fault tolerance, backup copy, read scaling | performance, scalability, storage capacity |
| Focus | **reliability** and **availability** | **handling large data** efficiently |

## SQL ↔ MongoDB (my addition)
| PostgreSQL / MySQL world | MongoDB |
|---|---|
| primary + streaming replicas (WAL shipping) | replica set (oplog) |
| manual or tool-based failover (Patroni, etc.) | **built-in** automatic election |
| table partitioning / Citus sharding | built-in sharding with `mongos` |
| WAL | oplog (logical) + journal (on-disk) |

## One line to remember
**Replication copies** the data (safety, availability); **sharding splits** the data (size, speed). Production clusters use **both**.

---
[Section overview](README.md) · [Quick view](notes.md) | [Listening for Changes to a Collection](02-listening-for-changes-to-a-collection.md) →
