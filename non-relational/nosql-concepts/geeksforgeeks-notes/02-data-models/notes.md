# NoSQL Data Models
> Source topics: GeeksforGeeks NoSQL tutorial, section 2. Notes are in my own words.

A **data model** is the **shape** in which a database keeps data. Relational databases have one shape (tables). NoSQL has several. This section covers:

| Topic | Shape of the data |
|---|---|
| Aggregate data model | a **unit of related data** kept together (the idea behind most NoSQL models) |
| Key-value data model | **key → value** pairs |
| Document data model | **JSON/BSON documents** in collections |
| JSON databases | document databases that speak JSON, with CRUD steps |
| Columnar (column-family) data model | **row key → column families → columns** |
| Graph data model | **nodes**, **relationships** and **properties** |
| One data set, four models (my addition) | the same students and courses drawn in each model |

### The sample data used in this file (my addition)
To compare the models fairly, most examples use the **same small data set**:

```text
Students                     Courses                       Enrolments (who takes what)
S1  Asha   Pune   21         C1  DBMS               4 cr   Asha -> DBMS     (grade A)
S2  Ravi   Delhi  22         C2  Operating Systems  3 cr   Asha -> OS       (grade B)
S3  Neha   Pune   20         C3  Networks           3 cr   Ravi -> DBMS     (grade A)
                                                           Neha -> OS       (grade A)
                                                           Neha -> Networks (grade B)
Friendships: Asha - Ravi, Ravi - Neha
```

In a relational database this is three tables (`students`, `courses`, `enrolments`) joined by keys. The rest of the file shows how each NoSQL model stores it instead.

## ===== Aggregate Data Model =====
The **aggregate data model** groups **related data into one unit**, called an **aggregate**. You read and write the aggregate **as a whole**.

Why it helps:
- Keeping related data together means **fewer joins** and **faster access**.
- Aggregates are usually stored as **JSON** or **BSON** documents.
- **MongoDB**, **CouchDB** and **Redis** are examples of systems that store data aggregate-style.
- One aggregate depends very little on other aggregates during a read or write, so aggregates can live on **different servers** easily.

(my addition) The term comes from **Domain-Driven Design**: an aggregate is a cluster of objects that is treated as **one unit for changes**. In NoSQL it simply means "the chunk you always load and save together".

### Components of an aggregate
| Component | Meaning | In a student aggregate (my example) |
|---|---|---|
| **Aggregate root** | the main entity that **owns and controls** the aggregate; outside code talks to the root | the student `S1` (Asha) |
| **Entities** | objects inside the aggregate that have **their own identity** | each enrolment, identified by its course id |
| **Value objects** | objects that only **describe** something and have **no identity** | the address `{ city: "Pune", pin: "411001" }` |
| **Embedded data** | related data stored **directly inside** the aggregate | the `enrolments` array |
| **References** | **links** to other aggregates or outside data, used only when needed | `course_id: "C1"` pointing to the course aggregate, `mentor_id` pointing to a teacher |

```text
Student aggregate (root = student)
+--------------------------------------------------+
| _id: "S1"  name: "Asha"            <- root        |
| address: { city, pin }             <- value object|
| enrolments: [                      <- embedded    |
|   { course_id: "C1", grade: "A" }  <- entity +    |
|   { course_id: "C2", grade: "B" }     reference   |
| ]                                     to course   |
| mentor_id: "T7"                    <- reference   |
+--------------------------------------------------+
           |  course_id "C1" (reference, not embedded)
           v
+---------------------------+
| Course aggregate  _id "C1" |
| title "DBMS", credits 4    |
+---------------------------+
```

The page's example shows a customer document with its **orders embedded as an array** (each order has a product and a quantity), and mentions that a customer could also hold a **membership id** that points to a separate membership aggregate (a reference).

### How the aggregate model works (5 steps)
1. **Group related data together**: put the student and their enrolments into one aggregate, instead of spreading them over three tables.
2. **Store the aggregate as one document**: insert the whole thing into a collection in one go.
3. **Retrieve the aggregate**: one query by the root's key returns everything.
4. **Update the aggregate**: change data inside it directly (here, Asha moves city).
5. **Get the updated data back**: the city is new, and the embedded enrolments are still in the same document.

