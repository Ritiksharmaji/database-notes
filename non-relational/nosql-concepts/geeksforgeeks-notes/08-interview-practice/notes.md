# NoSQL Interview Questions and Practice
> Source topics: GeeksforGeeks NoSQL tutorial, section 8. Notes are in my own words.

This section is for **revision before interviews**. All the questions, answers, scenarios and tasks below are my own. The topic list follows what NoSQL quizzes and interviews usually test: why NoSQL appeared, horizontal scaling, document/column/graph models, Big Data, real-time sync, choosing a database, data modeling (embedding vs referencing, normalization vs denormalization, BSON vs JSON), querying nested data, indexing, aggregation (`find()` vs `aggregate()`, top-N), bulk writes, CAP, sharding, caching with Redis, and backup.

| Part | What is inside |
|---|---|
| A | **40 interview questions** with short answers, in 9 topic groups |
| B | **15 scenario questions**: "Which database would you pick and why?" |
| C | **15 MongoDB hands-on tasks**, each with a runnable answer |
| D | **One-page NoSQL cheat sheet** |

How to use it: read the question, say your answer **out loud**, then compare. For Parts B and C, try first, then open the answer.

## ===== Part A: 40 Interview Questions =====

### 1. NoSQL basics (Q1 to Q5)

**Q1. What does "NoSQL" mean?**
It means **"Not only SQL"**. It is a family of databases that do **not** use the classic table-and-join relational model as their main design. They use documents, key-value pairs, wide columns or graphs instead. Many of them still offer an SQL-like query language.

**Q2. Why did NoSQL databases appear?**
Around 2005-2010, big web companies had **huge data**, **very high traffic** and **changing data shapes**. One relational server could not grow enough, and sharding it by hand was painful. NoSQL systems were built to **scale out over many cheap machines**, accept **flexible schemas**, and stay **available** when machines fail.

**Q3. Name the four main NoSQL types with one example each.**
| Type | Stores data as | Example |
|---|---|---|
| Document | JSON-like documents | MongoDB |
| Key-value | key -> value | Redis |
| Wide-column (column-family) | rows with flexible column groups, grouped by partition key | Cassandra |
| Graph | nodes and relationships | Neo4j |

**Q4. What does "schema-less" (or "flexible schema") really mean?**
The **database** does not force every record to have the same fields. The schema still exists, but it lives in the **application code**. You can still add rules if you want, for example MongoDB's `$jsonSchema` validator.

**Q5. Give three cases where NoSQL is NOT the best choice.**
1. Heavy **multi-table transactions** with strict rules, such as core banking ledgers.
2. Many **ad-hoc reports and joins** across many entities.
3. Small apps with **stable, relational** data, where one PostgreSQL server is simpler.

### 2. Data models (Q6 to Q10)

**Q6. What is the difference between a document store and a key-value store?**
A **key-value** store treats the value as a **black box**: you can only get it by its key. A **document** store **understands the inside** of the value (its fields), so you can query by any field, index fields and update one field.

**Q7. What is BSON, and how is it different from JSON?**
**BSON** (Binary JSON) is how MongoDB stores documents on disk and sends them over the network. It is **binary**, so it is fast to scan. It also has **more types** than JSON: `ObjectId`, `Date`, `Decimal128`, 32/64-bit integers, binary data. **JSON** is plain text and has only string, number, boolean, null, array and object.

**Q8. Explain a wide-column (column-family) store.**
Data is grouped by a **partition key**. Inside a partition, rows are **sorted by clustering columns**, and each row can have its own set of columns. Cassandra and HBase work this way. It suits **huge write-heavy** data that you read by a known key, such as time series.

**Q9. When is a graph database better than a relational one?**
When the **relationships are the main question**: friends-of-friends, shortest path, fraud rings, recommendations. A graph DB **follows stored links** directly. A relational DB would need many **self-joins**, which get slower with every extra hop.

**Q10. What is a multi-model database?**
A database that supports **more than one data model** in one engine, for example document + graph + key-value. OrientDB, ArangoDB and Azure Cosmos DB are examples.

### 3. CAP, BASE and consistency (Q11 to Q15)

**Q11. State the CAP theorem.**
In a distributed system, when a **network partition (P)** happens, you must choose between **Consistency (C)**, where every read sees the latest write, and **Availability (A)**, where every request gets a reply. You cannot have both **during** the partition. Since partitions cannot be avoided, the real choice is **CP or AP**.

