# Popular NoSQL Databases
> Source topics: GeeksforGeeks NoSQL tutorial, section 3. Notes are in my own words.

This section introduces the best-known NoSQL databases, one per topic, and ends with a list for data science and a comparison table.

| Topic | Type | One-word idea |
|---|---|---|
| MongoDB | document | flexible JSON documents |
| Apache Cassandra | wide-column | masterless ring |
| Redis | key-value (in memory) | speed / cache |
| CouchDB | document | HTTP + sync |
| Neo4j | graph | relationships |
| Firebase | Backend-as-a-Service with NoSQL databases | real-time apps |
| NoSQL for data science | list of 6 + others | analytics at scale |

Only **MongoDB** is installed on this machine, so only the MongoDB code runs. Cassandra CQL, Redis commands, Cypher and Firebase code are shown as **illustrations** (marked `no-run`, or in `sql` / `bash` / `text` blocks).

## ===== MongoDB: An Introduction =====
**MongoDB** is a **NoSQL document database**. It stores data as **documents** in **BSON**, a binary form of JSON, which is fast to store and read.

- **License**: MongoDB is released under the **SSPL** (Server Side Public License). The **Open Source Initiative does not accept SSPL** as an open-source license, because of its limits on offering MongoDB as a commercial service. (my addition: the code is still public; the limit mainly hits cloud providers that would sell "MongoDB as a service".)

### A sample document
One document can mix many data types and nested structures (my data):

```javascript
db.articles.drop()
db.articles.insertOne({
  _id: "A-17",                          // unique id of the document
  title: "Indexes in Plain English",    // string
  author: "Neha Rao",                   // string
  url: "https://example.com/indexes",   // string
  tags: ["database", "index", "guide"], // array of strings
  published: true,                      // boolean
  views: 1240                           // number
})

const doc = db.articles.findOne({ _id: "A-17" })
printjson(doc)
// result:
// {
//   _id: 'A-17', title: 'Indexes in Plain English', author: 'Neha Rao',
//   url: 'https://example.com/indexes', tags: [ 'database', 'index', 'guide' ],
//   published: true, views: 1240
// }

// the BSON type of each field (my addition)
printjson(db.articles.aggregate([
  { $project: { _id: 0, title: { $type: "$title" }, tags: { $type: "$tags" },
                published: { $type: "$published" }, views: { $type: "$views" } } }
]).toArray())
// result: [ { title: 'string', tags: 'array', published: 'bool', views: 'int' } ]
```

### How MongoDB works: a sharded cluster
For big data MongoDB runs as a **sharded cluster**. The parts work together like this:

| Part | Job |
|---|---|
| **Client application** | sends read and write requests (through a driver) |
| **Query router (`mongos`)** | receives each request and decides **which shard** must handle it |
| **Config servers** | store the cluster **metadata**: which data range lives on which shard |
| **Shards** | each shard holds **part of the data**; together they split the data horizontally; each shard is a **replica set** |
| **Primary node** | in each replica set, the **only node that takes writes** |
| **Secondary nodes** | **copy** the primary's data, give **high availability** (one becomes primary if the primary fails), and **can serve reads** |

```text
                     +---------------------+
                     |  Client application |
                     +----------+----------+
                                | requests
                         +------v------+        +-------------------------+
                         |   mongos    |<------>| Config servers (replica |
                         | query router|  "where| set): chunk -> shard map |
                         +--+-------+--+  is it"+-------------------------+
                            |       |
             +--------------+       +---------------+
             v                                      v
   +----------------------+              +----------------------+
   | Shard 1 (replica set)|              | Shard 2 (replica set)|
   |  [PRIMARY]  <- writes|              |  [PRIMARY]  <- writes|
   |   |  replicate       |              |   |  replicate       |
   |   v         v        |              |   v         v        |
   | [SECONDARY][SECONDARY]              | [SECONDARY][SECONDARY]
   |  students A-M        |              |  students N-Z        |
   +----------------------+              +----------------------+
```

#### Looking at a replica set (my addition)
The local test replica set has only one member, so it is its own primary:

```javascript
// replset
const st = rs.status()
print("set name:", st.set)
// result: set name: rs0
printjson(st.members.map(m => m.stateStr))
// result: [ 'PRIMARY' ]
print("is writable primary:", db.hello().isWritablePrimary)
// result: is writable primary: true
```

### CRUD operations
The four basic operations:

| Letter | Meaning | MongoDB methods | SQL (my addition) |
|---|---|---|---|
| **C**reate | add new documents to a collection | `insertOne`, `insertMany` | `INSERT` |
| **R**ead | get documents that match a filter | `find`, `findOne` | `SELECT ... WHERE` |
| **U**pdate | change existing documents | `updateOne`, `updateMany`, `replaceOne` | `UPDATE` |
| **D**elete | remove documents | `deleteOne`, `deleteMany` | `DELETE` |

```javascript
db.students.drop()

// Create
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",  marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi", marks: 67 },
  { _id: 3, name: "Neha",  city: "Pune",  marks: 91 },
  { _id: 4, name: "Karan", city: "Delhi", marks: 48 }
])

// Read: students from Pune with marks above 80
printjson(db.students.find({ city: "Pune", marks: { $gt: 80 } }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Update: give Karan 5 grace marks
db.students.updateOne({ name: "Karan" }, { $inc: { marks: 5 } })
print(db.students.findOne({ name: "Karan" }).marks)
// result: 53

// Delete: remove students below 60
printjson(db.students.deleteMany({ marks: { $lt: 60 } }))
// result: { acknowledged: true, deletedCount: 1 }
print(db.students.countDocuments())
// result: 3
```

