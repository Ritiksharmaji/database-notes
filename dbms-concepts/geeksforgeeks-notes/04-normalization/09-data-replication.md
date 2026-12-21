# Data Replication
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


**Data replication** = keeping **copies of the same data at several sites/nodes** of a distributed database.

Goals: better **availability**, **reliability**, **performance** and **fault tolerance**.
- Users read from a **local** copy.
- The system keeps working when some sites **fail**.
- Load is **spread** across servers.

Terms: data is copied from a **source** (also called **publisher**) to a **replica** (also called **subscriber** or **target**), so users everywhere see consistent, up-to-date data.

(my addition) Link to this section: normalization removes *unplanned* redundancy inside one database; replication and denormalization add *planned, controlled* redundancy for speed and safety.

## Why we need it
- Data stays available if one server fails.
- Faster access through local copies.
- More reliability and fault tolerance.
- **Load balancing** - reads spread over replicas.
- Easier **disaster recovery** and backups.

## Types of replication

| Type | How it works | Good for |
|---|---|---|
| **Transactional** | Full copy first, then every change sent **in real time and in the same order** -> transactional consistency | Server-to-server needing accuracy: banking, e-commerce |
| **Snapshot** | Sends the whole data **as it is at one moment**, periodically; does not track single changes | Data that changes rarely. Slow because the full set is resent |
| **Merge** | Publisher **and** subscribers change data independently; changes are **merged** later | Mobile / offline users who sync later, field data apps. Complex |
| **Master-slave** | One **master** takes all writes; **slaves** have read-only copies | Simple sync, high consistency |
| **Multi-master** | **Every** node accepts writes and passes them to the others | Large high-availability systems; needs **conflict detection and resolution** |
| **Peer-to-peer** | Each node is both master and slave, handles reads and writes | Redundancy, high availability |
| **Single source** | One source feeds many targets | Central control, distributed reads; adds load on the source |

```
Master-slave                      Multi-master / peer-to-peer
                                     
   writes                            writes      writes
     |                                 |            |
  [MASTER] ---copy---> [SLAVE 1]    [NODE A] <---> [NODE B]
     |                 (reads)          ^ \        / ^
     +-------copy----> [SLAVE 2]        |  \      /  |
                       (reads)          |   [NODE C] |
                                        +-- writes --+
```

## Replication schemes

### 1. Full replication
The **whole database** is copied to **every** site.
- Advantages: very high availability; fast local queries; good performance for global queries.
- Disadvantages: hard concurrency control; updates are slow because every site must change; consistency is complex; much more storage.

```
 users --> [central server] --> original DB ==full copy==> replica DB (at every site)
```

### 2. No replication
Each data item is stored at **exactly one** site.
- Advantages: few concurrency problems; simple recovery and management.
- Disadvantages: poor availability (single point of failure); slower responses because access is centralized.

### 3. Partial replication
Only **some fragments** are copied, chosen by importance or how often they are read.
- Advantages: saves storage; flexible; good performance for critical data.
- Disadvantages: complex setup; different sites may see different data.

## Advantages
- **Better performance** - read from a nearby replica.
- **Higher availability** - copies keep serving during failures.
- **Scalability** - reads spread out, less load on the primary.
- **Faster responses** - nearby copies answer quickly.
- **Reliability** - many copies protect against loss or corruption.

## Disadvantages
- **Complexity** - careful setup and synchronization needed.
- **Inconsistency risk** - simultaneous updates at different sites can conflict.
- **More storage and bandwidth**.
- **Maintenance overhead** - monitoring and admin work.
- **Update conflicts** - need resolution rules.

## Applications
- **OLTP** (online transaction processing)
- **Data warehousing and analytics**
- **Distributed database systems**
- **CDNs** (content delivery networks)
- **Cloud and high-availability systems**

(my addition) In PostgreSQL, built-in **streaming replication** is master-slave style (primary + read-only standbys), and **logical replication** works like publisher/subscriber:

```sql
-- no-run
-- needs two separate servers; shown only for the shape of the commands
-- on the publisher (source):
CREATE PUBLICATION shop_pub FOR TABLE orders, customers;
-- on the subscriber (replica):
CREATE SUBSCRIPTION shop_sub
  CONNECTION 'host=primary.example dbname=shop user=replicator'
  PUBLICATION shop_pub;
```

**One line to remember:** Replication = same data on many sites for availability and speed, paid for with sync complexity and possible conflicts.

---

---
← [Denormalization](08-denormalization.md) | [Section overview](README.md) · [Quick view](notes.md)
