# Columnar (Column-Family) Data Model
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

The **columnar data model** stores data **by column** (or by groups of columns) instead of by row.
- Built for **large data volumes** and **high scalability**.
- Data can be stored over **many machines**, so it suits **big data**.
- **Apache Cassandra** and **Apache HBase** use this approach.
- It **scales horizontally** and aims for **high availability** in distributed systems.

## Components
| Component | Meaning | Example (my data) |
|---|---|---|
| **Row key** | unique id of a record; used to find and fetch it quickly | `S1` |
| **Column family** | a **group of related columns** stored together | `personal`, `academic` |
| **Column** | one attribute | `name`, `age`, `course` |
| **Cell** | the value of one column in one row | `personal:name` of `S1` = `Asha` |
| **Timestamp** | many column stores attach a time to each cell, so **several versions** can be kept | `Asha @ 2026-03-15` |

```text
                 column family "personal"     column family "academic"
row key  |  name   | age | city             | course              | grade
---------+---------+-----+------------------+---------------------+------
S1       |  Asha   | 21  | Pune             | DBMS                | A
S2       |  Ravi   | 22  | Delhi            | DBMS                | A
S3       |  Neha   | 20  | Pune             | Networks            | B

One cell with versions (timestamps):
  S1 / personal:city  ->  [ 2026-03-15: "Mumbai", 2025-07-01: "Pune" ]   newest first
```

What each part is:
- **Row keys**: `S1`, `S2`, `S3`.
- **Column families**: `personal` and `academic`.
- **Columns**: `name`, `age`, `city`, `course`, `grade`.
- **Values (cells)**: `Asha`, `21`, `DBMS` and so on.
This is the layout used by **Cassandra** and **HBase**.

(my addition) A row does **not** need every column. If `S2` has no `grade`, nothing is stored for it (no NULL cell wasting space). That is why these are also called **wide-column** or **sparse** stores.

## How the columnar model works (5 steps)
1. **Store data under row keys**: each record gets a unique row key so it can be found fast.
2. **Organise columns into families**: related columns are grouped (`personal`: name, age; `academic`: course, grade) instead of one flat table.
3. **Insert data**: a new record goes in under its row key, into the right families. For example row `S4` = Karan, course Statistics.
4. **Read only the columns you need**: ask for just `personal:name` of `S1`, and the database does not read the other columns. This saves work.
5. **Scale for large data**: rows are spread over many servers, for example a university with **millions** of student records across a cluster.

In Cassandra's language (**CQL**) the same steps look like SQL. Illustration only, Cassandra is not installed here:

```sql
-- no-run (Cassandra CQL)
CREATE TABLE students (
  student_id text PRIMARY KEY,
  name   text,
  age    int,
  course text
);
INSERT INTO students (student_id, name, age, course) VALUES ('S4', 'Karan', 23, 'Statistics');
SELECT name FROM students WHERE student_id = 'S1';   -- step 4: only the name column
```

(my addition) Modern Cassandra hides the "column family" word: a CQL **table** *is* a column family. HBase still makes you name families (`personal:name`).

```text
Step 5: rows spread by row key over a cluster  (my addition)
   hash(S1) -> node A      hash(S2) -> node C      hash(S3) -> node B
   +--------+              +--------+              +--------+
   | node A |  <-------->  | node B |  <-------->  | node C |
   +--------+              +--------+              +--------+
```

### Seeing "read only needed columns" in MongoDB (my addition)
MongoDB is row/document-oriented on disk, so it cannot skip unread columns the way a true column store does. A **projection** still sends only the fields you ask for over the network, and a **covered query** (all needed fields inside an index) never touches the documents at all:

```javascript
db.students.drop()
db.students.insertMany([
  { _id: "S1", name: "Asha", age: 21, city: "Pune",  course: "DBMS",     grade: "A" },
  { _id: "S2", name: "Ravi", age: 22, city: "Delhi", course: "DBMS",     grade: "A" },
  { _id: "S3", name: "Neha", age: 20, city: "Pune",  course: "Networks", grade: "B" }
])
db.students.createIndex({ course: 1, name: 1 })

// projection: only "name" comes back, like SELECT name
printjson(db.students.find({ course: "DBMS" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]

// covered query: answered from the index alone, 0 documents read
const stats = db.students.find({ course: "DBMS" }, { _id: 0, name: 1 }).explain("executionStats").executionStats
print("docs examined:", stats.totalDocsExamined)
// result: docs examined: 0
```

## Column-family databases
- **Apache Cassandra**
- **Apache HBase**
- **Google Bigtable**
- **ScyllaDB** (a faster, C++ rewrite that speaks Cassandra's protocol; my addition)

## Advantages
1. **Well-structured storage**: column-wise grouping stores data efficiently (and compresses well, my addition).
2. **High scalability**: data is distributed to handle big workloads.
3. **Fast data loading**: very large volumes can be written and processed quickly.

## Limitations
1. **Complex data modelling**: you must plan tables around the **queries** the app will run.
2. **Limited query support**: complex joins and aggregations are weaker than in an RDBMS.
3. **Data redundancy**: data is often **copied into several tables** (one per query) to make reads fast, which uses more storage.

**One line to remember:** column-family = row key → families of columns, sparse and spread over a cluster; design one table per query.

---
← [JSON Databases (Why NoSQL JSON Databases Are Useful)](04-json-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Graph Data Model (Graph Databases)](06-graph-data-model.md) →
