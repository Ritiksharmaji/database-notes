# NoSQL Transactions and Scaling

GeeksforGeeks NoSQL tutorial — section 05. Notes are in my own words.

This section is about **keeping data correct** and **growing the database** when it runs on many servers:

| Topic | Main question |
|---|---|
| **Transactions in NoSQL** | How do I make several changes "all or nothing"? |
| **Eventual consistency in MongoDB** | When I write to one server, when do the other copies see it? |
| **ACID vs BASE** | Strict correctness or high availability: which model fits my app? |
| **CAP theorem** | What must a distributed database give up when the network breaks? |
| **Horizontal scaling in MongoDB** | How do I spread data over many servers (sharding)? |

Runnable examples use **MongoDB**. Blocks marked `// replset` need a **replica set** (transactions, read/write concerns), because MongoDB transactions do not work on a stand-alone server. Sharding commands are `// no-run`, because they need a full sharded cluster.

## Topics

- [x] Transactions in NoSQL → [`01-transactions-in-nosql.md`](01-transactions-in-nosql.md)
- [x] Eventual Consistency in MongoDB → [`02-eventual-consistency-in-mongodb.md`](02-eventual-consistency-in-mongodb.md)
- [x] ACID Model vs BASE Model → [`03-acid-model-vs-base-model.md`](03-acid-model-vs-base-model.md)
- [x] The CAP Theorem → [`04-the-cap-theorem.md`](04-the-cap-theorem.md)
- [x] Horizontal Scaling in MongoDB → [`05-horizontal-scaling-in-mongodb.md`](05-horizontal-scaling-in-mongodb.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
