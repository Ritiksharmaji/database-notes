# SQL ↔ MongoDB CRUD mapping (my addition)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

Assume a SQL table `students(id, name, age, city)` and a MongoDB collection `students`.

| SQL | MongoDB (mongosh) |
|---|---|
| `CREATE DATABASE college;` | `use college` (+ first write) |
| `DROP DATABASE college;` | `use college` then `db.dropDatabase()` |
| `CREATE TABLE students (...);` | `db.createCollection("students")` (or just insert) |
| `DROP TABLE students;` | `db.students.drop()` |
| `TRUNCATE students;` | `db.students.deleteMany({})` |
| `INSERT INTO students VALUES (...);` | `db.students.insertOne({...})` |
| `INSERT ... VALUES (...), (...);` | `db.students.insertMany([{...}, {...}])` |
| `SELECT * FROM students;` | `db.students.find()` |
| `SELECT name, age FROM students;` | `db.students.find({}, { name: 1, age: 1, _id: 0 })` |
| `SELECT * FROM students WHERE age > 20;` | `db.students.find({ age: { $gt: 20 } })` |
| `... WHERE age > 20 AND city = 'Pune'` | `find({ age: { $gt: 20 }, city: "Pune" })` |
| `... WHERE city = 'Pune' OR city = 'Goa'` | `find({ $or: [ { city: "Pune" }, { city: "Goa" } ] })` or `{ city: { $in: [...] } }` |
| `... WHERE email IS NULL` | `find({ email: null })` (null **or** missing) |
| `... WHERE name LIKE 'A%'` | `find({ name: /^A/ })` |
| `... ORDER BY age DESC LIMIT 5 OFFSET 10` | `find().sort({ age: -1 }).skip(10).limit(5)` |
| `SELECT ... LIMIT 1` | `findOne(...)` |
| `SELECT COUNT(*) ... WHERE ...` | `countDocuments({...})` |
| `UPDATE students SET age = 21 WHERE id = 1;` | `updateOne({ _id: 1 }, { $set: { age: 21 } })` |
| `UPDATE students SET age = age + 1 WHERE city = 'Pune';` | `updateMany({ city: "Pune" }, { $inc: { age: 1 } })` |
| `INSERT ... ON CONFLICT DO UPDATE` (upsert) | `updateOne(filter, update, { upsert: true })` |
| `UPDATE ... RETURNING *` (PostgreSQL) | `findOneAndUpdate(..., { returnDocument: "after" })` |
| `DELETE FROM students WHERE id = 1;` | `deleteOne({ _id: 1 })` |
| `DELETE FROM students WHERE age < 18;` | `deleteMany({ age: { $lt: 18 } })` |
| `DELETE ... RETURNING *` (PostgreSQL) | `findOneAndDelete(...)` (one document) |
| `ALTER TABLE ADD COLUMN` | not needed — just `$set` the new field on the documents that need it |

Big differences:
1. SQL `UPDATE`/`DELETE` without `WHERE` hits **all rows**; in MongoDB, `updateOne`/`deleteOne` hit only **one** document even with `{}`, and you must say `Many` to hit all.
2. MongoDB has no `ALTER TABLE`; the schema lives in the documents (plus optional validators).
3. A SQL statement on many rows is atomic as a whole; `updateMany`/`deleteMany` are atomic **per document** only (use a **transaction** if you need all-or-nothing).

The same task side by side, with each line of the MongoDB script matching one SQL statement:

```javascript
db.students.drop();
db.students.insertMany([                                   // INSERT ... VALUES (...), (...), (...)
  { _id: 1, name: "Asha", age: 20, city: "Pune" },
  { _id: 2, name: "Ravi", age: 17, city: "Goa" },
  { _id: 3, name: "Neha", age: 22, city: "Pune" }
]);
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).sort({ age: -1 }).toArray());
// SELECT name FROM students WHERE city = 'Pune' ORDER BY age DESC;
// result: [ { name: 'Neha' }, { name: 'Asha' } ]
db.students.updateMany({ city: "Pune" }, { $inc: { age: 1 } });
// UPDATE students SET age = age + 1 WHERE city = 'Pune';
printjson(db.students.deleteMany({ age: { $lt: 18 } }));
// DELETE FROM students WHERE age < 18;
// result: { acknowledged: true, deletedCount: 1 }
print(db.students.countDocuments());
// SELECT COUNT(*) FROM students;
// result: 2
```

---
← [Which update/delete method should I use? (my addition)](26-which-update-delete-method-should-i-use.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Library Catalogue (my addition)](28-mini-project-library-catalogue.md) →