**Q12. Classify MongoDB, Cassandra and Redis Cluster under CAP.**
- **MongoDB** (default settings): **CP**. Writes go only to the primary. During a split, the side without a majority cannot accept writes.
- **Cassandra**: **AP** by default, with **tunable** consistency (`QUORUM` reads and writes move it toward C).
- **Redis Cluster**: closer to **AP**. Replication is asynchronous, so a failover can lose recent writes.

**Q13. What is BASE?**
**B**asically **A**vailable, **S**oft state, **E**ventually consistent. The system stays up, data may be **temporarily different** on different nodes, and all copies **become the same** after some time. It is the opposite trade-off from ACID.

**Q14. What is eventual consistency, and what is a "stale read"?**
**Eventual consistency** means that if writes stop, all replicas will **eventually** show the same value. A **stale read** is a read from a replica that has **not yet received** the latest write, so it returns old data.

**Q15. What does R + W > N mean?**
In a quorum system, **N** is the number of copies, **W** is how many copies must confirm a write, and **R** is how many copies a read asks. If **R + W > N**, every read set **overlaps** every write set in at least one node, so a read always sees the latest write. Example: N=3, W=2, R=2.

### 4. Scaling and sharding (Q16 to Q20)

**Q16. Vertical vs horizontal scaling?**
**Vertical** (scale up) means a bigger machine: more CPU and RAM. It is simple, but it has a hard limit and is expensive. **Horizontal** (scale out) means more machines sharing the data. It has almost no limit, but it is harder to run.

**Q17. What is sharding?**
Splitting one big dataset into **pieces (shards)** that live on **different servers**. Each shard holds part of the data, so storage and write load are spread out.

**Q18. What makes a good shard key?**
1. **High cardinality**: many distinct values.
2. **Even spread** of writes: not always increasing, like a timestamp, which sends every insert to the "last" shard.
3. **Matches the common queries**, so most queries go to **one shard** (targeted) instead of all shards (scatter-gather).

**Q19. Hashed vs ranged sharding?**
**Ranged** keeps nearby key values together. Range queries are fast, but there is a risk of **hot spots**. **Hashed** spreads values evenly by their hash. Writes are balanced, but a range query has to ask **every shard**.

**Q20. What are mongos, config servers and the balancer in MongoDB?**
**mongos** is the **router** that apps connect to. **Config servers** (a replica set) store **which chunk lives on which shard**. The **balancer** moves chunks between shards to keep them even.

### 5. Replication (Q21 to Q24)