### Key features
1. **Document-oriented**: related data stays together in one flexible document, not split across tables.
2. **Indexing**: indexes avoid **full collection scans**, which matters a lot for big collections.
3. **Scalability**: **sharding** spreads data over many servers; add machines to grow.
4. **Replication and high availability**: copies on several servers give **redundancy** and **fault tolerance**.
5. **Aggregation**: summarise data like SQL `GROUP BY`, with `$sum`, `$avg`, `$min`, `$max` and more.

```javascript
db.students.drop()
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",  marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi", marks: 67 },
  { _id: 3, name: "Neha",  city: "Pune",  marks: 91 },
  { _id: 4, name: "Karan", city: "Delhi", marks: 48 }
])

// Indexing: with an index on city, the query uses IXSCAN instead of COLLSCAN
db.students.createIndex({ city: 1 })
const stage = db.students.find({ city: "Pune" }).explain().queryPlanner.winningPlan
print(JSON.stringify(stage).includes("IXSCAN") ? "index used" : "full scan")
// result: index used

// Aggregation: like SELECT city, COUNT(*), AVG(marks), MIN(marks), MAX(marks) ... GROUP BY city
printjson(db.students.aggregate([
  { $group: { _id: "$city", count: { $sum: 1 }, avg: { $avg: "$marks" },
              min: { $min: "$marks" }, max: { $max: "$marks" } } },
  { $sort: { _id: 1 } }
]).toArray())
// result:
// [
//   { _id: 'Delhi', count: 2, avg: 57.5, min: 48, max: 67 },
//   { _id: 'Pune', count: 2, avg: 86.5, min: 82, max: 91 }
// ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `SELECT name FROM students WHERE city='Pune' AND marks > 80` | `find({ city: "Pune", marks: { $gt: 80 } }, { name: 1 })` |
| `CREATE INDEX ON students(city)` | `createIndex({ city: 1 })` |
| `SELECT city, AVG(marks) FROM students GROUP BY city` | `aggregate([{ $group: { _id: "$city", avg: { $avg: "$marks" } } }])` |

### Real-world applications
- **Websites and apps**: online shops keep **product catalogues**, **user profiles** and **order history**.
- **Real-time analytics**: track activity and sales as they happen, for example top-selling products during a festival sale.
- **Content management and personalisation**: manage changing content and give **recommendations** (for example films based on what you watched).
- **Big data and IoT**: large amounts of unstructured data from sensors, logs and social media.

### Language support
MongoDB has **official drivers** for many languages, so it is easy to use from any app: **C**, **C++**, **Rust**, **C#**, **Java**, **Node.js**, **Perl**, **PHP**, **Python**, **Ruby**, **Scala**, **Go** and **Erlang** (the list on the page; my addition: some of these, like Perl and Erlang, are now community-maintained rather than official, and **Kotlin** and **Swift** have official drivers).

```javascript
// no-run (Node.js app code, needs the "mongodb" npm package)
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://127.0.0.1:27017");
await client.connect();
const top = await client.db("school").collection("students")
  .find({ marks: { $gt: 80 } }).toArray();
console.log(top);
await client.close();
```

### No fixed schema
Unlike a relational database, MongoDB **does not force a schema**, so the app can change as requirements change. (my addition: you **can** add rules when you want them, with **schema validation**.)

```javascript
db.students.drop()
db.createCollection("students", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "marks"],
    properties: { marks: { bsonType: "int", minimum: 0, maximum: 100 } }
  } }
})
db.students.insertOne({ name: "Asha", marks: 82 })          // ok
try {
  db.students.insertOne({ name: "Ravi", marks: 140 })       // breaks the rule
} catch (e) {
  print(e.errmsg)
}
// result: Document failed validation
print(db.students.countDocuments())
// result: 1
```

**One line to remember:** MongoDB = BSON documents + indexes + aggregation, scaled out with sharding and kept safe with replica sets.

## ===== Apache Cassandra =====
**Apache Cassandra** is an **open-source, distributed NoSQL database** built to handle **huge data** across **many servers**. It can store structured, semi-structured and unstructured data.

Key points:
- **Limited ACID**: Cassandra gives ACID-like guarantees **only inside one partition** (one row / one partition key).
- **Scalable, highly available and fault-tolerant**: grows with demand and keeps working when parts fail.
- **No full multi-row or multi-table transactions**: you cannot wrap changes to several partitions or tables into one ACID transaction. (my addition: it has **lightweight transactions** (`IF NOT EXISTS`, compare-and-set) and **batches**, but these are not general transactions.)

### Masterless ring architecture
- Cassandra is **masterless** and **peer-to-peer**: **all nodes are equal**. There is no leader, so there is **no single point of failure**.
- Data is copied to several nodes (**replicas**). You choose how when you create a **keyspace**, by setting a **replication strategy** and a **replication factor (RF)**.

```text
            Masterless ring (6 equal nodes)
                    N1
               N6         N2          a write for partition key "S1"
                                      can go to ANY node (the coordinator),
               N5         N3          which forwards it to the replicas
                    N4
   hash("S1") lands on N2 -> with RF = 3 the copies go to N2, N3, N4
```

### Cassandra and the CAP theorem
- Cassandra favours **Availability** and **Partition tolerance** (an **AP** system).
- It has **tunable consistency**: each query picks a consistency level (`ONE`, `QUORUM`, `ALL`, ...), trading consistency against availability.

```text
            C
           /\
          /  \
         /    \
        A------P    Cassandra sits on the A-P side,
                    but QUORUM reads + QUORUM writes give strong consistency (my addition)
