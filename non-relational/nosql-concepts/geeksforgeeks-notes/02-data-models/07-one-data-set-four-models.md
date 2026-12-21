# One Data Set, Four Models (my addition)
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

Here is the **same** students-and-courses data (from the top of the file) stored in each NoSQL model.

## 1. Key-value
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

## 2. Document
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

## 3. Column-family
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

## 4. Graph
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

## Side-by-side
| Question | Key-value | Document | Column-family | Graph |
|---|---|---|---|---|
| Asha's full profile and courses | `GET` 2 keys | 1 `findOne` | 1 row read | match node + edges |
| Students in course C2 | needs extra key `course-students:C2` | query `enrolments.course_id` (index it) | needs 2nd table | follow incoming edges |
| Students living in Pune | not possible without scanning | `find({ city: "Pune" })` | needs another table or index | filter node property |
| Friends of friends of Asha | many GETs in app code | `$graphLookup` | many reads in app code | 1 short query (best) |
| Rename course C1 | update every value that copied it | `updateMany` with array filter | update every row/table that copied it | change 1 node property |

### The document model, runnable (aggregate demo)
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

---
← [Graph Data Model (Graph Databases)](06-graph-data-model.md) | [Section overview](README.md) · [Quick view](notes.md)