**Q21. What is a replica set?**
A group of MongoDB servers holding the **same data**: one **primary** (takes writes) and several **secondaries** (copy the primary's **oplog**). If the primary fails, the members **elect** a new primary automatically.

**Q22. Why should a replica set have an odd number of voting members?**
An election needs a **majority** of votes. With 3 members, one can fail and 2 still form a majority. With 4, you still survive only one failure, so the extra member adds no fault tolerance for elections. An **arbiter** can be added to make the number odd, but data-bearing members are preferred.

**Q23. What are write concern and read concern?**
**Write concern** (`w`) says **how many members must confirm** a write before the app gets "OK". `w: "majority"` is the default in modern MongoDB and survives failover. **Read concern** says **how committed** the data you read must be: `"local"` (default), `"majority"` or `"linearizable"`.

**Q24. Leader-based vs leaderless replication?**
**Leader-based** (MongoDB, PostgreSQL): one node takes writes and the others copy it. **Leaderless** (Cassandra, Dynamo-style): **any node** can accept a write and send it to the replicas, and **quorums** plus repair processes fix differences later.

### 6. Schema design (Q25 to Q29)

**Q25. Embed or reference? How do you decide?**
**Embed** when the child data is **read together** with the parent, **belongs to it**, and stays **bounded** in size (an order's line items). **Reference** when the child data is **shared**, **grows without limit**, or is read **on its own** (a product used by many orders, or millions of comments).

**Q26. Why do NoSQL designs denormalize?**
To answer each common query with **one read** and no joins. The cost is **duplicate data**, which must be updated in several places, and **bigger documents**.

**Q27. What is the main design rule for NoSQL data models?**
**"Design for your queries (access patterns)."** List the reads and writes first, then shape documents, keys and indexes so the frequent ones are cheap.

**Q28. Name two MongoDB schema design patterns.**
- **Bucket pattern**: group many small events, such as one hour of sensor readings, into one document.
- **Subset pattern**: embed only the latest 10 reviews in the product, and keep the rest in another collection.
(Others: **computed** pattern, **extended reference**, **outlier**, **schema versioning**.)

**Q29. What limits a single MongoDB document?**
A **16 MB** maximum size, and nesting up to **100 levels**. That is why **unbounded arrays** (like every comment ever) are an anti-pattern.

### 7. Transactions (Q30 to Q33)

**Q30. Is a single-document write atomic in MongoDB?**
**Yes.** Every write to one document is **atomic**, even if it changes many fields and nested arrays. This is why good embedding often removes the need for transactions.

**Q31. Does MongoDB support multi-document ACID transactions?**
Yes. Since **4.0** on replica sets, and since **4.2** on sharded clusters. You start a **session**, call `startTransaction()`, then commit or abort. They cost more, so use them only when needed.

**Q32. How do Cassandra and Redis handle "transactions"?**
**Cassandra** has **lightweight transactions** (`IF NOT EXISTS`, `IF col = x`, based on Paxos) for one partition, plus logged **batches**. It has no general multi-row ACID. **Redis** has `MULTI`/`EXEC`, which run a queue of commands **together without interruption**, and `WATCH` for optimistic locking. There is **no rollback** if one command fails inside it. **Lua scripts** also run atomically.

**Q33. What is optimistic concurrency control?**
You do not lock data. You read a **version number**, and when writing you say "update only if the version is still 5". If someone else changed it first, your update matches **0 documents** and you retry.

### 8. Choosing SQL vs NoSQL (Q34 to Q36)

**Q34. Give five key differences between SQL and NoSQL.**
| Point | SQL | NoSQL |
|---|---|---|
| Model | tables, rows | document / KV / column / graph |
| Schema | fixed, declared | flexible |
| Scaling | mostly vertical | built for horizontal |
| Joins | strong | limited, so you denormalize |
| Consistency | ACID by default | often BASE / tunable (many now offer ACID too) |

**Q35. Can one product use both? Give an example.**
Yes, this is **polyglot persistence**. An online shop can keep orders and payments in **PostgreSQL**, the product catalog in **MongoDB**, carts and sessions in **Redis**, and recommendations in **Neo4j**.

**Q36. How does caching with Redis work in front of a database (cache-aside)?**
1. The app asks Redis for the key.
2. **Hit**: return it.
3. **Miss**: read from the main DB, store the result in Redis **with a TTL**, then return it.
4. On update, write to the DB and **delete (invalidate)** the cache key.

### 9. MongoDB vs Cassandra vs Redis vs Neo4j (Q37 to Q40)

**Q37. Compare the four in one table.**
| | MongoDB | Cassandra | Redis | Neo4j |
|---|---|---|---|---|
| Model | document | wide-column | in-memory key-value | graph |
| Query | MQL + aggregation | CQL | commands | Cypher |
| Strength | flexible app data | huge write scale | sub-ms speed | relationships |
| Replication | primary + secondaries | leaderless, peer-to-peer | primary + replicas | primary + secondaries (cluster) |
| Weak spot | heavy cross-collection joins | ad-hoc queries | data must fit RAM | huge-scale sharding |

**Q38. Why is Cassandra so good at writes?**
Writes go to an append-only **commit log** and an in-memory **memtable**. Later they are flushed to immutable **SSTables** (an LSM tree). There is no read-before-write and no master bottleneck, and any node can take a write.

**Q39. Is Redis only a cache? How does it persist data?**
No. It is also used as a **primary store** for some data, a **message broker** (pub/sub, streams), and for **rate limiting**. It persists with **RDB snapshots** (a copy at intervals), **AOF** (an append-only log of every write), or both.

**Q40. When is `find()` enough, and when do you need `aggregate()` in MongoDB?**
`find()` **filters, projects, sorts and limits** documents as they are. Use `aggregate()` when you need to **reshape or combine**: group and sum, join (`$lookup`), unwind arrays, compute new fields, or top-N per group.

## ===== Part B: 15 Scenario Questions =====

For each one: **"Which database would you pick and why?"** There is often more than one good answer. What interviewers want is your **reasoning**.

**S1.** A college LMS stores courses. Each course has different extra fields (labs, projects, video links), and the fields change every semester.
<details><summary>Answer</summary>

**MongoDB (document store).** Each course is one document with its own optional fields, and nested arrays for modules and videos. A flexible schema handles new fields without migrations. A course page loads in one read.
</details>

**S2.** A mobile game needs a live leaderboard of the top 100 players, updated thousands of times per second.
<details><summary>Answer</summary>

**Redis sorted set.** `ZADD`/`ZINCRBY` update a score in O(log N) and `ZREVRANGE 0 99` returns the top 100, all in memory with sub-millisecond latency. Store the permanent player profiles in a normal DB.
</details>

**S3.** A smart-meter company receives one reading every minute from 5 million meters and must keep 3 years of data.
<details><summary>Answer</summary>

**Cassandra** (or a time-series DB). The workload is enormous, append-only and write-heavy. Partition by `(meter_id, month)` and cluster by time, so reads of "meter X in March" hit one partition. Leaderless replication means no single write bottleneck.
</details>

**S4.** A bank's core ledger must move money between accounts with strict correctness and auditing.
<details><summary>Answer</summary>

**A relational database (PostgreSQL)**. Mature ACID transactions, constraints, foreign keys and strong consistency are the priority, not flexible schema or extreme scale.
</details>

**S5.** A social app wants "people you may know" (friends of friends who share a college).
<details><summary>Answer</summary>

**Neo4j (graph).** It is a multi-hop relationship query. Cypher expresses it in one `MATCH` pattern, and following stored links stays fast as the hops increase.
</details>

**S6.** A website needs to store login sessions that expire after 30 minutes.
<details><summary>Answer</summary>

**Redis** with `SET session:id value EX 1800`. It is fast and has built-in key expiry. (A MongoDB TTL index also works if Redis is not available.)
</details>

**S7.** An e-commerce product catalog: phones have RAM and camera fields, shirts have size and fabric, and search by many filters is needed.
<details><summary>Answer</summary>

**MongoDB**: one `products` collection with shared fields and per-category attributes (or the **attribute pattern** `attrs: [{k, v}]` with one index). Add **Atlas Search / Elasticsearch** if full-text and faceted search become important.
</details>

**S8.** A fraud team wants to find rings of accounts that share phone numbers, devices and addresses.
<details><summary>Answer</summary>

**Neo4j (graph).** Accounts, phones and devices become nodes. Shared use becomes relationships. Finding connected clusters and short paths is exactly what graph algorithms do well.
</details>

**S9.** A field-sales app must work offline on phones and sync when the network returns.
<details><summary>Answer</summary>

**CouchDB + PouchDB** (offline-first replication built in), or **MongoDB Atlas Device Sync / Realm-style** local storage. The key need is **two-way sync with conflict handling**.
</details>

**S10.** A news site's home page is read 50,000 times per second, but its content changes once a minute.
<details><summary>Answer</summary>

**Redis as a cache** in front of the main database (cache-aside or pre-computed page cache with a short TTL). Almost all reads hit memory, and the DB sees only one rebuild per minute.
</details>

**S11.** A global chat app with users on four continents needs writes to succeed even if one region is cut off.
<details><summary>Answer</summary>

**Cassandra** (multi-datacenter, AP, `LOCAL_QUORUM`) or **DynamoDB global tables**. Each region accepts writes locally, and the regions reconcile later. A short delay in seeing a message from another region is acceptable.
</details>

**S12.** A serverless startup on AWS wants a key-value store with no servers to manage and pay-per-request pricing.
<details><summary>Answer</summary>

**Amazon DynamoDB** (on-demand mode). It is fully managed, scales automatically and integrates with Lambda. Design the table around access patterns (PK/SK, GSIs) using NoSQL Workbench.
</details>

**S13.** An analytics team needs complex ad-hoc SQL reports joining sales, inventory and HR data.
<details><summary>Answer</summary>

**A relational database or data warehouse** (PostgreSQL, BigQuery, Snowflake). Ad-hoc joins and aggregations across many entities are SQL's strength. Most NoSQL stores need the queries known in advance.
</details>

**S14.** A blog platform: each post has comments, and some viral posts get 200,000 comments.
<details><summary>Answer</summary>

**MongoDB** with a **hybrid design**. Keep `posts` and `comments` as separate collections (reference by `postId`, index `{postId: 1, createdAt: -1}`), and embed only the **latest few comments and a count** in the post (subset pattern). Embedding all comments would break the 16 MB limit.
</details>

**S15.** An IoT platform needs the latest value of each sensor instantly, plus history for charts.
<details><summary>Answer</summary>

**Two stores.** **Redis** hash for the latest value of each sensor (instant read), and **MongoDB time-series collections or Cassandra** for history. This is polyglot persistence: each store does what it is best at.
</details>

## ===== Part C: 15 MongoDB Hands-on Tasks =====

Each answer **creates its own data**, so you can paste it into `mongosh` on an empty database. Try first, then open the answer.

### SQL to MongoDB quick map (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT name FROM students WHERE city='Pune'` | `db.students.find({city:"Pune"}, {name:1})` |
| `ORDER BY marks DESC LIMIT 3` | `.sort({marks:-1}).limit(3)` |
| `UPDATE ... SET` | `updateOne/updateMany({..}, {$set:{..}})` |
| `DELETE FROM ... WHERE` | `deleteMany({..})` |
| `GROUP BY` + `SUM` | `aggregate([{$group:{_id:"$x", t:{$sum:"$y"}}}])` |
| `JOIN` | `$lookup` |
| `CREATE UNIQUE INDEX` | `createIndex({..}, {unique:true})` |
| `CHECK` constraint | `$jsonSchema` validator |
| `BEGIN ... COMMIT` | `session.startTransaction()` ... `commitTransaction()` |

**T1. Insert five students and show the names of students from Pune, sorted by name, without `_id`.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 88 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 72 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 95 },
  { _id: 4, name: "Karan", city: "Mumbai", marks: 64 },
  { _id: 5, name: "Divya", city: "Pune",   marks: 79 }
]);
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).sort({ name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Divya' }, { name: 'Neha' } ]
```
</details>

**T2. Find students who are from Delhi OR Mumbai, OR have marks of 90 and above. Count them too.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 88 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 72 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 95 },
  { _id: 4, name: "Karan", city: "Mumbai", marks: 64 },
  { _id: 5, name: "Divya", city: "Pune",   marks: 79 }
]);
const filter = { $or: [ { city: { $in: ["Delhi", "Mumbai"] } }, { marks: { $gte: 90 } } ] };
printjson(db.students.find(filter, { _id: 0, name: 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' }, { name: 'Karan' } ]
print(db.students.countDocuments(filter));
// result: 3
```
</details>

**T3. For Asha: set her city to "Bengaluru", add 5 marks, and push "DB101" into her `courses` array, all in one update.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", city: "Pune", marks: 88, courses: ["JS201"] });
const r = db.students.updateOne(
  { _id: 1 },
  { $set: { city: "Bengaluru" }, $inc: { marks: 5 }, $push: { courses: "DB101" } }
);
print(r.modifiedCount);
// result: 1
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Asha', city: 'Bengaluru', marks: 93, courses: [ 'JS201', 'DB101' ] }
```
</details>

**T4. Use an upsert to record attendance: add 1 to Ravi's counter for "2026-03-15", creating the document if it does not exist. Run it twice.**
<details><summary>Answer</summary>

```javascript
db.attendance.drop();
for (let i = 0; i < 2; i++) {
  const r = db.attendance.updateOne(
    { _id: "Ravi#2026-03-15" },
    { $inc: { present: 1 }, $setOnInsert: { student: "Ravi", day: ISODate("2026-03-15") } },
    { upsert: true }
  );
  print("upserted: " + r.upsertedCount + ", modified: " + r.modifiedCount);
}
// result: upserted: 1, modified: 0
// result: upserted: 0, modified: 1
printjson(db.attendance.findOne());
// result: { _id: 'Ravi#2026-03-15', day: ISODate('2026-03-15T00:00:00.000Z'), present: 2, student: 'Ravi' }
```
</details>

**T5. Delete every order with status "cancelled", then show how many orders remain.**
<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  status: "paid" },
  { _id: 2, customer: "Ravi",  status: "cancelled" },
  { _id: 3, customer: "Neha",  status: "cancelled" },
  { _id: 4, customer: "Karan", status: "shipped" }
]);
print(db.orders.deleteMany({ status: "cancelled" }).deletedCount);
// result: 2
print(db.orders.countDocuments({}));
// result: 2
```
</details>

**T6. Students have an embedded `address` and an array of `scores` (subject + score). Find students in pincode 411001 who scored above 90 in "DB" (the same array element must match both).**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", address: { city: "Pune", pin: "411001" },
    scores: [ { subject: "DB", score: 94 }, { subject: "JS", score: 70 } ] },
  { _id: 2, name: "Neha", address: { city: "Pune", pin: "411001" },
    scores: [ { subject: "DB", score: 60 }, { subject: "JS", score: 97 } ] },
  { _id: 3, name: "Ravi", address: { city: "Delhi", pin: "110001" },
    scores: [ { subject: "DB", score: 99 } ] }
]);
printjson(db.students.find(
  { "address.pin": "411001", scores: { $elemMatch: { subject: "DB", score: { $gt: 90 } } } },
  { _id: 0, name: 1 }
).toArray());
// result: [ { name: 'Asha' } ]

