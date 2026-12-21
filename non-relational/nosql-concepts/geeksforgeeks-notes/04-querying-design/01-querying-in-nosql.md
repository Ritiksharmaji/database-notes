# Querying in NoSQL
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

**NoSQL** ("Not Only SQL") databases are **non-relational**. They do not force data into fixed tables with fixed columns. They keep data in flexible shapes:

- **documents** (JSON-like objects), for example MongoDB, CouchDB
- **key-value pairs**, for example Redis, DynamoDB
- **columns / wide rows**, for example Cassandra, HBase
- **graphs** (nodes and edges), for example Neo4j

They can hold **structured**, **semi-structured** and **unstructured** data, and they are built for **large volumes**. In a document database, one record is one **JSON-like document**.

This topic shows querying in the document style, because that is where a "query language" looks most different from SQL.

## Query syntax
A NoSQL query (document style) has two parts:
1. **Which collection** to search (a collection is like a table).
2. **Which conditions** a document must meet to be returned. The conditions are written with **filter**, **logical** and **conditional** operators.

## Basic query structure
```javascript
// no-run
db.collection.find({ condition })
```

| Part | Meaning |
|---|---|
| `db` | the current database |
| `collection` | the collection that holds the documents (for example `students`) |
| `find()` | the method that reads documents |
| `{ condition }` | the **filter document**; only documents that match it come back. `{}` means "all documents" |

SQL ↔ MongoDB (my addition):

| SQL | MongoDB |
|---|---|
| `SELECT * FROM students;` | `db.students.find({})` |
| `SELECT * FROM students WHERE city = 'Pune';` | `db.students.find({ city: "Pune" })` |
| `SELECT name FROM students WHERE ...;` | `db.students.find({ ... }, { name: 1, _id: 0 })` (second argument = **projection**) |

## Sample data used in this topic
Every runnable block below creates its own copy of this `students` collection, so each block works alone.

| _id | name | age | city | address.city | skills | status | email | joined |
|---|---|---|---|---|---|---|---|---|
| 1 | Asha | 22 | Pune | Pune | Python, SQL | Active | yes | 2026-01-10 |
| 2 | Ravi | 25 | Delhi | Delhi | Java | Inactive | no | 2025-11-20 |
| 3 | Neha | 25 | Delhi | Noida | Python | Active | yes | 2026-03-15 |
| 4 | Karan | 28 | Mumbai | Mumbai | Go, SQL | Active | no | 2025-08-01 |

---
[Section overview](README.md) · [Quick view](notes.md) | [Filtering Operators](02-filtering-operators.md) →
