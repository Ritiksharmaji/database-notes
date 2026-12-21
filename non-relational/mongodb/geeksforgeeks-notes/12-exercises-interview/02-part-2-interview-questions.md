# Part 2: Interview Questions
> Part of **MongoDB Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks MongoDB tutorial, section 12). Notes are in my own words.

Short answers. Say them in your own words in an interview.

## A. Basics (1–7)

**1. What is MongoDB?**
An open-source **document database** (NoSQL). It stores data as JSON-like documents inside collections, has a flexible schema, and scales out with replication and sharding.

**2. Document vs collection vs database?**
A **document** is one record (like a row). A **collection** is a group of documents (like a table). A **database** holds collections. A single server can host many databases.

**3. What is BSON and why not plain JSON?**
**BSON** is binary JSON. It is fast to scan, stores lengths so the server can skip fields, and has more types than JSON: `ObjectId`, `Date`, `Decimal128`, `int32/int64`, binary data.

**4. What is `_id` and what is inside an ObjectId?**
`_id` is the required, unique primary key of every document; it is indexed automatically. If you do not give one, the driver creates an **ObjectId**: 12 bytes = 4-byte timestamp + 5-byte random value + 3-byte counter. So ObjectIds roughly sort by creation time.

**5. How is MongoDB different from a relational database?**
| | Relational | MongoDB |
|---|---|---|
| Unit | row in a table | document in a collection |
| Schema | fixed, set first | flexible, optional validation |
| Related data | separate tables + JOIN | often **embedded**; `$lookup` when needed |
| Scaling | mostly vertical | horizontal via **sharding** |
| Transactions | always | single-document atomic; multi-document since 4.0 |

**6. Maximum document size?**
**16 MB**. For bigger files use **GridFS**, which splits a file into chunks (255 KB by default).

**7. When should you NOT pick MongoDB?**
When data is highly relational with many joins across entities, when you need complex multi-row transactions on every request, or when a strict, stable schema with heavy reporting SQL fits better.

## B. CRUD and queries (8–13)

**8. `insertOne` vs `insertMany`?** One document vs an array. `insertMany` is **ordered** by default — it stops at the first error. With `{ ordered: false }` it continues and reports all errors.

**9. `updateOne` vs `replaceOne`?** `updateOne` changes fields with operators (`$set`, `$inc` ...). `replaceOne` swaps the **whole** document (except `_id`) for a new one.

**10. What is an upsert?** An update with `{ upsert: true }`: update the match if it exists, **insert** a new document if not.

**11. `find()` vs `findOne()`?** `find()` returns a **cursor** over all matches. `findOne()` returns the first document or `null`.

**12. What is projection?** Choosing which fields come back: `{ name: 1, _id: 0 }`. You cannot mix include (1) and exclude (0) except for `_id`.

**13. How do you paginate?** Simple: `sort().skip(n).limit(k)`. It gets slow for big `skip`. Better: **range (keyset) pagination** — remember the last `_id` and query `{ _id: { $gt: lastId } }` with `limit`.

## C. Indexes (14–19)

**14. Why indexes and what is their cost?** They turn a full collection scan into a quick B-tree lookup. Cost: extra disk/RAM and slower writes, because every insert/update must also update each index.

**15. Index types?** Single-field, **compound**, **multikey** (on arrays, automatic), **text**, **geospatial** (`2dsphere`), **hashed** (for sharding), **wildcard**, plus options: **unique**, **partial**, **sparse**, **TTL**.

**16. What is the ESR rule?** In a compound index put **E**quality fields first, then **S**ort fields, then **R**ange fields.

**17. What is a covered query?** One answered **only from the index**: all filter and returned fields are in the index and `_id` is excluded. `totalDocsExamined` is 0.

**18. What is a TTL index?** An index on a date field with `expireAfterSeconds`. A background job (about every 60 seconds) deletes expired documents — good for sessions, OTPs and logs.

**19. How do you find a slow query?** `explain("executionStats")` (look for `COLLSCAN`, high docs examined, an in-memory `SORT`), the **database profiler** (`db.setProfilingLevel(1, { slowms: 100 })`), slow-query lines in the log, and Atlas Performance Advisor.

## D. Aggregation (20–24)