// Without $elemMatch, Neha also matches (DB from one element, >90 from another): a classic trap
print(db.students.countDocuments({ "address.pin": "411001", "scores.subject": "DB", "scores.score": { $gt: 90 } }));
// result: 2
```
</details>

**T7. Paginate 7 courses sorted by title, 3 per page. Show page 2.**
<details><summary>Answer</summary>

```javascript
db.courses.drop();
db.courses.insertMany(
  ["Algorithms", "Cloud", "Databases", "Excel", "Go", "Java", "Kotlin"].map((t, i) => ({ _id: i + 1, title: t }))
);
const page = 2, size = 3;
printjson(db.courses.find({}, { _id: 0, title: 1 }).sort({ title: 1 }).skip((page - 1) * size).limit(size).toArray());
// result: [ { title: 'Excel' }, { title: 'Go' }, { title: 'Java' } ]
```
For big collections, prefer **range pagination** (`find({title: {$gt: lastTitleSeen}}).limit(3)`) because `skip` still walks over the skipped documents.
</details>

**T8. Top-N: find the top 2 customers by total amount spent on paid orders.**
<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  amount: 1200, status: "paid" },
  { _id: 2, customer: "Ravi",  amount: 3000, status: "paid" },
  { _id: 3, customer: "Asha",  amount: 2500, status: "paid" },
  { _id: 4, customer: "Neha",  amount: 4000, status: "cancelled" },
  { _id: 5, customer: "Karan", amount: 1800, status: "paid" },
  { _id: 6, customer: "Neha",  amount: 900,  status: "paid" }
]);
printjson(db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customer", total: { $sum: "$amount" }, orders: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 2 }
]).toArray());
// result: [ { _id: 'Asha', total: 3700, orders: 2 }, { _id: 'Ravi', total: 3000, orders: 1 } ]
```
</details>

