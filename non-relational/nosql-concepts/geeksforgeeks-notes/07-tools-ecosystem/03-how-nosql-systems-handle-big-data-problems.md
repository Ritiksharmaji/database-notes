# How NoSQL Systems Handle Big Data Problems
> Part of **NoSQL Tools and Ecosystem** (GeeksforGeeks NoSQL tutorial, section 7). Notes are in my own words.


NoSQL databases were built for **Big Data**. They offer **scale, flexibility and speed**.

The usual Big Data challenges are:
- **Storing** a huge amount of data.
- **Processing** data that arrives at high speed (streams).
- **Managing** many different data formats.
- **Staying available** and **fault tolerant** when machines fail.

These match the famous "**V**s" of Big Data (my addition): **Volume** (size), **Velocity** (speed), **Variety** (formats), and often **Veracity** (trust) and **Value**.

NoSQL answers these with seven techniques.

## 1. Horizontal scalability
Data is spread across **many servers**. To get more storage and more processing power, you **add servers** (scale out) instead of buying one bigger machine (scale up). Performance stays good as the data grows.

Example: one server's disk is almost full. New servers join the cluster and take part of the load.

```
Scale UP (vertical)                Scale OUT (horizontal)
+-----------+                      +-----+  +-----+  +-----+  +-----+
|  BIGGER   |                      | S1  |  | S2  |  | S3  |  | S4  |  <- just add one more
|  SERVER   |                      +-----+  +-----+  +-----+  +-----+
+-----------+
 limit: one machine's max size      limit: almost none
```

## 2. Distributed data storage
The data lives on **many nodes**, not on one machine. This gives:
- **Faster access** (many machines answer in parallel),
- **Better fault tolerance** (one dead node does not lose everything),
- **Less load** on each server.

## 3. Flexible schema design
No schema has to be declared in advance, unlike a relational table. Records in the same collection can have **different fields**. Structured, semi-structured and unstructured data all fit.

```javascript
db.sensor_readings.drop();
// three devices, three different shapes, one collection
db.sensor_readings.insertMany([
  { _id: 1, device: "door-1",  type: "door",  open: true,  at: ISODate("2026-03-15T09:00:00Z") },
  { _id: 2, device: "temp-7",  type: "temp",  celsius: 31.5, humidity: 60, at: ISODate("2026-03-15T09:00:05Z") },
  { _id: 3, device: "cam-2",   type: "camera", tags: ["person", "bag"], frame: { w: 1280, h: 720 },
    at: ISODate("2026-03-15T09:00:07Z") }
]);

// query a field that only some documents have
printjson(db.sensor_readings.find({ celsius: { $gt: 30 } }, { _id: 0, device: 1, celsius: 1 }).toArray());
// result: [ { device: 'temp-7', celsius: 31.5 } ]

// count readings per type
printjson(db.sensor_readings.aggregate([
  { $group: { _id: "$type", n: { $sum: 1 } } }, { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'camera', n: 1 }, { _id: 'door', n: 1 }, { _id: 'temp', n: 1 } ]
```

## 4. High-speed data processing
NoSQL stores are tuned for **fast reads and writes**, and can take in large amounts of **real-time** data. Typical users: **social media**, **online games** and **IoT** systems.

One common trick is to send many writes in **one batch** and let the server apply them without waiting for order (my addition):

```javascript
db.clicks.drop();
const ops = [];
for (let i = 1; i <= 1000; i++) {
  ops.push({ insertOne: { document: { _id: i, user: "u" + (i % 4), page: "/course/" + (i % 3) } } });
}
const res = db.clicks.bulkWrite(ops, { ordered: false });
print(res.insertedCount);
// result: 1000
printjson(db.clicks.aggregate([
  { $group: { _id: "$page", hits: { $sum: 1 } } }, { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: '/course/0', hits: 333 }, { _id: '/course/1', hits: 334 }, { _id: '/course/2', hits: 333 } ]
```

## 5. Replication for high availability
**Several copies** of the data are kept on **different servers**. If one server fails, a **replica** keeps answering requests.

Benefits:
- **Less downtime**,
- **More reliability**,
- **Better disaster recovery**.

```
           writes
   app ------------> PRIMARY ----copy----> SECONDARY 1
                        |
                        +-------copy----> SECONDARY 2

   PRIMARY dies  ->  the secondaries vote  ->  one becomes the new PRIMARY
```

In MongoDB this is a **replica set** (my addition). The block below reads the status of our practice replica set (it has only one member).

```javascript
// replset
const st = rs.status();
print(st.set);
// result: rs0
printjson(st.members.map(m => m.stateStr));
// result: [ 'PRIMARY' ]
```

## 6. Partitioning (sharding)
A large dataset is cut into **smaller pieces called shards**. Each shard lives on a **different server**.

Benefits:
- **Faster queries** (each server searches less data),
- **Better scalability**,
- **Better load balancing**.

```
              customers (10 million documents)
                         |
              shard key = customerId (hashed)
         +---------------+----------------+
         v               v                v
     Shard A          Shard B          Shard C
   ~3.3 million     ~3.3 million     ~3.3 million
```

A quick simulation of hash-style spreading, without a real sharded cluster (my addition):

```javascript
db.customers.drop();
const docs = [];
for (let id = 1; id <= 9; id++) docs.push({ _id: id, name: "cust" + id });
db.customers.insertMany(docs);

// pretend shard number = id mod 3
printjson(db.customers.aggregate([
  { $group: { _id: { $mod: ["$_id", 3] }, ids: { $push: "$_id" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 0, ids: [ 3, 6, 9 ] }, { _id: 1, ids: [ 1, 4, 7 ] }, { _id: 2, ids: [ 2, 5, 8 ] } ]
```

In real MongoDB you would run `sh.shardCollection("shop.customers", { customerId: "hashed" })` on a sharded cluster (my addition).

## 7. Support for many data types
NoSQL handles **structured** (fixed fields), **semi-structured** (JSON, XML) and **unstructured** (text, images, logs) data. This variety is exactly what Big Data apps produce, so NoSQL handles **data-heavy** applications efficiently.

| Data kind | Example (my own) | Good NoSQL fit |
|---|---|---|
| Structured | marks table: student, subject, score | wide-column, document |
| Semi-structured | JSON order with nested items | document |
| Unstructured | lecture video metadata + transcript text | document / object store + search |

## Where this is used
| Area | What NoSQL stores there |
|---|---|
| **Social media** | posts, comments, likes, follows |
| **E-commerce** | product catalog, orders, customer profiles, carts |
| **Real-time analytics** | events processed and summarised as they arrive |
| **IoT** | readings from connected devices |
| **Online gaming** | player profiles, scores, game state |

**One line to remember:** NoSQL beats Big Data with **scale-out, distribution, flexible schema, fast writes, replication and sharding**.

---
← [Integration Databases in NoSQL](02-integration-databases-in-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Open-Source NoSQL Databases and Their Features](04-open-source-nosql-databases-and-their-features.md) →
