# Document Data Model (Document Databases)
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

A **document database** stores data as **documents**, not rows and tables. Documents are usually **JSON**, **BSON** or **XML**.

Main traits:
- **Flexible and dynamic schema**.
- Handles **nested** and **complex** structures.
- Built for **scaling** and **fast retrieval**.

## Components of the document model
### 1. Document
The **basic unit** of storage, made of key-value pairs. One document holds all details of one thing.
```text
{ "_id": "S1", "name": "Asha", "age": 21, "city": "Pune" }
```

### 2. Fields
The single attributes of a document. Each has a **name** and a **value**.

| Field | Value |
|---|---|
| name | Asha |
| age | 21 |
| city | Pune |

### 3. Collection
A **group of related documents**. It is like a table, but **no fixed schema** is required.
```text
collection "students"
  { "_id": "S1", "name": "Asha", "age": 21 }
  { "_id": "S2", "name": "Ravi", "age": 22 }
```

### 4. Embedded documents
A document **inside** another document, so related data stays together.
```text
{ "_id": "S1", "name": "Asha",
  "address": { "city": "Pune", "pin": "411001" } }     <- embedded document
```

```text
Relational world             Document world
database   ----------------> database
table      ----------------> collection
row        ----------------> document
column     ----------------> field
foreign key / join --------> embedded document or reference ($lookup)
```

## How the document model works (5 steps)
1. **Store data as documents**: each student is one document, instead of one row.
2. **Group documents into collections**: all students go into `students`. The documents **do not need the same fields** (below, Ravi has no `age`).
3. **Insert data**: add new documents without changing the collection's structure.
4. **Retrieve data**: query directly by any field: id, name, branch.
5. **Scale across servers**: a collection can be spread (sharded) across many servers for big data.

```javascript
db.students.drop()

// Steps 1-3: documents with different shapes in one collection
db.students.insertMany([
  { _id: "S1", name: "Asha", branch: "Computer",    age: 21, address: { city: "Pune", pin: "411001" } },
  { _id: "S2", name: "Ravi", branch: "Electronics" },
  { _id: "S3", name: "Neha", branch: "Computer",    age: 20, skills: ["SQL", "Python"] }
])

// Step 4: query by any field, even nested ones
printjson(db.students.find({ branch: "Computer" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

printjson(db.students.find({ "address.city": "Pune" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' } ]

// query on an array: who knows SQL?
printjson(db.students.find({ skills: "SQL" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Neha' } ]

// which documents have no age field at all?
printjson(db.students.find({ age: { $exists: false } }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Ravi' } ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `SELECT name FROM students WHERE branch = 'Computer'` | `db.students.find({ branch: "Computer" }, { name: 1 })` |
| `WHERE city = 'Pune'` (needs a join to an address table) | `find({ "address.city": "Pune" })` (dot notation into the embedded doc) |
| `WHERE age IS NULL` | `find({ age: { $exists: false } })` (field missing) or `find({ age: null })` (missing or null) |

## Example: an employee as one document
The whole employee record, with address and projects, is **one document** (my data):

```javascript
db.employees.drop()
db.employees.insertOne({
  _id: "E10",
  name: "Karan Mehta",
  dept: "IT",
  address: { street: "12 MG Road", city: "Bengaluru" },
  projects: [
    { code: "PRJ-A", role: "Developer", months: 6 },
    { code: "PRJ-B", role: "Lead",      months: 3 }
  ]
})

// flexible schema: add a new field to just this document
db.employees.updateOne({ _id: "E10" }, { $set: { certifications: ["MongoDB Associate"] } })

// one query returns details, address, projects and the new field
printjson(db.employees.findOne({ _id: "E10" }, { _id: 0, name: 1, "address.city": 1, "projects.code": 1, certifications: 1 }))
// result:
// {
//   name: 'Karan Mehta',
//   address: { city: 'Bengaluru' },
//   projects: [ { code: 'PRJ-A' }, { code: 'PRJ-B' } ],
//   certifications: [ 'MongoDB Associate' ]
// }
```
What it shows:
- The **whole employee record** is one document.
- Details, address and projects are **stored together**.
- The flexible schema lets you **add fields easily**.
- **One query** fetches all related data.

## Popular document databases
- **MongoDB**
- **CouchDB**
- **Amazon DocumentDB** (MongoDB-compatible, on AWS)
- **Azure Cosmos DB** (has a MongoDB-compatible API)

## Advantages
1. **Flexible schema**: documents can have different fields without affecting each other.
2. **Easy to represent data**: nested, complex data fits naturally in one document.
3. **High scalability**: data can be distributed over servers.
4. **Fast access**: no complex joins needed for the common read.
5. **Developer friendly**: JSON-like format is easy to read and maps to objects in code.

## Limitations
1. **Data redundancy**: similar data may repeat across documents and use more storage.
2. **Complex relationships**: links between documents are harder to manage than foreign keys.
3. **Limited joins**: joins (like `$lookup`) exist but are limited or slower than in an RDBMS.

**One line to remember:** a document database stores each thing as a self-contained JSON-like document, queryable by any field, inside a schema-free collection.

---
← [Key-Value Data Model](02-key-value-data-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [JSON Databases (Why NoSQL JSON Databases Are Useful)](04-json-databases.md) →