```

(my addition) Rule of thumb: if **R + W > RF** (replicas read + replicas written > replication factor), every read sees the latest write. With RF = 3, `QUORUM` = 2, and 2 + 2 > 3.

### Example: creating a keyspace with RF = 3
A **keyspace** is Cassandra's top-level container (like a database/schema). This one keeps **three copies** of every partition on different nodes:

```sql
-- no-run (Cassandra CQL)
CREATE KEYSPACE college
  WITH replication = { 'class': 'SimpleStrategy', 'replication_factor': 3 };
```

```text
RF = 3: each partition lives on 3 nodes
   partition "S1"  ->  N2 (copy 1)  N3 (copy 2)  N4 (copy 3)
   partition "S2"  ->  N5 (copy 1)  N6 (copy 2)  N1 (copy 3)
   any one node can die and every partition still has 2 copies
```

(my addition) `SimpleStrategy` is for one data centre / learning. Production uses `NetworkTopologyStrategy`, with an RF per data centre.

### cqlsh
**`cqlsh`** is Cassandra's **command-line shell**. You type **CQL** (Cassandra Query Language) in it.

```bash
# no-run (Cassandra not installed here)
cqlsh 127.0.0.1 9042
```

### Basic CQL operations, step by step
**Step 1: create a keyspace** (one copy only, fine for a laptop):
```sql
-- no-run (Cassandra CQL)
CREATE KEYSPACE staff WITH replication = { 'class': 'SimpleStrategy', 'replication_factor': 1 };
```

**Step 2: select the keyspace.** The syntax is `USE <keyspace_name>;`
```sql
-- no-run (Cassandra CQL)
USE staff;
```

**Step 3: create a table** (`name` is the primary key, so it decides the partition):
```sql
-- no-run (Cassandra CQL)
CREATE TABLE employees (
  name     text PRIMARY KEY,
  emp_id   int,
  city     text,
  email    text
);
```

**Step 4: insert data.** Two rows may share an `emp_id`, because uniqueness is only on the **primary key** (`name`):
```sql
-- no-run (Cassandra CQL)
INSERT INTO employees (name, emp_id, city, email) VALUES ('Asha',       2001, 'Pune',      'asha@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Asha Kapoor',2001, 'Bengaluru', 'asha.k@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Ravi',       2002, 'Delhi',     'ravi@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Neha',       2003, 'Hyderabad', 'neha@example.com');
INSERT INTO employees (name, emp_id, city, email) VALUES ('Karan',      2004, 'Jaipur',    'karan@example.com');
```

**Step 5: read data.**
```sql
-- no-run (Cassandra CQL)
SELECT * FROM employees;
-- returns all 5 rows, in token (hash) order, not in insert order (my addition)
```

(my addition) Two CQL surprises for SQL users:
- An `INSERT` on an existing primary key **silently overwrites** it (it is an **upsert**).
- `SELECT * FROM employees WHERE city = 'Pune'` is **rejected** unless `city` is part of the key or indexed (or you add `ALLOW FILTERING`), because Cassandra refuses queries that must scan every node.

#### The same steps in MongoDB (my addition)
```javascript
db.employees.drop()
db.employees.insertMany([
  { _id: "Asha",        emp_id: 2001, city: "Pune",      email: "asha@example.com" },
  { _id: "Asha Kapoor", emp_id: 2001, city: "Bengaluru", email: "asha.k@example.com" },
  { _id: "Ravi",        emp_id: 2002, city: "Delhi",     email: "ravi@example.com" }
])

// like Cassandra INSERT on an existing key: overwrite (upsert)
db.employees.replaceOne({ _id: "Ravi" }, { emp_id: 2002, city: "Noida", email: "ravi@example.com" }, { upsert: true })

// unlike Cassandra, filtering on a non-key field is allowed
printjson(db.employees.find({ emp_id: 2001 }, { _id: 1 }).sort({ _id: 1 }).toArray())
// result: [ { _id: 'Asha' }, { _id: 'Asha Kapoor' } ]
print(db.employees.findOne({ _id: "Ravi" }).city)
// result: Noida
```

| Cassandra CQL | MongoDB (my addition) |
|---|---|
| keyspace | database |
| table (column family) | collection |
| `PRIMARY KEY (partition key, clustering cols)` | `_id` + shard key |
| `INSERT` (always upsert) | `insertOne` (error on duplicate `_id`) or `replaceOne(..., { upsert: true })` |
| consistency level `QUORUM` | write concern `"majority"` / read concern `"majority"` |

**One line to remember:** Cassandra is a masterless ring of equal nodes, tuned for massive writes and always-on availability, with consistency you dial per query.

## ===== Redis =====
**Redis** (**RE**mote **DI**ctionary **S**erver) is an **in-memory data store** built for very fast data access.
- It supports many **data structures**: strings, hashes, lists, sets and more.
- It offers **persistence** (saving to disk), **key expiry** and **replication**.

### How Redis caching works
Redis keeps **frequently used data** in memory for a short time, so the app makes **fewer database queries** and answers faster.

Example: an online shop caches the details of popular products.
1. A customer asks for a product. The app **checks Redis first**.
2. If the data is there, return it at once: a **cache hit**.
3. If not, the app reads it from the main database: a **cache miss**.
4. The app **stores** that data in Redis (usually with an expiry) and returns it.

This is the **cache-aside** (lazy loading) pattern.

```text
            1. GET product:42
   App ---------------------------> Redis
    |  <--- 2. hit: return data ---   |
    |                                  |
    |  3. miss: read from DB           |
    +-----------> Database             |
    |  <--------- row                  |
    |  4. SET product:42 ... EX 600    |
    +--------------------------------->+
    returns data to the customer
