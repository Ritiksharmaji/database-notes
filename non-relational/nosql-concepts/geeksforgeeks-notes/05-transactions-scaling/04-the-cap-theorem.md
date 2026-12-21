# The CAP Theorem
> Part of **NoSQL Transactions and Scaling** (GeeksforGeeks NoSQL tutorial, section 5). Notes are in my own words.

The **CAP theorem** says a distributed data system cannot be perfect: when a **network partition** happens, it must choose between **consistency** and **availability**. It cannot keep both.

```
                  C  Consistency
                     /\
                    /  \
                   / CA \        CA: only possible without partitions
                  /  (single     (one server)
                 /   server)\
                /____________\
               /\            /\
              /  \   none   /  \
             / CP \ of all /  AP\
            /______\  3   /_____\
  P Partition                    A Availability
    tolerance
   CP: HBase, MongoDB, Spanner     AP: DynamoDB, Cassandra, CouchDB
```

## The three properties

### Consistency (C)
All nodes hold the **same** copy of the data. Every read, on any node, returns the **most recent successful write**, so all clients see the same data. (There are several consistency **models**; CAP means the strongest, "linearizable" one. (my addition))

Example: Karan has ₹800 and spends ₹300, so the balance should be ₹500. Both copies (DB1 and DB2) started at ₹800. After the spend, DB1 shows ₹500 but DB2 still shows ₹800. That is **inconsistent**. A consistent system must make both show ₹500.

```
 Karan spends 300
        │
        ▼
 +-----------+    sync?     +-----------+
 | DB1: 500  | ──── X ────► | DB2: 800  |   ← a read here is wrong (not consistent)
 +-----------+              +-----------+
```

### Availability (A)
Every request to a **working** node gets a **response** (not an error), within a reasonable time, **even if the data might be old**. This holds for nodes on **both sides** of a partition.

Example: a YouTuber, Asha, has 2,000 subscribers. A viewer far away subscribes.
- **Available**: the subscribe works and the count shows 2,001, even if other replicas still show 2,000.
- **Not available**: the request fails ("try again later") and the count stays 2,000.
Refusing the write to protect consistency means giving up availability.

### Partition tolerance (P)
The system **keeps working** when the network splits the nodes into groups that can only talk inside their own group. Network faults **will** happen, so real distributed systems must tolerate them, and they recover (re-sync) after the partition heals. Whether the system then acts as CP or AP depends on its design.

Example: the link between DB1 (primary) and DB2 (replica) breaks. A user reading from DB2 gets the last copied value (2,000 subscribers). Both sides keep running on their own. That is partition tolerance.

**Key idea:** a distributed database can have at most **two** of the three at the same time (during a partition), so each system chooses which two matter most.

## CAP consistency vs ACID consistency

| | Meaning of "C" |
|---|---|
| **CAP** | every **replica** has the **same, latest value** |
| **ACID** | a transaction keeps the data **valid** under all **rules/constraints** (no negative stock, foreign keys hold) |

## Trade-offs

### CA: Consistency + Availability
- Always answers, and every node has the same data.
- **Not realistic in a distributed system**: during a partition it must either return possibly old data (choosing A) or refuse (choosing C).
- Works only when there is **no network between nodes**, i.e. a **single server**.
- Examples: a **stand-alone** MySQL or PostgreSQL server.

### AP: Availability + Partition tolerance
- Keeps accepting **reads and writes** during a partition, even if some answers are **stale** until the partition heals.
- Used where being **always up** matters more than being instantly correct: social media, blogs, news sites.
- Traits:
  - short-term inconsistency is acceptable,
  - stays reachable during partitions,
  - data is spread over nodes for reliability and fault tolerance.
- Examples: **Amazon DynamoDB**, **Apache Cassandra**, **CouchDB**.

### CP: Consistency + Partition tolerance
- Every answer is **correct and up to date**, even during a partition; some requests may be **delayed or refused** to keep it that way.
- The system will not let users read important data from a replica that was copied **before** the partition.
- Example: train booking with **one seat left**. If a user on the cut-off side could read the old replica, they might see "1 seat free" and book a seat that someone on the other side already took. A CP system refuses that read/booking instead.
- Traits:
  - used where correctness is critical: ticket booking, stock trading,
  - prevents problems like **double-booking the last seat**,
  - every user sees **accurate** data.
- Examples: **Apache HBase**, **MongoDB**, **Google Cloud Spanner**.

Why MongoDB is "CP" (my addition): only the **primary** accepts writes. If the primary is cut off from the majority, it **steps down** and that side stops taking writes until a new primary is elected on the majority side. With default settings it chooses consistency. If you read from secondaries (`readPreference: secondary`), you trade some consistency back for availability.

Also (my addition): the **PACELC** extension says: if **P**artition, choose **A** or **C**; **E**lse (normal running), choose **L**atency or **C**onsistency. That second half is exactly what MongoDB's write/read concerns tune.

## One line to remember
Partitions will happen, so a distributed database picks **CP** (correct, may refuse) or **AP** (always answers, may be stale); **CA** exists only on a single server.

---
← [ACID Model vs BASE Model](03-acid-model-vs-base-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Horizontal Scaling in MongoDB](05-horizontal-scaling-in-mongodb.md) →
