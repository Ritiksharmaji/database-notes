# Scaling in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

**Scaling** means increasing a database's **capacity and performance** so it can handle more **data**, more **users** and heavier **processing**, while still working well.

Key points:
- Capacity is adjusted as data and workload **grow**.
- Performance stays **steady** as usage rises.
- Resources are used **efficiently** at large size.
- MongoDB has **built-in tools** (replica sets, sharding) for growth and traffic.

## Why scaling is needed
| Reason | How scaling helps |
|---|---|
| **More data** | spread data over several nodes so queries don't slow down |
| **More users** | handle more reads and writes at the same time and stay responsive |
| **Different workloads** | adapt as query patterns and processing needs change |
| **Fault tolerance** | data is spread out (and copied), so the system stays up when a server fails |
| **Cost control** | with horizontal scaling you add capacity **little by little** |

## Types of scaling
### 1. Horizontal scaling (scaling out)
- Spread the data over **many servers**. Each piece is a **shard**.
- The database is cut into **smaller parts**; each part holds a **subset** of the data.
- A shard can be one server or a **replica set**.
- All shards together form a **sharded cluster**, which gives scalability and availability.

```
                    ┌────────────┐
   app ───────────▶ │   mongos   │  (router)
                    └─────┬──────┘
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌────────────┐  ┌────────────┐  ┌────────────┐
   │  Shard A   │  │  Shard B   │  │  Shard C   │
   │ ids 1-1000 │  │ 1001-2000  │  │ 2001-3000  │
   └────────────┘  └────────────┘  └────────────┘
         (each shard holds only part of the data)
```

**Sharding** is MongoDB's horizontal scaling method:
- It improves **performance, scalability and write throughput** for large data.
- Big data sets are split over shards to **balance the load**.
- A **shard key** (a field or fields) decides which shard each document goes to. Each shard (a server or replica set) stores a **subset**.

### 2. Vertical scaling (scaling up)
Make **one server** stronger: more **CPU**, more **RAM**, faster or bigger **storage**.
- **Upgrading hardware** — a bigger machine, more cores, more memory, or SSD/NVMe disks.
- **More capacity** — one server handles more connections and heavier work.
- **Downtime risk** — swapping important parts may need the service to stop for a while.

```
   before                 after
  ┌────────┐          ┌──────────────┐
  │ 4 CPU  │   ───▶   │   16 CPU     │
  │ 8 GB   │          │   64 GB RAM  │
  │ HDD    │          │   NVMe SSD   │
  └────────┘          └──────────────┘
   (still one server, just bigger)
```

## Horizontal vs vertical scaling
| Point | Horizontal (out) | Vertical (up) |
|---|---|---|
| Approach | spread the work over many nodes | make one server stronger |
| How | **add machines** | upgrade CPU / RAM / disk |
| How far it goes | very far; handles big growth | limited; top hardware gets very expensive |
| Availability | replication keeps it up with little downtime | depends on backups; upgrades can cause downtime |
| Best for | unpredictable or fast growth | small or predictable growth |
| Example (my own) | a food-delivery app adds servers for the Diwali-night order rush | a school portal moves to a bigger server for its new video lectures |

## Replica sets
A **replica set** keeps **several synchronized copies** of the same data on different nodes. It gives **high availability** and **fault tolerance** during failures or maintenance.

```
                 writes + reads (default)
       app ───────────────────────────────▶ ┌───────────┐
        │                                   │  PRIMARY  │
        │                                   └─────┬─────┘
        │                    oplog (async copy)   │
        │                    ┌────────────────────┴───────────┐
        │  reads (optional)  ▼                                ▼
        └──────────────▶ ┌───────────┐                  ┌───────────┐
                         │ SECONDARY │                  │ SECONDARY │
                         └───────────┘                  └───────────┘
```

- **Primary node** — takes **all writes**, and serves reads by default. Only **one** primary at a time.
- **Secondary nodes** — copy the primary's data for redundancy. They can serve reads to spread read traffic, but those reads are **eventually consistent** (maybe a little behind).
- **Replication** — **asynchronous**: secondaries catch up shortly after the primary.
- **High availability** — the database keeps working if one or more nodes go down (a new primary is elected).

## Sharding vs replica sets
| Point | Sharding | Replica set |
|---|---|---|
| Main purpose | handle **huge data** and **heavy writes** | **redundancy** and **high availability** |
| Use it when | data size or write rate is too big for one server | you need to survive failures and maintenance |
| Data layout | data split into **chunks** by shard key; each shard has a **part** | every member has a **full copy**; no shard key |
| Writes | spread over shards, run **in parallel** | all go to the **primary** |
| Reads | sent through the **mongos** router, targeted by shard key | can be spread over members (read preference) |
| Fault tolerance | other shards keep working if one fails | a secondary takes over (new primary elected) |
| Consistency | eventual across shards (per the page) | strong on the primary; secondaries may lag |
| Failover | not by sharding itself — each shard is a replica set | **automatic** election |
| Metadata | **config servers** | the replica set's own config |
| Complexity | higher (config servers, shard key choice) | simpler |

In real production clusters you use **both**: every shard is itself a replica set. (my addition)

---
← [Schema Design Patterns (my addition)](08-schema-design-patterns.md) | [Section overview](README.md) · [Quick view](notes.md)