**T9. Join: show each order with its customer's name and city (`orders.customerId` -> `customers._id`).**
<details><summary>Answer</summary>

```javascript
db.customers.drop();
db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha", city: "Pune" },
  { _id: "C2", name: "Ravi", city: "Delhi" }
]);
db.orders.insertMany([
  { _id: 101, customerId: "C1", amount: 1200 },
  { _id: 102, customerId: "C2", amount: 3000 },
  { _id: 103, customerId: "C1", amount: 2500 }
]);
printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId", foreignField: "_id", as: "cust" } },
  { $unwind: "$cust" },
  { $project: { _id: 1, amount: 1, name: "$cust.name", city: "$cust.city" } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [
//   { _id: 101, amount: 1200, name: 'Asha', city: 'Pune' },
//   { _id: 102, amount: 3000, name: 'Ravi', city: 'Delhi' },
//   { _id: 103, amount: 2500, name: 'Asha', city: 'Pune' }
// ]
```
</details>

**T10. Each student has an array of courses. Count how many students take each course, most popular first.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  courses: ["DB101", "JS201"] },
  { _id: 2, name: "Ravi",  courses: ["DB101"] },
  { _id: 3, name: "Neha",  courses: ["DB101", "GO301", "JS201"] },
  { _id: 4, name: "Karan", courses: ["GO301"] }
]);
printjson(db.students.aggregate([
  { $unwind: "$courses" },
  { $group: { _id: "$courses", students: { $sum: 1 } } },
  { $sort: { students: -1, _id: 1 } }
]).toArray());
// result: [ { _id: 'DB101', students: 3 }, { _id: 'GO301', students: 2 }, { _id: 'JS201', students: 2 } ]
```
</details>

**T11. Create an index that helps "employees of a department sorted by salary", and prove with `explain()` that it is used.**
<details><summary>Answer</summary>

```javascript
db.employees.drop();
const depts = ["HR", "IT", "Sales"];
const emps = [];
for (let i = 1; i <= 300; i++) emps.push({ _id: i, dept: depts[i % 3], salary: 30000 + i * 100 });
db.employees.insertMany(emps);

