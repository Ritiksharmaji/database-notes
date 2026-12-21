# Part C: 15 MongoDB Hands-on Tasks
> Part of **NoSQL Interview Questions and Practice** (GeeksforGeeks NoSQL tutorial, section 8). Notes are in my own words.


Each answer **creates its own data**, so you can paste it into `mongosh` on an empty database. Try first, then open the answer.

## SQL to MongoDB quick map (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT name FROM students WHERE city='Pune'` | `db.students.find({city:"Pune"}, {name:1})` |
| `ORDER BY marks DESC LIMIT 3` | `.sort({marks:-1}).limit(3)` |
| `UPDATE ... SET` | `updateOne/updateMany({..}, {$set:{..}})` |
| `DELETE FROM ... WHERE` | `deleteMany({..})` |
| `GROUP BY` + `SUM` | `aggregate([{$group:{_id:"$x", t:{$sum:"$y"}}}])` |
| `JOIN` | `$lookup` |
| `CREATE UNIQUE INDEX` | `createIndex({..}, {unique:true})` |
| `CHECK` constraint | `$jsonSchema` validator |
| `BEGIN ... COMMIT` | `session.startTransaction()` ... `commitTransaction()` |

**T1. Insert five students and show the names of students from Pune, sorted by name, without `_id`.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 88 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 72 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 95 },
  { _id: 4, name: "Karan", city: "Mumbai", marks: 64 },
  { _id: 5, name: "Divya", city: "Pune",   marks: 79 }
]);
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).sort({ name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Divya' }, { name: 'Neha' } ]
```
</details>

**T2. Find students who are from Delhi OR Mumbai, OR have marks of 90 and above. Count them too.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 88 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 72 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 95 },
  { _id: 4, name: "Karan", city: "Mumbai", marks: 64 },
  { _id: 5, name: "Divya", city: "Pune",   marks: 79 }
]);
const filter = { $or: [ { city: { $in: ["Delhi", "Mumbai"] } }, { marks: { $gte: 90 } } ] };
printjson(db.students.find(filter, { _id: 0, name: 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' }, { name: 'Karan' } ]
print(db.students.countDocuments(filter));
// result: 3
```
</details>

**T3. For Asha: set her city to "Bengaluru", add 5 marks, and push "DB101" into her `courses` array, all in one update.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", city: "Pune", marks: 88, courses: ["JS201"] });
const r = db.students.updateOne(
  { _id: 1 },
  { $set: { city: "Bengaluru" }, $inc: { marks: 5 }, $push: { courses: "DB101" } }
);
print(r.modifiedCount);
// result: 1
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Asha', city: 'Bengaluru', marks: 93, courses: [ 'JS201', 'DB101' ] }
```
</details>

**T4. Use an upsert to record attendance: add 1 to Ravi's counter for "2026-03-15", creating the document if it does not exist. Run it twice.**
<details><summary>Answer</summary>

```javascript
db.attendance.drop();
for (let i = 0; i < 2; i++) {
  const r = db.attendance.updateOne(
    { _id: "Ravi#2026-03-15" },
    { $inc: { present: 1 }, $setOnInsert: { student: "Ravi", day: ISODate("2026-03-15") } },
    { upsert: true }
  );
  print("upserted: " + r.upsertedCount + ", modified: " + r.modifiedCount);
}
// result: upserted: 1, modified: 0
// result: upserted: 0, modified: 1
printjson(db.attendance.findOne());
// result: { _id: 'Ravi#2026-03-15', day: ISODate('2026-03-15T00:00:00.000Z'), present: 2, student: 'Ravi' }
```
</details>

**T5. Delete every order with status "cancelled", then show how many orders remain.**
<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  status: "paid" },
  { _id: 2, customer: "Ravi",  status: "cancelled" },
  { _id: 3, customer: "Neha",  status: "cancelled" },
  { _id: 4, customer: "Karan", status: "shipped" }
]);
print(db.orders.deleteMany({ status: "cancelled" }).deletedCount);
// result: 2
print(db.orders.countDocuments({}));
// result: 2
```
</details>

**T6. Students have an embedded `address` and an array of `scores` (subject + score). Find students in pincode 411001 who scored above 90 in "DB" (the same array element must match both).**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", address: { city: "Pune", pin: "411001" },
    scores: [ { subject: "DB", score: 94 }, { subject: "JS", score: 70 } ] },
  { _id: 2, name: "Neha", address: { city: "Pune", pin: "411001" },
    scores: [ { subject: "DB", score: 60 }, { subject: "JS", score: 97 } ] },
  { _id: 3, name: "Ravi", address: { city: "Delhi", pin: "110001" },
    scores: [ { subject: "DB", score: 99 } ] }
]);
printjson(db.students.find(
  { "address.pin": "411001", scores: { $elemMatch: { subject: "DB", score: { $gt: 90 } } } },
  { _id: 0, name: 1 }
).toArray());
// result: [ { name: 'Asha' } ]

