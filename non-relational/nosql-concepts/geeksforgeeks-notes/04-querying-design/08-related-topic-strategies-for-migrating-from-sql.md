# Related topic: Strategies for Migrating from SQL to NoSQL
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

Many older systems run on an RDBMS (Oracle, SQL Server, MySQL) with SQL for transactions. Today NoSQL is common too, either **instead of** or **alongside** the RDBMS. Moving data and code from SQL to NoSQL needs a plan.

## Six migration strategies
1. **Study the current SQL schema and data model.** Find problems before moving: which relationships must change, which tables should be **merged (denormalized)**, which should be **split**.
2. **Choose the right NoSQL database.** Each type (document, key-value, column, graph) is strong at different things; match it to how the app stores and reads data.
3. **Find the data access patterns.** NoSQL is tuned for access patterns, not for "any query". The patterns decide the data model.
4. **Plan the data move.** **Export** from SQL into a format the NoSQL database can **import** (often JSON or CSV), then import it.
5. **Change the application code.** Data access code, the query language and in-memory data structures may all need to change.
6. **Test the new system.** Check read/write times, query performance and reliability, to confirm the expected gains.

With careful planning, a team gets NoSQL's **scalability**, **performance** and **flexibility**.

A tiny end-to-end version of steps 1, 4 and 6 (my addition): two SQL tables (`students`, `enrolments`) become one collection with embedded enrolments.

```bash
# Step 4 (export side), PostgreSQL: one JSON document per student, enrolments nested
psql -At -d school -c "
  SELECT json_build_object(
           '_id', s.id, 'name', s.name,
           'enrolments', COALESCE(json_agg(json_build_object('course', e.course, 'grade', e.grade))
                                  FILTER (WHERE e.course IS NOT NULL), '[]'))
  FROM students s LEFT JOIN enrolments e ON e.student_id = s.id
  GROUP BY s.id, s.name;" > students.jsonl

# Step 4 (import side): load the JSON lines into MongoDB
mongoimport --db school --collection students --file students.jsonl
```

```javascript
// What the imported data looks like, and a test query (step 6)
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", enrolments: [ { course: "DBMS", grade: "A" }, { course: "Java", grade: "B" } ] },
  { _id: 2, name: "Ravi", enrolments: [ { course: "DBMS", grade: "B" } ] },
  { _id: 3, name: "Neha", enrolments: [] }
]);

// Old SQL: SELECT s.name FROM students s JOIN enrolments e ON ... WHERE e.course = 'DBMS';
printjson(db.students.find({ "enrolments.course": "DBMS" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]

// Check row counts match the source (step 6): 3 students, 3 enrolments
printjson(db.students.aggregate([
  { $group: { _id: null, students: { $sum: 1 }, enrolments: { $sum: { $size: "$enrolments" } } } },
  { $project: { _id: 0 } }
]).toArray());
// result: [ { students: 3, enrolments: 3 } ]
```

## Advantages of NoSQL (when moving from SQL)
1. **Freedom from the strict relational model.** No forced foreign keys, joins or object-relational mapping (ORM). Document databases (MongoDB, CouchDB) keep an object's data **encapsulated** in one document and still give many RDBMS-like features.
2. **Simpler data shapes.** A list (for example an array of numbers or tags) can be stored **as part of one entity**, instead of a child table and a join.
3. **Indexes for fast reads.** NoSQL databases index fields for quick lookups (the page names **RavenDB**'s indexing as an example).
4. **String keys instead of number IDs.** A natural, unique string can be the key. Example: no two users share an email, so the email can be the key; login becomes a direct key lookup.
5. **Relationships are still possible.** Some NoSQL databases (RavenDB, for example) support relationships, so you do not have to drop them all at once.

## NoSQL alternatives to RDBMS features
1. **ACID transactions.** Some NoSQL databases support transactions and atomic writes (the page names RavenDB; MongoDB has multi-document ACID transactions since 4.0, covered in section 5 (my addition)).
2. **Denormalization instead of keys and joins.** Store related data together. Example: a blog post document that holds the article, its comments, likes and shares, so the whole page loads in one read.
3. **Consistency through BASE.** **BASE** = **B**asically **A**vailable, **S**oft state, **E**ventually consistent. The page says RavenDB gives ACID for writes and reads by ID, but BASE-style (eventually consistent) **queries**, and offers "wait" options (`WaitForIndexesAfterSaveChanges()`, `WaitForNonStaleResults`) when you need fresh results. It says MongoDB can reach a similar effect by **blocking writes**. In modern MongoDB the usual tools are **write concern `majority`** plus **read concern `majority`/`linearizable`** or **causally consistent sessions** (my addition; see section 5).

## Important factors when migrating
1. **Redesign the schema.** Change only the **data layer and schema** to fit NoSQL; the **business logic** should not need to change.
2. **Refactor.** Move data logic and the RDBMS schema into a model tuned for NoSQL.
3. **Host first, then tune.** Deploy on the chosen technology, then optimize performance where needed.

## Terminology mapping: Couchbase vs SQL Server
(The page writes "Couchdatabase"; the product is **Couchbase**.)

| Couchbase | SQL Server | Note |
|---|---|---|
| **Cluster** | Server | gives scalability and high availability |
| **Bucket** | Database | has a **built-in cache** for speed |
| **Scope** | Schema | `dbo` is SQL Server's default schema |
| **Collection** | Table | flexible; no fixed columns or constraints |
| **Document** | Row | stored as **JSON** |
| **N1QL** (now **SQL++**) | T-SQL | SQL-like queries over JSON, without strict table mapping |
| **Document key** | Primary key | unique inside a collection |
| **Index** | Index | built on JSON fields |

The same mapping for MongoDB (my addition):

| MongoDB | SQL |
|---|---|
| deployment / replica set / sharded cluster | server |
| database | database |
| collection | table |
| document | row |
| field | column |
| `_id` | primary key |
| embedded document / `$lookup` | join |
| MQL / aggregation pipeline | SQL |

## Data type mapping: SQL Server → JSON

| SQL Server types | JSON type | Note |
|---|---|---|
| `char`, `varchar`, `nvarchar`, ... | **string** | text, including special characters |
| `int`, `decimal`, `float`, `real`, ... | **number** | |
| `bit` | **boolean** | true / false |
| `date`, `datetime`, `time`, ... | **string** | dates become text in plain JSON |

Keep this mapping in mind, refactor, and redesign the schema where needed. In MongoDB, prefer real BSON types over plain JSON ones: `Date` for dates (so range queries and sorting work) and `Decimal128` for money (no rounding errors). (my addition)

## JSON as the bridge
- **JSON** is the main strength of document stores: it is **portable** across clouds and fits **web and mobile** apps.
- **REST services** usually answer in JSON, so their data can go **straight** into collections.
- Data already in an RDBMS can be moved using the mapping above, at low cost, for faster reads later.
- NoSQL databases ship **import tools that accept JSON** (for example `mongoimport`), so JSON is the main path between RDBMS and NoSQL. **XML** is partly supported too.

## Conclusion
NoSQL is a strong choice, especially on cloud platforms like **AWS** and **Azure** where it is widely used, so a **planned, step-by-step** migration is recommended. Not every system should move: strongly relational, heavily transactional data (accounting, banking ledgers) is often best left in SQL. (my addition)

## One line to remember
Migrate by **access patterns**, not table by table: study the schema, pick the right NoSQL type, reshape (denormalize) the data, move it via JSON, change the code, then test.

---
← [Denormalization of Data in MongoDB](07-denormalization-of-data-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md)
