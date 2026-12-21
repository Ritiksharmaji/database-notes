# MongoDB Exercises, Interview Questions and Cheat Sheet
> Source topics: GeeksforGeeks MongoDB tutorial, section 12. Notes are in my own words.

This section has three parts:

| Part | What is inside | How to use it |
|---|---|---|
| **Exercises** | 30 practice tasks, easy → hard | Try each task first, then open the answer |
| **Interview questions** | 40 short questions and answers, grouped by topic | Read the question, say your answer aloud, then check |
| **Cheat sheet** | mongosh commands, CRUD, operators, stages, indexes, admin, SQL ↔ MongoDB | Keep it open while you code |

The exercises, questions and cheat sheet are all my own. The source pages were only used to see **which topics** are usually tested: inserting, comparison and logical operators, nested fields and arrays, `$in` / `$nin` / `$all`, date ranges, projection, sort / limit / count, update operators (`$set`, `$push`, `$inc`, `$mul`), deletes, aggregation (`$match`, `$group`, `$sort`, `$unwind`), `$lookup`, "records with no related records", single and compound indexes, and cursor loops. On top of these I added the topics the task asked for: `explain()`, schema validation and a transaction. (my addition)

**How every answer block works**
- Each answer is a **self-contained mongosh script**. It drops its collections, inserts its own data and prints the result.
- Run one with: `mongosh --quiet "mongodb://127.0.0.1:27017/practice" answer.js`
- The `// result:` comments show what mongosh really printed (written on one line to save space).
- The transaction exercise starts with `// replset`. It needs a **replica set** (for example `mongodb://127.0.0.1:27018/practice?replicaSet=rs0`), because transactions do not work on a single standalone server.

## ===== Part 1: Exercises =====

### Level 1 — Easy (CRUD and basic operators)

#### Exercise 1: Insert many and count
Create a `students` collection with 4 students (Asha, Ravi, Neha, Karan) with `age`, `city` and `marks`. Print the inserted ids, the total count, and how many live in Pune.

<details><summary>Answer</summary>

```javascript
db.students.drop();
const r = db.students.insertMany([
  { _id: 1, name: "Asha",  age: 21, city: "Pune",   marks: 88 },
  { _id: 2, name: "Ravi",  age: 23, city: "Delhi",  marks: 72 },
  { _id: 3, name: "Neha",  age: 20, city: "Mumbai", marks: 95 },
  { _id: 4, name: "Karan", age: 22, city: "Pune",   marks: 64 }
]);
printjson(r.insertedIds);
// result: { '0': 1, '1': 2, '2': 3, '3': 4 }
print(db.students.countDocuments());
// result: 4
print(db.students.countDocuments({ city: "Pune" }));
// result: 2
```
`insertedIds` maps the **position in the array** to the `_id` of that document. Use `countDocuments(filter)` to count; the old `count()` is deprecated.
</details>

#### Exercise 2: Filter, project, sort, limit
Show only the `name` and `marks` of the **top 2** students who scored more than 70.

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  marks: 88 },
  { _id: 2, name: "Ravi",  marks: 72 },
  { _id: 3, name: "Neha",  marks: 95 },
  { _id: 4, name: "Karan", marks: 64 }
]);
printjson(
  db.students.find({ marks: { $gt: 70 } }, { _id: 0, name: 1, marks: 1 })
    .sort({ marks: -1 }).limit(2).toArray()
);
// result: [ { name: 'Neha', marks: 95 }, { name: 'Asha', marks: 88 } ]
```
Order of work inside the server: **filter → sort → limit → projection**. The order you write `.sort()` and `.limit()` in does not change this.
</details>

#### Exercise 3: `$in` and `$nin`
List students who live in Pune **or** Delhi. Then list students who live in **neither**.

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune" },
  { _id: 2, name: "Ravi",  city: "Delhi" },
  { _id: 3, name: "Neha",  city: "Mumbai" },
  { _id: 4, name: "Karan", city: "Chennai" }
]);
printjson(db.students.find({ city: { $in: ["Pune", "Delhi"] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
printjson(db.students.find({ city: { $nin: ["Pune", "Delhi"] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Neha' }, { name: 'Karan' } ]
```
`$in` is a short way to write many `$or` conditions **on the same field**. Note: `$nin` also returns documents that do **not have** the field at all.
</details>

#### Exercise 4: Mixing AND and OR
Find students who are (younger than 22 **and** have at least 60 marks) **or** who scored 90+.

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 21, marks: 88 },
  { _id: 2, name: "Ravi",  age: 23, marks: 92 },
  { _id: 3, name: "Neha",  age: 20, marks: 55 },
  { _id: 4, name: "Karan", age: 24, marks: 64 }
]);
// (age < 22 AND marks >= 60) OR marks >= 90
printjson(db.students.find(
  { $or: [ { age: { $lt: 22 }, marks: { $gte: 60 } }, { marks: { $gte: 90 } } ] },
  { _id: 0, name: 1 }
).sort({ _id: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
```
Two fields inside one `{ }` are an **implicit AND**. You only need `$and` when you repeat the **same field** or the **same operator** (for example two `$or` lists).
</details>

#### Exercise 5: `$set` and `$inc` in one update
Asha re-took the exam: set her marks to 91, add `city: "Pune"`, and add 1 to `attempts`.

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", marks: 88, attempts: 1 });
const r = db.students.updateOne(
  { _id: 1 },
  { $set: { marks: 91, city: "Pune" }, $inc: { attempts: 1 } }
);
print(r.matchedCount, r.modifiedCount);
// result: 1 1
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Asha', marks: 91, attempts: 2, city: 'Pune' }
```
`$set` creates the field if it is missing (`city`). One update can use **several operators**, but not two operators on the **same field**.
</details>

#### Exercise 6: `$mul` on many documents
Raise the price of every **stationery** product by 10 %.

<details><summary>Answer</summary>

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      category: "stationery", price: 10 },
  { _id: 2, name: "Notebook", category: "stationery", price: 50 },
  { _id: 3, name: "Mouse",    category: "electronics", price: 500 }
]);
const r = db.products.updateMany({ category: "stationery" }, { $mul: { price: 1.1 } });
print(r.modifiedCount);
// result: 2
printjson(db.products.find({ _id: { $lte: 2 } }, { _id: 0, name: 1, price: 1 }).toArray());
// result: [ { name: 'Pen', price: 11 }, { name: 'Notebook', price: 55.00000000000001 } ]
```
Look at `55.00000000000001`. This is normal **floating-point** rounding. For money, store prices as **`Decimal128`** (`NumberDecimal("50.00")`) or as whole paise/cents in an integer.
</details>

#### Exercise 7: `deleteOne` vs `deleteMany`
Remove inactive users. First try `deleteOne`, then `deleteMany`, and print how many each removed.

<details><summary>Answer</summary>

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha",  status: "active" },
  { _id: 2, name: "Ravi",  status: "inactive" },
  { _id: 3, name: "Neha",  status: "inactive" },
  { _id: 4, name: "Karan", status: "active" }
]);
const one = db.users.deleteOne({ status: "inactive" });   // removes only the first match
print(one.deletedCount);
// result: 1
const many = db.users.deleteMany({ status: "inactive" }); // removes the rest
print(many.deletedCount);
// result: 1
printjson(db.users.find({}, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Karan' } ]
```
`deleteMany({})` with an **empty filter** deletes everything. Always test the filter with `find()` first.
</details>