db.employees.createIndex({ dept: 1, salary: -1 });   // ESR rule: Equality, Sort, Range
const ex = db.employees.find({ dept: "IT" }).sort({ salary: -1 }).limit(5).explain("executionStats");
const planText = JSON.stringify(ex.queryPlanner.winningPlan);
print(planText.includes("IXSCAN") + " " + planText.includes("dept_1_salary_-1"));
// result: true true   (the plan is LIMIT -> FETCH -> IXSCAN on dept_1_salary_-1)
print("docs examined: " + ex.executionStats.totalDocsExamined);
// result: docs examined: 5
```
Without the index, MongoDB would do a `COLLSCAN` over all 300 documents and then sort in memory.
</details>

**T12. Make `email` unique, then try to insert a duplicate and print the error code.**
<details><summary>Answer</summary>

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true });
db.users.insertOne({ _id: 1, name: "Asha", email: "asha@example.com" });
try {
  db.users.insertOne({ _id: 2, name: "Asha R", email: "asha@example.com" });
} catch (e) {
  print("error code: " + e.code);
}
// result: error code: 11000
print(db.users.countDocuments());
// result: 1
```
`11000` is MongoDB's **duplicate key** error.
</details>

**T13. Add a `$jsonSchema` validator to `employees`: `name` (string) and `salary` (number at least 10000) are required. Show that a bad insert is rejected.**
<details><summary>Answer</summary>

