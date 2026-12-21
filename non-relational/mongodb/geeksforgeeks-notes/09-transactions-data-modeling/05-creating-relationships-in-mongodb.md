# Creating Relationships in MongoDB
> Part of **Transactions and Data Modeling** (GeeksforGeeks MongoDB tutorial, section 9). Notes are in my own words.

MongoDB gives three ways to connect related data:
1. **Embedded documents** — related data inside one document; fastest reads.
2. **References** (normalized model) — documents in separate collections linked by IDs.
3. **`$lookup`** (aggregation stage) — joins collections **at query time**; useful for complex cases like many-to-many.

The right choice is a balance between **performance**, **structure** and **query flexibility**.

## 1. Embedded document model
- Related data is stored as **sub-documents** in one document.
- **One query** returns the related data.
- Data that sits together is **faster to read**.
- Best when the data is **usually accessed together**.

### 1a. One-to-one with embedded documents
**Scenario:** a student and their address.

**Before embedding** — two separate documents linked by the student's name. To show both you need two queries:
```
students:  { _id: 1, name: "Ravi", course: "BCA" }
addresses: { student: "Ravi", street: "12 MG Road", city: "Indore", pin: "452001" }
```

**After embedding** — the address becomes a sub-document:
```javascript
db.students.drop();
db.students.insertOne({
  _id: 1,
  name: "Ravi",
  course: "BCA",
  address: { street: "12 MG Road", city: "Indore", pin: "452001" }
});

// show only Ravi's address (dot notation reaches into the sub-document)
printjson(db.students.findOne({ name: "Ravi" }, { _id: 0, address: 1 }));
// result: { address: { street: '12 MG Road', city: 'Indore', pin: '452001' } }

printjson(db.students.findOne({ name: "Ravi" }, { _id: 0, "address.city": 1 }));
// result: { address: { city: 'Indore' } }
```

Advantages:
- **One query** gets everything.
- Better read speed and **data locality** (related data sits together on disk).
- **Atomic updates** inside one document.

Limitations:
- The document keeps **growing** as you embed more (academics, sports, hostel, ...).
- Very large documents make reads **slower**, because the whole document is loaded even when you need one field.

**The subset pattern** (the fix for growing documents):
- Keep the **frequently used** fields in the main document.
- Move **large or rarely used** data to a separate collection.
- Benefit: lighter main documents, faster common queries.
- Cost: more maintenance, and the data is spread over collections, so it is harder to keep track of.

(A full runnable subset-pattern example is in "Schema design patterns" below.)

### 1b. One-to-many with embedded documents
**Scenario:** one student has **several** addresses (permanent and current).

**Before embedding** — each address is its own document with a `type` field:
```
{ student: "Neha", type: "permanent", street: "5 Lake View", city: "Bhopal", pin: "462001" }
{ student: "Neha", type: "current",   street: "B-204 Hostel", city: "Pune",  pin: "411007" }
```

**After embedding** — an **array** of address sub-documents:
```javascript
db.students.drop();
db.students.insertOne({
  _id: 2,
  name: "Neha",
  addresses: [
    { type: "permanent", street: "5 Lake View",  city: "Bhopal", pin: "462001" },
    { type: "current",   street: "B-204 Hostel", city: "Pune",   pin: "411007" }
  ]
});

// all addresses, one query
printjson(db.students.findOne({ name: "Neha" }, { _id: 0, "addresses.type": 1, "addresses.city": 1 }));
// result: { addresses: [ { type: 'permanent', city: 'Bhopal' }, { type: 'current', city: 'Pune' } ] }

// only the current address ($elemMatch in a projection returns the first matching element)
printjson(db.students.findOne({ name: "Neha" }, { _id: 0, addresses: { $elemMatch: { type: "current" } } }));
// result: { addresses: [ { type: 'current', street: 'B-204 Hostel', city: 'Pune', pin: '411007' } ] }
```

Advantages:
- All related data in **one query**.
- **Fewer reads** and simpler query code.
- **Arrays** fit one-to-many naturally.
- Data stays **together**.

Guidelines:
- Use a **bounded** array — one that stays small (a few addresses), not one that grows forever.
- Embed when the related items are **read together** with the parent.

### SQL ↔ MongoDB for one-to-many (my addition)
| SQL | MongoDB (embedded) |
|---|---|
| `addresses` table with `student_id` foreign key | `addresses` array inside the student document |
| `SELECT ... FROM students JOIN addresses ...` | `findOne({ name: ... })` — no join |
| `WHERE a.type = 'current'` | `{ "addresses.type": "current" }` or `$elemMatch` |

## 2. Reference model (normalized)
- Related data sits in **separate collections**, linked by **IDs**.
- Each side can be **queried and updated on its own**.
- Fits normalized relationships and **large or shared** data.

### One-to-many with document references
**Scenario:** one teacher teaches several classes.