#### Exercise 8: Upsert a page counter
Count visits to `/home`. If the document does not exist, create it and store `firstSeen` only on that first insert. Run it 3 times.

<details><summary>Answer</summary>

```javascript
db.visits.drop();
for (let i = 0; i < 3; i++) {
  const r = db.visits.updateOne(
    { page: "/home" },
    { $inc: { count: 1 }, $setOnInsert: { firstSeen: ISODate("2026-03-15") } },
    { upsert: true }
  );
  print(i, r.upsertedCount, r.modifiedCount);
}
// result:
// 0 1 0
// 1 0 1
// 2 0 1
printjson(db.visits.findOne({}, { _id: 0 }));
// result: { page: '/home', count: 3, firstSeen: ISODate('2026-03-15T00:00:00.000Z') }
```
On an upsert-insert, the equality fields of the filter (`page`) are copied into the new document. `$setOnInsert` does nothing on later updates.
</details>

#### Exercise 9: Missing fields, `null` and `$type`
Find contacts with **no** phone field, then those where phone is missing **or** null, then those whose phone is stored as a **string**.

<details><summary>Answer</summary>

```javascript
db.contacts.drop();
db.contacts.insertMany([
  { _id: 1, name: "Asha",  phone: "98200 11111" },
  { _id: 2, name: "Ravi" },
  { _id: 3, name: "Neha",  phone: null },
  { _id: 4, name: "Karan", phone: 9820022222 }
]);
printjson(db.contacts.find({ phone: { $exists: false } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]
printjson(db.contacts.find({ phone: null }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]
printjson(db.contacts.find({ phone: { $type: "string" } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```
`{ field: null }` matches **both** "missing" and "is null". Use `$exists` or `$type: "null"` when you must tell them apart.
</details>

#### Exercise 10: Regex and a cursor loop
Print the id and the UPPER-CASE name of every student whose name starts with "a" (any case).

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "arjun" },
  { _id: 3, name: "Ravi" }, { _id: 4, name: "Aman" }
]);
db.students.find({ name: { $regex: "^a", $options: "i" } }).sort({ _id: 1 })
  .forEach(doc => print(doc._id + " -> " + doc.name.toUpperCase()));