```javascript
db.students.drop()

// Steps 1 + 2: group related data and store it as ONE document
db.students.insertOne({
  _id: "S1",
  name: "Asha",
  address: { city: "Pune", pin: "411001" },
  enrolments: [
    { course_id: "C1", title: "DBMS", grade: "A" },
    { course_id: "C2", title: "Operating Systems", grade: "B" }
  ]
})

// Step 3: one query brings back the whole aggregate
printjson(db.students.findOne({ name: "Asha" }))
// result:
// {
//   _id: 'S1', name: 'Asha',
//   address: { city: 'Pune', pin: '411001' },
//   enrolments: [
//     { course_id: 'C1', title: 'DBMS', grade: 'A' },
//     { course_id: 'C2', title: 'Operating Systems', grade: 'B' }
//   ]
// }

// Step 4: update inside the aggregate (one atomic write)
printjson(db.students.updateOne(
  { _id: "S1" },
  { $set: { "address.city": "Mumbai", "address.pin": "400001" } }
))
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Step 5: the change is there, the enrolments are untouched
printjson(db.students.findOne({ _id: "S1" }, { _id: 0, address: 1, "enrolments.title": 1 }))
// result:
// {
//   address: { city: 'Mumbai', pin: '400001' },
//   enrolments: [ { title: 'DBMS' }, { title: 'Operating Systems' } ]
// }
```

| SQL | MongoDB aggregate (my addition) |
|---|---|
| `INSERT` into 3 tables inside a transaction | one `insertOne` of the whole aggregate |
| `SELECT ... FROM students JOIN enrolments JOIN courses` | `findOne({ _id: "S1" })` |
| `UPDATE students SET city = 'Mumbai' WHERE id = 'S1'` | `updateOne({ _id: "S1" }, { $set: { "address.city": "Mumbai" } })` |

### Aggregate-oriented NoSQL models
Three NoSQL models are **aggregate-oriented** (they store aggregates):
1. **Key-value model**: the aggregate is the **value**, hidden behind a key.
2. **Document model**: the aggregate is a **document** whose inside the database can see and query.
3. **Column-family model**: the aggregate is a **row** whose columns are grouped into families.

(my addition) The **graph** model is **not** aggregate-oriented. It breaks data into small nodes and edges, because it cares about the links between them.

```text
How much of the aggregate can the database "see"?  (my addition)
  key-value      [ key ] -> [ ######## opaque blob ######## ]   only by key
  document       [ _id ] -> { name, address{...}, enrolments[...] }  any field
  column-family  [ row ] -> family A {cols...} | family B {cols...}  by row + family
```

### Example in MongoDB: an order as an aggregate
In MongoDB **every document is an aggregate**: it holds everything about one business thing. Here is an order (my own data). It has:
- `_id`: the unique order id.
- `customer`: an **embedded object** with the customer's id, name and email.
- `items`: an **array** of products, each with id, name, quantity and price.
- `total`: the order total, **stored**, not computed at query time.

```javascript
db.orders.drop()
db.orders.insertOne({
  _id: "ORD-501",
  customer: { cust_id: "K9", name: "Karan", email: "karan@example.com" },
  items: [
    { sku: "BK-11", name: "DBMS textbook", qty: 1, price: 650 },
    { sku: "PN-02", name: "Gel pen",       qty: 3, price: 20 }
  ],
  total: 710
})

// the whole order, customer and items included, in one read
printjson(db.orders.findOne({ _id: "ORD-501" }, { _id: 1, "customer.name": 1, "items.name": 1, total: 1 }))
// result:
// {
//   _id: 'ORD-501',
//   customer: { name: 'Karan' },
//   items: [ { name: 'DBMS textbook' }, { name: 'Gel pen' } ],
//   total: 710
// }

// atomic update inside one aggregate: add a pen AND fix the total in a single write
db.orders.updateOne(
  { _id: "ORD-501", "items.sku": "PN-02" },
  { $inc: { "items.$.qty": 1, total: 20 } }
)
printjson(db.orders.findOne({ _id: "ORD-501" }, { _id: 0, items: { $elemMatch: { sku: "PN-02" } }, total: 1 }))
// result: { total: 730, items: [ { sku: 'PN-02', name: 'Gel pen', qty: 4, price: 20 } ] }

// (my addition) check: the stored total matches the items
printjson(db.orders.aggregate([
  { $project: { _id: 0, stored: "$total",
      computed: { $sum: { $map: { input: "$items", as: "i", in: { $multiply: ["$$i.qty", "$$i.price"] } } } } } }
]).toArray())
// result: [ { stored: 730, computed: 730 } ]
```