```

#### Cache-aside, simulated with MongoDB as the "cache" (my addition)
Here a `cache` collection with a **TTL index** plays Redis, and `products` plays the main database. (A TTL index deletes documents after a time; MongoDB's TTL monitor runs about once a minute, so it is coarser than Redis.)

```javascript
db.products.drop()
db.cache.drop()
db.products.insertOne({ _id: 42, name: "Scientific calculator", price: 950 })
db.cache.createIndex({ createdAt: 1 }, { expireAfterSeconds: 600 })   // like EX 600

function getProduct(id) {
  const hit = db.cache.findOne({ _id: "product:" + id })
  if (hit) { print("cache hit"); return hit.value }
  print("cache miss")
  const row = db.products.findOne({ _id: id })
  db.cache.insertOne({ _id: "product:" + id, value: row, createdAt: new Date() })
  return row
}

printjson(getProduct(42))
// result:
// cache miss
// { _id: 42, name: 'Scientific calculator', price: 950 }
printjson(getProduct(42))
// result:
// cache hit
// { _id: 42, name: 'Scientific calculator', price: 950 }
```

### Redis example in Python
Redis has client libraries for many languages. The basic steps in Python:

**Step 1: install and run Redis**, listening on `localhost`, port **6379**, then install the client:
```bash
# no-run (Redis is not installed here)
brew install redis        # macOS (Linux: apt install redis-server)
redis-server              # starts on port 6379
pip install redis         # Python client
```

**Step 2: the code** (my own values):
```python
# no-run (needs a Redis server)
import redis

r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)

r.set("student", "Asha")                 # create
print("Stored:", r.get("student"))       # Stored: Asha

r.set("student", "Neha")                 # same key -> overwrite
print("Updated:", r.get("student"))      # Updated: Neha

r.set("otp:9876", "481516", ex=300)      # expires after 300 seconds
print("OTP:", r.get("otp:9876"))         # OTP: 481516

r.delete("student")
print("After delete:", r.get("student")) # After delete: None
```

What each call does:
| Call | Meaning |
|---|---|
| `redis.Redis(host, port, db=0, decode_responses=True)` | connect to the local server, database number 0, and return **strings** instead of raw bytes |
| `set(key, value)` | create **or update** a key |
| `get(key)` | read the value (`None` if missing) |
| `ex=300` | expire the key after **300 seconds** |
| `delete(key)` | remove the key |

The same in the `redis-cli` shell:
```bash
# no-run (redis-cli)
SET student "Asha"
GET student            # "Asha"
SET otp:9876 481516 EX 300
TTL otp:9876           # (integer) 300, counting down
DEL student
GET student            # (nil)
```

### Common Redis data structures
| Structure | Holds | Typical use | Example command (my addition) |
|---|---|---|---|
| **String** | text, number or binary data | caching, **counters** | `INCR views:article7` |
| **Hash** | field → value pairs under one key | **user profiles** | `HSET user:S1 name Asha city Pune` |
| **List** | ordered sequence | **queues** | `LPUSH jobs "email:42"` / `RPOP jobs` |
| **Set** | unique, unordered items | **membership** checks | `SADD course:C1 S1 S2` / `SISMEMBER course:C1 S1` |
| **Sorted set** | unique members ranked by a **score** | **leaderboards** | `ZADD quiz 91 Neha 82 Asha` / `ZREVRANGE quiz 0 2` |
| **Stream** | append-only log of event records | **event processing** | `XADD clicks * user S1 page /home` |

### Expiration and TTL
- **TTL (Time To Live)** = how long a key stays valid.
- When the time is up, the key **expires** and can no longer be read.
- Useful for **temporary sessions**, **OTPs** and **cached data**.

### Eviction policies
When Redis reaches its **memory limit** (`maxmemory`), it uses an **eviction policy** to free space:

| Policy | Removes |
|---|---|
| **LRU** (Least Recently Used) | keys not used for the longest time |
| **LFU** (Least Frequently Used) | keys used the fewest times |
| **Random** | random keys |
| **TTL-based** (`volatile-ttl`) | keys with expiry that will expire soonest |
| **noeviction** | nothing; instead **new writes are rejected** with an error |

(my addition) Real config names: `allkeys-lru`, `volatile-lru`, `allkeys-lfu`, `volatile-lfu`, `allkeys-random`, `volatile-random`, `volatile-ttl`, `noeviction`. "volatile" means "only keys that have an expiry".

### Why Redis is fast
1. **Data lives in RAM** (my addition: the biggest reason) and uses **optimised data structures**.
2. Commands run **mostly on a single thread**, so there is no locking or synchronisation cost.
3. **Pipelining** sends many commands in one batch, saving network round trips.

### Persistence
Redis can rebuild its data after a restart in two ways:

| Method | How | Trade-off (my addition) |
|---|---|---|
| **RDB** (Redis Database) | saves **point-in-time snapshots** of all data to disk | compact, fast restart, but you lose writes since the last snapshot |
| **AOF** (Append Only File) | **logs every write**; replays the log on restart | loses little or nothing, but the file is bigger |

You can use **one, the other, or both**, depending on how much data loss is acceptable.

```text
   RAM (live data)
     |          \
     | every N   \ every write
     | minutes    \
     v             v
  dump.rdb     appendonly.aof
  (snapshot)   (write log)