// result:
// 1 -> ASHA
// 2 -> ARJUN
// 4 -> AMAN
```
`find()` returns a **cursor**. `forEach` pulls documents in batches, so it works even for millions of documents (unlike `toArray()`, which loads all into memory). A case-insensitive regex cannot use an index well; a **case-insensitive collation index** is the faster option.
</details>

### Level 2 — Medium (arrays and aggregation)

#### Exercise 11: Querying arrays
Developers have a `skills` array. Find: (a) who knows `mongodb`, (b) who knows **both** `mongodb` and `node`, (c) who has exactly 2 skills.

<details><summary>Answer</summary>

```javascript
db.devs.drop();
db.devs.insertMany([
  { _id: 1, name: "Asha",  skills: ["mongodb", "node", "react"] },
  { _id: 2, name: "Ravi",  skills: ["java", "mongodb"] },
  { _id: 3, name: "Neha",  skills: ["node", "postgres"] }
]);
printjson(db.devs.find({ skills: "mongodb" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
printjson(db.devs.find({ skills: { $all: ["mongodb", "node"] } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
printjson(db.devs.find({ skills: { $size: 2 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Neha' } ]
```
`{ skills: "mongodb" }` means "the array **contains** this value". `$all` = contains all of these, in any order. `$size` only takes an exact number (no `$gt`).
</details>

#### Exercise 12: `$elemMatch` on an array of objects
Find students who scored **more than 90 in math** — the subject and the score must be in the **same** test.

<details><summary>Answer</summary>

```javascript
db.results.drop();
db.results.insertMany([
  { _id: 1, name: "Asha", tests: [ { subject: "math", score: 92 }, { subject: "art", score: 40 } ] },
  { _id: 2, name: "Ravi", tests: [ { subject: "math", score: 45 }, { subject: "art", score: 95 } ] }
]);
// Wrong: the two conditions may match DIFFERENT elements
printjson(db.results.find({ "tests.subject": "math", "tests.score": { $gt: 90 } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
// Right: both conditions on the SAME element
printjson(db.results.find({ tests: { $elemMatch: { subject: "math", score: { $gt: 90 } } } }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' } ]
```
Ravi matched the wrong query because his **math** test satisfies the subject and his **art** test satisfies the score.
</details>

#### Exercise 13: `$push` with `$each` + `$slice`, `$addToSet`, `$pull`
Keep only the **last 4** songs when adding 3 new ones, add tags without duplicates, then remove song `s3`.

<details><summary>Answer</summary>

```javascript
db.playlists.drop();
db.playlists.insertOne({ _id: 1, owner: "Neha", songs: ["s1", "s2"], tags: ["chill"] });
db.playlists.updateOne({ _id: 1 }, { $push: { songs: { $each: ["s3", "s4", "s5"], $slice: -4 } } });
db.playlists.updateOne({ _id: 1 }, { $addToSet: { tags: { $each: ["chill", "focus"] } } });
db.playlists.updateOne({ _id: 1 }, { $pull: { songs: "s3" } });
printjson(db.playlists.findOne({ _id: 1 }, { _id: 0, songs: 1, tags: 1 }));
// result: { songs: [ 's2', 's4', 's5' ], tags: [ 'chill', 'focus' ] }
```
After the push the array was `s2 s3 s4 s5` (`$slice: -4` keeps the last 4). `$addToSet` skipped `chill` because it was already there.
</details>

#### Exercise 14: Positional `$` update
In order 101, add 2 to the quantity of the item with sku `BOOK`.

<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertOne({ _id: 101, customer: "Karan", items: [
  { sku: "PEN", qty: 2 }, { sku: "BOOK", qty: 1 }
] });
db.orders.updateOne({ _id: 101, "items.sku": "BOOK" }, { $inc: { "items.$.qty": 2 } });
printjson(db.orders.findOne({ _id: 101 }).items);
// result: [ { sku: 'PEN', qty: 2 }, { sku: 'BOOK', qty: 3 } ]
```
`$` means "the **first** element that matched the array part of the filter". The array field must be in the filter.
</details>

#### Exercise 15: `arrayFilters` — update many elements
Give 5 grace marks to **every** student in the class who has less than 40.

<details><summary>Answer</summary>

```javascript
db.classes.drop();
db.classes.insertOne({ _id: 1, name: "DBMS", students: [
  { name: "Asha", marks: 35 }, { name: "Ravi", marks: 80 }, { name: "Neha", marks: 38 }
] });
db.classes.updateOne(
  { _id: 1 },
  { $inc: { "students.$[low].marks": 5 } },
  { arrayFilters: [ { "low.marks": { $lt: 40 } } ] }
);
printjson(db.classes.findOne({ _id: 1 }).students);
// result: [ { name: 'Asha', marks: 40 }, { name: 'Ravi', marks: 80 }, { name: 'Neha', marks: 43 } ]
```
| Placeholder | Updates |
|---|---|
| `$` | the first matching element |
| `$[]` | **all** elements |
| `$[name]` + `arrayFilters` | all elements that pass the filter |
</details>

#### Exercise 16: `$match` → `$group` → `$sort`
Total **paid** sales and number of orders per city, biggest city first.

<details><summary>Answer</summary>

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, city: "Pune",   amount: 1200, status: "paid" },
  { _id: 2, city: "Delhi",  amount: 800,  status: "paid" },
  { _id: 3, city: "Pune",   amount: 300,  status: "paid" },
  { _id: 4, city: "Delhi",  amount: 5000, status: "refunded" },
  { _id: 5, city: "Mumbai", amount: 950,  status: "paid" }
]);
printjson(db.sales.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$city", total: { $sum: "$amount" }, orders: { $sum: 1 } } },
  { $sort: { total: -1 } }
]).toArray());
// result: [ { _id: 'Pune', total: 1500, orders: 2 }, { _id: 'Mumbai', total: 950, orders: 1 }, { _id: 'Delhi', total: 800, orders: 1 } ]
```
Put `$match` **first** so fewer documents flow through the pipeline and an index can be used. SQL: `SELECT city, SUM(amount), COUNT(*) FROM sales WHERE status='paid' GROUP BY city ORDER BY 2 DESC`.
</details>

#### Exercise 17: Average, min, max per group
For each department show the average (rounded), lowest and highest salary.

<details><summary>Answer</summary>

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  dept: "IT", salary: 70000 },
  { _id: 2, name: "Ravi",  dept: "IT", salary: 52000 },
  { _id: 3, name: "Neha",  dept: "HR", salary: 48000 },
  { _id: 4, name: "Karan", dept: "IT", salary: 61000 },
  { _id: 5, name: "Meera", dept: "HR", salary: 45500 }
]);
printjson(db.employees.aggregate([
  { $group: { _id: "$dept",
      avgSalary: { $avg: "$salary" }, minSalary: { $min: "$salary" }, maxSalary: { $max: "$salary" } } },
  { $set: { avgSalary: { $round: ["$avgSalary", 0] } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'HR', avgSalary: 46750, minSalary: 45500, maxSalary: 48000 }, { _id: 'IT', avgSalary: 61000, minSalary: 52000, maxSalary: 70000 } ]
```
`$set` in a pipeline is the same as `$addFields`.
</details>

#### Exercise 18: `$unwind` and count per tag
Blog posts have a `tags` array. Count how many posts use each tag.

<details><summary>Answer</summary>

```javascript
db.posts.drop();
db.posts.insertMany([
  { _id: 1, title: "Intro",   tags: ["mongodb", "nosql"] },
  { _id: 2, title: "Indexes", tags: ["mongodb", "performance"] },
  { _id: 3, title: "Joins",   tags: ["sql", "mongodb", "nosql"] }
]);
printjson(db.posts.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", posts: { $sum: 1 } } },
  { $sort: { posts: -1, _id: 1 } }
]).toArray());
// result: [ { _id: 'mongodb', posts: 3 }, { _id: 'nosql', posts: 2 }, { _id: 'performance', posts: 1 }, { _id: 'sql', posts: 1 } ]
```
`$unwind` turns 1 document with an array of 3 into 3 documents with one value each. The second sort key (`_id`) makes ties come out in a fixed order.
</details>

#### Exercise 19: Date range and group by month
Show revenue and order count per month for Q1 2026.

<details><summary>Answer</summary>

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, placedAt: ISODate("2026-01-05"), amount: 400 },
  { _id: 2, placedAt: ISODate("2026-01-20"), amount: 600 },
  { _id: 3, placedAt: ISODate("2026-02-11"), amount: 250 },
  { _id: 4, placedAt: ISODate("2026-03-02"), amount: 900 },
  { _id: 5, placedAt: ISODate("2026-03-28"), amount: 100 }
]);
printjson(db.orders.aggregate([
  { $match: { placedAt: { $gte: ISODate("2026-01-01"), $lt: ISODate("2026-04-01") } } },
  { $group: { _id: { $dateToString: { format: "%Y-%m", date: "$placedAt" } },
              revenue: { $sum: "$amount" }, orders: { $sum: 1 } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: '2026-01', revenue: 1000, orders: 2 }, { _id: '2026-02', revenue: 250, orders: 1 }, { _id: '2026-03', revenue: 1000, orders: 2 } ]
```
Use `$gte` start and `$lt` **next** start for ranges. Then you never miss the last day's evening orders.
</details>

#### Exercise 20: Computed fields with `$cond` and `$switch`
Add `total = theory + practical`, then show PASS/FAIL (pass mark 40) and a grade (A ≥ 80, B ≥ 60, else C).

<details><summary>Answer</summary>

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  theory: 60, practical: 28 },
  { _id: 2, name: "Ravi",  theory: 25, practical: 10 },
  { _id: 3, name: "Neha",  theory: 48, practical: 30 }
]);
printjson(db.students.aggregate([
  { $addFields: { total: { $add: ["$theory", "$practical"] } } },
  { $project: { _id: 0, name: 1, total: 1,
      result: { $cond: { if: { $gte: ["$total", 40] }, then: "PASS", else: "FAIL" } },
      grade: { $switch: { branches: [
        { case: { $gte: ["$total", 80] }, then: "A" },
        { case: { $gte: ["$total", 60] }, then: "B" } ], default: "C" } } } }
]).toArray());
// result: [ { name: 'Asha', total: 88, result: 'PASS', grade: 'A' }, { name: 'Ravi', total: 35, result: 'FAIL', grade: 'C' }, { name: 'Neha', total: 78, result: 'PASS', grade: 'B' } ]
```
`$cond` = SQL `CASE WHEN ... ELSE`. `$switch` = a `CASE` with many `WHEN`s.
</details>

### Level 3 — Hard (`$lookup`, indexes, validation, transactions)

#### Exercise 21: Basic `$lookup` (join)
Show each order with the customer's name and city.

<details><summary>Answer</summary>

```javascript
db.customers.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha", city: "Pune" },
  { _id: "C2", name: "Ravi", city: "Delhi" },
  { _id: "C3", name: "Neha", city: "Mumbai" }
]);
db.orders.insertMany([
  { _id: 1, customerId: "C1", amount: 500 },
  { _id: 2, customerId: "C2", amount: 1200 },
  { _id: 3, customerId: "C1", amount: 300 }
]);
printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customerId", foreignField: "_id", as: "customer" } },
  { $unwind: "$customer" },
  { $project: { _id: 1, amount: 1, name: "$customer.name", city: "$customer.city" } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 1, amount: 500, name: 'Asha', city: 'Pune' }, { _id: 2, amount: 1200, name: 'Ravi', city: 'Delhi' }, { _id: 3, amount: 300, name: 'Asha', city: 'Pune' } ]
```
`$lookup` always produces an **array** (`customer`). `$unwind` turns it into a single object. Without `preserveNullAndEmptyArrays: true`, `$unwind` drops orders that found no customer — this is like an **INNER JOIN**.
</details>

#### Exercise 22: Customers with no orders
Find customers who have **never** ordered. Solve it two ways.

<details><summary>Answer</summary>

```javascript
db.customers.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha" }, { _id: "C2", name: "Ravi" },
  { _id: "C3", name: "Neha" }, { _id: "C4", name: "Karan" }
]);
db.orders.insertMany([
  { _id: 1, customerId: "C1", amount: 500 },
  { _id: 2, customerId: "C3", amount: 700 }
]);
// Way 1: $lookup, then keep customers whose orders array is empty (an anti-join)
printjson(db.customers.aggregate([
  { $lookup: { from: "orders", localField: "_id", foreignField: "customerId", as: "orders" } },
  { $match: { orders: { $size: 0 } } },
  { $sort: { _id: 1 } },
  { $project: { _id: 0, name: 1 } }
]).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
// Way 2: distinct + $nin
const buyers = db.orders.distinct("customerId");
printjson(db.customers.find({ _id: { $nin: buyers } }, { _id: 0, name: 1 }).sort({ _id: 1 }).toArray());
// result: [ { name: 'Ravi' }, { name: 'Karan' } ]
```
Way 2 is two round trips and `distinct` must fit in 16 MB. Way 1 is one query and scales better; index `orders.customerId` for it.
</details>

#### Exercise 23: `$lookup` with a pipeline
For each customer, list only their orders of **1000 or more**, biggest first.

<details><summary>Answer</summary>

```javascript
db.customers.drop(); db.orders.drop();
db.customers.insertMany([ { _id: "C1", name: "Asha" }, { _id: "C2", name: "Ravi" } ]);
db.orders.insertMany([
  { _id: 1, customerId: "C1", amount: 500 },
  { _id: 2, customerId: "C1", amount: 2500 },
  { _id: 3, customerId: "C1", amount: 1800 },
  { _id: 4, customerId: "C2", amount: 900 }
]);
printjson(db.customers.aggregate([
  { $lookup: {
      from: "orders",
      let: { cid: "$_id" },
      pipeline: [
        { $match: { $expr: { $and: [ { $eq: ["$customerId", "$$cid"] }, { $gte: ["$amount", 1000] } ] } } },
        { $sort: { amount: -1 } },
        { $project: { _id: 1, amount: 1 } }
      ],
      as: "bigOrders" } },
  { $project: { _id: 0, name: 1, bigOrders: 1 } }
]).toArray());
// result: [ { name: 'Asha', bigOrders: [ { _id: 2, amount: 2500 }, { _id: 3, amount: 1800 } ] }, { name: 'Ravi', bigOrders: [] } ]
```
`let` copies fields from the outer document into variables (`$$cid`). Inside the sub-pipeline you compare them with `$expr`.
</details>

#### Exercise 24: `$facet` with `$sortByCount` and `$bucket`
In **one** query, return (a) product count per category and (b) product count per price band: 0–99, 100–999, 1000–4999.

<details><summary>Answer</summary>

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      category: "stationery",  price: 20 },
  { _id: 2, name: "Notebook", category: "stationery",  price: 80 },
  { _id: 3, name: "Mouse",    category: "electronics", price: 650 },
  { _id: 4, name: "Keyboard", category: "electronics", price: 1500 },
  { _id: 5, name: "Bag",      category: "travel",      price: 1200 }
]);
printjson(db.products.aggregate([
  { $facet: {
      byCategory: [ { $sortByCount: "$category" }, { $sort: { count: -1, _id: 1 } } ],
      byPrice: [ { $bucket: { groupBy: "$price", boundaries: [0, 100, 1000, 5000],
                              default: "other", output: { count: { $sum: 1 } } } } ]
  } }
]).toArray());
// result: [ { byCategory: [ { _id: 'electronics', count: 2 }, { _id: 'stationery', count: 2 }, { _id: 'travel', count: 1 } ], byPrice: [ { _id: 0, count: 2 }, { _id: 100, count: 1 }, { _id: 1000, count: 2 } ] } ]
```
`$facet` runs several sub-pipelines on the **same input** — handy for search pages with filters on the side. Each bucket `_id` is its **lower** boundary.
</details>

#### Exercise 25: Top N per group
Show the **top 2 earners** in each department.

<details><summary>Answer</summary>

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  dept: "IT", salary: 70000 },
  { _id: 2, name: "Ravi",  dept: "IT", salary: 52000 },
  { _id: 3, name: "Neha",  dept: "HR", salary: 48000 },
  { _id: 4, name: "Karan", dept: "IT", salary: 61000 },
  { _id: 5, name: "Meera", dept: "HR", salary: 45500 }
]);
printjson(db.employees.aggregate([
  { $group: { _id: "$dept",
      top: { $topN: { n: 2, sortBy: { salary: -1 }, output: { name: "$name", salary: "$salary" } } } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'HR', top: [ { name: 'Neha', salary: 48000 }, { name: 'Meera', salary: 45500 } ] }, { _id: 'IT', top: [ { name: 'Asha', salary: 70000 }, { name: 'Karan', salary: 61000 } ] } ]
```
Older way (still fine): `$sort` by salary, then `$group` with `$push`, then `$slice` the array. For only the single top person use `$top` or `$first` after a sort.
</details>

#### Exercise 26: Prove an index helps, with `explain()`
Insert 1000 students. Look up roll `R500` before and after creating an index on `roll`. Print the scan type and how many documents were examined.

<details><summary>Answer</summary>

```javascript
db.students.drop();
const docs = [];
for (let i = 1; i <= 1000; i++) docs.push({ _id: i, roll: "R" + i, city: i % 2 ? "Pune" : "Delhi", marks: i % 100 });
db.students.insertMany(docs);
// helper: walk down to the scan stage (COLLSCAN or IXSCAN) of the winning plan
function scanStage(plan) { while (plan.inputStage) plan = plan.inputStage; return plan.stage; }
let ex = db.students.find({ roll: "R500" }).explain("executionStats");
print("before:", scanStage(ex.queryPlanner.winningPlan), ex.executionStats.totalDocsExamined);
// result: before: COLLSCAN 1000
db.students.createIndex({ roll: 1 });
ex = db.students.find({ roll: "R500" }).explain("executionStats");
print("after: ", scanStage(ex.queryPlanner.winningPlan), ex.executionStats.totalDocsExamined);
// result: after:  IXSCAN 1
```
What to read in `explain("executionStats")`:

| Field | Good sign |
|---|---|
| `winningPlan` stage | `IXSCAN` (index) instead of `COLLSCAN` (full scan) |
| `totalKeysExamined` | close to `nReturned` |
| `totalDocsExamined` | close to `nReturned` (0 for a covered query) |
| a `SORT` stage | absent — the index gave the order for free |
</details>

#### Exercise 27: Compound index (ESR rule) and a covered query
Find Pune students with marks ≥ 95, sorted by marks descending, returning only `city` and `marks`. Build an index so that **no documents** need to be read.

<details><summary>Answer</summary>

```javascript
db.students.drop();
const docs = [];
for (let i = 1; i <= 1000; i++) docs.push({ _id: i, city: i % 2 ? "Pune" : "Delhi", marks: i % 100, name: "S" + i });
db.students.insertMany(docs);
// ESR: Equality field first (city), then the Sort / Range field (marks)
db.students.createIndex({ city: 1, marks: -1 });
// Covered: filter and projection use only indexed fields, and _id is excluded
const ex = db.students.find({ city: "Pune", marks: { $gte: 95 } }, { _id: 0, city: 1, marks: 1 })
  .sort({ marks: -1 }).explain("executionStats");
const s = ex.executionStats;
print("returned:", s.nReturned, "keysExamined:", s.totalKeysExamined, "docsExamined:", s.totalDocsExamined);
// result: returned: 30 keysExamined: 30 docsExamined: 0
```
**ESR rule** for compound indexes: **E**quality fields → **S**ort fields → **R**ange fields. `docsExamined: 0` means the answer came from the index only (a **covered query**).
</details>

#### Exercise 28: Unique index and the duplicate key error
Make `email` unique. Try to insert the same email twice and catch the error.

<details><summary>Answer</summary>

```javascript
db.accounts.drop();
db.accounts.createIndex({ email: 1 }, { unique: true });
db.accounts.insertOne({ _id: 1, email: "asha@example.com" });
try {
  db.accounts.insertOne({ _id: 2, email: "asha@example.com" });
} catch (e) {
  print("code:", e.code);
}
// result: code: 11000
print(db.accounts.countDocuments());
// result: 1
```
Error code **11000** = duplicate key. Apps catch this code to show "email already registered" (the project in section 13 does exactly this).
</details>

#### Exercise 29: Schema validation with `$jsonSchema`
Create a `courses` collection where `title` (string, 3+ chars) and `fee` (number ≥ 0) are required, and `level` must be `beginner` or `advanced`. Show a good insert and a rejected insert.

<details><summary>Answer</summary>

```javascript
db.courses.drop();
db.createCollection("courses", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: ["title", "fee"],
    properties: {
      title: { bsonType: "string", minLength: 3 },
      fee:   { bsonType: ["int", "double"], minimum: 0 },
      level: { enum: ["beginner", "advanced"] }
    }
  } },
  validationAction: "error"
});
db.courses.insertOne({ _id: 1, title: "MongoDB Basics", fee: 999, level: "beginner" });
try {
  db.courses.insertOne({ _id: 2, title: "DB", fee: -5 });
} catch (e) {
  print("code:", e.code, e.errmsg);
}
// result: code: 121 Document failed validation
print(db.courses.countDocuments());
// result: 1
```
| Option | Values | Meaning |
|---|---|---|
| `validationAction` | `error` (default) / `warn` | reject the write, or only log a warning |
| `validationLevel` | `strict` (default) / `moderate` | check all writes, or skip updates to documents that were already invalid |

To add rules to an **existing** collection use `db.runCommand({ collMod: "courses", validator: {...} })`.
</details>

#### Exercise 30: Transfer money in a transaction
Move money between two wallets. If the sender does not have enough, **nothing** must change.

<details><summary>Answer</summary>

```javascript
// replset
db.wallets.drop();
db.wallets.insertMany([ { _id: "Asha", balance: 1000 }, { _id: "Ravi", balance: 200 } ]);

function transfer(from, to, amount) {
  const session = db.getMongo().startSession();
  const w = session.getDatabase(db.getName()).wallets;
  try {
    session.withTransaction(() => {
      const r = w.updateOne({ _id: from, balance: { $gte: amount } }, { $inc: { balance: -amount } });
      if (r.modifiedCount !== 1) throw new Error("Not enough balance");
      w.updateOne({ _id: to }, { $inc: { balance: amount } });
    });
    print("transfer", amount, "ok");
  } catch (e) {
    print("transfer", amount, "failed:", e.message);
  } finally {
    session.endSession();
  }
}
transfer("Asha", "Ravi", 300);
// result: transfer 300 ok
transfer("Asha", "Ravi", 5000);
// result: transfer 5000 failed: Not enough balance
printjson(db.wallets.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'Asha', balance: 700 }, { _id: 'Ravi', balance: 500 } ]
```
Steps:
1. Start a **session**.
2. Get the collection **through the session** (`session.getDatabase(...)`), so every write belongs to the transaction.
3. `withTransaction` commits if the function finishes, **aborts** if it throws, and **retries** on temporary errors.
4. Always `endSession()`.

The `balance: { $gte: amount }` filter is a guard: the debit only happens when there is enough money. Transactions need a **replica set** or a sharded cluster.
</details>

## ===== Part 2: Interview Questions =====
Short answers. Say them in your own words in an interview.

### A. Basics (1–7)

**1. What is MongoDB?**
An open-source **document database** (NoSQL). It stores data as JSON-like documents inside collections, has a flexible schema, and scales out with replication and sharding.

**2. Document vs collection vs database?**
A **document** is one record (like a row). A **collection** is a group of documents (like a table). A **database** holds collections. A single server can host many databases.

**3. What is BSON and why not plain JSON?**
**BSON** is binary JSON. It is fast to scan, stores lengths so the server can skip fields, and has more types than JSON: `ObjectId`, `Date`, `Decimal128`, `int32/int64`, binary data.

**4. What is `_id` and what is inside an ObjectId?**
`_id` is the required, unique primary key of every document; it is indexed automatically. If you do not give one, the driver creates an **ObjectId**: 12 bytes = 4-byte timestamp + 5-byte random value + 3-byte counter. So ObjectIds roughly sort by creation time.

**5. How is MongoDB different from a relational database?**
| | Relational | MongoDB |
|---|---|---|
| Unit | row in a table | document in a collection |
| Schema | fixed, set first | flexible, optional validation |
| Related data | separate tables + JOIN | often **embedded**; `$lookup` when needed |
| Scaling | mostly vertical | horizontal via **sharding** |
| Transactions | always | single-document atomic; multi-document since 4.0 |

**6. Maximum document size?**
**16 MB**. For bigger files use **GridFS**, which splits a file into chunks (255 KB by default).

**7. When should you NOT pick MongoDB?**
When data is highly relational with many joins across entities, when you need complex multi-row transactions on every request, or when a strict, stable schema with heavy reporting SQL fits better.

### B. CRUD and queries (8–13)

**8. `insertOne` vs `insertMany`?** One document vs an array. `insertMany` is **ordered** by default — it stops at the first error. With `{ ordered: false }` it continues and reports all errors.

**9. `updateOne` vs `replaceOne`?** `updateOne` changes fields with operators (`$set`, `$inc` ...). `replaceOne` swaps the **whole** document (except `_id`) for a new one.

**10. What is an upsert?** An update with `{ upsert: true }`: update the match if it exists, **insert** a new document if not.

**11. `find()` vs `findOne()`?** `find()` returns a **cursor** over all matches. `findOne()` returns the first document or `null`.

**12. What is projection?** Choosing which fields come back: `{ name: 1, _id: 0 }`. You cannot mix include (1) and exclude (0) except for `_id`.

**13. How do you paginate?** Simple: `sort().skip(n).limit(k)`. It gets slow for big `skip`. Better: **range (keyset) pagination** — remember the last `_id` and query `{ _id: { $gt: lastId } }` with `limit`.

### C. Indexes (14–19)

**14. Why indexes and what is their cost?** They turn a full collection scan into a quick B-tree lookup. Cost: extra disk/RAM and slower writes, because every insert/update must also update each index.

**15. Index types?** Single-field, **compound**, **multikey** (on arrays, automatic), **text**, **geospatial** (`2dsphere`), **hashed** (for sharding), **wildcard**, plus options: **unique**, **partial**, **sparse**, **TTL**.

**16. What is the ESR rule?** In a compound index put **E**quality fields first, then **S**ort fields, then **R**ange fields.

**17. What is a covered query?** One answered **only from the index**: all filter and returned fields are in the index and `_id` is excluded. `totalDocsExamined` is 0.

**18. What is a TTL index?** An index on a date field with `expireAfterSeconds`. A background job (about every 60 seconds) deletes expired documents — good for sessions, OTPs and logs.

**19. How do you find a slow query?** `explain("executionStats")` (look for `COLLSCAN`, high docs examined, an in-memory `SORT`), the **database profiler** (`db.setProfilingLevel(1, { slowms: 100 })`), slow-query lines in the log, and Atlas Performance Advisor.

### D. Aggregation (20–24)

**20. What is the aggregation pipeline?** A list of **stages**. Each stage transforms the documents and passes them on: `$match → $group → $sort → $project`, and so on.

**21. `$match` early — why?** It shrinks the data that later stages handle, and only a `$match`/`$sort` at the **start** can use an index.

**22. How do you join collections?** `$lookup` (left outer join). It adds an array field; follow it with `$unwind` if you want one object.

**23. What is `$unwind`?** It makes one output document for **each array element**.

**24. What happened to map-reduce?** It is **deprecated** since MongoDB 5.0. Use the aggregation pipeline (with `$group`, `$accumulator` or `$function` if you really need custom JavaScript).

### E. Data modeling (25–29)

**25. Embed or reference?** **Embed** when data is read together, is owned by the parent, and is bounded in size (address inside a user). **Reference** when it is shared, very large, grows without limit, or changes on its own.

**26. Why are unbounded arrays bad?** The document can hit 16 MB, updates get slower, and multikey indexes get huge. Use a separate collection or the **bucket** pattern.

**27. Name some schema design patterns.** **Bucket** (group time-series rows), **computed** (store totals), **subset** (keep the top N embedded), **extended reference** (copy a few fields of the parent), **outlier**, **schema versioning**, **polymorphic**.

**28. How do you enforce structure in a "schemaless" DB?** **Schema validation** with `$jsonSchema` (`validationAction: "error"`), plus an ODM like Mongoose in the app.

**29. What is a capped collection?** A fixed-size collection that keeps insertion order and overwrites the oldest documents when full. Good for small logs. For time-based data, **time-series collections** or TTL indexes are usually better today.

### F. Replication and sharding (30–35)

**30. What is a replica set?** A group of `mongod` servers with the same data: one **primary** takes writes, **secondaries** copy its **oplog**. If the primary fails, the members **elect** a new one, usually within seconds. Use at least 3 members.

**31. Write concern?** How many members must confirm a write: `w: 1`, `w: "majority"` (default since 5.0), plus `j: true` for journal-on-disk.

**32. Read preference vs read concern?** **Read preference** = **which member** to read from (`primary`, `secondaryPreferred`, `nearest` ...). **Read concern** = **how committed** the data must be (`local`, `majority`, `snapshot`, `linearizable`).

**33. What is sharding?** Splitting one collection across many **shards** by a **shard key**. A `mongos` router sends each query to the right shard; **config servers** store which key ranges live where.

**34. How do you choose a shard key?** High **cardinality**, even write distribution, and present in most queries (so they hit one shard). Avoid a key that always increases (like a timestamp) with ranged sharding, because all inserts hit one shard — use a **hashed** key or a compound key instead.

**35. Ranged vs hashed sharding?** **Ranged**: good for range queries, risk of hot spots. **Hashed**: spreads writes evenly, but a range query must ask every shard.

### G. Transactions, operations and security (36–40)

**36. Is MongoDB ACID?** Every **single-document** write is atomic. **Multi-document ACID transactions** exist since 4.0 (replica sets) and 4.2 (sharded). Keep them short; by default they abort after 60 seconds.

**37. What is the storage engine?** **WiredTiger** (default since 3.2, the only on-disk engine since MMAPv1 was removed in 4.2). It has document-level concurrency, compression and checkpoints + a journal for crash recovery.

**38. How do you back up MongoDB?** `mongodump` / `mongorestore` (logical, small DBs), file-system or cloud **snapshots**, or Atlas continuous backup with point-in-time restore.

**39. Basic security checklist?** Enable **authentication** (SCRAM) and **role-based access control**, give least-privilege roles, bind only to private IPs and use a firewall, turn on **TLS**, encrypt at rest, enable auditing (Enterprise/Atlas), keep secrets out of code.

**40. What are change streams?** A way to **subscribe** to inserts/updates/deletes on a collection, database or deployment (`watch()`). They read the oplog, need a replica set, and can **resume** after a disconnect with a resume token. Used for real-time features, cache invalidation and syncing to search.

## ===== Part 3: Cheat Sheet =====

### mongosh basics
```javascript
// no-run
mongosh "mongodb://127.0.0.1:27017"          // connect (run from a terminal)
show dbs                                       // list databases
use shop                                       // switch / create database
show collections                               // list collections in current db
db                                             // name of current db
db.orders.help()                               // methods on a collection
cls                                            // clear screen
exit                                           // leave mongosh
load("script.js")                              // run a file inside mongosh
```

### CRUD at a glance
```javascript
// no-run
// CREATE
db.c.insertOne({ name: "Asha" })
db.c.insertMany([{ ... }, { ... }], { ordered: false })
// READ
db.c.find(filter, projection).sort({ f: 1 }).skip(10).limit(5)
db.c.findOne(filter)
db.c.countDocuments(filter)        // exact
db.c.estimatedDocumentCount()      // fast, from metadata
db.c.distinct("city", filter)
// UPDATE
db.c.updateOne(filter, { $set: { ... } }, { upsert: true })
db.c.updateMany(filter, { $inc: { n: 1 } })
db.c.replaceOne(filter, newDoc)
db.c.findOneAndUpdate(filter, update, { returnDocument: "after" })
// DELETE
db.c.deleteOne(filter)
db.c.deleteMany(filter)
db.c.findOneAndDelete(filter)
// BULK
db.c.bulkWrite([ { insertOne: { document: {...} } }, { updateOne: { filter: {...}, update: {...} } } ])
// Removed/legacy in current mongosh -> use the methods above:
// insert(), update(), remove(), save(), count()
```

### Query operators
| Group | Operators | Example |
|---|---|---|
| Comparison | `$eq $ne $gt $gte $lt $lte $in $nin` | `{ marks: { $gte: 60, $lt: 80 } }` |
| Logical | `$and $or $nor $not` | `{ $or: [ { a: 1 }, { b: 2 } ] }` |
| Element | `$exists $type` | `{ phone: { $exists: false } }` |
| Evaluation | `$regex $expr $mod $jsonSchema $text` | `{ $expr: { $gt: ["$spent", "$budget"] } }` |
| Array | `$all $elemMatch $size` | `{ tags: { $all: ["a", "b"] } }` |
| Geo | `$near $geoWithin $geoIntersects` | needs a `2dsphere` index |

### Update operators
| Group | Operators | Example |
|---|---|---|
| Field | `$set $unset $inc $mul $rename $min $max $currentDate $setOnInsert` | `{ $inc: { stock: -1 } }` |
| Array | `$push $addToSet $pop $pull $pullAll` | `{ $push: { log: { $each: [...], $slice: -10 } } }` |
| Array position | `$` / `$[]` / `$[id]` + `arrayFilters` | `{ $set: { "items.$.qty": 3 } }` |

### Aggregation stages
| Stage | Does | SQL idea |
|---|---|---|
| `$match` | filter | `WHERE` / `HAVING` |
| `$project` / `$set` / `$addFields` / `$unset` | shape fields | `SELECT` list |
| `$group` | group + accumulators (`$sum $avg $min $max $push $addToSet $first $last $topN`) | `GROUP BY` |
| `$sort`, `$limit`, `$skip` | order and page | `ORDER BY`, `LIMIT`, `OFFSET` |
| `$count` | count documents | `COUNT(*)` |
| `$unwind` | one doc per array element | — |
| `$lookup` | join another collection | `LEFT JOIN` |
| `$facet` | several pipelines at once | several queries |
| `$bucket`, `$bucketAuto`, `$sortByCount` | histograms and counts | `CASE` + `GROUP BY` |
| `$unionWith` | append another collection | `UNION ALL` |
| `$out`, `$merge` | write result to a collection | `CREATE TABLE AS` / `MERGE` |
| `$setWindowFields` | running totals, ranks | window functions `OVER()` |

### Indexes
```javascript
// no-run
db.c.createIndex({ email: 1 }, { unique: true })                 // unique
db.c.createIndex({ city: 1, marks: -1 })                         // compound (ESR)
db.c.createIndex({ tags: 1 })                                    // multikey (array field)
db.c.createIndex({ title: "text", body: "text" })                // text search
db.c.createIndex({ location: "2dsphere" })                       // geo
db.c.createIndex({ userId: "hashed" })                           // hashed
db.c.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }) // TTL
db.c.createIndex({ email: 1 }, { partialFilterExpression: { active: true } }) // partial
db.c.getIndexes()
db.c.dropIndex("email_1")
db.c.find({ ... }).explain("executionStats")
db.c.find({ ... }).hint({ city: 1, marks: -1 })                  // force an index
```

### Admin commands (runnable check)
This block uses only safe, read-only admin helpers plus its own collection.

```javascript
db.notes.drop();
db.notes.insertMany([{ _id: 1, t: "a" }, { _id: 2, t: "b" }]);
db.notes.createIndex({ t: 1 });
printjson(db.notes.getIndexes().map(i => i.name));
// result: [ '_id_', 't_1' ]
print(db.notes.estimatedDocumentCount());
// result: 2
const cs = db.notes.aggregate([{ $collStats: { storageStats: {} } }]).toArray()[0];
print(cs.storageStats.count);                // collection statistics
// result: 2
print(typeof db.stats().dataSize);           // database statistics
// result: number
print(db.version().split(".")[0]);           // server major version
// result: 9
print(db.serverStatus().ok);                 // server health
// result: 1
db.notes.dropIndex("t_1");
printjson(db.notes.getIndexes().map(i => i.name));
// result: [ '_id_' ]
```

Other admin commands (need extra rights or a replica set / cluster):
```javascript
// no-run
db.currentOp({ secs_running: { $gt: 5 } })   // long-running operations
db.killOp(opId)                              // stop one
db.setProfilingLevel(1, { slowms: 100 })     // log slow queries to system.profile
db.system.profile.find().sort({ ts: -1 }).limit(5)
rs.status()   rs.conf()   rs.stepDown()       // replica set
sh.status()   sh.shardCollection("shop.orders", { customerId: "hashed" })  // sharding
db.createUser({ user: "app", pwd: passwordPrompt(), roles: [{ role: "readWrite", db: "shop" }] })
db.getUsers()   db.dropUser("app")
db.runCommand({ collMod: "orders", validator: { ... } })
db.c.renameCollection("c_old")
db.dropDatabase()
```

Shell tools:
```bash
mongodump   --uri="mongodb://127.0.0.1:27017" --db=shop --out=./backup
mongorestore --uri="mongodb://127.0.0.1:27017" ./backup
mongoexport --uri="mongodb://127.0.0.1:27017/shop" --collection=orders --type=json --out=orders.json
mongoimport --uri="mongodb://127.0.0.1:27017/shop" --collection=orders --file=orders.json
```

### SQL ↔ MongoDB
| SQL | MongoDB |
|---|---|
| database / table / row / column | database / collection / document / field |
| `CREATE TABLE t (...)` | `db.createCollection("t")` (or just insert) |
| `INSERT INTO t VALUES (...)` | `db.t.insertOne({...})` |
| `SELECT * FROM t` | `db.t.find()` |
| `SELECT a, b FROM t WHERE x = 1` | `db.t.find({ x: 1 }, { a: 1, b: 1 })` |
| `WHERE x > 5 AND y = 'A'` | `{ x: { $gt: 5 }, y: "A" }` |
| `WHERE x = 1 OR y = 2` | `{ $or: [ { x: 1 }, { y: 2 } ] }` |
| `WHERE x IN (1, 2)` | `{ x: { $in: [1, 2] } }` |
| `WHERE name LIKE 'A%'` | `{ name: /^A/ }` |
| `WHERE x IS NULL` | `{ x: null }` |
| `ORDER BY x DESC LIMIT 10 OFFSET 20` | `.sort({ x: -1 }).skip(20).limit(10)` |
| `SELECT COUNT(*) FROM t WHERE ...` | `db.t.countDocuments({...})` |
| `SELECT DISTINCT city FROM t` | `db.t.distinct("city")` |
| `GROUP BY city` + `SUM(amount)` | `$group: { _id: "$city", total: { $sum: "$amount" } }` |
| `HAVING SUM(amount) > 100` | `$match` after `$group` |
| `LEFT JOIN b ON a.id = b.a_id` | `$lookup` |
| `UPDATE t SET x = 1 WHERE ...` | `db.t.updateMany({...}, { $set: { x: 1 } })` |
| `DELETE FROM t WHERE ...` | `db.t.deleteMany({...})` |
| `ALTER TABLE ADD COLUMN` | not needed; or `updateMany({}, { $set: { newField: default } })` |
| `CREATE INDEX i ON t(a, b)` | `db.t.createIndex({ a: 1, b: 1 })` |
| `PRIMARY KEY` | `_id` |
| `UNIQUE` | `createIndex(..., { unique: true })` |
| `CHECK` / `NOT NULL` | `$jsonSchema` validator |
| `BEGIN ... COMMIT` | `session.withTransaction(...)` |
| `EXPLAIN` | `.explain("executionStats")` |

### One line to remember
Practise CRUD → operators → arrays → aggregation → `$lookup` → indexes with `explain()`, and in interviews always connect your answer to a **trade-off** (embed vs reference, index speed vs write cost, ranged vs hashed).

**Practice question 1:** Your query `find({ status: "paid" }).sort({ createdAt: -1 })` shows a `SORT` stage in `explain()`. Which index removes it?
<details><summary>Answer</summary>

`db.orders.createIndex({ status: 1, createdAt: -1 })`. Equality field (`status`) first, then the sort field. The index already holds the documents in the right order, so no in-memory sort is needed.
</details>

**Practice question 2:** Why does `{ "tests.subject": "math", "tests.score": { $gt: 90 } }` return too many documents?
<details><summary>Answer</summary>

Each condition can be satisfied by a **different** array element. Use `{ tests: { $elemMatch: { subject: "math", score: { $gt: 90 } } } }` so both apply to the same element.
</details>

**Practice question 3:** What is the MongoDB version of `SELECT city, COUNT(*) FROM users GROUP BY city HAVING COUNT(*) > 10`?
<details><summary>Answer</summary>

```javascript
// no-run
db.users.aggregate([
  { $group: { _id: "$city", n: { $sum: 1 } } },
  { $match: { n: { $gt: 10 } } }
])
```
A `$match` **after** `$group` acts as `HAVING`.
</details>
