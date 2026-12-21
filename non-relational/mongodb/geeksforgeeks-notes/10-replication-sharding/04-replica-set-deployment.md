# Replica Set Deployment
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

A replica set is a group of servers with the same data. It gives **high availability** and **fault tolerance**, with **automatic failover** and synced copies.

Benefits:
- **High availability** — a new primary is chosen automatically if the current one fails.
- **Fault tolerance** — several copies keep the data reachable during failures.
- **Scalability** — secondaries can serve reads; only the primary writes.
- **Consistency** — replication is **asynchronous**, so secondaries **eventually** match the primary (eventual consistency).

## Architecture
- **Primary** — handles all writes and records them for replication.
- **Secondaries** — copy the primary, keep identical data, can serve reads.
- **Arbiter** — no data; votes in elections to help form a quorum.

## Deployment steps
**Step 1 — prepare servers.** Get several physical or virtual machines that can **reach each other** over the network.

**Step 2 — install MongoDB** on every server, following the steps for its operating system.

**Step 3 — plan the configuration.** Decide the **replica set name**, the **role** of each member, and every member's **network address**.
```bash
# three members on one machine for practice (names/paths are my own)
mongod --replSet collegeRS --port 27201 --dbpath /data/college-1 --bind_ip localhost
mongod --replSet collegeRS --port 27202 --dbpath /data/college-2 --bind_ip localhost
mongod --replSet collegeRS --port 27203 --dbpath /data/college-arb --bind_ip localhost
```
All three are started the same way. The arbiter becomes an arbiter only in the **configuration** in step 5, not by the start command.

**Step 4 — start every instance** with `--replSet`, a port and a data path, so they can find each other. In a config file the same settings look like this (my addition):
```yaml
# /etc/mongod.conf (one per member)
net:
  port: 27201
  bindIp: localhost
storage:
  dbPath: /data/college-1
replication:
  replSetName: collegeRS
```

**Step 5 — initiate the set.** Connect to the first member with mongosh and pass a configuration document:
```javascript
// no-run
// mongosh --port 27201
rs.initiate({
  _id: "collegeRS",                       // must equal --replSet
  members: [
    { _id: 0, host: "localhost:27201" },
    { _id: 1, host: "localhost:27202" },
    { _id: 2, host: "localhost:27203", arbiterOnly: true }
  ]
});
// result: { ok: 1, '$clusterTime': {...}, operationTime: Timestamp(...) }
```
`ok: 1` means the set was created with those members. Wait a few seconds, then `rs.status()` shows one `PRIMARY`, one `SECONDARY` and one `ARBITER`.

Notes (my addition):
- Host names in `members` must be **resolvable and reachable** from every member (use real DNS names or IPs in production, not `localhost`).
- The old `mongo` shell is replaced by **`mongosh`**.

## Handling failures
- **Automatic failover** — when the primary fails, a secondary is **promoted**, and work continues (usually within about 10–12 seconds — my addition).
- **Automatic recovery** — a member that dropped out (network issue, maintenance) **rejoins** on its own and catches up from the oplog.
- **Data synchronization** — all members copy from the primary, keeping the data consistent.

## Connecting to a replica set (my addition)
List several members and the set name in the URI. The driver finds the current primary by itself and follows failovers.
```bash
mongosh "mongodb://localhost:27201,localhost:27202/college?replicaSet=collegeRS"
```

## One line to remember
Deploy = **start each mongod with `--replSet`**, then **`rs.initiate()` once** with the member list; failover and recovery are automatic after that.

---
← [Replica Set Members](03-replica-set-members.md) | [Section overview](README.md) · [Quick view](notes.md) | [Sharded Cluster Components](05-sharded-cluster-components.md) →