```

### Real-world uses
- **E-commerce**: cache product info, manage **shopping carts**.
- **Social media**: notifications, like/view **counters**, live activity.
- **Gaming**: **leaderboards** and **matchmaking queues**.

### Limitations
1. **RAM is expensive** for very large data sets.
2. **Bad cache invalidation** can serve **stale** (old) data.
3. **Data loss is possible**, depending on the persistence and replication settings.
4. **No complex relational queries or joins**.

**One line to remember:** Redis is an in-memory key-value server with rich data types, used mostly as a cache, session store, counter and leaderboard.

## ===== CouchDB =====
**Apache CouchDB** is an **open-source document database**, maintained by the **Apache Software Foundation**. It stores data as **JSON documents** made of key-value pairs, lists and maps.

### Key features
- **Flexible document model**: schema-less JSON documents.
- **Querying**: filter, map and query data (using **views** built with map/reduce functions, and the **Mango** JSON query language; my addition).
- **RESTful API**: you talk to it over **HTTP**.
- **Simple HTTP methods**: `GET`, `PUT`, `POST` and `DELETE` do the CRUD work.

### Data model
- A **database** is the outermost container: a set of **independent documents**.
- Each document holds its own data and its **own schema**.
- Each document has **revision metadata** (`_rev`). Revisions help **merge differences** that build up while copies are **disconnected**.
- CouchDB uses **MVCC** (multi-version concurrency control): writers **do not lock** the database; each update creates a new revision.

```text
Document "S1" over time (MVCC)
  _rev 1-a1f  { name: "Asha", city: "Pune" }
  _rev 2-c7d  { name: "Asha", city: "Mumbai" }      <- an update must send _rev "1-a1f";
                                                      if someone else already wrote 2-..., you get 409 Conflict
```

### A simple document
```text
{
  "_id": "S1",
  "name": "Asha Kulkarni",
  "age": 21,
  "email": "asha@example.com",
  "city": "Pune"
}
```
- **`_id`**: the document's unique id.
- **Fields**: key-value pairs with the real data.
- **JSON format**: stored as JSON.
- **Flexible schema**: documents in the same database can have different fields.

### CRUD over HTTP (my addition)
```bash
# no-run (CouchDB not installed here; default port 5984)
curl -X PUT  http://admin:pass@127.0.0.1:5984/college                       # create database
curl -X PUT  http://admin:pass@127.0.0.1:5984/college/S1 \
     -H 'Content-Type: application/json' -d '{"name":"Asha","city":"Pune"}'  # create doc -> {"ok":true,"id":"S1","rev":"1-..."}
curl         http://admin:pass@127.0.0.1:5984/college/S1                    # read
curl -X PUT  http://admin:pass@127.0.0.1:5984/college/S1 \
     -d '{"_rev":"1-...","name":"Asha","city":"Mumbai"}'                     # update (needs current _rev)
curl -X DELETE "http://admin:pass@127.0.0.1:5984/college/S1?rev=2-..."      # delete
```

#### Optimistic concurrency like `_rev`, in MongoDB (my addition)
MongoDB does not need `_rev`, but you can copy the idea with a version field: update only if the version is still the one you read.

```javascript
db.college.drop()
db.college.insertOne({ _id: "S1", name: "Asha", city: "Pune", rev: 1 })

// writer A read rev 1 and updates -> succeeds, rev becomes 2
printjson(db.college.updateOne({ _id: "S1", rev: 1 }, { $set: { city: "Mumbai" }, $inc: { rev: 1 } }).modifiedCount)
// result: 1

// writer B also read rev 1 earlier -> no match, so its stale write is refused (like 409 Conflict)
printjson(db.college.updateOne({ _id: "S1", rev: 1 }, { $set: { city: "Nagpur" }, $inc: { rev: 1 } }).modifiedCount)
// result: 0
printjson(db.college.findOne({ _id: "S1" }))
// result: { _id: 'S1', name: 'Asha', city: 'Mumbai', rev: 2 }
```

### Advantages
1. **Schema-less**: no fixed schema needed.
2. **Easy replication**: **master-master** (multi-master) replication and sync between servers.
3. **RESTful API**: works over HTTP/HTTPS, so it plugs into web apps easily.
4. **Offline-first**: apps can work **offline** and **sync** when the connection returns (my addition: the browser library **PouchDB** syncs with CouchDB).

```text
  Phone (PouchDB)  <==== sync when online ====>  CouchDB server A  <== master-master ==>  CouchDB server B
  works offline                                   accepts writes                        accepts writes
```

### Limitations
1. **No native joins** between documents.
2. **Limited querying**: complex queries are harder than in SQL.
3. **Eventual consistency**: replicas may not match **right away**.
4. **Poor for highly relational data**: many linked entities perform badly.

**One line to remember:** CouchDB is a JSON document store you talk to over HTTP, built for multi-master replication and offline-first sync.

## ===== Neo4j =====
**Neo4j** is an **open-source graph database** (NoSQL) built to store, manage and query **highly connected data**. Relational systems like MySQL keep data in tables and must join them; Neo4j's **graph model** makes walking complex relationships fast.

Three building blocks:
- **Nodes**: entities such as people, products, places.
- **Relationships**: links between nodes that say how they relate.
- **Properties**: key-value pairs with extra details on nodes and relationships.

### A business as a graph
The page shows a whole organisation as a graph with four layers. My version for a college:

```text
   PEOPLE              PROCESS                 APPLICATION            INFRASTRUCTURE
 (Admissions) --RUNS--> (Enrol students) --USES--> (Student portal) --RUNS_ON--> (Web servers)
 (Accounts)   --RUNS--> (Collect fees)   --USES--> (ERP)            --RUNS_ON--> (Data centre)
 (Faculty)    --RUNS--> (Teach courses)  --USES--> (LMS)            --RUNS_ON--> (Cloud storage)
                              |
                         SUPPORTS
                              v
                   (Goal: better results)
