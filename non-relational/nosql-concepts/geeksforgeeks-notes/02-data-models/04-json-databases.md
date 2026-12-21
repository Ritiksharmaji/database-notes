# JSON Databases (Why NoSQL JSON Databases Are Useful)
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

A **JSON database** keeps data as **JSON documents**. This suits semi-structured and unstructured data with **no fixed schema**.
- **Dynamic structure**: documents in the same store can have **different fields and values**.
- Examples of JSON-based storage: **MongoDB**, **CouchDB**, **Azure Cosmos DB**.
- **Indexes** on document fields make queries fast.

(my addition) A JSON database is basically a **document database** whose document format is JSON (or a binary form of it, like MongoDB's **BSON**, which adds types such as dates, 64-bit integers and decimals that plain JSON lacks).

## Components of a JSON database
| Component | What it is | My example |
|---|---|---|
| **Document** | the full JSON object for one record | one employee |
| **Collection** | a group of related documents | `employees` |
| **Fields** (key-value pairs) | the attributes in a document | `emp_id`, `name`, `dept`, `email` |
| **Nested objects and arrays** | sub-objects and lists inside a document | `address { city, state }`, `skills [ ... ]` |
| **Indexes** | a lookup structure on a field, so the database finds a record **without scanning every document** | index on `email` |
| **Query engine** | finds documents that match conditions | "all employees in dept IT" |
| **Storage engine** | writes documents to disk, manages memory and indexes, reads data back efficiently | MongoDB's **WiredTiger** (my addition) |

## Ways to store JSON data
1. **As a single document**: one document has all the information about one entity.
   ```text
   { "emp_id": 201, "name": "Neha Rao", "dept": "HR" }
   ```
2. **As embedded documents**: related data goes **inside** the same document as nested objects or arrays. This keeps related data together and **reduces the number of queries**.
   ```text
   { "emp_id": 201, "name": "Neha Rao", "dept": "HR",
     "address": { "city": "Hyderabad", "state": "Telangana" },
     "skills": ["recruiting", "payroll"] }
   ```

## How a JSON database works: CRUD in 5 steps
1. **Create**: build a JSON document with key-value pairs, maybe with nested objects or arrays.
2. **Store**: insert it into a **collection** (the collection plays the role of a table).
3. **Retrieve**: query by one or more fields.
4. **Update**: change **only the fields you need**, without rewriting the whole document.
5. **Delete**: remove a document that is no longer needed.

```javascript
db.employees.drop()

// Steps 1 + 2: create and store
db.employees.insertMany([
  { _id: 201, name: "Neha Rao",  dept: "HR", email: "neha@example.com",
    address: { city: "Hyderabad", state: "Telangana" }, skills: ["recruiting", "payroll"] },
  { _id: 202, name: "Ravi Iyer", dept: "IT", email: "ravi@example.com",
    address: { city: "Chennai", state: "Tamil Nadu" }, skills: ["Java", "MongoDB"] },
  { _id: 203, name: "Asha Jain", dept: "IT", email: "asha@example.com" }
])

// an index on email: find by email without scanning every document
db.employees.createIndex({ email: 1 }, { unique: true })
printjson(db.employees.getIndexes().map(i => i.name))
// result: [ '_id_', 'email_1' ]

// the query engine uses that index (IXSCAN = index scan, COLLSCAN = full scan)
const plan = db.employees.find({ email: "ravi@example.com" }).explain().queryPlanner.winningPlan
print(JSON.stringify(plan).includes("IXSCAN"))
// result: true

// query engine: everyone in IT
printjson(db.employees.find({ dept: "IT" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Ravi Iyer' }, { name: 'Asha Jain' } ]

// Step 3: retrieve by id
printjson(db.employees.findOne({ _id: 201 }, { _id: 1, name: 1, dept: 1 }))
// result: { _id: 201, name: 'Neha Rao', dept: 'HR' }

// Step 4: update one field (adds salary; nothing else is rewritten)
db.employees.updateOne({ _id: 201 }, { $set: { salary: 58000 } })
printjson(db.employees.findOne({ _id: 201 }, { _id: 0, name: 1, salary: 1 }))
// result: { name: 'Neha Rao', salary: 58000 }

// Step 5: delete
printjson(db.employees.deleteOne({ _id: 201 }))
// result: { acknowledged: true, deletedCount: 1 }
print(db.employees.countDocuments())
// result: 2
```

## Popular JSON databases
| Database | Note |
|---|---|
| **MongoDB** | stores **BSON** (binary JSON) |
| **CouchDB** | JSON documents with built-in **replication** |
| **Couchbase** | distributed, high-performance JSON storage |
| **Amazon DocumentDB** | managed service, **MongoDB-compatible** |
| **Azure Cosmos DB** | **globally distributed** JSON documents |

## Example: an online bookstore
Each **book is one JSON document** with everything about it, so a product page needs **one read** (my data):

```javascript
db.books.drop()
db.books.insertMany([
  { _id: "ISBN-111", title: "Learning SQL", author: "R. Verma", price: 499,
    tags: ["database", "beginner"], stock: { pune: 4, delhi: 0 },
    reviews: [ { by: "Asha", stars: 5 }, { by: "Karan", stars: 4 } ] },
  { _id: "ISBN-222", title: "NoSQL in Practice", author: "S. Nair", price: 699,
    tags: ["database", "nosql"], stock: { pune: 2, delhi: 6 },
    reviews: [ { by: "Neha", stars: 4 } ] }
])

// books tagged nosql that are in stock in Delhi
printjson(db.books.find({ tags: "nosql", "stock.delhi": { $gt: 0 } }, { _id: 0, title: 1 }).toArray())
// result: [ { title: 'NoSQL in Practice' } ]

// average stars per book
printjson(db.books.aggregate([
  { $project: { _id: 0, title: 1, avgStars: { $avg: "$reviews.stars" } } }
]).toArray())
// result: [ { title: 'Learning SQL', avgStars: 4.5 }, { title: 'NoSQL in Practice', avgStars: 4 } ]
```

## Use cases of JSON databases
| Area | What is stored as JSON |
|---|---|
| **Artificial intelligence** | training data sets, model metadata, inference results |
| **Machine learning** | feature data, model parameters, prediction outputs |
| **Microservices** | documents passed and stored between independent services |
| **REST APIs** | request and response bodies, stored and processed as they are |
| **Internet of Things** | sensor data, device configuration, telemetry |

## Advantages
1. **Flexible schema**: documents can have different structures.
2. **Faster development**: **no schema migrations** for every new field.
3. **Performance**: related data is stored together, so fewer joins.
4. **Natural representation**: JSON maps directly to objects in JavaScript, Python, Java and so on.

## Limitations
1. **Data duplication**: the same data can sit in many documents.
2. **Large documents**: very big documents slow queries down. (my addition: MongoDB caps a document at **16 MB**.)
3. **Limited joins**: complex relationships are harder to handle.

**One line to remember:** a JSON database stores app objects as they are, indexes their fields, and supports full CRUD without schema migrations.

---
← [Document Data Model (Document Databases)](03-document-data-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Columnar (Column-Family) Data Model](05-columnar-data-model.md) →
