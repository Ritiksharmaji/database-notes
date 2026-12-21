# NoSQL Querying and Design — quick view
> Source topics: GeeksforGeeks NoSQL tutorial, section 4. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable MongoDB examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Querying in NoSQL](01-querying-in-nosql.md) | `db.collection.find(filter, projection)` — a filter document picks the matching documents. |
| 02 | [Filtering operators](02-filtering-operators.md) | Field match, several fields (implicit AND), dot notation for sub-fields, and `$regex`. |
| 03 | [Logical operators](03-logical-operators.md) | `$and`, `$or`, `$not` (inside a field), `$in`, `$nin`. |
| 04 | [Conditional operators](04-conditional-operators.md) | `$gt`, `$gte`, `$lt`, `$lte`, `$ne`, `$exists`, `$elemMatch` and date comparisons. |
| 05 | [NoSQL database design](05-nosql-database-design.md) | Design starts from the **queries**: principles, seven steps, modelling techniques and CAP. |
| 06 | [Schema design and relationships](06-schema-design-and-relationships-in-document.md) | 1:1, 1:N and N:M with **embedding** or **referencing**. |
| 07 | [Denormalization in MongoDB](07-denormalization-of-data-in-mongodb.md) | Copy data together for faster reads, at the cost of harder updates. |
| 08 | [Migrating from SQL to NoSQL](08-related-topic-strategies-for-migrating-from-sql.md) | Six strategies, from studying the SQL schema to testing the new system, plus term mappings. |

## Query cheat sheet (MongoDB)

```javascript
// no-run  (templates)
db.students.find({})                                         // all documents
db.students.find({ city: "Pune" }, { name: 1, _id: 0 })      // filter + projection
db.students.find({ city: "Delhi", age: 25 })                 // implicit AND
db.students.find({ "address.city": "Noida" })                // dot notation
db.students.find({ name: { $regex: "^As" } })                // starts with ( "vi$" = ends with)
db.students.find({ $or: [ { city: "Pune" }, { age: { $gt: 26 } } ] })
db.students.find({ city: { $in: ["Pune", "Delhi"] } })       // $nin = none of them
db.students.find({ status: { $not: { $eq: "Inactive" } } })  // or { $ne: "Inactive" }
db.students.find({ age: { $gte: 22, $lte: 25 } })            // range
db.students.find({ email: { $exists: true } })               // field present
db.employees.find({ skills: { $elemMatch: { name: "Python", level: { $gte: 3 } } } })
db.students.find({ joined: { $gt: ISODate("2026-01-01") } }) // dates in mongosh
```

| SQL | MongoDB |
|---|---|
| `WHERE a AND b` / `a OR b` | implicit AND or `$and` / `$or` |
| `IN (...)` / `NOT IN (...)` | `$in` / `$nin` |
| `>`, `>=`, `<`, `<=`, `<>` | `$gt`, `$gte`, `$lt`, `$lte`, `$ne` |
| `IS NOT NULL` (close, not the same) | `$exists: true` |
| `EXISTS (subquery)` on a child table | `$elemMatch` on an array |
| `JOIN` | `$lookup`, or embed the data |

## Design: relational vs NoSQL

| Relational design | NoSQL design |
|---|---|
| start from the **data** (entities, normal forms) | start from the **queries** (access patterns) |
| normalize, avoid duplication | denormalize when it makes reads faster |
| joins at read time | data already together |
| one schema for many queries | schema shaped for the main queries |

```text
Design steps:
requirements -> access patterns -> choose model -> design schema
             -> embed or reference -> shard/partition key -> test and optimize
```

## Embed or reference

| Relationship | Usual choice | Example |
|---|---|---|
| **One-to-one** | embed | student ↔ ID card |
| **One-to-few** | embed | student → addresses |
| **One-to-many (lots)** | reference: child stores the parent ID | course → thousands of enrolments |
| **Many-to-many** | reference: arrays of IDs or a link collection | students ↔ courses |