```
Idea: **people** use **applications**, which run on **infrastructure**, to carry out **processes** that serve the organisation's **goals**. Asking "which goals break if the data centre fails?" is just following edges.

### Neo4j architecture
| Component | Job |
|---|---|
| **Storage engine** | stores nodes, relationships and properties efficiently on disk (native graph storage) |
| **Query engine** | parses, plans and optimises **Cypher** queries |
| **Transaction manager** | enforces **ACID** and keeps data consistent |
| **Index manager** | indexes to find **starting nodes** quickly |
| **Cluster manager** | replication, high availability and fault tolerance |

### Features
1. **High performance and scalability**: native graph storage handles huge graphs (billions of nodes and relationships) and complex queries.
2. **Cypher query language**: expressive, graph-shaped syntax for create, read, update and delete.
3. **ACID compliance**: transactions are reliable even during failures.
4. **Flexible schema**: add new labels, properties or relationship types **without downtime**.

### Core concepts
1. **Nodes**: objects like Person, Customer, Product, City, Movie.
   ```text
   (:Student { name: "Asha", age: 21 })
   ```
2. **Relationships**: always connect **two nodes**, always have a **direction** and a **type**, and may have properties.
   ```text
   (Asha)-[:FRIEND_OF]->(Ravi)
   ```
3. **Properties** on nodes and on relationships:
   ```text
   (:Book { title: "Learning SQL", price: 499 })                    <- node properties
   (Asha)-[:BOUGHT { on: date("2026-03-15") }]->(:Book)             <- relationship property
   ```

### Cypher query language
**Cypher** is Neo4j's **declarative** language. Its patterns look like ASCII art: `(node)-[:REL]->(node)`. (Illustration only; Neo4j is not installed here.)

```text
// no-run (Cypher)

// 1. create a node
CREATE (:Student { name: "Karan", age: 23 });

// 2. create a relationship between two existing nodes
MATCH (k:Student { name: "Karan" }), (a:Student { name: "Asha" })
CREATE (k)-[:FRIEND_OF]->(a);

// 3. read nodes
MATCH (s:Student) RETURN s;

// 4. update a property
MATCH (s:Student { name: "Karan" }) SET s.age = 24;

// 5. delete a node AND all its relationships
MATCH (s:Student { name: "Karan" }) DETACH DELETE s;
```
Note on step 5: plain `DELETE` fails if the node still has relationships. **`DETACH DELETE`** removes the relationships first, then the node.

#### The same five steps in MongoDB (my addition)
```javascript
db.students.drop()
db.students.insertOne({ _id: "Asha", age: 21, friends: [] })

// 1. create a "node"
db.students.insertOne({ _id: "Karan", age: 23, friends: [] })
// 2. create a "relationship" (store the edge as a reference)
db.students.updateOne({ _id: "Karan" }, { $addToSet: { friends: "Asha" } })
// 3. read
printjson(db.students.find().sort({ _id: 1 }).toArray())
// result:
// [
//   { _id: 'Asha', age: 21, friends: [] },
//   { _id: 'Karan', age: 23, friends: [ 'Asha' ] }
// ]
// 4. update a property
db.students.updateOne({ _id: "Karan" }, { $set: { age: 24 } })
// 5. "DETACH DELETE": remove edges that point to Karan, then Karan
db.students.updateMany({}, { $pull: { friends: "Karan" } })
db.students.deleteOne({ _id: "Karan" })
print(db.students.countDocuments())
// result: 1
```
In MongoDB **you** must clean up dangling references; Neo4j does it for you with `DETACH DELETE`.

### How Neo4j differs from a relational database
| Relational | Neo4j |
|---|---|
| **tables** with primary and foreign keys | **nodes** and **relationships** |
| a link is a **foreign key**; reading it needs a **JOIN** at query time | a link is **stored directly** as a relationship; reading it is a pointer hop |
| deep links (friends of friends of friends) = many self-joins | `-[:FRIEND_OF*3]->` |

```sql
-- no-run (SQL, for comparison): friends of friends of Asha
SELECT DISTINCT s3.name
FROM students s1
JOIN friendships f1 ON f1.a = s1.id
JOIN friendships f2 ON f2.a = f1.b
JOIN students s3    ON s3.id = f2.b
WHERE s1.name = 'Asha';
```

### Advantages
1. Shows **connected** and **semi-structured** data naturally.
2. **High performance**, **scalability** and **flexibility**; one of the most widely used graph databases.
3. **Fast traversal** of connected data with a simple model.

### Limitations
1. **OLAP** (big analytical, whole-data-set) support is weak.
2. Graph databases are still an area of **active research**, so tools and standards are younger.

**One line to remember:** Neo4j stores nodes and directed, typed relationships with properties, and queries them with Cypher patterns instead of joins.

## ===== Firebase =====
**Firebase** is Google's **Backend-as-a-Service (BaaS)**. It gives web and mobile apps a ready backend, so you do not build or run servers yourself.

Core services:
| Service | What it does |
|---|---|
| **Realtime Database** | a NoSQL **JSON tree** that **syncs live** to all connected clients |
| **Cloud Firestore** | a scalable NoSQL **document database** (collections → documents) |
| **Authentication** | sign-in with email/password, Google, phone OTP and more |
| **Cloud Functions** | server-side code that runs **in response to events** |
| **Cloud Messaging (FCM)** | **push notifications** across Android, iOS and web |
| **Hosting** | fast, secure web hosting with **SSL built in** |

```text
Firestore data model (my addition)
  collection "students"
     document "S1"  { name: "Asha", city: "Pune" }
         subcollection "marks"
             document "DBMS"  { score: 82 }
     document "S2"  { name: "Ravi", city: "Delhi" }