// Without $elemMatch, Neha also matches (DB from one element, >90 from another): a classic trap
print(db.students.countDocuments({ "address.pin": "411001", "scores.subject": "DB", "scores.score": { $gt: 90 } }));
// result: 2
```
</details>

**T7. Paginate 7 courses sorted by title, 3 per page. Show page 2.**
<details><summary>Answer</summary>

```javascript
db.courses.drop();
db.courses.insertMany(
  ["Algorithms", "Cloud", "Databases", "Excel", "Go", "Java", "Kotlin"].map((t, i) => ({ _id: i + 1, title: t }))
);
const page = 2, size = 3;
printjson(db.courses.find({}, { _id: 0, title: 1 }).sort({ title: 1 }).skip((page - 1) * size).limit(size).toArray());
// result: [ { title: 'Excel' }, { title: 'Go' }, { title: 'Java' } ]
```
For big collections, prefer **range pagination** (`find({title: {$gt: lastTitleSeen}}).limit(3)`) because `skip` still walks over the skipped documents.
</details>

**T8. Top-N: find the top 2 customers by total amount spent on paid orders.**
<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  amount: 1200, status: "paid" },
  { _id: 2, customer: "Ravi",  amount: 3000, status: "paid" },
  { _id: 3, customer: "Asha",  amount: 2500, status: "paid" },
  { _id: 4, customer: "Neha",  amount: 4000, status: "cancelled" },
  { _id: 5, customer: "Karan", amount: 1800, status: "paid" },
  { _id: 6, customer: "Neha",  amount: 900,  status: "paid" }
]);
printjson(db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customer", total: { $sum: "$amount" }, orders: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 2 }
]).toArray());
// result: [ { _id: 'Asha', total: 3700, orders: 2 }, { _id: 'Ravi', total: 3000, orders: 1 } ]
```
</details>

**T9. Join: show each order with its customer's name and city (`orders.customerId` -> `customers._id`).**
<details><summary>Answer</summary>

```javascript
db.customers.drop();
db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha", city: "Pune" },
  { _id: "C2", name: "Ravi", city: "Delhi" }
]);
db.orders.insertMany([
  { _id: 101, customerId: "C1", amount: 1200 },
  { _id: 102, customerId: "C2", amount: 3000 },
  { _id: 103, customerId: "C1", amount: 2500 }
]);
printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId", foreignField: "_id", as: "cust" } },
  { $unwind: "$cust" },
  { $project: { _id: 1, amount: 1, name: "$cust.name", city: "$cust.city" } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [
//   { _id: 101, amount: 1200, name: 'Asha', city: 'Pune' },
//   { _id: 102, amount: 3000, name: 'Ravi', city: 'Delhi' },
//   { _id: 103, amount: 2500, name: 'Asha', city: 'Pune' }
// ]
```
</details>

**T10. Each student has an array of courses. Count how many students take each course, most popular first.**
<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  courses: ["DB101", "JS201"] },
  { _id: 2, name: "Ravi",  courses: ["DB101"] },
  { _id: 3, name: "Neha",  courses: ["DB101", "GO301", "JS201"] },
  { _id: 4, name: "Karan", courses: ["GO301"] }
]);
printjson(db.students.aggregate([
  { $unwind: "$courses" },
  { $group: { _id: "$courses", students: { $sum: 1 } } },
  { $sort: { students: -1, _id: 1 } }
]).toArray());
// result: [ { _id: 'DB101', students: 3 }, { _id: 'GO301', students: 2 }, { _id: 'JS201', students: 2 } ]
```
</details>

**T11. Create an index that helps "employees of a department sorted by salary", and prove with `explain()` that it is used.**
<details><summary>Answer</summary>

```javascript
db.employees.drop();
const depts = ["HR", "IT", "Sales"];
const emps = [];
for (let i = 1; i <= 300; i++) emps.push({ _id: i, dept: depts[i % 3], salary: 30000 + i * 100 });
db.employees.insertMany(emps);