**Before referencing** — each class stores the teacher's id; to list a teacher's classes you search the classes collection.

**After referencing** — the teacher document holds an **array of class ids**. The classes stay in their own collection and can grow without changing the teacher's shape.

```javascript
db.teachers.drop();
db.classes.drop();

db.classes.insertMany([
  { _id: "C101", subject: "DBMS",       room: "Lab 1" },
  { _id: "C102", subject: "SQL Basics", room: "R-204" },
  { _id: "C103", subject: "MongoDB",    room: "Lab 2" }
]);
db.teachers.insertOne({ _id: 1, name: "Mr. Iyer", classIds: ["C101", "C103"] });

// step 1: get the ids (projection on the array field)
const t = db.teachers.findOne({ name: "Mr. Iyer" }, { _id: 0, classIds: 1 });
printjson(t);
// result: { classIds: [ 'C101', 'C103' ] }

// step 2: fetch the classes with those ids
printjson(db.classes.find({ _id: { $in: t.classIds } }, { subject: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'C101', subject: 'DBMS' }, { _id: 'C103', subject: 'MongoDB' } ]
```

## 3. `$lookup` — joining at query time
`$lookup` is an aggregation stage that pulls matching documents from another collection into an array field. It does in one query what the two steps above did by hand. (The page names `$lookup` but gives no example; the examples below are my addition.)

```javascript
db.teachers.drop();
db.classes.drop();
db.classes.insertMany([
  { _id: "C101", subject: "DBMS" },
  { _id: "C102", subject: "SQL Basics" },
  { _id: "C103", subject: "MongoDB" }
]);
db.teachers.insertOne({ _id: 1, name: "Mr. Iyer", classIds: ["C101", "C103"] });

printjson(db.teachers.aggregate([
  { $match: { name: "Mr. Iyer" } },
  { $lookup: { from: "classes", localField: "classIds", foreignField: "_id", as: "classes" } },
  { $project: { _id: 0, name: 1, subjects: { $sortArray: { input: "$classes.subject", sortBy: 1 } } } }
]).toArray());
// result: [ { name: 'Mr. Iyer', subjects: [ 'DBMS', 'MongoDB' ] } ]
```
When `localField` is an array, `$lookup` matches **any** element of it. The joined array does not keep any fixed order, so I sort it with `$sortArray`. (my addition)

### Many-to-many (my addition)
**Scenario:** a student takes many courses; a course has many students. Store an array of ids on **one** side (the side whose list stays small), and use `$lookup` when you need the other direction.

```javascript
db.students.drop();
db.courses.drop();
db.courses.insertMany([
  { _id: "DB1", title: "Databases" },
  { _id: "JV1", title: "Java" },
  { _id: "PY1", title: "Python" }
]);
db.students.insertMany([
  { _id: 1, name: "Asha",  courseIds: ["DB1", "JV1"] },
  { _id: 2, name: "Ravi",  courseIds: ["DB1"] },
  { _id: 3, name: "Karan", courseIds: ["JV1", "PY1"] }
]);

// direction 1: courses of each student
printjson(db.students.aggregate([
  { $lookup: { from: "courses", localField: "courseIds", foreignField: "_id", as: "c" } },
  { $project: { _id: 0, name: 1, courses: { $sortArray: { input: "$c.title", sortBy: 1 } } } }
]).toArray());
// result: [ { name: 'Asha', courses: [ 'Databases', 'Java' ] },
//           { name: 'Ravi', courses: [ 'Databases' ] },
//           { name: 'Karan', courses: [ 'Java', 'Python' ] } ]

// direction 2: students in each course
printjson(db.courses.aggregate([
  { $lookup: { from: "students", localField: "_id", foreignField: "courseIds", as: "s" } },
  { $project: { title: 1, students: { $sortArray: { input: "$s.name", sortBy: 1 } } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'DB1', title: 'Databases', students: [ 'Asha', 'Ravi' ] },
//           { _id: 'JV1', title: 'Java', students: [ 'Asha', 'Karan' ] },
//           { _id: 'PY1', title: 'Python', students: [ 'Karan' ] } ]
```

## SQL ↔ MongoDB relationships (my addition)
| Relationship | SQL | MongoDB |
|---|---|---|
| one-to-one | same table, or FK with `UNIQUE` | embedded sub-document |
| one-to-few | child table + FK | embedded array |
| one-to-many (big) | child table + FK | references (child stores parent id, or parent stores id array) |
| many-to-many | junction table | id array on one side + `$lookup` |
| `JOIN` | `JOIN ... ON` | `$lookup` |

## One line to remember
Three tools for relationships: **embed** (fast, one document), **reference** (ids, separate collections), **`$lookup`** (join when you read).

---
← [Data Modeling in MongoDB](04-data-modeling-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Embedded Documents in MongoDB](06-embedded-documents-in-mongodb.md) →