```javascript
db.employees.drop();
db.createCollection("employees", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "salary"],
    properties: {
      name:   { bsonType: "string" },
      salary: { bsonType: ["int", "long", "double", "decimal"], minimum: 10000 }
    }
  } }
});
db.employees.insertOne({ _id: 1, name: "Karan", salary: 52000 });
try {
  db.employees.insertOne({ _id: 2, name: "Neha", salary: 500 });
} catch (e) {
  print("error code: " + e.code);
}
// result: error code: 121   (121 = DocumentValidationFailed)
print(db.employees.countDocuments());
// result: 1
```
</details>

**T14. Use one `bulkWrite` to insert two products, raise the price of one, and delete another. Print the counts.**
<details><summary>Answer</summary>

```javascript
db.products.drop();
db.products.insertMany([
  { _id: "p1", name: "Notebook", price: 50 },
  { _id: "p2", name: "Pen",      price: 10 }
]);
const r = db.products.bulkWrite([
  { insertOne: { document: { _id: "p3", name: "Bag",   price: 900 } } },
  { insertOne: { document: { _id: "p4", name: "Ruler", price: 20 } } },
  { updateOne: { filter: { _id: "p1" }, update: { $inc: { price: 5 } } } },
  { deleteOne: { filter: { _id: "p2" } } }
], { ordered: true });
print(`inserted=${r.insertedCount} modified=${r.modifiedCount} deleted=${r.deletedCount}`);
// result: inserted=2 modified=1 deleted=1
printjson(db.products.find().sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'p1', name: 'Notebook', price: 55 },
//   { _id: 'p3', name: 'Bag', price: 900 },
//   { _id: 'p4', name: 'Ruler', price: 20 }
// ]
```
</details>

**T15. Transaction: move 500 of fee credit from Asha's wallet to Ravi's. If Asha does not have enough money, abort. (Needs a replica set.)**
<details><summary>Answer</summary>

```javascript
// replset
db.wallets.drop();
db.wallets.insertMany([ { _id: "Asha", balance: 1200 }, { _id: "Ravi", balance: 300 } ]);

function transfer(from, to, amount) {
  const session = db.getMongo().startSession();
  const w = session.getDatabase(db.getName()).wallets;
  session.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
  try {
    const r = w.updateOne({ _id: from, balance: { $gte: amount } }, { $inc: { balance: -amount } });
    if (r.modifiedCount !== 1) throw new Error("not enough balance");
    w.updateOne({ _id: to }, { $inc: { balance: amount } });
    session.commitTransaction();
    print("committed " + amount);
  } catch (e) {
    session.abortTransaction();
    print("aborted: " + e.message);
  } finally {
    session.endSession();
  }
}

transfer("Asha", "Ravi", 500);
// result: committed 500
transfer("Asha", "Ravi", 5000);
// result: aborted: not enough balance
printjson(db.wallets.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'Asha', balance: 700 }, { _id: 'Ravi', balance: 800 } ]
```
</details>

## ===== Part D: One-Page NoSQL Cheat Sheet =====

```
+============================== NoSQL ON ONE PAGE ===============================+
| WHY NoSQL      scale OUT | flexible schema | high availability | huge, fast data |
|--------------------------------------------------------------------------------|
| 4 MODELS       Document  -> MongoDB, CouchDB   (JSON docs, query any field)      |
|                Key-Value -> Redis, DynamoDB    (get/put by key, fastest)         |
|                Column    -> Cassandra, HBase   (partition key + sorted rows)     |
|                Graph     -> Neo4j              (nodes + relationships)           |
|--------------------------------------------------------------------------------|
| CAP            on a Partition choose C (refuse) or A (answer, maybe stale)       |
|                CP: MongoDB, HBase      AP: Cassandra, DynamoDB(default), Riak    |
| PACELC         else (no partition): Latency vs Consistency                       |
| ACID vs BASE   strict & immediate  vs  Basically Available, Soft state, Eventual |
| QUORUM         R + W > N  => reads see latest write   (N=3, W=2, R=2)          |
|--------------------------------------------------------------------------------|
| SCALE          Replication = same data, many nodes  -> availability, reads      |
|                Sharding    = split data, many nodes -> storage, writes           |
| SHARD KEY      high cardinality, even writes, used by queries; no plain counter |
|--------------------------------------------------------------------------------|
| MODELING       design for ACCESS PATTERNS | denormalize | embed if read together |
|                & bounded | reference if shared / unbounded | doc max 16 MB      |
| PATTERNS       bucket, subset, computed, extended reference, outlier, versioning|
+================================================================================+
```