```

### Setting up Firebase
1. **Create a project** in the **Firebase Console**: give it a name and follow the wizard. Google Analytics is **optional**.
2. **Add the SDK** for your platform (**Web**, **Android** or **iOS**). For the web, the page uses the old **v8** script tags for the app and Firestore.
3. **Initialise** Firebase with your project's **config object** (API key, auth domain, project id, storage bucket, messaging sender id, app id).
4. **Use the services**: Authentication, Firestore, Storage, Cloud Functions and so on.

(my addition) The page's code uses **SDK v8** (the "namespaced" `firebase.firestore()` style). Current projects use the **modular SDK (v9+)**, which imports only what you use. Below is my own example in the modular style.

```javascript
// no-run (browser/Node app code, needs the "firebase" npm package and a real project)
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc } from "firebase/firestore";

const app = initializeApp({
  apiKey: "<your-api-key>",
  authDomain: "<project>.firebaseapp.com",
  projectId: "<project>",
  storageBucket: "<project>.appspot.com",
  messagingSenderId: "<sender-id>",
  appId: "<app-id>"
});

const db = getFirestore(app);
try {
  const ref = await addDoc(collection(db, "students"), { name: "Neha", email: "neha@example.com" });
  console.log("Saved with id:", ref.id);
} catch (err) {
  console.error("Save failed:", err);
}
```

### A complete web example (Auth + Firestore)
The page builds one HTML page that loads the app, auth and Firestore scripts, then: sets the config, initialises Firebase, **adds a user document**, and **signs in** with email and password, logging success or errors. My own version:

```html
<!-- no-run (needs a real Firebase project) -->
<!DOCTYPE html>
<html>
<head><title>Firebase demo</title></head>
<body>
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import { getFirestore, collection, addDoc } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";
  import { getAuth, signInWithEmailAndPassword } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";

  const app = initializeApp({ apiKey: "<your-api-key>", projectId: "<project>", appId: "<app-id>" });

  // 1. write a document
  addDoc(collection(getFirestore(app), "students"), { name: "Karan", city: "Jaipur" })
    .then(r => console.log("doc id", r.id))
    .catch(e => console.error(e));

  // 2. sign in (the user types these; never hard-code real credentials)
  const email = prompt("Email"), password = prompt("Password");
  signInWithEmailAndPassword(getAuth(app), email, password)
    .then(c => console.log("signed in as", c.user.email))
    .catch(e => console.error("sign-in failed", e.code));
</script>
</body>
</html>
```

(my addition) The Firebase **API key is not a secret** (it only identifies the project). Real protection comes from **Security Rules**, which decide who may read or write each path.

### Firebase architecture
- **Backend-as-a-Service**: backend features come as **APIs**; there are **no servers** for you to manage.
- **Event-driven**: events (a new user, a new document) can **trigger Cloud Functions** automatically.
- **Real-time sync**: a change reaches **all connected clients instantly**.
- Runs on **Google Cloud** and is **serverless**.

```text
  Android / iOS / Web clients
         |   live sync (websocket)
         v
  +-----------------------------------------------+
  |  Firebase (on Google Cloud)                   |
  |  Auth   Firestore / Realtime DB   Storage     |
  |              | onCreate event                 |
  |              v                                |
  |        Cloud Functions  --> FCM push          |
  +-----------------------------------------------+
```

### Advantages
1. **Serverless**: nothing to manage or scale by hand.
2. **Simpler development**: auth, databases, storage, hosting and functions are built in.
3. **Real-time sync** across all devices.
4. **Cross-platform**: one API for Android, iOS and web.
5. **Built-in security**: authentication plus **security rules**.
6. **Automatic scaling** with traffic.

### Use cases
- **Social and chat apps**: real-time messages and notifications.
- **Collaborative apps**: live editing, shared data.
- **E-commerce**: user accounts, product catalogues, orders.
- **Games**: backend services, analytics and performance monitoring.

#### Real-time sync, compared with MongoDB change streams (my addition)
Firestore's `onSnapshot` pushes changes to clients. The MongoDB equivalent on the server side is a **change stream** (needs a replica set):

```javascript
// replset
db.messages.drop()
db.createCollection("messages")
const cs = db.messages.watch([], { maxAwaitTimeMS: 1000 })

db.messages.insertOne({ _id: 1, from: "Asha", text: "Class at 10?" })
db.messages.insertOne({ _id: 2, from: "Ravi", text: "Yes, room 204" })

const seen = []
while (seen.length < 2) {
  const ev = cs.tryNext()
  if (ev) seen.push(ev.operationType + " " + ev.fullDocument.from)
}
cs.close()
printjson(seen)
// result: [ 'insert Asha', 'insert Ravi' ]
```

**One line to remember:** Firebase is a serverless Google backend whose NoSQL databases (Firestore, Realtime Database) sync data live to every client.

## ===== Top NoSQL Databases for Data Science =====
NoSQL databases hold **large** amounts of **structured, semi-structured and unstructured** data with **flexible models**, which is why data scientists use them for big, messy data sets.
- They handle **large data volumes** efficiently.
- They **scale** for data-heavy applications.
- They support **real-time analytics** and **distributed processing**.

### 1. MongoDB
- **Overview**: document database storing **BSON** documents (JSON-like); related information can live in one document.
- **Features**:
  - **embedded documents and arrays** for complex data,
  - the **aggregation pipeline** for transforming and analysing data,
  - **indexes on any field** for fast queries.
- **Use cases**: content management, e-commerce, **customer data platforms**, apps whose data shape keeps changing.

A small analytics pipeline, the kind a data scientist runs (my data):

```javascript
db.sales.drop()
db.sales.insertMany([
  { _id: 1, city: "Pune",  item: "pen",      qty: 10, price: 20,  day: ISODate("2026-03-14") },
  { _id: 2, city: "Pune",  item: "notebook", qty: 4,  price: 60,  day: ISODate("2026-03-15") },
  { _id: 3, city: "Delhi", item: "pen",      qty: 25, price: 20,  day: ISODate("2026-03-15") },
  { _id: 4, city: "Delhi", item: "bag",      qty: 1,  price: 900, day: ISODate("2026-03-16") }
])

