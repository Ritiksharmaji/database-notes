# Part 1: Exercises
> Part of **MongoDB Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks MongoDB tutorial, section 12). Notes are in my own words.


## Level 1 — Easy (CRUD and basic operators)

### Exercise 1: Insert many and count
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

### Exercise 2: Filter, project, sort, limit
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

### Exercise 3: `$in` and `$nin`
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

### Exercise 4: Mixing AND and OR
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

### Exercise 5: `$set` and `$inc` in one update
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

### Exercise 6: `$mul` on many documents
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

### Exercise 7: `deleteOne` vs `deleteMany`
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

### Exercise 8: Upsert a page counter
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

### Exercise 9: Missing fields, `null` and `$type`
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

### Exercise 10: Regex and a cursor loop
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

## Level 2 — Medium (arrays and aggregation)

### Exercise 11: Querying arrays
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

### Exercise 12: `$elemMatch` on an array of objects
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

### Exercise 13: `$push` with `$each` + `$slice`, `$addToSet`, `$pull`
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

### Exercise 14: Positional `$` update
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

### Exercise 15: `arrayFilters` — update many elements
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

### Exercise 16: `$match` → `$group` → `$sort`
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

### Exercise 17: Average, min, max per group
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

### Exercise 18: `$unwind` and count per tag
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

### Exercise 19: Date range and group by month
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

### Exercise 20: Computed fields with `$cond` and `$switch`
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

## Level 3 — Hard (`$lookup`, indexes, validation, transactions)

### Exercise 21: Basic `$lookup` (join)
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

### Exercise 22: Customers with no orders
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

### Exercise 23: `$lookup` with a pipeline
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

### Exercise 24: `$facet` with `$sortByCount` and `$bucket`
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

### Exercise 25: Top N per group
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

### Exercise 26: Prove an index helps, with `explain()`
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

### Exercise 27: Compound index (ESR rule) and a covered query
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

### Exercise 28: Unique index and the duplicate key error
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

### Exercise 29: Schema validation with `$jsonSchema`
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

### Exercise 30: Transfer money in a transaction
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

---
[Section overview](README.md) · [Quick view](notes.md) | [Part 2: Interview Questions](02-part-2-interview-questions.md) →