**20. What is the aggregation pipeline?** A list of **stages**. Each stage transforms the documents and passes them on: `$match → $group → $sort → $project`, and so on.

**21. `$match` early — why?** It shrinks the data that later stages handle, and only a `$match`/`$sort` at the **start** can use an index.

**22. How do you join collections?** `$lookup` (left outer join). It adds an array field; follow it with `$unwind` if you want one object.

**23. What is `$unwind`?** It makes one output document for **each array element**.

**24. What happened to map-reduce?** It is **deprecated** since MongoDB 5.0. Use the aggregation pipeline (with `$group`, `$accumulator` or `$function` if you really need custom JavaScript).

## E. Data modeling (25–29)

**25. Embed or reference?** **Embed** when data is read together, is owned by the parent, and is bounded in size (address inside a user). **Reference** when it is shared, very large, grows without limit, or changes on its own.

**26. Why are unbounded arrays bad?** The document can hit 16 MB, updates get slower, and multikey indexes get huge. Use a separate collection or the **bucket** pattern.

**27. Name some schema design patterns.** **Bucket** (group time-series rows), **computed** (store totals), **subset** (keep the top N embedded), **extended reference** (copy a few fields of the parent), **outlier**, **schema versioning**, **polymorphic**.

**28. How do you enforce structure in a "schemaless" DB?** **Schema validation** with `$jsonSchema` (`validationAction: "error"`), plus an ODM like Mongoose in the app.

**29. What is a capped collection?** A fixed-size collection that keeps insertion order and overwrites the oldest documents when full. Good for small logs. For time-based data, **time-series collections** or TTL indexes are usually better today.

## F. Replication and sharding (30–35)

**30. What is a replica set?** A group of `mongod` servers with the same data: one **primary** takes writes, **secondaries** copy its **oplog**. If the primary fails, the members **elect** a new one, usually within seconds. Use at least 3 members.

**31. Write concern?** How many members must confirm a write: `w: 1`, `w: "majority"` (default since 5.0), plus `j: true` for journal-on-disk.

**32. Read preference vs read concern?** **Read preference** = **which member** to read from (`primary`, `secondaryPreferred`, `nearest` ...). **Read concern** = **how committed** the data must be (`local`, `majority`, `snapshot`, `linearizable`).

**33. What is sharding?** Splitting one collection across many **shards** by a **shard key**. A `mongos` router sends each query to the right shard; **config servers** store which key ranges live where.

**34. How do you choose a shard key?** High **cardinality**, even write distribution, and present in most queries (so they hit one shard). Avoid a key that always increases (like a timestamp) with ranged sharding, because all inserts hit one shard — use a **hashed** key or a compound key instead.

**35. Ranged vs hashed sharding?** **Ranged**: good for range queries, risk of hot spots. **Hashed**: spreads writes evenly, but a range query must ask every shard.

## G. Transactions, operations and security (36–40)

**36. Is MongoDB ACID?** Every **single-document** write is atomic. **Multi-document ACID transactions** exist since 4.0 (replica sets) and 4.2 (sharded). Keep them short; by default they abort after 60 seconds.

**37. What is the storage engine?** **WiredTiger** (default since 3.2, the only on-disk engine since MMAPv1 was removed in 4.2). It has document-level concurrency, compression and checkpoints + a journal for crash recovery.

**38. How do you back up MongoDB?** `mongodump` / `mongorestore` (logical, small DBs), file-system or cloud **snapshots**, or Atlas continuous backup with point-in-time restore.

**39. Basic security checklist?** Enable **authentication** (SCRAM) and **role-based access control**, give least-privilege roles, bind only to private IPs and use a firewall, turn on **TLS**, encrypt at rest, enable auditing (Enterprise/Atlas), keep secrets out of code.

**40. What are change streams?** A way to **subscribe** to inserts/updates/deletes on a collection, database or deployment (`watch()`). They read the oplog, need a replica set, and can **resume** after a disconnect with a resume token. Used for real-time features, cache invalidation and syncing to search.

---
← [Part 1: Exercises](01-part-1-exercises.md) | [Section overview](README.md) · [Quick view](notes.md) | [Part 3: Cheat Sheet](03-part-3-cheat-sheet.md) →