### MongoDB commands in one table
| Task | Command |
|---|---|
| Insert | `insertOne({..})`, `insertMany([..])` |
| Read | `find(filter, projection).sort().skip().limit()`, `findOne()` |
| Count | `countDocuments(filter)`, `estimatedDocumentCount()` |
| Update | `updateOne/updateMany(filter, {$set, $inc, $push, $pull, $unset})`, `{upsert:true}` |
| Replace | `replaceOne(filter, doc)` |
| Delete | `deleteOne/deleteMany(filter)` |
| Batch | `bulkWrite([...], {ordered:false})` |
| Operators | `$eq $ne $gt $gte $lt $lte $in $nin $and $or $not $exists $type $regex $elemMatch $size $all` |
| Aggregate | `$match $project $group $sort $limit $skip $unwind $lookup $addFields $facet $bucket $merge $out` |
| Index | `createIndex({a:1,b:-1})`, `{unique:true}`, `{expireAfterSeconds:N}`, text, 2dsphere, hashed |
| Explain | `.explain("executionStats")`: look for `IXSCAN` vs `COLLSCAN`, docs examined |
| Validation | `createCollection(name, {validator:{$jsonSchema:{..}}})` |
| Transaction | `s=db.getMongo().startSession(); s.startTransaction(); ... s.commitTransaction()` |
| Replica set | `rs.status()`, `rs.conf()`, `rs.stepDown()`; `w:"majority"` default write concern |
| Backup | `mongodump` / `mongorestore`, `mongoexport` / `mongoimport` |

### Pick-a-database guide
| Need | Pick |
|---|---|
| flexible app objects, rich queries | MongoDB |
| cache, sessions, counters, leaderboard, queue | Redis |
| massive writes, time series, multi-region always-on | Cassandra |
| relationships, paths, recommendations, fraud | Neo4j |
| serverless key-value on AWS | DynamoDB |
| strict money transactions, ad-hoc joins, reports | PostgreSQL / SQL |

### Numbers worth remembering
| Fact | Value |
|---|---|
| MongoDB max document size | 16 MB |
| MongoDB replica set | up to 50 members, max 7 voting |
| Multi-document transactions | MongoDB 4.0 (replica set), 4.2 (sharded) |
| Duplicate key error code | 11000 |
| Validation error code | 121 |
| Redis Cluster hash slots | 16384 |

### Backup in one look
```bash
# dump one database to a folder, then restore it into another database
mongodump    --uri="mongodb://127.0.0.1:27017" --db=school --out=./backup
mongorestore --uri="mongodb://127.0.0.1:27017" --nsFrom='school.*' --nsTo='school_copy.*' ./backup
# export / import one collection as JSON
mongoexport --db=school --collection=students --out=students.json
mongoimport --db=school_copy --collection=students --file=students.json
```

### One line to remember
**Know the four models, CAP/BASE and quorums, replication vs sharding, and "design for your queries", then practise CRUD, aggregation, indexes and transactions until you can write them without looking.**

### Practice questions
1. Your MongoDB query on `orders` by `customerId` is slow, and `explain()` shows `COLLSCAN`. What do you do?
<details><summary>Answer</summary>

Create an index on `customerId` (or a compound index such as `{customerId: 1, createdAt: -1}` if you also sort by date). Run `explain("executionStats")` again and check that the stage is `IXSCAN` and that `totalDocsExamined` is close to the number of results.
</details>

2. Why is a timestamp alone a bad shard key?
<details><summary>Answer</summary>

It always increases, so every new insert goes to the chunk with the highest values, which lives on one shard. That shard becomes a write **hot spot**. Use a hashed key, or a compound key such as `{deviceId: 1, ts: 1}`.
</details>

3. In a 3-node replica set, two nodes go down. Can the app still write? Why?
<details><summary>Answer</summary>

No. The one remaining node is not a **majority** (1 of 3), so it steps down to secondary and no primary can be elected. Reads with `readPreference: "secondaryPreferred"` can still work, but writes wait until a majority is back.
</details>
