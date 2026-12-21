# NoSQL Basics — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 1. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams and runnable MongoDB examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Introduction to NoSQL](01-introduction-to-nosql.md) | "Not only SQL": data stored in shapes other than tables, built to scale out across many servers. |
| 02 | [Types of NoSQL databases](02-types-of-nosql-databases.md) | Four types: **document**, **key-value**, **column-family** and **graph**. |
| 03 | [Relational database vs NoSQL](03-relational-database-vs-nosql.md) | Fixed schema + joins + ACID versus flexible schema + denormalised data + BASE. |
| 04 | [Advantages and disadvantages of SQL vs NoSQL](04-related-topic-advantages-and-disadvantages-of-sql.md) | Each side's strengths and weaknesses, plus the **CAP theorem** trade-off. |
| 05 | [Top reasons to choose NoSQL](05-related-topic-top-reasons-to-choose-nosql.md) | Flexible schema, easy scale-out, global distribution, built-in redundancy, big data. |

## Key definitions

| Term | Meaning |
|---|---|
| **NoSQL** | "Not only SQL" — any database that does not use classic relational tables. |
| **Structured / semi-structured / unstructured** | fixed fields / fields that vary per record (JSON) / no fixed fields (logs, images). |
| **Horizontal scaling (scale out)** | add more servers and split the data between them. |
| **Vertical scaling (scale up)** | buy a bigger server (more CPU, RAM). |
| **Replication** | keep copies of data on several nodes, with **automatic failover**. |
| **Denormalisation** | store related data together (copied) instead of joining at read time. |
| **ACID** | Atomicity, Consistency, Isolation, Durability — strict transactions (SQL). |
| **BASE** | Basically Available, Soft state, Eventual consistency (many NoSQL systems). |
| **Eventual consistency** | copies may differ for a short time, but agree once writes stop. |
| **CAP theorem** | during a network **partition**, a distributed database must pick **Consistency** or **Availability**. |

## The four types

```text
                         NoSQL databases
        +-----------------+------+-----------+----------------+
   Document          Key-value         Column-family         Graph
 (JSON/BSON docs)   (key -> value)   (row key + column     (nodes +
                                      families)            relationships)
   MongoDB            Redis            Cassandra            Neo4j
```

| Type | Unit of data | Best question | Weak at | Good for |
|---|---|---|---|---|
| **Document** | JSON/BSON document | "everything about order 42" | many-to-many links | catalogues, profiles, CMS |
| **Key-value** | key → value | "value for key X?" | searching by value | caching, sessions, leaderboards |
| **Column-family** | row key + column families | "readings for sensor S in March" | ad-hoc joins | IoT, time series, analytics |
| **Graph** | nodes + edges | "friends of friends of Asha?" | simple bulk transactions | social networks, fraud detection |

## SQL vs NoSQL in one table

| Point | Relational (SQL) | NoSQL |
|---|---|---|
| Structure | tables of rows and columns | documents, key-value, column families, graphs |
| Schema | **rigid**, defined first | **flexible**, changes on the fly |
| Query language | standard SQL | varies: JSON queries, APIs, CQL, Cypher |
| Scaling | mostly **vertical** | mostly **horizontal** |
| Relationships | **joins** | limited; data often **denormalised** |
| Transactions | **ACID**, strong consistency | usually **BASE**, eventual consistency |
| Best for | money, stock, complex reports | huge volume, low latency, changing data |

| SQL term | MongoDB term |
|---|---|
| table / row / column | collection / document / field |
| `JOIN` | `$lookup`, or embed the data |
| `ALTER TABLE ... ADD COLUMN` | not needed — insert a document with the new field |

## How to choose

```text
Strict correctness of every write (money, stock)?   -> SQL
Stable schema with many complex joins/reports?      -> SQL
Huge scale, very low latency (gaming, IoT)?         -> NoSQL
Data shape keeps changing / fast prototyping?       -> NoSQL
```

## Common confusions

- **"NoSQL = no SQL at all"** — no: it means "not only SQL"; many systems have SQL-like languages.
- **"NoSQL never has transactions"** — MongoDB has multi-document ACID transactions (since 4.0), and Cassandra lets you tune consistency per query.
- **"All NoSQL is masterless"** — Cassandra is peer-to-peer, but MongoDB uses a primary + secondaries replica set and scales out by sharding.
- **"Column-family = columnar"** — Cassandra/HBase group columns into families per row key; pure columnar engines store every column separately.
- **"SQL can't do analytics"** — too strong: SQL data warehouses are excellent at analytics; choose by **data shape and access pattern**.
- **"Schema-less"** — the schema is flexible, not missing; design still follows your **queries**.

### One line to remember
NoSQL is a family of four non-table models (document, key-value, column-family, graph) that scale out and bend to changing data, while SQL stays the best tool for strict, highly related, transactional data.

**Practice question 1:** An app stores products where a phone has `ram_gb` and a shirt has `size`. Why is a document store a natural fit, and what problem appears in one SQL table?
<details><summary>Answer</summary>

In a document store each product is its own document with **only its own fields**, and new product types add new fields without any schema change. In one SQL table you need a column for every possible attribute, so most cells are **NULL**, and every new product type needs an `ALTER TABLE`.
</details>

**Practice question 2:** Which NoSQL type would you choose for (a) login sessions, (b) "friends of friends" suggestions, (c) sensor readings per device over time, (d) a blog with posts and comments?
<details><summary>Answer</summary>

(a) **Key-value** (e.g. Redis): look up a session by its key, fast, with expiry.
(b) **Graph** (e.g. Neo4j): walk relationships two hops away.
(c) **Column-family** (e.g. Cassandra): row key = device, columns = time-ordered readings, huge write volume.
(d) **Document** (e.g. MongoDB): a post document with its comments embedded or referenced.
</details>

**Practice question 3:** What does "eventual consistency" mean, and in which ACID/BASE letter does it appear?
<details><summary>Answer</summary>

It means that after a write, **copies on different nodes may differ for a short time**, but if no new writes arrive they will **all become equal**. A read during that window may return old data. It is the **E** in **BASE** (Basically Available, Soft state, Eventual consistency).
</details>

**Practice question 4:** A bank wants to move money between two accounts so that both changes happen or neither does. SQL or NoSQL, and why?
<details><summary>Answer</summary>

**SQL (RDBMS)** is the classic choice, because it gives full **ACID transactions** and strong consistency, and "eventually correct" balances are not acceptable. (Some NoSQL systems, like MongoDB with multi-document transactions, can also do it, but relational databases are the default for money.)
</details>