db.employees.createIndex({ dept: 1, salary: -1 });   // ESR rule: Equality, Sort, Range
const ex = db.employees.find({ dept: "IT" }).sort({ salary: -1 }).limit(5).explain("executionStats");
const planText = JSON.stringify(ex.queryPlanner.winningPlan);
print(planText.includes("IXSCAN") + " " + planText.includes("dept_1_salary_-1"));
// result: true true   (the plan is LIMIT -> FETCH -> IXSCAN on dept_1_salary_-1)
print("docs examined: " + ex.executionStats.totalDocsExamined);
// result: docs examined: 5
```
Without the index, MongoDB would do a `COLLSCAN` over all 300 documents and then sort in memory.
</details>

**T12. Make `email` unique, then try to insert a duplicate and print the error code.**
<details><summary>Answer</summary>

```javascript
db.users.drop();
db.users.createIndex({ email: 1 }, { unique: true });
db.users.insertOne({ _id: 1, name: "Asha", email: "asha@example.com" });
try {
  db.users.insertOne({ _id: 2, name: "Asha R", email: "asha@example.com" });
} catch (e) {
  print("error code: " + e.code);
}
// result: error code: 11000
print(db.users.countDocuments());
// result: 1
```
`11000` is MongoDB's **duplicate key** error.
</details>

**T13. Add a `$jsonSchema` validator to `employees`: `name` (string) and `salary` (number at least 10000) are required. Show that a bad insert is rejected.**
<details><summary>Answer</summary>

```javascript
db.employees.drop();
db.createCollection("employees", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["name", "salary"],
    properties: {
      name:   { bsonType: "string" },
      salary: { bsonType: ["int", "long", "double", "decimal"], minimum: 10000 }
    }
  } }
});
db.employees.insertOne({ _id: 1, name: "Karan", salary: 52000 });
try {
  db.employees.insertOne({ _id: 2, name: "Neha", salary: 500 });
} catch (e) {
  print("error code: " + e.code);
}
// result: error code: 121   (121 = DocumentValidationFailed)
print(db.employees.countDocuments());
// result: 1
```
</details>

**T14. Use one `bulkWrite` to insert two products, raise the price of one, and delete another. Print the counts.**
<details><summary>Answer</summary>

```javascript
db.products.drop();
db.products.insertMany([
  { _id: "p1", name: "Notebook", price: 50 },
  { _id: "p2", name: "Pen",      price: 10 }
]);
const r = db.products.bulkWrite([
  { insertOne: { document: { _id: "p3", name: "Bag",   price: 900 } } },
  { insertOne: { document: { _id: "p4", name: "Ruler", price: 20 } } },
  { updateOne: { filter: { _id: "p1" }, update: { $inc: { price: 5 } } } },
  { deleteOne: { filter: { _id: "p2" } } }
], { ordered: true });
print(`inserted=${r.insertedCount} modified=${r.modifiedCount} deleted=${r.deletedCount}`);
// result: inserted=2 modified=1 deleted=1
printjson(db.products.find().sort({ _id: 1 }).toArray());
// result: [
//   { _id: 'p1', name: 'Notebook', price: 55 },
//   { _id: 'p3', name: 'Bag', price: 900 },
//   { _id: 'p4', name: 'Ruler', price: 20 }
// ]
```
</details>

**T15. Transaction: move 500 of fee credit from Asha's wallet to Ravi's. If Asha does not have enough money, abort. (Needs a replica set.)**
<details><summary>Answer</summary>

```javascript
// replset
db.wallets.drop();
db.wallets.insertMany([ { _id: "Asha", balance: 1200 }, { _id: "Ravi", balance: 300 } ]);

function transfer(from, to, amount) {
  const session = db.getMongo().startSession();
  const w = session.getDatabase(db.getName()).wallets;
  session.startTransaction({ readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
  try {
    const r = w.updateOne({ _id: from, balance: { $gte: amount } }, { $inc: { balance: -amount } });
    if (r.modifiedCount !== 1) throw new Error("not enough balance");
    w.updateOne({ _id: to }, { $inc: { balance: amount } });
    session.commitTransaction();
    print("committed " + amount);
  } catch (e) {
    session.abortTransaction();
    print("aborted: " + e.message);
  } finally {
    session.endSession();
  }
}

transfer("Asha", "Ravi", 500);
// result: committed 500
transfer("Asha", "Ravi", 5000);
// result: aborted: not enough balance
printjson(db.wallets.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'Asha', balance: 700 }, { _id: 'Ravi', balance: 800 } ]
```
</details>

---
← [Part B: 15 Scenario Questions](02-part-b-15-scenario-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Part D: One-Page NoSQL Cheat Sheet](04-part-d-one-page-nosql-cheat-sheet.md) →
