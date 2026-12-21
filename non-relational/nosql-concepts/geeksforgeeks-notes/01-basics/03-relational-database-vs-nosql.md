# Relational Database vs NoSQL
> Part of **NoSQL Basics** (GeeksforGeeks NoSQL tutorial, section 1). Notes are in my own words.

Choosing between an **RDBMS** and a **NoSQL** database is a big **architecture decision**. It affects **scalability**, **performance** and how **flexible** development can be.

- **RDBMS** focuses on **structured data**, a **fixed schema** and **strong consistency**.
- **NoSQL** focuses on **horizontal scaling**, a **flexible schema** and **high performance** in large distributed apps.

```text
        Relational database                         NoSQL database
  +---------------------------+          +-------------------------------+
  | students    | enrolments  |          | { _id: 1, name: "Asha",       |
  |-------------|-------------|  JOIN    |   courses: ["DBMS", "OS"] }   |
  | 1 Asha      | 1  DBMS     | <------> | { _id: 2, name: "Ravi",       |
  | 2 Ravi      | 1  OS       |          |   courses: ["DBMS"] }         |
  |             | 2  DBMS     |          |  (related data kept together) |
  +---------------------------+          +-------------------------------+
   fixed schema, one server (scale up)    flexible schema, many servers (scale out)
```

## Comparison table
| Point | Relational (RDBMS) | NoSQL |
|---|---|---|
| **Data structure** | tables of rows and columns | documents, key-value pairs, column families or graphs; often called unstructured/semi-structured |
| **Schema** | **rigid**, defined before you insert data | **flexible** and dynamic |
| **Query language** | standard **SQL** | varies: JSON-style queries, APIs, UnQL, CQL, Cypher |
| **Scaling** | mostly **vertical** (a bigger server) | mostly **horizontal** (more servers) |
| **Relationships** | **joins** across tables | limited; data is often **denormalised** (copied together) |
| **Transactions** | **ACID**, strong consistency | usually **BASE**, eventual consistency |
| **Best for** | complex queries, financial systems | high throughput, huge data volumes, fast-changing apps |

### ACID vs BASE (my addition: the page names them but does not explain)
| ACID (SQL) | BASE (many NoSQL systems) |
|---|---|
| **A**tomicity: all or nothing | **B**asically **A**vailable: the system always answers |
| **C**onsistency: rules are always kept | **S**oft state: data may be changing while copies sync |
| **I**solation: transactions do not see each other's half work | **E**ventual consistency: all copies agree **after a short time** |
| **D**urability: committed data survives a crash | |

Note: this is not black and white. MongoDB has multi-document ACID transactions (since 4.0), and Cassandra lets you tune consistency per query. (my addition)

### Joins vs denormalised data (my addition)
The same "students and their courses" question, both ways.

```sql
-- no-run
SELECT s.name, c.title
FROM students s
JOIN enrolments e ON e.student_id = s.id
JOIN courses c    ON c.id = e.course_id
WHERE s.name = 'Asha';
```

In MongoDB you can **embed** the course titles (no join at all), or keep two collections and use **`$lookup`** (a join stage) when you really need it:

```javascript
db.students.drop()
db.courses.drop()

// style 1: denormalised (embedded) - one read, no join
db.students.insertMany([
  { _id: 1, name: "Asha", courses: ["DBMS", "Operating Systems"] },
  { _id: 2, name: "Ravi", courses: ["DBMS"] }
])
printjson(db.students.findOne({ name: "Asha" }, { _id: 0, name: 1, courses: 1 }))
// result: { name: 'Asha', courses: [ 'DBMS', 'Operating Systems' ] }

// style 2: referenced - needs $lookup, like a SQL JOIN
db.courses.insertMany([
  { _id: "C1", title: "DBMS" },
  { _id: "C2", title: "Operating Systems" }
])
db.students.drop()
db.students.insertMany([
  { _id: 1, name: "Asha", course_ids: ["C1", "C2"] },
  { _id: 2, name: "Ravi", course_ids: ["C1"] }
])
printjson(db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "courses", localField: "course_ids", foreignField: "_id", as: "courses" } },
  { $project: { _id: 0, name: 1, titles: "$courses.title" } }
]).toArray())
// result: [ { name: 'Asha', titles: [ 'DBMS', 'Operating Systems' ] } ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `JOIN ... ON` | `$lookup` stage, or simply embed the data |
| `WHERE name = 'Asha'` | `{ $match: { name: "Asha" } }` or `find({ name: "Asha" })` |
| `SELECT name, title` | `$project` / projection `{ name: 1 }` |

## Choosing the right database for your use case

### Choose an RDBMS (SQL) if:
1. **Data integrity is critical.** Money transfers, stock (inventory) counts, accounting. "Eventually correct" is not acceptable here.
2. **The structure will not change much.** You know the schema clearly and it is stable.
3. **Relationships are complex.** You need many joins across many tables, for example for reports.

### Choose NoSQL if:
1. **Speed and scale are critical.** You need very low latency (a few milliseconds) and very high throughput, for example in **gaming** or **IoT**.
2. **The data is unstructured or keeps changing.** Data streams, logs, social media feeds, where the format changes often.
3. **You are prototyping fast.** A startup app whose data model changes every day.

```text
Decision sketch (my addition)
  Is strict correctness of every write the top need (money, stock)?
        yes -> RDBMS
        no  -> Does the data shape change often, or must it scale to many servers?
                  yes -> NoSQL (pick the type by access pattern)
                  no  -> either works; RDBMS is the safe default
```

**One line to remember:** pick SQL for strict consistency and complex joins; pick NoSQL for flexible shape, huge scale and very fast simple access.

---
← [Types of NoSQL Databases](02-types-of-nosql-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Related topic: Advantages and Disadvantages of SQL vs NoSQL](04-related-topic-advantages-and-disadvantages-of-sql.md) →
