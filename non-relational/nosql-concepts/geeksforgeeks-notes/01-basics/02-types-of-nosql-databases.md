# Types of NoSQL Databases
> Part of **NoSQL Basics** (GeeksforGeeks NoSQL tutorial, section 1). Notes are in my own words.

NoSQL databases are grouped by **how they store and organise data**. Each type fits certain data shapes and access patterns, and has different strengths in scaling, speed and data access. The four types are common in **big data**, **real-time analytics**, **cloud computing** and **distributed systems**.

```text
                         NoSQL databases
        +-----------------+------+-----------+----------------+
        |                 |                  |                |
   Document          Key-value         Column-family         Graph
 (JSON/BSON docs)   (key -> value)   (row key + column     (nodes +
                                      families)            relationships)
   MongoDB            Redis            Cassandra            Neo4j
   CouchDB            DynamoDB         HBase                Neptune
```

## 1. Document-based database
- Stores data as **documents**, not table rows.
- Document formats: **JSON**, **BSON** (binary JSON) and **XML**.
- A document looks very much like an **object in your program code**, so there is little translation between code and storage.
- Related documents are grouped into **collections**.
- The schema is **flexible**: documents in the same collection do not need the same fields.

```text
collection: students
{ "_id": 1, "name": "Asha", "city": "Pune", "skills": ["SQL", "Java"] }
{ "_id": 2, "name": "Ravi", "email": "ravi@example.com" }      <- different fields, same collection
```

| Database | Good for |
|---|---|
| **MongoDB** | content management, product catalogues, user profiles |
| **CouchDB** | offline-first apps, syncing with mobile devices |
| **Firebase Firestore** | real-time apps, chat apps |

## 2. Key-value stores
- Stores simple **key → value pairs**, so a lookup by key is **very fast**.
- Each **key is unique** and points to exactly one value.
- The value can be **simple** (a string or number) or **complex** (a JSON blob, a list).
- There is **no enforced schema**, **no built-in relationships** and **no SQL-style querying**. You mostly ask "give me the value for this key".

```text
key                  value
"session:9f2a"   ->  "user=Neha; loggedIn=true"
"cart:Karan"     ->  ["pen", "notebook"]
"views:article7" ->  1532
```

| Database | Good for |
|---|---|
| **Redis** | caching, real-time leaderboards, session storage |
| **Memcached** | very fast in-memory caching |
| **Amazon DynamoDB** | scalable cloud applications |

## 3. Column-oriented (column-family) databases
- Stores data **by column**, not by row.
- A query can read **only the columns it needs**, so it uses less memory and disk reading.
- Very good for **read-heavy analytical queries** and **large-scale processing**.
- Built for **big data** and **distributed systems**.

```text
Row store (SQL)                    Column store
row 1: Asha | 21 | Pune            name: Asha  | Ravi | Neha
row 2: Ravi | 22 | Delhi           age : 21    | 22   | 20
row 3: Neha | 20 | Pune            city: Pune  | Delhi| Pune
                                   "average age" reads only the age column
```

(my addition) Careful: "column-family" stores like Cassandra and HBase group columns into **families** per row key. Pure **columnar** analytics engines (like ClickHouse or Parquet files) store every column separately. Both ideas get called "column-oriented" in many tutorials.

| Database | Good for |
|---|---|
| **Apache Cassandra** | real-time analytics, IoT apps |
| **Google Bigtable** | large-scale machine learning, time-series data |
| **HBase** | the Hadoop ecosystem, distributed storage |

## 4. Graph-based databases
- Data is stored as **nodes** (things) and **relationships** (links between things).
- Best when data is **highly connected** and the links matter: **social networks**, **fraud detection**.
- The schema is **flexible or optional** (it is not totally missing; you can still add rules).
- You **walk along relationships** instead of doing costly joins.

```text
 (Asha) --FRIEND_OF--> (Ravi) --FRIEND_OF--> (Neha)
    |
    +--ENROLLED_IN--> (Databases course)
```

| Database | Good for |
|---|---|
| **Neo4j** | fraud detection, social networks |
| **Amazon Neptune** | knowledge graphs, AI recommendations |
| **ArangoDB** | multi-model use, cybersecurity |

## Quick summary table (my addition)
| Type | Unit of data | Best question to ask it | Weak at |
|---|---|---|---|
| Document | JSON/BSON document | "Give me everything about order 42" | many-to-many links |
| Key-value | key → value | "Value for key X?" | searching by value |
| Column-family | row key + column families | "Readings for sensor S in March" | ad-hoc joins |
| Graph | nodes + edges | "Friends of friends of Asha?" | simple bulk transactions |

**One line to remember:** document = JSON objects, key-value = dictionary, column-family = rows split into column groups, graph = nodes and links.

---
← [Introduction to NoSQL](01-introduction-to-nosql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Relational Database vs NoSQL](03-relational-database-vs-nosql.md) →