What this shows:
- `_id` **uniquely** identifies the order.
- Customer details are **inside** the order (no separate join).
- The `items` array holds **every** product of the order.
- The total is **stored directly**. A single-document update is **atomic**, so the quantity and the total change together.

### Advantages of the aggregate model
1. **Faster data access**: related data sits in one aggregate.
2. **Efficient queries**: fewer database operations per request.
3. **Easy horizontal scaling**: each aggregate can live on any server, which fits distributed NoSQL systems.
4. **Atomic updates**: changes inside **one** aggregate happen as one unit.

### Limitations of the aggregate model
1. **Data redundancy**: the same data (like a customer's email) may be **copied** into many aggregates.
2. **Update complexity**: keeping those copies in sync is harder.
3. **Weak at relationships**: complex **many-to-many** links (students ↔ courses) fit badly in one aggregate.

#### Seeing the many-to-many problem (my addition)
If every student embeds the course title, renaming a course means touching **every** student that took it:

```javascript
db.students.drop()
db.students.insertMany([
  { _id: "S1", name: "Asha", enrolments: [ { course_id: "C1", title: "DBMS" }, { course_id: "C2", title: "Operating Systems" } ] },
  { _id: "S2", name: "Ravi", enrolments: [ { course_id: "C1", title: "DBMS" } ] },
  { _id: "S3", name: "Neha", enrolments: [ { course_id: "C2", title: "Operating Systems" }, { course_id: "C3", title: "Networks" } ] }
])

// rename course C1 in every copy
printjson(db.students.updateMany(
  { "enrolments.course_id": "C1" },
  { $set: { "enrolments.$[e].title": "Database Systems" } },
  { arrayFilters: [ { "e.course_id": "C1" } ] }
))
// result: { acknowledged: true, insertedId: null, matchedCount: 2, modifiedCount: 2, upsertedCount: 0 }
```
Two documents had to change for one fact. With a reference (`course_id` only) you change **one** course document, but then you need `$lookup` to read titles.

**One line to remember:** an aggregate is the chunk you always read and write together; design it around your queries, and accept some duplication.

## ===== Key-Value Data Model =====
A **key-value database** stores every piece of data as a **pair**: a **unique key** and **one value**. The design is very simple, handles large distributed data well, and suits **high-performance** apps.

### Components
| Component | Meaning | Example (my data) |
|---|---|---|
| **Key** | a **unique id**; the database jumps straight to the value, no scanning | `student:S1` |
| **Value** | the data for that key: text, number, JSON, image bytes, anything; no fixed structure | `{"name":"Asha","city":"Pune","age":21}` |
| **Key-value pair** | key + value together; you add, change and read data through pairs | `student:S1 -> {...}` |

```text
key            value
student:S1  -> {"name":"Asha","city":"Pune","age":21}
student:S2  -> {"name":"Ravi","city":"Delhi","age":22}
student:S3  -> {"name":"Neha","city":"Pune","age":20}
```

### How a key-value database works (5 steps)
1. **Store data** as pairs: `101 → Asha`, `102 → Ravi`, `103 → Neha`.
2. **Request data** by giving a key, for example `102`.
3. **Locate the key**: an internal **index (usually a hash table)** finds the pair directly, without scanning everything.
4. **Return the value**: `Ravi`.
5. **Update or delete**: the key stays, the value changes (`102 → Karan`). Or the pair is removed (`103` deleted, so it no longer exists).

```text
          hash("102")
GET 102 ------------> bucket 7 ---> [102 | Ravi]  ---> "Ravi"
                     (no scan of other keys)
```

#### Demo: a key-value store inside MongoDB (my addition)
MongoDB is a document database, but a collection with only `_id` (the key) and `v` (the value) behaves like a key-value store, because `_id` always has a unique index.

```javascript
db.kv.drop()

// Step 1: store pairs
db.kv.insertMany([
  { _id: 101, v: "Asha" },
  { _id: 102, v: "Ravi" },
  { _id: 103, v: "Neha" }
])

// Steps 2-4: GET by key (uses the _id index, no scan)
print(db.kv.findOne({ _id: 102 }).v)
// result: Ravi

// Step 5a: update the value, key stays the same
db.kv.updateOne({ _id: 102 }, { $set: { v: "Karan" } })
print(db.kv.findOne({ _id: 102 }).v)
// result: Karan

// Step 5b: delete a pair
db.kv.deleteOne({ _id: 103 })
printjson(db.kv.findOne({ _id: 103 }))
// result: null

// "PUT" that inserts or overwrites (upsert), like SET in Redis
db.kv.replaceOne({ _id: 104 }, { v: "Meera" }, { upsert: true })
printjson(db.kv.find().sort({ _id: 1 }).toArray())
// result: [ { _id: 101, v: 'Asha' }, { _id: 102, v: 'Karan' }, { _id: 104, v: 'Meera' } ]
```

The same steps as real key-value commands (Redis syntax, illustration only):
```bash
# no-run (Redis CLI, not installed here)
SET 101 "Asha"
GET 102        # "Ravi"
SET 102 "Karan"
DEL 103
```

### Uses of the key-value model
| Use | Key → value (my examples) | Why key-value fits |
|---|---|---|
| **Caching** | `course:C1 → {"title":"DBMS","credits":4}` | keeps hot data in memory, fewer trips to the main database |
| **Session management** | `sess:7f3a → "S1 logged in, theme=dark"` | each request reads its session by id, keeps users logged in |
| **User profiles** | `user:S2 → {"name":"Ravi","email":"ravi@example.com"}` | the user id is the natural key |
| **Shopping carts** | `cart:S3 → ["notebook","pen","calculator"]` | quick read at checkout |
| **Configuration** | `theme → dark`, `language → Hindi`, `timezone → UTC+5:30` | settings loaded at app start |
| **IoT** | `sensor:LAB-2 → 27.5 °C` | latest reading per device id |

### Example: three students as key-value pairs
```text
{
  "S1": { "name": "Asha", "age": 21, "city": "Pune"  },
  "S2": { "name": "Ravi", "age": 22, "city": "Delhi" },
  "S3": { "name": "Neha", "age": 20, "city": "Pune"  }
}
lookup "S2"  ->  { "name": "Ravi", "age": 22, "city": "Delhi" }
```
The **keys** identify each record; the **values** hold the details.

### Key-value databases
| Database | Note |
|---|---|
| **Couchbase** | key-value core plus **SQL-like queries** (SQL++) and text search |
| **Amazon DynamoDB** | very scalable, fully managed cloud key-value store |
| **Riak** | built for distributed, fault-tolerant apps |
| **Aerospike** | open-source, tuned for real-time workloads |
| **Berkeley DB** | fast embedded key-value library that scales |
| **Redis** (my addition) | in-memory key-value store with rich data types |

### Advantages
1. **Efficient key access**: unique keys give very fast retrieval.
2. **Low latency**: reads and writes are quick.
3. **Horizontal scalability**: keys are easy to spread over many nodes (for example by hashing the key).
4. **Schema flexibility**: any kind of value, no predefined schema.
5. **High availability**: data stays reachable in distributed setups.

### Limitations
1. **Limited queries**: only lookups **by key** are efficient. "All students in Pune" means reading every value.
2. **No relationships**: links between entities are not supported natively.
3. **Data redundancy**: related data may need to be **copied** into several pairs (for example the student name in the session value and in the profile value).

**One line to remember:** key-value = a giant distributed dictionary; perfect for "get by id", useless for "search by content".

## ===== Document Data Model (Document Databases) =====
A **document database** stores data as **documents**, not rows and tables. Documents are usually **JSON**, **BSON** or **XML**.

Main traits:
- **Flexible and dynamic schema**.
- Handles **nested** and **complex** structures.
- Built for **scaling** and **fast retrieval**.

### Components of the document model
#### 1. Document
The **basic unit** of storage, made of key-value pairs. One document holds all details of one thing.
```text
{ "_id": "S1", "name": "Asha", "age": 21, "city": "Pune" }
```

#### 2. Fields
The single attributes of a document. Each has a **name** and a **value**.

| Field | Value |
|---|---|
| name | Asha |
| age | 21 |
| city | Pune |

#### 3. Collection
A **group of related documents**. It is like a table, but **no fixed schema** is required.
```text
collection "students"
  { "_id": "S1", "name": "Asha", "age": 21 }
  { "_id": "S2", "name": "Ravi", "age": 22 }
```

#### 4. Embedded documents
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

### How the document model works (5 steps)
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

### Example: an employee as one document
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

### Popular document databases
- **MongoDB**
- **CouchDB**
- **Amazon DocumentDB** (MongoDB-compatible, on AWS)
- **Azure Cosmos DB** (has a MongoDB-compatible API)

### Advantages
1. **Flexible schema**: documents can have different fields without affecting each other.
2. **Easy to represent data**: nested, complex data fits naturally in one document.
3. **High scalability**: data can be distributed over servers.
4. **Fast access**: no complex joins needed for the common read.
5. **Developer friendly**: JSON-like format is easy to read and maps to objects in code.

### Limitations
1. **Data redundancy**: similar data may repeat across documents and use more storage.
2. **Complex relationships**: links between documents are harder to manage than foreign keys.
3. **Limited joins**: joins (like `$lookup`) exist but are limited or slower than in an RDBMS.

**One line to remember:** a document database stores each thing as a self-contained JSON-like document, queryable by any field, inside a schema-free collection.

## ===== JSON Databases (Why NoSQL JSON Databases Are Useful) =====
A **JSON database** keeps data as **JSON documents**. This suits semi-structured and unstructured data with **no fixed schema**.
- **Dynamic structure**: documents in the same store can have **different fields and values**.
- Examples of JSON-based storage: **MongoDB**, **CouchDB**, **Azure Cosmos DB**.
- **Indexes** on document fields make queries fast.

(my addition) A JSON database is basically a **document database** whose document format is JSON (or a binary form of it, like MongoDB's **BSON**, which adds types such as dates, 64-bit integers and decimals that plain JSON lacks).

### Components of a JSON database
| Component | What it is | My example |
|---|---|---|
| **Document** | the full JSON object for one record | one employee |
| **Collection** | a group of related documents | `employees` |
| **Fields** (key-value pairs) | the attributes in a document | `emp_id`, `name`, `dept`, `email` |
| **Nested objects and arrays** | sub-objects and lists inside a document | `address { city, state }`, `skills [ ... ]` |
| **Indexes** | a lookup structure on a field, so the database finds a record **without scanning every document** | index on `email` |
| **Query engine** | finds documents that match conditions | "all employees in dept IT" |
| **Storage engine** | writes documents to disk, manages memory and indexes, reads data back efficiently | MongoDB's **WiredTiger** (my addition) |

### Ways to store JSON data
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

### How a JSON database works: CRUD in 5 steps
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

### Popular JSON databases
| Database | Note |
|---|---|
| **MongoDB** | stores **BSON** (binary JSON) |
| **CouchDB** | JSON documents with built-in **replication** |
| **Couchbase** | distributed, high-performance JSON storage |
| **Amazon DocumentDB** | managed service, **MongoDB-compatible** |
| **Azure Cosmos DB** | **globally distributed** JSON documents |

### Example: an online bookstore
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

### Use cases of JSON databases
| Area | What is stored as JSON |
|---|---|
| **Artificial intelligence** | training data sets, model metadata, inference results |
| **Machine learning** | feature data, model parameters, prediction outputs |
| **Microservices** | documents passed and stored between independent services |
| **REST APIs** | request and response bodies, stored and processed as they are |
| **Internet of Things** | sensor data, device configuration, telemetry |

### Advantages
1. **Flexible schema**: documents can have different structures.
2. **Faster development**: **no schema migrations** for every new field.
3. **Performance**: related data is stored together, so fewer joins.
4. **Natural representation**: JSON maps directly to objects in JavaScript, Python, Java and so on.

### Limitations
1. **Data duplication**: the same data can sit in many documents.
2. **Large documents**: very big documents slow queries down. (my addition: MongoDB caps a document at **16 MB**.)
3. **Limited joins**: complex relationships are harder to handle.

**One line to remember:** a JSON database stores app objects as they are, indexes their fields, and supports full CRUD without schema migrations.

## ===== Columnar (Column-Family) Data Model =====
The **columnar data model** stores data **by column** (or by groups of columns) instead of by row.
- Built for **large data volumes** and **high scalability**.
- Data can be stored over **many machines**, so it suits **big data**.
- **Apache Cassandra** and **Apache HBase** use this approach.
- It **scales horizontally** and aims for **high availability** in distributed systems.

### Components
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

### How the columnar model works (5 steps)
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

#### Seeing "read only needed columns" in MongoDB (my addition)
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

### Column-family databases
- **Apache Cassandra**
- **Apache HBase**
- **Google Bigtable**
- **ScyllaDB** (a faster, C++ rewrite that speaks Cassandra's protocol; my addition)

### Advantages
1. **Well-structured storage**: column-wise grouping stores data efficiently (and compresses well, my addition).
2. **High scalability**: data is distributed to handle big workloads.
3. **Fast data loading**: very large volumes can be written and processed quickly.

### Limitations
1. **Complex data modelling**: you must plan tables around the **queries** the app will run.
2. **Limited query support**: complex joins and aggregations are weaker than in an RDBMS.
3. **Data redundancy**: data is often **copied into several tables** (one per query) to make reads fast, which uses more storage.

**One line to remember:** column-family = row key → families of columns, sparse and spread over a cluster; design one table per query.

## ===== Graph Data Model (Graph Databases) =====
A **graph database** stores data as **nodes**, **relationships (edges)** and **properties**. It is built to represent and query **connected data**.
- Designed for **interconnected** data.
- Examples: **Neo4j**, **Amazon Neptune**, **JanusGraph**.
- Relationships are **stored as edges**, so the database can **jump directly** from one node to the next (no join needed at query time).

### Components
Instead of tables, a graph has:

| Component | Meaning | Example (my data) |
|---|---|---|
| **Node (vertex)** | an entity: person, customer, product, city; can carry properties | a Student node for Asha |
| **Relationship (edge)** | connects two nodes and says **how** they are related | `FRIEND_OF`, `ENROLLED_IN`, `TEACHES`, `LIVES_IN` |
| **Property** | key-value details on a node **or** a relationship | Asha: `age 21`; `ENROLLED_IN`: `grade "A"` |
| **Label** | a category for nodes (Student, Course, Teacher); a node can have **more than one** | Asha is `:Student:Person` |
| **Relationship type** | the meaning of an edge; makes traversal precise and efficient | follow only `FRIEND_OF` edges |

```text
 (:Student {name:"Asha", age:21}) -[:FRIEND_OF {since:2024}]-> (:Student {name:"Ravi"})
   \_____ node + label + properties ___/ \__ relationship + type + property __/
```

### Example: walking a graph (4 steps)
**Step 1: identify the nodes.** Asha, Ravi, Neha, Meera (students), DBMS and Networks (courses), and the city Pune.

**Step 2: identify the relationships.**
- Asha is `FRIEND_OF` Ravi, and Ravi is `FRIEND_OF` Neha.
- Asha is `ENROLLED_IN` DBMS; Neha is `ENROLLED_IN` Networks.
- Asha `LIVES_IN` Pune.
- Meera has **no** relationships yet (a node can be alone).

**Step 3: identify the properties.**
| Node | Properties |
|---|---|
| Asha | age 21, city Pune |
| Ravi | age 22, city Delhi |
| Neha | age 20, city Pune |
| Meera | age 23, city Chennai |
| DBMS | credits 4, dept CS |
| Networks | credits 3, dept CS |

**Step 4: traverse the graph.** Follow edges, no JOINs:
- Asha's friends → **Ravi**.
- Friends of Asha's friends → **Neha**.
- Courses Asha takes → **DBMS**.

```text
          FRIEND_OF            FRIEND_OF
 (Asha) ------------> (Ravi) ------------> (Neha)
   |   \                                     |
   |    \ LIVES_IN                           | ENROLLED_IN
   |     v                                   v
   |    (Pune)                            (Networks)
   | ENROLLED_IN
   v
 (DBMS)                (Meera)   <- no edges
```

The same traversal in **Cypher** (Neo4j's language; illustration only):
```text
// no-run (Cypher)
MATCH (a:Student {name: "Asha"})-[:FRIEND_OF]->(f) RETURN f.name;                 // Ravi
MATCH (a:Student {name: "Asha"})-[:FRIEND_OF*2]->(ff) RETURN ff.name;            // Neha
MATCH (a:Student {name: "Asha"})-[:ENROLLED_IN]->(c:Course) RETURN c.title;      // DBMS
```

#### Graph traversal in MongoDB with `$graphLookup` (my addition)
MongoDB is not a graph database, but its **`$graphLookup`** stage can follow links recursively, which is enough for simple "friends of friends" questions:

```javascript
db.people.drop()
db.people.insertMany([
  { _id: "Asha",  friends: ["Ravi"] },
  { _id: "Ravi",  friends: ["Neha"] },
  { _id: "Neha",  friends: [] },
  { _id: "Meera", friends: [] }
])

printjson(db.people.aggregate([
  { $match: { _id: "Asha" } },
  { $graphLookup: {
      from: "people",
      startWith: "$friends",
      connectFromField: "friends",
      connectToField: "_id",
      as: "network",
      depthField: "hops"
  } },
  { $unwind: "$network" },
  { $project: { _id: 0, name: "$network._id", hops: { $toInt: { $add: ["$network.hops", 1] } } } },
  { $sort: { hops: 1 } }
]).toArray())
// result: [ { name: 'Ravi', hops: 1 }, { name: 'Neha', hops: 2 } ]
```

| SQL | Cypher | MongoDB (my addition) |
|---|---|---|
| self-JOIN on a `friendships` table, once per hop (or a recursive CTE) | `-[:FRIEND_OF*1..2]->` | `$graphLookup` with `maxDepth` |

### Uses of graph databases
- **Social networks**: who is connected to whom, friend suggestions.
- **Recommendation systems**: "students who took DBMS also took Networks", movies, products, friends.
- **Fraud detection**: spot suspicious **rings** (many accounts sharing one phone or card).
- **Knowledge graphs**: linked facts for search and analysis.

### Advantages
1. **High performance** on relationship queries (each hop just follows a stored edge).
2. **Efficient for connected data**: handles complex networks well.
3. **Flexible model**: add new nodes, labels and relationship types without changing a schema.

### Limitations
1. **Database-specific query languages**: Cypher, Gremlin, SPARQL; many are vendor-specific, so code is **less portable**. (my addition: **GQL** became an ISO standard in 2024 to fix this.)
2. **Poor fit for transaction-heavy apps**: less efficient for huge volumes of **simple** transactions (like millions of payment rows).
3. **Needs special knowledge**: developers must learn graph thinking and traversal.

**One line to remember:** a graph database stores the links themselves, so "who is connected to whom, how many hops away" is fast and natural.

## ===== One Data Set, Four Models (my addition) =====
Here is the **same** students-and-courses data (from the top of the file) stored in each NoSQL model.

### 1. Key-value
```text
KEY                      VALUE (opaque to the database)
student:S1           ->  {"name":"Asha","city":"Pune","age":21}
student:S2           ->  {"name":"Ravi","city":"Delhi","age":22}
student:S3           ->  {"name":"Neha","city":"Pune","age":20}
course:C1            ->  {"title":"DBMS","credits":4}
course:C2            ->  {"title":"Operating Systems","credits":3}
course:C3            ->  {"title":"Networks","credits":3}
enrol:S1             ->  ["C1:A","C2:B"]          <- one key per access path
enrol:S2             ->  ["C1:A"]
enrol:S3             ->  ["C2:A","C3:B"]
course-students:C1   ->  ["S1","S2"]              <- duplicate for the reverse question
course-students:C2   ->  ["S1","S3"]
course-students:C3   ->  ["S3"]
friends:S2           ->  ["S1","S3"]
```
- Fast: "Asha's enrolments" is one `GET enrol:S1`.
- Weak: "all students in Pune" cannot be asked; you must keep **extra keys** for each question.

### 2. Document
```text
collection students
{ "_id": "S1", "name": "Asha", "city": "Pune", "age": 21,
  "enrolments": [ { "course_id": "C1", "title": "DBMS", "grade": "A" },
                  { "course_id": "C2", "title": "Operating Systems", "grade": "B" } ],
  "friends": ["S2"] }
{ "_id": "S2", "name": "Ravi", "city": "Delhi", "age": 22,
  "enrolments": [ { "course_id": "C1", "title": "DBMS", "grade": "A" } ],
  "friends": ["S1", "S3"] }
{ "_id": "S3", "name": "Neha", "city": "Pune", "age": 20,
  "enrolments": [ { "course_id": "C2", "title": "Operating Systems", "grade": "A" },
                  { "course_id": "C3", "title": "Networks", "grade": "B" } ],
  "friends": ["S2"] }

collection courses
{ "_id": "C1", "title": "DBMS", "credits": 4 }
{ "_id": "C2", "title": "Operating Systems", "credits": 3 }
{ "_id": "C3", "title": "Networks", "credits": 3 }
```
- Fast: a student page is one read; any field is queryable.
- Weak: the course title is **copied** into each enrolment.

### 3. Column-family
```text
table students_by_id
row key | info:name | info:city | info:age | enrol:C1 | enrol:C2 | enrol:C3
--------+-----------+-----------+----------+----------+----------+---------
S1      | Asha      | Pune      | 21       | A        | B        |
S2      | Ravi      | Delhi     | 22       | A        |          |
S3      | Neha      | Pune      | 20       |          | A        | B
                   (empty cells are simply not stored: sparse rows)

table students_by_course        <- second table for the reverse query
row key | student:S1 | student:S2 | student:S3
--------+------------+------------+-----------
C1      | Asha       | Ravi       |
C2      | Asha       |            | Neha
C3      |            |            | Neha
```
- Fast: huge write volume, "students in course C2" is one row read.
- Weak: **one table per query**, so data is written twice.

### 4. Graph
```text
  (S1:Student Asha) --ENROLLED_IN{grade:A}--> (C1:Course DBMS) <--ENROLLED_IN{grade:A}-- (S2:Student Ravi)
         |  \                                                                                |
         |   \--ENROLLED_IN{grade:B}--> (C2:Course OS) <--ENROLLED_IN{grade:A}--+            |
         |                                                                     |            |
         +------------------------------FRIEND_OF-----------------------------------------> +
                                                                               |            |
                                                                    (S3:Student Neha) <-FRIEND_OF-+
                                                                               |
                                                                      ENROLLED_IN{grade:B}
                                                                               v
                                                                      (C3:Course Networks)
```
- Fast: "classmates of Asha's friends", "courses taken by friends of friends".
- Weak: bulk work like "average age of all students" is not what it is built for.

### Side-by-side
| Question | Key-value | Document | Column-family | Graph |
|---|---|---|---|---|
| Asha's full profile and courses | `GET` 2 keys | 1 `findOne` | 1 row read | match node + edges |
| Students in course C2 | needs extra key `course-students:C2` | query `enrolments.course_id` (index it) | needs 2nd table | follow incoming edges |
| Students living in Pune | not possible without scanning | `find({ city: "Pune" })` | needs another table or index | filter node property |
| Friends of friends of Asha | many GETs in app code | `$graphLookup` | many reads in app code | 1 short query (best) |
| Rename course C1 | update every value that copied it | `updateMany` with array filter | update every row/table that copied it | change 1 node property |

#### The document model, runnable (aggregate demo)
The document version of the data set, with a few typical questions answered:

```javascript
db.students.drop()
db.courses.drop()
db.courses.insertMany([
  { _id: "C1", title: "DBMS", credits: 4 },
  { _id: "C2", title: "Operating Systems", credits: 3 },
  { _id: "C3", title: "Networks", credits: 3 }
])
db.students.insertMany([
  { _id: "S1", name: "Asha", city: "Pune",  age: 21, friends: ["S2"],
    enrolments: [ { course_id: "C1", grade: "A" }, { course_id: "C2", grade: "B" } ] },
  { _id: "S2", name: "Ravi", city: "Delhi", age: 22, friends: ["S1", "S3"],
    enrolments: [ { course_id: "C1", grade: "A" } ] },
  { _id: "S3", name: "Neha", city: "Pune",  age: 20, friends: ["S2"],
    enrolments: [ { course_id: "C2", grade: "A" }, { course_id: "C3", grade: "B" } ] }
])
db.students.createIndex({ "enrolments.course_id": 1 })

// students in course C2 (multikey index on the array field)
printjson(db.students.find({ "enrolments.course_id": "C2" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// students living in Pune
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).toArray())
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// how many students per course, with titles (GROUP BY + JOIN)
printjson(db.students.aggregate([
  { $unwind: "$enrolments" },
  { $group: { _id: "$enrolments.course_id", students: { $sum: 1 } } },
  { $lookup: { from: "courses", localField: "_id", foreignField: "_id", as: "c" } },
  { $project: { _id: 0, course: { $first: "$c.title" }, students: 1 } },
  { $sort: { course: 1 } }
]).toArray())
// result:
// [
//   { students: 2, course: 'DBMS' },
//   { students: 1, course: 'Networks' },
//   { students: 2, course: 'Operating Systems' }
// ]

// total credits per student (each enrolment joined to its course)
printjson(db.students.aggregate([
  { $lookup: { from: "courses", localField: "enrolments.course_id", foreignField: "_id", as: "c" } },
  { $project: { _id: 0, name: 1, credits: { $sum: "$c.credits" } } },
  { $sort: { name: 1 } }
]).toArray())
// result: [ { name: 'Asha', credits: 7 }, { name: 'Neha', credits: 6 }, { name: 'Ravi', credits: 4 } ]
```

| SQL | MongoDB (my addition) |
|---|---|
| `SELECT ... WHERE course_id = 'C2'` (via `enrolments` table) | `find({ "enrolments.course_id": "C2" })` |
| `GROUP BY course_id` + `COUNT(*)` | `$unwind` then `$group` with `$sum: 1` |
| `JOIN courses ON ...` | `$lookup` |
| `ORDER BY course` | `$sort: { course: 1 }` |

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
