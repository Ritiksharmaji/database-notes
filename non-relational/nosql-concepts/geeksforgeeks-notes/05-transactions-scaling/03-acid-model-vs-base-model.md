# ACID Model vs BASE Model
> Part of **NoSQL Transactions and Scaling** (GeeksforGeeks NoSQL tutorial, section 5). Notes are in my own words.

Databases follow different models for transactions, consistency, availability and scale:

- **ACID** (Atomicity, Consistency, Isolation, Durability) puts **strong consistency** and **reliable transactions** first.
- **BASE** puts **availability** and **scalability** first and usually accepts **eventual consistency**:
  - **B**asically **A**vailable: the system always answers, even if part of it is down.
  - **S**oft state: the data may change over time even without new input, while copies sync.
  - **E**ventually consistent: all copies agree after a while.

```
        ACID                                  BASE
  "correct first"                       "available first"
  +----------------+                    +-------------------+
  | one valid state|                    | copies may differ |
  | at all times   |                    | for a short time  |
  | scale UP       |                    | scale OUT         |
  | bank ledger    |                    | social feed       |
  +----------------+                    +-------------------+
```

## Comparison

| Point | ACID | BASE |
|---|---|---|
| Main focus | consistency and reliable transactions | availability and scalability |
| Consistency | **strong** | **eventual** |
| Availability | not the first goal | a **key** goal |
| State | always **consistent** | **soft** state |
| Transactions | strong guarantees | relaxed guarantees |
| Scaling | often **vertical** (bigger server) | usually **horizontal** (more servers) |
| Data integrity | very strict | may give up instant consistency for availability |
| Best for | banking, payments, inventory | large distributed and real-time apps |
| Examples | Oracle, MySQL, SQL Server (and PostgreSQL (my addition)) | DynamoDB, Cassandra, CouchDB |

## Choosing between ACID and BASE
Choose **per application**, based on how much consistency it really needs, not because a technology is popular.

**Prefer ACID when:**
- strong consistency is **critical**,
- transactions must be **reliable**,
- data integrity **cannot** be compromised,
- the app is banking, finance, payments (for example an online payment service like PayPal) or inventory.

**Prefer BASE when:**
- high availability and scale matter most,
- eventual consistency is **acceptable**,
- the app handles **large distributed** data,
- developers can handle consistency in the **application** layer,
- the app is social media, e-commerce browsing or a real-time web service.

Note (my addition): the line is blurry today. **MongoDB** gives ACID transactions plus tunable consistency; **DynamoDB** and **Cassandra** offer transactions or "lightweight transactions" too. Many real systems mix both: ACID for the **order and payment**, BASE for the **product views counter**.

## One line to remember
ACID = always correct, scales up (banks); BASE = always available, eventually correct, scales out (social feeds).

---
← [Eventual Consistency in MongoDB](02-eventual-consistency-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [The CAP Theorem](04-the-cap-theorem.md) →
