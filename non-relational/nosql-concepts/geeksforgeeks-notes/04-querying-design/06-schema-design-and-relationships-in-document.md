# Schema Design and Relationships in Document Databases
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

A **document database** stores data as **documents** in formats like **JSON**, **BSON** (binary JSON, used by MongoDB) or **XML**. **Schema design** decides how documents are **organized** and how they are **related**, so data is stored and read efficiently. Key points:

- It supports **one-to-one**, **one-to-many** and **many-to-many** relationships.
- It balances **embedding** and **referencing** based on the queries.
- It tries to **avoid queries that hop across many documents** when reading.

## Schema design in document databases
Document databases have a **flexible schema**: documents in the **same collection can have different fields**.

### Main components
| Component | What it is | Relational cousin (my addition) |
|---|---|---|
| **Document** | the basic unit of storage; JSON-like (BSON in MongoDB); made of **field: value** pairs | a row |
| **Collection** | a group of related documents; documents **do not need the same structure** | a table |

### Example of a document
A student document with four fields: a unique ID, the name, the age and the course.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, student_id: "S101", name: "Asha", age: 21, course: "B.Tech CSE" },
  // flexible schema: same collection, different fields
  { _id: 2, student_id: "S102", name: "Ravi", age: 22, course: "BCA", hostel: "H2", phone: "98xxxx" }
]);
printjson(db.students.find({}, { _id: 0, name: 1, hostel: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi', hostel: 'H2' } ]
```

### Advantages of a flexible schema
- It is **easy to change and extend** the structure (just start writing the new field).
- It suits applications that **change quickly**.
- It needs **fewer complex schema migrations** (no `ALTER TABLE` on a huge table).
- It supports **nested and hierarchical** data naturally.

## Relationships in document databases
A **relationship** says how pieces of data are connected. Document databases **use joins much less** than relational ones. They model relationships in two ways: **embedding** or **referencing**.

### Embedded relationships
- The related data sits **inside the same document**.
- Best when the related data is **usually read together**.
- **Fewer queries**, so **faster reads**.
- Example: the student's address is embedded in the student document.

### Referenced relationships
- The related data sits in a **separate document**; a **reference field** (an ID) links them.
- Useful when the related data is **large** or **shared** by many documents.
- Example: a student document has `course_id`; the course is a separate document with that `_id`. The `course_id` field is the link.

```
EMBEDDED                                  REFERENCED
+-----------------------------+           +------------------------+      +---------------------------+
| students                    |           | students               |      | courses                   |
| { _id: 1, name: "Asha",     |           | { _id: 1, name:"Asha", |      | { _id: "C10",             |
|   address: {                |           |   course_id: "C10" } --+----->|   title: "Databases",     |
|     city: "Pune",           |           +------------------------+      |   credits: 4 }            |
|     pin: "411001" } }       |                                           +---------------------------+
+-----------------------------+
 one read gets everything                  two reads (or one $lookup)
```

Runnable demo of both, side by side:

```javascript
db.students_embedded.drop();
db.students_ref.drop();
db.courses.drop();

// EMBEDDING: address lives inside the student
db.students_embedded.insertOne({
  _id: 1, name: "Asha", age: 21,
  address: { street: "MG Road", city: "Pune", pin: "411001" }
});
printjson(db.students_embedded.findOne({ _id: 1 }, { name: 1, "address.city": 1 }));
// result: { _id: 1, name: 'Asha', address: { city: 'Pune' } }

// REFERENCING: the course is its own document; the student stores course_id
db.courses.insertOne({ _id: "C10", title: "Databases", credits: 4 });
db.students_ref.insertMany([
  { _id: 1, name: "Asha", course_id: "C10" },
  { _id: 2, name: "Ravi", course_id: "C10" }
]);

// Option A: two queries (what an application often does)
const s = db.students_ref.findOne({ _id: 1 });
printjson(db.courses.findOne({ _id: s.course_id }));
// result: { _id: 'C10', title: 'Databases', credits: 4 }

// Option B: one query with $lookup
printjson(db.students_ref.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "courses", localField: "course_id", foreignField: "_id", as: "course" } },
  { $project: { name: 1, "course.title": 1 } }
]).toArray());
// result: [ { _id: 1, name: 'Asha', course: [ { title: 'Databases' } ] } ]
```

## Common relationship types
| Type | Meaning | Usual choice (my addition) | Example |
|---|---|---|---|
| **One-to-One** | one document ↔ exactly one other | **embed** | student ↔ ID card |
| **One-to-Many** | one document ↔ many others | embed if "few", reference (child stores parent ID) if "many" | student → addresses (few); course → thousands of enrolments (many) |
| **Many-to-Many** | many ↔ many | **reference**: arrays of IDs on one or both sides, or a separate link collection | students ↔ courses |

Many-to-many with arrays of IDs (my addition):

```javascript
db.students.drop();
db.courses.drop();
db.courses.insertMany([
  { _id: "C10", title: "Databases" },
  { _id: "C20", title: "Java" },
  { _id: "C30", title: "Networks" }
]);
db.students.insertMany([
  { _id: 1, name: "Asha",  course_ids: [ "C10", "C20" ] },
  { _id: 2, name: "Ravi",  course_ids: [ "C10" ] },
  { _id: 3, name: "Karan", course_ids: [ "C20", "C30" ] }
]);

// Courses of Asha
printjson(db.students.aggregate([
  { $match: { name: "Asha" } },
  { $lookup: { from: "courses", localField: "course_ids", foreignField: "_id", as: "courses" } },
  { $project: { _id: 0, name: 1, courses: "$courses.title" } }
]).toArray());
// result: [ { name: 'Asha', courses: [ 'Databases', 'Java' ] } ]

// Students in Java (the other direction: query the array field)
printjson(db.students.find({ course_ids: "C20" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Karan' } ]
```

## Embedding vs referencing

| Point | Embedding | Referencing |
|---|---|---|
| Where the data is | inside the **same** document | in **separate** documents |
| Number of queries | **one** query gets everything | may need **several** queries (or `$lookup`) |
| Duplication | can **duplicate** data | **less** duplication |
| Best for | data that is **read together** often | data that is **large** or **shared** |
| Strength | **faster reads** | **easier updates** and maintenance |
| Limit (my addition) | one MongoDB document can be at most **16 MB**; an array that grows forever will hit it | each extra hop costs a round trip or a `$lookup` |

## One line to remember
Embed when the child **belongs to** and is **read with** the parent; reference when it is **big, shared or many-to-many**.

---
← [NoSQL Database Design](05-nosql-database-design.md) | [Section overview](README.md) · [Quick view](notes.md) | [Denormalization of Data in MongoDB](07-denormalization-of-data-in-mongodb.md) →
