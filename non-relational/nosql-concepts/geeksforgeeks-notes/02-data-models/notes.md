# NoSQL Data Models — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 2. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with diagrams and runnable MongoDB examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Aggregate data model](01-aggregate-data-model.md) | Group related data into one **aggregate** that is read and written as a whole. |
| 02 | [Key-value data model](02-key-value-data-model.md) | A giant distributed dictionary: perfect for "get by id", useless for "search by content". |
| 03 | [Document data model](03-document-data-model.md) | Each thing is a self-contained JSON-like document, queryable by any field. |
| 04 | [JSON databases](04-json-databases.md) | Document databases that store JSON (or BSON) objects as they are, with indexes and full CRUD. |
| 05 | [Columnar (column-family) data model](05-columnar-data-model.md) | Row key → families of columns, sparse and spread over a cluster; one table per query. |
| 06 | [Graph data model](06-graph-data-model.md) | Nodes, edges and properties; queries walk stored links instead of joining. |
| 07 | [One data set, four models](07-one-data-set-four-models.md) | The same students-and-courses data in each model, compared question by question. |

## Key definitions

| Term | Meaning |
|---|---|
| **Aggregate** | the chunk of related data you always load and save together (from Domain-Driven Design). |
| **Aggregate root** | the main entity that owns the aggregate; outside code talks to it. |
| **Entity / value object** | inside object with its own identity / object that only describes (no identity, e.g. an address). |
| **Embedded data / reference** | related data stored inside the aggregate / a link to another aggregate. |
| **Key / value** | unique id found through a hash index / any data, opaque to the database. |
| **Document / field / collection** | one JSON-like record / one name-value attribute / a group of documents with no fixed schema. |
| **BSON** | MongoDB's binary JSON; adds types like dates, 64-bit integers and decimals. |
| **Row key / column family / cell** | record id / group of related columns stored together / one value, often with a **timestamp** version. |
| **Node / edge / property / label** | entity / typed relationship / key-value detail on either / category of a node. |

## How much of the aggregate the database can see

```text
  key-value      [ key ] -> [ ######## opaque blob ######## ]        only by key
  document       [ _id ] -> { name, address{...}, enrolments[...] } any field
  column-family  [ row ] -> family A {cols...} | family B {cols...}  by row + family
  graph          not aggregate-oriented: small nodes + edges, the links matter
```

## The models compared

| Model | Strength | Weakness | Examples |
|---|---|---|---|
| **Key-value** | very fast lookup by key, low latency, easy to spread over nodes | no queries by value, no relationships, copied data | Redis, DynamoDB, Riak, Aerospike, Couchbase |
| **Document** | flexible schema, nested data, one read per object, any field queryable | duplicated data, limited `$lookup` joins, documents capped at 16 MB in MongoDB | MongoDB, CouchDB, DocumentDB, Cosmos DB |
| **Column-family** | huge write volume, reads only needed columns, sparse rows, scales out | model around queries, weak joins/aggregations, data written to several tables | Cassandra, HBase, Bigtable, ScyllaDB |
| **Graph** | fast multi-hop relationship queries, flexible | vendor-specific languages (Cypher, Gremlin, SPARQL), poor for bulk simple transactions | Neo4j, Neptune, JanusGraph |

| Question | Key-value | Document | Column-family | Graph |
|---|---|---|---|---|
| Asha's full profile | `GET` 2 keys | 1 `findOne` | 1 row read | match node + edges |
| Students in course C2 | extra key needed | query the embedded field (index it) | 2nd table | follow incoming edges |
| Students living in Pune | needs a full scan | `find({ city: "Pune" })` | another table or index | filter node property |
| Friends of friends | many GETs in app code | `$graphLookup` | many reads in app code | 1 short query (best) |
| Rename a course | update every copy | `updateMany` | update every copy | change 1 property |

## Typical uses

- **Key-value:** caching, sessions, user profiles, shopping carts, configuration, latest IoT reading.
- **Document / JSON:** catalogues, CMS, user profiles, REST API bodies, microservice data, ML metadata.
- **Column-family:** IoT and time series, real-time analytics, millions of rows across a cluster.
- **Graph:** social networks, recommendations, fraud rings, knowledge graphs.

## Common confusions

- **Graph is not aggregate-oriented** — the other three are; graph splits data into nodes and edges.
- **JSON database = document database** whose format is JSON/BSON, not a separate model.
- **Column-family rows are sparse** — a missing column stores nothing (no NULL cell).
- **In Cassandra a CQL table *is* a column family**; HBase still makes you name families (`personal:name`).
- **MongoDB is row/document-oriented on disk** — a projection limits what is sent, not what is read like a true column store.
- **`find({ age: null })`** matches missing **or** null; `{ $exists: false }` matches only missing.

### One line to remember
Pick the NoSQL model by the question you ask most: by key (key-value), by whole object (document), by huge row-keyed writes (column-family), or by connections (graph).

**Practice question 1:** In an order aggregate, which parts are the aggregate root, an entity, a value object and a reference: the order, an order line with a line number, a delivery address, and `customer_id`?
<details><summary>Answer</summary>

- **Aggregate root**: the order (outside code works through it).
- **Entity**: the order line (it has its own identity, the line number).
- **Value object**: the delivery address (only describes, no identity).
- **Reference**: `customer_id` (points to the separate customer aggregate instead of embedding it).
</details>

**Practice question 2:** Why can't a pure key-value store answer "all students whose city is Pune" efficiently, and what are two ways around it?
<details><summary>Answer</summary>

The store only indexes the **key**; the value is opaque, so it would have to read **every** value. Ways around it: (1) keep an extra key like `city:Pune -> ["S1","S3"]` and update it on every write, or (2) use a store with secondary indexes (a document database, or DynamoDB with a secondary index).
</details>

**Practice question 3:** In a column-family store you need "student by id" and "students by course". Why do you usually create two tables?
<details><summary>Answer</summary>

Column-family stores are fast only when you read by the **row (partition) key**, and they have weak joins. So you design **one table per query**: `students_by_id` keyed by student, and `students_by_course` keyed by course. The data is written twice (denormalised) so that each read is a single fast row lookup.
</details>

**Practice question 4:** Write a MongoDB query that finds students who have at least one grade "A", returning only names.
<details><summary>Answer</summary>

```javascript
db.students.drop()
db.students.insertMany([
  { _id: "S1", name: "Asha", enrolments: [ { course_id: "C1", grade: "A" }, { course_id: "C2", grade: "B" } ] },
  { _id: "S2", name: "Ravi", enrolments: [ { course_id: "C1", grade: "C" } ] },
  { _id: "S3", name: "Neha", enrolments: [ { course_id: "C2", grade: "A" } ] }
])
printjson(db.students.find({ "enrolments.grade": "A" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]
```
Dot notation reaches into every element of the array, so one matching enrolment is enough.
</details>