printjson(db.sales.aggregate([
  { $match: { day: { $gte: ISODate("2026-03-15") } } },
  { $group: { _id: "$city", revenue: { $sum: { $multiply: ["$qty", "$price"] } }, orders: { $sum: 1 } } },
  { $sort: { revenue: -1 } }
]).toArray())
// result:
// [
//   { _id: 'Delhi', revenue: 1400, orders: 2 },
//   { _id: 'Pune', revenue: 240, orders: 1 }
// ]
```

### 2. Apache Cassandra
- **Overview**: **wide-column** database spread over a **cluster**; data stays reachable when nodes fail.
- **Features**: a **partition key** decides where data goes; **replication** keeps copies; **consistency levels** are set **per operation**.
- **Use cases**: **IoT** platforms, **event tracking**, **messaging**, **time-series** apps.

```sql
-- no-run (Cassandra CQL): time-series table, newest reading first (my example)
CREATE TABLE readings (
  sensor_id text, ts timestamp, temp double,
  PRIMARY KEY ((sensor_id), ts)
) WITH CLUSTERING ORDER BY (ts DESC);
SELECT ts, temp FROM readings WHERE sensor_id = 'LAB-2' LIMIT 10;
```

### 3. Redis
- **Overview**: **in-memory key-value** store with several data structures; great for fast access to hot data.
- **Features**: strings, lists, sets, hashes and **sorted sets**; **Pub/Sub** for real-time messages; **transactions** (`MULTI`/`EXEC`) to run commands together.
- **Use cases**: caching, sessions, **leaderboards**, **real-time dashboards**, **message queues**.

```bash
# no-run (redis-cli): a live quiz leaderboard and a pub/sub channel
ZADD quiz 91 Neha 82 Asha 67 Ravi
ZREVRANGE quiz 0 1 WITHSCORES      # Neha 91, Asha 82
PUBLISH scores "Neha scored 91"    # every SUBSCRIBEd client gets it at once
MULTI
INCR visits
INCR visits:today
EXEC
```

### 4. Amazon DynamoDB
- **Overview**: AWS's **fully managed** NoSQL service. Data is organised into **tables**, **items** (records) and **attributes** (fields), without a fixed relational schema.
- **Features**: a **primary key** (partition key, optionally plus sort key) identifies each item; **secondary indexes** let you query by other attributes; **DynamoDB Streams** capture every change to items.
- **Use cases**: **serverless** apps, **gaming**, **mobile** apps, online services.

```text
DynamoDB table "Enrolments" (my example)
 partition key  | sort key   | other attributes (free shape per item)
 student_id     | course_id  |
----------------+------------+----------------------------------
 S1             | C1         | grade: "A", title: "DBMS"
 S1             | C2         | grade: "B"
 S3             | C3         | grade: "B", retake: true
 GSI "by_course": partition key course_id -> "who takes C1?"
```

```bash
# no-run (AWS CLI, needs an AWS account)
aws dynamodb query --table-name Enrolments \
  --key-condition-expression "student_id = :s" \
  --expression-attribute-values '{":s":{"S":"S1"}}'
```

### 5. Neo4j
- **Overview**: **graph** database: entities are **nodes**, links are **relationships**; built for analysing complex connections.
- **Features**: nodes, relationships and properties; **Cypher** for queries; **graph algorithms** (shortest path, PageRank, community detection, my examples) for connected data.
- **Use cases**: **fraud detection**, **recommendation engines**, **social network analysis**, **knowledge graphs**.

```text
// no-run (Cypher): "students who took the same course as Asha also took..."
MATCH (a:Student {name:"Asha"})-[:ENROLLED_IN]->(c)<-[:ENROLLED_IN]-(other)-[:ENROLLED_IN]->(rec)
WHERE NOT (a)-[:ENROLLED_IN]->(rec)
RETURN rec.title, count(*) AS score ORDER BY score DESC;
```

### 6. Apache HBase
- **Overview**: **column-family** database for **very large** data sets on distributed systems; works closely with **Hadoop** (it stores data on **HDFS**).
- **Features**: data grouped into **column families**; **row keys** identify records; **timestamps** keep **versions** of cells.
- **Use cases**: **sensor readings**, **logs**, **scientific data** and other apps that need random access to massive data.

```bash
# no-run (HBase shell)
create 'students', 'personal', 'academic'
put 'students', 'S1', 'personal:name', 'Asha'
put 'students', 'S1', 'academic:course', 'DBMS'
get 'students', 'S1'
```

### Others worth knowing
**CouchDB**, **Couchbase**, **ArangoDB** (multi-model: document + graph + key-value), **RavenDB** (.NET-friendly document DB) and **Firebase Realtime Database** serve specific needs: distributed systems, real-time apps, graph processing and document management.

**One line to remember:** for data science, MongoDB and HBase hold big flexible data, Cassandra and DynamoDB take huge write streams, Redis serves hot results, and Neo4j analyses connections.

## ===== Comparison of the Six Databases (my addition) =====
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
