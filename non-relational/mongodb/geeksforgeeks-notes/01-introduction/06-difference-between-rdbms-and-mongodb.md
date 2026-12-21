# Difference between RDBMS and MongoDB
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

**RDBMS** (MySQL, PostgreSQL, Oracle) and **MongoDB** are both very popular, but they differ in their **data model** and in **how they scale**.
- RDBMS uses **tables** (relational model).
- MongoDB uses **documents** (NoSQL document model).
- RDBMS focuses on a **fixed schema** and **relationships** between tables.
- MongoDB focuses on a **flexible schema** and **horizontal scaling**.

## 1. MongoDB
MongoDB is a **document-oriented NoSQL database** (source-available, see the licence note above) built for **scalable, high-volume** storage in modern applications.
- Stores data in **BSON** (Binary JSON).
- Uses a **non-relational**, document-based model.
- Supports a **schema-less / flexible** structure.
- **Scales horizontally** to handle large data.
- Fits **distributed** and modern applications.

### 1.1 Features of MongoDB
1. **Multiple servers** — it can run on several servers (a replica set) for **high availability** and **fault tolerance**.
2. **Schema-flexible** — no schema needs to be defined first.
3. **Indexing** — **any field** in a document can be indexed to speed up queries.
4. **Rich object model** — handles complex data: nested objects, arrays, many data types.
5. **High scalability** — scales **horizontally** as data and traffic grow.
6. **Distributed database** — spreads data across machines for large data sets and redundancy.

## 2. RDBMS
An **RDBMS** (Relational Database Management System) stores data in **structured tables** with a **fixed schema**. It is known for **consistency**, **integrity** and **security**.
- Data is in **tables** of **rows** and **columns**.
- A **strict, predefined schema** is enforced.
- Supports **complex relationships** (foreign keys, joins).
- Gives **strong consistency** and **integrity**.
- Examples: **MySQL**, **PostgreSQL**, **Oracle**.
- Ideal for **structured data** with **transactions** (banking, billing).

### 2.1 Features of RDBMS
1. **Data security** — strong security and access control.
2. **Data integrity** — accuracy and consistency through **constraints** (PRIMARY KEY, FOREIGN KEY, CHECK) and **normalisation**.
3. **ACID compliance** — **A**tomicity, **C**onsistency, **I**solation, **D**urability for every transaction.
4. **Fixed schema** — the structure must be defined **before** inserting data.
5. **Scalability** — usually **vertical** (a bigger server). Horizontal scaling is harder.
6. **Query language** — **SQL**, a standard and very powerful language.

## 3. The trade-off
Each one is strong where the other is weaker:
- **RDBMS** — great for **structured data** with **complex relationships**. It protects **integrity** and offers powerful **SQL** queries.
- **MongoDB** — great **performance**, **scalability** and **flexibility** for modern, **data-heavy** applications.

## 3.1 Comparison picture
The source shows a performance graph. Here is the same idea as a plain-text chart (my own rough summary, not measured numbers):

```
                         RDBMS              MongoDB
 Fixed structure        [##########]       [#####     ]
 Complex joins          [##########]       [#####     ]   ($lookup)
 Schema flexibility     [###       ]       [##########]
 Horizontal scaling     [####      ]       [##########]   (sharding built in)
 Multi-row ACID         [##########]       [########  ]   (since 4.0, with cost)
```

## 4. RDBMS vs MongoDB (detailed table)
| # | Feature | RDBMS | MongoDB |
|---|---|---|---|
| 1 | Database type | relational | non-relational, document-oriented |
| 2 | Data format | tables of rows and columns | JSON-like documents (BSON) |
| 3 | Schema | fixed, defined first | flexible, dynamic |
| 4 | Scaling | **vertical** (more CPU/RAM) | **horizontal** (more servers) |
| 5 | ACID | strong, everywhere | single-document always; **multi-document transactions** since 4.0 |
| 6 | Joins | full, complex joins | `$lookup` (less powerful than SQL joins) |
| 7 | Storage model | row-based | document-based |
| 8 | Very large distributed data | usually slower to spread out | built to spread out, so usually faster at this |
| 9 | Security | strong | strong (auth, roles, TLS, encryption) |
| 10 | Query language | SQL | MongoDB Query Language (JSON-like) |
| 11 | Schema changes | harder (`ALTER TABLE`) | easy (just write the new field) |
| 12 | Indexing | B-tree and other types on columns | indexes on **any field**, including nested fields and arrays |
| 13 | Best for | structured data, clear relationships | semi-structured or unstructured data |
| 14 | Backup and recovery | often set up by hand | automated options (especially in Atlas) |
| 15 | Deployment | on-premises or cloud | cloud-native, multi-cloud (Atlas) |
| 16 | Ideal use case | transactional systems | high scale and big data |

A fair note (my addition): rows 12 and 14 in the source are too one-sided. Modern RDBMSs also have many index types (PostgreSQL has B-tree, hash, GIN, GiST, BRIN), and managed cloud RDBMSs (RDS, Cloud SQL) have automated backups too.

## SQL ↔ MongoDB words and queries (my addition)
| SQL / RDBMS | MongoDB |
|---|---|
| database | database |
| table | collection |
| row | document |
| column | field |
| primary key | `_id` |
| `SELECT * FROM students WHERE city = 'Pune'` | `db.students.find({ city: "Pune" })` |
| `SELECT name FROM students` | `db.students.find({}, { name: 1, _id: 0 })` |
| `GROUP BY` | `$group` |
| `JOIN` | `$lookup` (or embed the data) |
| `INSERT` / `UPDATE` / `DELETE` | `insertOne` / `updateOne` / `deleteOne` |

A `JOIN` in SQL and the same thing with `$lookup`:

```sql
-- no-run
SELECT s.name, c.title
FROM enrollments e
JOIN students s ON s.id = e.student_id
JOIN courses  c ON c.id = e.course_id
WHERE s.name = 'Asha';
```

```javascript
db.students.drop();
db.enrollments.drop();

db.students.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);
db.enrollments.insertMany([
  { _id: 10, student_id: 1, course: "Java" },
  { _id: 11, student_id: 1, course: "MongoDB" },
  { _id: 12, student_id: 2, course: "SQL" }
]);

printjson(db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "enrollments", localField: "_id", foreignField: "student_id", as: "enrolled" } },
  { $project: { _id: 0, name: 1, courses: "$enrolled.course" } }
]).toArray());
// result: [ { name: 'Asha', courses: [ 'Java', 'MongoDB' ] } ]
```

One line to remember: **RDBMS = fixed tables, joins, scale up; MongoDB = flexible documents, embedding, scale out.**

---
← [How MongoDB Works](05-how-mongodb-works.md) | [Section overview](README.md) · [Quick view](notes.md) | [MongoDB vs MySQL](07-mongodb-vs-mysql.md) →