| Point | Embedding | Referencing |
|---|---|---|
| Queries | **one** read gets everything | several reads or `$lookup` |
| Duplication | can duplicate | less |
| Best for | data read together, small | large, shared or often-changing data |
| Strength | **faster reads** | **easier updates** |
| Limit | 16 MB per MongoDB document | an extra hop per relationship |

**Middle way (extended reference):** keep the reference, but copy the few fields you read most.

## Common confusions

- **`$startsWith` / `$endsWith` don't exist** in MongoDB — use `$regex` with `^` or `$`.
- **`$not` needs an operator or a regex**, not a plain value; `$not` and `$ne` also return documents that **lack** the field.
- **Without `$elemMatch`**, two conditions on an array can be met by **different** elements.
- **Dates:** `ISODate(...)` in mongosh; `{ "$date": "..." }` only in plain JSON (Compass, `mongoexport`, REST).
- **Shard key:** must spread data evenly and avoid **hotspots**, and should match the main queries.
- **Denormalize only for a clear speed benefit** — every copy is another place to update.
- **Migration changes the data layer**, not the business logic.

## Section summary
| Topic | Key idea |
|---|---|
| Querying | `find(filter)`: field match, dot notation, `$regex`; `$and/$or/$not/$in/$nin`; `$gt...$lte`, `$ne`, `$exists`, `$elemMatch`, dates with `ISODate` |
| Design principles | query-first, denormalize, embed, reference big/shared data, right model |
| Design steps | requirements → access patterns → model → schema → embed/reference → shard key → test |
| Schema & relationships | flexible schema; 1:1, 1:N, N:M via embedding or referencing |
| Denormalization | faster reads, but duplicates and harder updates |
| SQL → NoSQL | six strategies, term and type mappings, JSON as the bridge |

### One line to remember
In NoSQL you **design for the questions you ask**: queries decide the shape of the documents, and embedding vs referencing is the central trade-off between fast reads and easy updates.

**Practice question 1:** A `students` collection has documents like `{ name: "Asha", marks: [ { subject: "DBMS", score: 91 }, { subject: "Java", score: 55 } ] }`. Write a query for students who scored **at least 90 in DBMS** (in the same array element).
<details><summary>Answer</summary>

Use `$elemMatch` so both conditions apply to **one** element:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", marks: [ { subject: "DBMS", score: 91 }, { subject: "Java", score: 55 } ] },
  { _id: 2, name: "Ravi", marks: [ { subject: "DBMS", score: 60 }, { subject: "Java", score: 95 } ] }
]);
printjson(db.students.find({ marks: { $elemMatch: { subject: "DBMS", score: { $gte: 90 } } } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' } ]
```

Without `$elemMatch`, `{ "marks.subject": "DBMS", "marks.score": { $gte: 90 } }` would also return Ravi (DBMS from one element, 95 from another).
</details>

**Practice question 2:** A blog shows each post with its **last 5 comments**, but popular posts get **50,000 comments**. Embed or reference the comments?
<details><summary>Answer</summary>

**Reference** the full comment list (a `comments` collection with `post_id`), because embedding 50,000 comments makes the document huge and could pass the 16 MB limit. For speed you can **also embed a copy of the latest 5 comments** in the post (a denormalized "subset"), so the main page still loads in one read.
</details>

**Practice question 3:** Why does `db.c.find({ status: { $not: "Inactive" } })` fail, and what are two correct versions?
<details><summary>Answer</summary>

`$not` must wrap an **operator expression** or a **regex**, not a plain value. Correct: `{ status: { $not: { $eq: "Inactive" } } }` or `{ status: { $ne: "Inactive" } }`. (Both also return documents with no `status` field.)
</details>

**Practice question 4:** Name two disadvantages of denormalization and one best practice that limits them.
<details><summary>Answer</summary>

Disadvantages: more storage (duplicated data), and harder updates with a risk of inconsistent copies (also bigger, slower-to-write documents). Best practice: copy only **small** fields that are **read often and change rarely**, and keep a reference (ID) to the master document.
</details>
