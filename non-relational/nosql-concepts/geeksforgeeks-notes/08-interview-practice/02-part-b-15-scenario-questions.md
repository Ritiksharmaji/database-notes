# Part B: 15 Scenario Questions
> Part of **NoSQL Interview Questions and Practice** (GeeksforGeeks NoSQL tutorial, section 8). Notes are in my own words.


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

---
← [Part A: 40 Interview Questions](01-part-a-40-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Part C: 15 MongoDB Hands-on Tasks](03-part-c-15-mongodb-hands-on-tasks.md) →
