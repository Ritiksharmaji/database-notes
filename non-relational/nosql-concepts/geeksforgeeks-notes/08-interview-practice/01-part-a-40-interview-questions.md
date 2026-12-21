# Part A: 40 Interview Questions
> Part of **NoSQL Interview Questions and Practice** (GeeksforGeeks NoSQL tutorial, section 8). Notes are in my own words.


## 1. NoSQL basics (Q1 to Q5)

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

## 2. Data models (Q6 to Q10)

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

## 3. CAP, BASE and consistency (Q11 to Q15)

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

## 4. Scaling and sharding (Q16 to Q20)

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

## 5. Replication (Q21 to Q24)

**Q21. What is a replica set?**
A group of MongoDB servers holding the **same data**: one **primary** (takes writes) and several **secondaries** (copy the primary's **oplog**). If the primary fails, the members **elect** a new primary automatically.

**Q22. Why should a replica set have an odd number of voting members?**
An election needs a **majority** of votes. With 3 members, one can fail and 2 still form a majority. With 4, you still survive only one failure, so the extra member adds no fault tolerance for elections. An **arbiter** can be added to make the number odd, but data-bearing members are preferred.

**Q23. What are write concern and read concern?**
**Write concern** (`w`) says **how many members must confirm** a write before the app gets "OK". `w: "majority"` is the default in modern MongoDB and survives failover. **Read concern** says **how committed** the data you read must be: `"local"` (default), `"majority"` or `"linearizable"`.

**Q24. Leader-based vs leaderless replication?**
**Leader-based** (MongoDB, PostgreSQL): one node takes writes and the others copy it. **Leaderless** (Cassandra, Dynamo-style): **any node** can accept a write and send it to the replicas, and **quorums** plus repair processes fix differences later.

## 6. Schema design (Q25 to Q29)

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

## 7. Transactions (Q30 to Q33)

**Q30. Is a single-document write atomic in MongoDB?**
**Yes.** Every write to one document is **atomic**, even if it changes many fields and nested arrays. This is why good embedding often removes the need for transactions.

**Q31. Does MongoDB support multi-document ACID transactions?**
Yes. Since **4.0** on replica sets, and since **4.2** on sharded clusters. You start a **session**, call `startTransaction()`, then commit or abort. They cost more, so use them only when needed.

**Q32. How do Cassandra and Redis handle "transactions"?**
**Cassandra** has **lightweight transactions** (`IF NOT EXISTS`, `IF col = x`, based on Paxos) for one partition, plus logged **batches**. It has no general multi-row ACID. **Redis** has `MULTI`/`EXEC`, which run a queue of commands **together without interruption**, and `WATCH` for optimistic locking. There is **no rollback** if one command fails inside it. **Lua scripts** also run atomically.

**Q33. What is optimistic concurrency control?**
You do not lock data. You read a **version number**, and when writing you say "update only if the version is still 5". If someone else changed it first, your update matches **0 documents** and you retry.

## 8. Choosing SQL vs NoSQL (Q34 to Q36)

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

## 9. MongoDB vs Cassandra vs Redis vs Neo4j (Q37 to Q40)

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

---
[Section overview](README.md) · [Quick view](notes.md) | [Part B: 15 Scenario Questions](02-part-b-15-scenario-questions.md) →
