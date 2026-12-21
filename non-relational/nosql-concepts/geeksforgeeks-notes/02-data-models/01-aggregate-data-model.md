# Aggregate Data Model
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

The **aggregate data model** groups **related data into one unit**, called an **aggregate**. You read and write the aggregate **as a whole**.

Why it helps:
- Keeping related data together means **fewer joins** and **faster access**.
- Aggregates are usually stored as **JSON** or **BSON** documents.
- **MongoDB**, **CouchDB** and **Redis** are examples of systems that store data aggregate-style.
- One aggregate depends very little on other aggregates during a read or write, so aggregates can live on **different servers** easily.

(my addition) The term comes from **Domain-Driven Design**: an aggregate is a cluster of objects that is treated as **one unit for changes**. In NoSQL it simply means "the chunk you always load and save together".

## Components of an aggregate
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

## How the aggregate model works (5 steps)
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

## Aggregate-oriented NoSQL models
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

## Example in MongoDB: an order as an aggregate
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

## Advantages of the aggregate model
1. **Faster data access**: related data sits in one aggregate.
2. **Efficient queries**: fewer database operations per request.
3. **Easy horizontal scaling**: each aggregate can live on any server, which fits distributed NoSQL systems.
4. **Atomic updates**: changes inside **one** aggregate happen as one unit.

## Limitations of the aggregate model
1. **Data redundancy**: the same data (like a customer's email) may be **copied** into many aggregates.
2. **Update complexity**: keeping those copies in sync is harder.
3. **Weak at relationships**: complex **many-to-many** links (students ↔ courses) fit badly in one aggregate.

### Seeing the many-to-many problem (my addition)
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

---
[Section overview](README.md) · [Quick view](notes.md) | [Key-Value Data Model](02-key-value-data-model.md) →
