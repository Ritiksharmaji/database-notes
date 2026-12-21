# Aggregation
> Source topics: GeeksforGeeks MongoDB tutorial, section 7. Notes are in my own words.

**Aggregation** means taking many documents and producing a **summary** or a **reshaped result** from them: totals, averages, counts, top-N lists, joined data, reports. In MongoDB this work is done **inside the database server**, so the application receives only the final answer.

What this section covers:

| Topic | Main idea |
|---|---|
| Aggregation in MongoDB | the three ways to aggregate, and the pipeline basics |
| Update with an aggregation pipeline | `updateMany(filter, [ stages ])` to compute new values |
| Pipeline stages | `$addFields`, `$set`, `$unset`, `$project`, `$count`, `$unwind`, `$limit`, `$sort`, `$sortByCount`, `$skip` |
| `$limit` and pipeline limits | top-N, pagination, optimisation tips |
| Aggregation commands | `aggregate()`, `mapReduce()`, single-purpose methods, accumulators |
| `$out` | save the result into a collection |
| `count()` | the old count method, and what to use now |
| `$group` | group documents and compute per-group values |
| `$lookup` | left outer join with another collection |
| `$first` | first value in each group |
| Map-Reduce | the old JavaScript way, and its pipeline replacement |
| Extra stages (my addition) | `$facet`, `$bucket`, `$merge`, `$setWindowFields`, more `$unwind` / `$project` / `$addFields` |
| Mini project (my addition) | a small sales-analytics report |

## ===== The pipeline picture =====
Before the details, here is the main idea in one diagram. Documents flow from the collection through the **stages** in order. Each stage gets the **output of the stage before it**.

```
  collection: orders (many documents)
        |
        v
 +--------------+   keeps only matching docs        (like SQL WHERE)
 |   $match     |
 +--------------+
        |
        v
 +--------------+   one output doc per group key    (like SQL GROUP BY)
 |   $group     |   + accumulators: $sum, $avg ...
 +--------------+
        |
        v
 +--------------+   filter the groups               (like SQL HAVING)
 |   $match     |
 +--------------+
        |
        v
 +--------------+   order the groups                (like SQL ORDER BY)
 |   $sort      |
 +--------------+
        |
        v
 +--------------+   keep the first N                (like SQL LIMIT)
 |   $limit     |
 +--------------+
        |
        v
   result cursor  --> sent to the application
   (or saved with $out / $merge as the LAST stage)
```

### SQL ↔ aggregation stages (my addition)
| SQL clause | Aggregation stage | Note |
|---|---|---|
| `WHERE` | `$match` (before `$group`) | uses normal query operators like `$gt`, `$in` |
| `GROUP BY` | `$group` | the group key goes in `_id` |
| `COUNT(*)`, `SUM()`, `AVG()`, `MIN()`, `MAX()` | `$sum: 1`, `$sum`, `$avg`, `$min`, `$max` inside `$group` | called **accumulators** |
| `HAVING` | `$match` **after** `$group` | filters on the computed fields |
| `ORDER BY` | `$sort` | `1` = ascending, `-1` = descending |
| `LIMIT` / `OFFSET` | `$limit` / `$skip` | |
| `SELECT col1, col2` / `AS` | `$project`, `$addFields`, `$set` | also computes new fields |
| `JOIN` (`LEFT OUTER JOIN`) | `$lookup` | matches come back as an **array** |
| `SELECT DISTINCT` | `$group` with only `_id`, or `distinct()` | |
| `CREATE TABLE ... AS SELECT` | `$out` | replaces the target collection |
| `INSERT ... ON CONFLICT DO UPDATE` / `MERGE` | `$merge` | upsert results into a collection |
| window functions `OVER (...)` | `$setWindowFields` | running totals, ranks |

### One line to remember
A pipeline is a list of stages; each stage takes documents in and passes documents out to the next one.

## ===== Aggregation in MongoDB =====
**Aggregation** = sending documents through a series of **stages** that **filter**, **change**, **group** and **calculate**, so that the result is computed **inside the database**.

Why do it in the database?
- The work runs **step by step**, one stage after another.
- The calculation happens **on the server**, so the client (your app) does less work and less data travels over the network.
- You can **reshape** documents into exactly the form a report or dashboard needs.

### Ways to aggregate
MongoDB gives you more than one tool. You choose by how complex the analysis is.

| Approach | Methods | When to use |
|---|---|---|
| **Single-purpose aggregation** | `countDocuments()`, `estimatedDocumentCount()`, `distinct()` (and the old `count()`) | a quick count or a list of unique values |
| **Aggregation pipeline** | `db.collection.aggregate([...])` | almost everything else: grouping, joins, reports |
| **Map-Reduce** (old) | `db.collection.mapReduce(...)` | legacy code only; deprecated, see the Map-Reduce topic |

#### 1. Single-purpose aggregation
These are simple, ready-made methods. They do **not** use a pipeline.

| Method | What it returns |
|---|---|
| `count()` | number of documents. **Deprecated**, see the `count()` topic |
| `countDocuments(filter)` | **exact** number of documents that match a filter. The recommended replacement for `count()` |
| `estimatedDocumentCount()` | a **fast estimate** of all documents in the collection, read from collection metadata. It takes no filter |
| `distinct(field, filter)` | an array of the **unique values** of a field |

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha",  age: 28, city: "Pune" },
  { _id: 2, name: "Ravi",  age: 34, city: "Delhi" },
  { _id: 3, name: "Neha",  age: 22, city: "Pune" },
  { _id: 4, name: "Karan", age: 41, city: "Mumbai" }
]);

print(db.users.countDocuments({}));               // every document
// result: 4
print(db.users.countDocuments({ city: "Pune" })); // only Pune users
// result: 2
print(db.users.estimatedDocumentCount());         // fast, from metadata
// result: 4
printjson(db.users.distinct("city"));             // unique cities, sorted
// result: [ 'Delhi', 'Mumbai', 'Pune' ]
```

**Users per city.** A common first example is "how many users live in each city". Note: even though it is often shown next to the single-purpose methods, it is really a **pipeline** example, because it uses the `$group` stage.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha",  age: 28, city: "Pune" },
  { _id: 2, name: "Ravi",  age: 34, city: "Delhi" },
  { _id: 3, name: "Neha",  age: 22, city: "Pune" },
  { _id: 4, name: "Karan", age: 41, city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $group: { _id: "$city", totalUsers: { $sum: 1 } } },
  { $sort: { _id: 1 } }       // $group output has no fixed order, so sort it
]).toArray());
// result:
// [ { _id: 'Delhi',  totalUsers: 1 },
//   { _id: 'Mumbai', totalUsers: 1 },
//   { _id: 'Pune',   totalUsers: 2 } ]
```

> **Note:** for counting, use **`countDocuments()`**. It is accurate, accepts a filter, and replaces the deprecated `count()`.

#### 2. The aggregation pipeline
The **pipeline** is a multi-stage process. The output of one stage is the input of the next.

What the pipeline can do:
- **Filter** documents, the same way a normal query does (`$match`).
- **Transform** documents: add, remove, rename and compute fields.
- **Group** and **sort** documents.
- Run on **sharded collections**: each shard does its part, and the results are **merged**.

The three building blocks:

| Part | Meaning | Examples |
|---|---|---|
| **Stage** | one step of the pipeline. It filters, groups, sorts or reshapes | `$match`, `$group`, `$sort`, `$project` |
| **Expression** | computes a value or transforms a field | `"$price"`, `{ $multiply: ["$price", "$qty"] }` |
| **Accumulator** | collects values across the documents of a group | `$sum`, `$avg`, `$min`, `$max` |

General template:

```javascript
// no-run
db.collection.aggregate([
  { $group: { _id: "$<group_field>", <output_field>: { $sum: 1 } } }
]);
```

A field name with a **`$` in front** (`"$city"`) means "the value of this field in the current document". This is called a **field path**.

#### The five basic stages on one collection
Sample data used for each of the five stages:

| _id | name | age | email | city |
|---|---|---|---|---|
| 1 | Asha | 30 | asha@example.com | Pune |
| 2 | Ravi | 35 | ravi@example.com | Delhi |
| 3 | Neha | 25 | neha@example.com | Mumbai |

**1. `$group`** — group by city and compute the **average age** with `$avg`.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", age: 30, email: "asha@example.com", city: "Pune" },
  { _id: 2, name: "Ravi", age: 35, email: "ravi@example.com", city: "Delhi" },
  { _id: 3, name: "Neha", age: 25, email: "neha@example.com", city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $group: { _id: "$city", averageAge: { $avg: "$age" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Delhi', averageAge: 35 },
//   { _id: 'Mumbai', averageAge: 25 },
//   { _id: 'Pune', averageAge: 30 } ]
```

**2. `$project`** — choose which fields to show. `1` = include, `0` = exclude. Here we keep `name` and `city` and hide `_id`.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", age: 30, email: "asha@example.com", city: "Pune" },
  { _id: 2, name: "Ravi", age: 35, email: "ravi@example.com", city: "Delhi" },
  { _id: 3, name: "Neha", age: 25, email: "neha@example.com", city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $project: { _id: 0, name: 1, city: 1 } }
]).toArray());
// result:
// [ { name: 'Asha', city: 'Pune' },
//   { name: 'Ravi', city: 'Delhi' },
//   { name: 'Neha', city: 'Mumbai' } ]
```

**3. `$match`** — keep only documents that pass a condition. Here: age **greater than 30**.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", age: 30, email: "asha@example.com", city: "Pune" },
  { _id: 2, name: "Ravi", age: 35, email: "ravi@example.com", city: "Delhi" },
  { _id: 3, name: "Neha", age: 25, email: "neha@example.com", city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $match: { age: { $gt: 30 } } }
]).toArray());
// result:
// [ { _id: 2, name: 'Ravi', age: 35, email: 'ravi@example.com', city: 'Delhi' } ]
```

Asha is exactly 30, so `$gt: 30` does **not** include her. Use `$gte` to include 30.

**4. `$sort`** — order the documents. `{ age: 1 }` = youngest first.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", age: 30, email: "asha@example.com", city: "Pune" },
  { _id: 2, name: "Ravi", age: 35, email: "ravi@example.com", city: "Delhi" },
  { _id: 3, name: "Neha", age: 25, email: "neha@example.com", city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $sort: { age: 1 } },
  { $project: { _id: 0, name: 1, age: 1 } }
]).toArray());
// result:
// [ { name: 'Neha', age: 25 }, { name: 'Asha', age: 30 }, { name: 'Ravi', age: 35 } ]
```

**5. `$limit`** — pass on only the first N documents. Without a `$sort` before it, "first" means **natural order**, which is not guaranteed. So we sort by `_id` first.

```javascript
db.users.drop();
db.users.insertMany([
  { _id: 1, name: "Asha", age: 30, email: "asha@example.com", city: "Pune" },
  { _id: 2, name: "Ravi", age: 35, email: "ravi@example.com", city: "Delhi" },
  { _id: 3, name: "Neha", age: 25, email: "neha@example.com", city: "Mumbai" }
]);

printjson(db.users.aggregate([
  { $sort: { _id: 1 } },
  { $limit: 2 },
  { $project: { _id: 0, name: 1 } }
]).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]
```

### Using aggregation: the four steps
1. **Connect** to the MongoDB server (for example with `mongosh`).
2. **Pick the collection** you want to analyse, for example `students`.
3. **Write the pipeline**: an **array** of stage documents, for example one `$group` stage.
4. **Run** it with `db.<collection>.aggregate(pipeline)`.

Example: the **average grade of all students**. `_id: null` means "put **every** document into **one** group".

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  grade: 90 },
  { _id: 2, name: "Ravi",  grade: 80 },
  { _id: 3, name: "Neha",  grade: 85 },
  { _id: 4, name: "Karan", grade: 85 }
]);

const pipeline = [
  { $group: { _id: null, averageGrade: { $avg: "$grade" } } }
];
printjson(db.students.aggregate(pipeline).toArray());
// result: [ { _id: null, averageGrade: 85 } ]
```

### What affects aggregation speed
- **How complex** the pipeline is (number and type of stages).
- **How much data** goes through it.
- **Server hardware**: CPU, RAM, disk.
- **Indexes**: a `$match` or `$sort` at the **start** of the pipeline can use an index, which is much faster.

Points to keep in mind:
- The framework is built for **large data** and complex work.
- Good **query design** and **indexes** make it faster.
- **Server configuration** decides how well it scales.
- Results differ for every workload, so **measure** (for example with `explain()`) and tune. (`explain()` as the measuring tool is my addition.)

### One line to remember
Use `countDocuments()` / `distinct()` for quick answers, and `aggregate([...])` for everything with grouping, reshaping or joining.

## ===== Update with an Aggregation Pipeline =====
Normally an update uses operators like `$set: { field: value }` with a **fixed** value. Since **MongoDB 4.2**, the second argument of an update can also be an **array of pipeline stages**. Then the new value can be **calculated from the document's own fields**.

Why this is useful:
- The document is changed **in place**, using pipeline expressions.
- You do not need to read documents into your app, calculate, and write them back. Less code on the application side.
- More flexible updates, done in one round trip.

**Allowed stages inside an update pipeline** (only a small set):

| Stage | Use in an update |
|---|---|
| `$set` / `$addFields` | add or overwrite fields (these two are aliases) |
| `$project` | keep / drop fields |
| `$unset` | remove fields |
| `$replaceRoot` / `$replaceWith` | replace the whole document (`$replaceWith` is my addition) |

Stages that **change the number of documents** or need other documents are **not allowed**: `$group`, `$sort`, `$lookup`, `$match`, and so on.

```javascript
// no-run
// Deliberate error, run by hand on MongoDB 9.0:
db.employees.updateOne({}, [ { $group: { _id: null } } ]);
// MongoServerError: $group is not allowed to be used within an update
```

### Syntax
```javascript
// no-run
db.collection.updateMany(
  <filter>,
  [
    { $set: { <field>: <expression> } },
    ...more stages
  ]
);
```

| Part | Meaning |
|---|---|
| `<filter>` | which documents to update (`{}` = all) |
| `[ ... ]` | the **square brackets** make it a pipeline. Without them it is a normal update |
| `$set` | the stage that writes fields |
| `<field>` | the field to write |
| `<expression>` | an aggregation expression; it can read other fields with `"$field"` |

### Example: give everyone a 10% raise
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000, department: "HR",    status: "Senior" },
  { _id: 2, name: "Ravi",  salary: 45000, department: "Sales", status: "Junior" },
  { _id: 3, name: "Karan", salary: 75000, department: "IT",    status: "Senior" }
]);

const r = db.employees.updateMany(
  {},                                                        // all employees
  [ { $set: { salary: { $multiply: ["$salary", 1.1] } } } ]  // new = old * 1.1
);
print(r.modifiedCount);
// result: 3
printjson(db.employees.find({}, { _id: 0, name: 1, salary: 1 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000 },
//   { name: 'Ravi', salary: 49500.00000000001 },
//   { name: 'Karan', salary: 82500 } ]
```

Look at Ravi: `45000 * 1.1` gives `49500.00000000001`. This is normal **floating-point rounding** for `double` numbers. (my addition) For money, round with `$round`, or store amounts as `Decimal128` (`NumberDecimal("...")`).

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000 },
  { _id: 2, name: "Ravi",  salary: 45000 },
  { _id: 3, name: "Karan", salary: 75000 }
]);

// (my addition) same raise, rounded to 2 decimal places
db.employees.updateMany({}, [
  { $set: { salary: { $round: [ { $multiply: ["$salary", 1.1] }, 2 ] } } }
]);
printjson(db.employees.find({}, { _id: 0, name: 1, salary: 1 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000 },
//   { name: 'Ravi', salary: 49500 },
//   { name: 'Karan', salary: 82500 } ]
```

### Using aggregation operators in updates
Any aggregation expression can be used inside the update pipeline: maths, strings, dates, and conditions.

#### Example with `$cond`
`$cond` is the **if / then / else** of aggregation. Here: salary **≥ 50000** → `"Senior"`, else `"Junior"`.

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000 },
  { _id: 2, name: "Ravi",  salary: 45000 },
  { _id: 3, name: "Karan", salary: 75000 }
]);

db.employees.updateMany({}, [
  { $set: {
      status: {
        $cond: {
          if:   { $gte: ["$salary", 50000] },  // condition
          then: "Senior",                      // value when true
          else: "Junior"                       // value when false
        }
      }
  } }
]);
printjson(db.employees.find({}, { _id: 0, name: 1, status: 1 }).toArray());
// result:
// [ { name: 'Asha', status: 'Senior' },
//   { name: 'Ravi', status: 'Junior' },
//   { name: 'Karan', status: 'Senior' } ]
```

Note the form: inside an expression, `$gte` takes an **array** `["$salary", 50000]`. This is different from the query form `{ salary: { $gte: 50000 } }`.

### Combining several stages
One update can have **several stages**. They run in order, and a later stage sees the result of the earlier one.

#### Example: change two fields in one update
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 60000, department: "HR" },
  { _id: 2, name: "Ravi",  salary: 45000, department: "Sales" },
  { _id: 3, name: "Karan", salary: 75000, department: "IT" }
]);

db.employees.updateMany({}, [
  { $set: { salary: { $round: [ { $multiply: ["$salary", 1.1] }, 2 ] } } }, // stage 1
  { $set: { department: "Engineering" } }                                  // stage 2
]);
printjson(db.employees.find({}, { _id: 0 }).toArray());
// result:
// [ { name: 'Asha', salary: 66000, department: 'Engineering' },
//   { name: 'Ravi', salary: 49500, department: 'Engineering' },
//   { name: 'Karan', salary: 82500, department: 'Engineering' } ]
```

#### (my addition) A later stage using a field from an earlier stage
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, first: "Asha", last: "Rao",   salary: 60000 },
  { _id: 2, first: "Ravi", last: "Kumar", salary: 45000 }
]);

db.employees.updateMany({}, [
  { $set: { fullName: { $concat: ["$first", " ", "$last"] } } },
  { $set: { label: { $concat: ["$fullName", " (", { $toString: "$salary" }, ")"] } } },
  { $unset: ["first", "last"] }
]);
printjson(db.employees.find().toArray());
// result:
// [ { _id: 1, salary: 60000, fullName: 'Asha Rao', label: 'Asha Rao (60000)' },
//   { _id: 2, salary: 45000, fullName: 'Ravi Kumar', label: 'Ravi Kumar (45000)' } ]
```

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `UPDATE emp SET salary = salary * 1.1;` | `updateMany({}, [ { $set: { salary: { $multiply: ["$salary", 1.1] } } } ])` |
| `UPDATE emp SET status = CASE WHEN salary >= 50000 THEN 'Senior' ELSE 'Junior' END;` | `updateMany({}, [ { $set: { status: { $cond: [...] } } } ])` |

### One line to remember
Put the update in **square brackets** and it becomes a pipeline, so new values can be computed from the document's own fields.

## ===== Aggregation Pipeline Stages =====
The pipeline is a **multi-stage** framework:
- Data moves through the stages in the **order you write them**.
- Each stage does **one job**: filter, group, sort or transform.
- The output of one stage is the input of the next.
- So complex processing is broken into **small, simple steps**.
- The most common stages are `$match`, `$group`, `$sort`, `$project` and `$limit`.

### Syntax
```javascript
// no-run
db.<collection_name>.aggregate(pipeline, options)

db.<collection_name>.aggregate([
  { <stage1> },
  { <stage2> },
  ...
])
```

| Part | Meaning |
|---|---|
| `db.<collection_name>` | the collection to read from |
| `.aggregate()` | starts the aggregation |
| `pipeline` | an **array** of stages; each stage is one `{ }` document |
| `options` | optional settings, for example `{ allowDiskUse: true }`, `{ collation: ... }`, `{ maxTimeMS: 5000 }` (example options are my addition) |

The stages run **one after another**, in array order.

### Sample data for this topic
All examples below use this `staff` collection (one block per example, so each block re-creates it).

| _id | name.first | name.last | salary | skills | address.phone.type |
|---|---|---|---|---|---|
| 1 | Asha | Rao | 52000 | Java, SQL | mobile |
| 2 | Ravi | Kumar | 61000 | Python | home |
| 3 | Neha | Shah | 45000 | Java, Go, SQL | mobile |
| 4 | Karan | Mehta | 78000 | (empty array) | mobile |
| 5 | Meera | Iyer | 58000 | Python, SQL | home |

### 1. `$addFields`
Adds **new fields** to each document. The output has **all the old fields plus the new ones**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha",  last: "Rao" },   salary: 52000 },
  { _id: 2, name: { first: "Ravi",  last: "Kumar" }, salary: 61000 }
]);

printjson(db.staff.aggregate([
  { $addFields: { isActive: true } }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' }, salary: 52000, isActive: true },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' }, salary: 61000, isActive: true } ]
```

The collection itself is **not changed**. Only the pipeline output has the new field. (my addition — a common confusion)

### 2. `$set`
`$set` (added in **MongoDB 4.2**) is another name (**alias**) for `$addFields`. It adds new fields or **overwrites** existing ones. You may not use it to change `_id` to a new value in a way that breaks the document (in an **update** pipeline, `_id` cannot be changed at all).

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha",  last: "Rao" },   salary: 52000 },
  { _id: 2, name: { first: "Ravi",  last: "Kumar" }, salary: 61000 }
]);

printjson(db.staff.aggregate([
  { $set: { company: "Orbit Labs", salary: { $add: ["$salary", 1000] } } }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' }, salary: 53000, company: 'Orbit Labs' },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' }, salary: 62000, company: 'Orbit Labs' } ]
```

`salary` already existed, so it was **overwritten**; `company` was new, so it was **added**.

### 3. `$unset`
Removes fields from the output (added in **MongoDB 4.2**). Use **dot notation** for a field inside an embedded document.

Two forms:
```javascript
// no-run
{ $unset: "<field>" }                      // one field
{ $unset: [ "<field1>", "<field2>", ... ] } // several fields
```

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" }, salary: 52000,
    address: { city: "Pune",  phone: { type: "mobile", no: "98000" } } },
  { _id: 2, name: { first: "Ravi", last: "Kumar" }, salary: 61000,
    address: { city: "Delhi", phone: { type: "home",   no: "11000" } } }
]);

// one embedded field
printjson(db.staff.aggregate([
  { $unset: "address.phone.type" },
  { $project: { _id: 1, address: 1 } }
]).toArray());
// result:
// [ { _id: 1, address: { city: 'Pune', phone: { no: '98000' } } },
//   { _id: 2, address: { city: 'Delhi', phone: { no: '11000' } } } ]

// several fields
printjson(db.staff.aggregate([
  { $unset: ["salary", "address"] }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' } },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' } } ]
```

### 4. `$project`
`$project` decides the **shape** of each output document. It can **include** fields, **exclude** `_id`, **add** new computed fields, or **replace** the value of a field.

| Specification | Meaning |
|---|---|
| `field: 1` or `true` | include this field |
| `_id: 0` or `false` | hide `_id` (it is shown by default) |
| `field: <expression>` | add a new field, or replace the value |
| `field: 0` or `false` | exclude this field. If you exclude any field other than `_id`, you **cannot** include or compute other fields in the same `$project` |

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },   salary: 52000, skills: ["Java", "SQL"] },
  { _id: 2, name: { first: "Ravi", last: "Kumar" }, salary: 61000, skills: ["Python"] }
]);

printjson(db.staff.aggregate([
  { $project: { _id: 0, "name.first": 1, "name.last": 1, salary: 1 } }
]).toArray());
// result:
// [ { name: { first: 'Asha', last: 'Rao' }, salary: 52000 },
//   { name: { first: 'Ravi', last: 'Kumar' }, salary: 61000 } ]
```

Mixing **include** and **exclude** (other than `_id`) is an error:

```javascript
// no-run
// Deliberate error, run by hand on MongoDB 9.0:
db.staff.aggregate([ { $project: { salary: 1, skills: 0 } } ]);
// MongoServerError: Invalid $project :: caused by :: Cannot do exclusion on field skills in inclusion projection
```

### 5. `$count`
Counts the documents that reach this stage and returns **one document** with that count in a field **you name**.

```javascript
// no-run
{ $count: "<output_field_name>" }
```

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha" },  salary: 52000 },
  { _id: 2, name: { first: "Ravi" },  salary: 61000 },
  { _id: 3, name: { first: "Neha" },  salary: 45000 },
  { _id: 4, name: { first: "Karan" }, salary: 78000 },
  { _id: 5, name: { first: "Meera" }, salary: 58000 }
]);

printjson(db.staff.aggregate([ { $count: "staff_count" } ]).toArray());
// result: [ { staff_count: 5 } ]

// count only after a filter
printjson(db.staff.aggregate([
  { $match: { salary: { $gte: 55000 } } },
  { $count: "well_paid" }
]).toArray());
// result: [ { well_paid: 3 } ]

// the single-purpose method returns just a number, with no field name
print(db.staff.countDocuments({}));
// result: 5
```

### 6. `$unwind`
`$unwind` **opens up an array**: it outputs **one document per array element**. Each output document is a copy of the original, but the array field holds **one element** instead of the whole array.

- If the field is **not an array** (a plain value), it is treated like an array with one element.
- If the field is **missing**, `null` or an **empty array**, the document is **dropped** — unless `preserveNullAndEmptyArrays: true`.

Options (full form):

| Option | Meaning |
|---|---|
| `path` | the array field, with `$` in front, e.g. `"$skills"` |
| `includeArrayIndex` | name of a new field that stores the element's **position** (0, 1, 2…). For a non-array value it is `null` |
| `preserveNullAndEmptyArrays` | `true` = keep documents whose array is missing, `null` or empty. Default `false` |

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha",  skills: ["Java", "SQL"] },
  { _id: 2, name: "Ravi",  skills: ["Python"] },
  { _id: 3, name: "Neha",  skills: ["Java", "Go", "SQL"] },
  { _id: 4, name: "Karan", skills: [] },
  { _id: 5, name: "Meera", skills: "Python" }      // not an array
]);

// short form; skip the first 3 docs first, like a mini page
printjson(db.staff.aggregate([
  { $sort: { _id: 1 } },
  { $skip: 3 },
  { $unwind: "$skills" }
]).toArray());
// result: Karan (empty array) is dropped; Meera's plain value counts as one element
// [ { _id: 5, name: 'Meera', skills: 'Python' } ]

// full form with both options
printjson(db.staff.aggregate([
  { $match: { _id: { $in: [1, 4, 5] } } },
  { $sort: { _id: 1 } },
  { $unwind: { path: "$skills", includeArrayIndex: "pos", preserveNullAndEmptyArrays: true } }
]).toArray());
// result:
// [ { _id: 1, name: 'Asha', skills: 'Java', pos: Long('0') },
//   { _id: 1, name: 'Asha', skills: 'SQL', pos: Long('1') },
//   { _id: 4, name: 'Karan', pos: null },
//   { _id: 5, name: 'Meera', skills: 'Python', pos: null } ]
```

Notes on the output:
- Asha's two skills became **two documents**, with positions 0 and 1 (stored as 64-bit `Long`).
- Karan was **kept** because of `preserveNullAndEmptyArrays: true`; his `skills` field is gone.
- Meera's `skills` is a plain string, so `pos` is `null`.

### 7. `$limit`
Passes only the **first N** documents to the next stage. N must be a **positive 64-bit integer**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan" }, { _id: 5, name: "Meera" }
]);

printjson(db.staff.aggregate([
  { $limit: 2 },
  { $count: "staff_count" }
]).toArray());
// result: [ { staff_count: 2 } ]
```

### 8. `$sort`
Orders documents by one or more fields. `1` = ascending, `-1` = descending. With several fields, the sort goes **left to right**: the second field is only used when the first field is equal (a **tie**).

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Neha" },  dept: "IT" },
  { _id: 2, name: { first: "Asha" },  dept: "HR" },
  { _id: 3, name: { first: "Ravi" },  dept: "IT" },
  { _id: 4, name: { first: "Karan" }, dept: "HR" }
]);

// ascending by first name
printjson(db.staff.aggregate([
  { $sort: { "name.first": 1 } },
  { $project: { _id: 0, n: "$name.first" } }
]).toArray());
// result: [ { n: 'Asha' }, { n: 'Karan' }, { n: 'Neha' }, { n: 'Ravi' } ]

// descending by first name
printjson(db.staff.aggregate([
  { $sort: { "name.first": -1 } },
  { $project: { _id: 0, n: "$name.first" } }
]).toArray());
// result: [ { n: 'Ravi' }, { n: 'Neha' }, { n: 'Karan' }, { n: 'Asha' } ]

// two keys: dept ascending, then name descending inside each dept
printjson(db.staff.aggregate([
  { $sort: { dept: 1, "name.first": -1 } },
  { $project: { _id: 0, dept: 1, n: "$name.first" } }
]).toArray());
// result:
// [ { dept: 'HR', n: 'Karan' }, { dept: 'HR', n: 'Asha' },
//   { dept: 'IT', n: 'Ravi' },  { dept: 'IT', n: 'Neha' } ]
```

A `$sort` can have **at most 32 keys**. With 33 keys, MongoDB 9.0 says: `too many compound keys`.

### 9. `$sortByCount`
Groups by an expression, **counts** each group, and **sorts by the count, highest first**. It is a short form of:

```javascript
// no-run
{ $group: { _id: <expression>, count: { $sum: 1 } } },
{ $sort: { count: -1 } }
```

Example: how many people have each skill. `$unwind` first, so that each skill is its own document.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha",  skills: ["Java", "SQL"] },
  { _id: 2, name: "Ravi",  skills: ["Python"] },
  { _id: 3, name: "Neha",  skills: ["Java", "Go", "SQL"] },
  { _id: 4, name: "Karan", skills: [] },
  { _id: 5, name: "Meera", skills: ["Python", "SQL"] }
]);

printjson(db.staff.aggregate([
  { $unwind: "$skills" },
  { $sortByCount: "$skills" },
  { $sort: { count: -1, _id: 1 } }   // (my addition) break ties by name for a stable order
]).toArray());
// result:
// [ { _id: 'SQL', count: 3 }, { _id: 'Java', count: 2 },
//   { _id: 'Python', count: 2 }, { _id: 'Go', count: 1 } ]
```

### 10. `$skip`
Skips the first N documents and passes **the rest** on. N is a **positive 64-bit integer**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan" }, { _id: 5, name: "Meera" }
]);

printjson(db.staff.aggregate([
  { $sort: { _id: 1 } },
  { $skip: 3 }
]).toArray());
// result: [ { _id: 4, name: 'Karan' }, { _id: 5, name: 'Meera' } ]
```

### Stage summary
| Stage | Changes the number of documents? | Changes the shape? |
|---|---|---|
| `$addFields` / `$set` | no | yes (adds/overwrites) |
| `$unset` | no | yes (removes) |
| `$project` | no | yes |
| `$count` | yes → 1 document | yes |
| `$unwind` | yes → more (or fewer) | yes |
| `$limit`, `$skip` | yes → fewer | no |
| `$sort` | no | no (only the order) |
| `$sortByCount` | yes → one per group | yes |

### One line to remember
`$set`/`$addFields`/`$unset`/`$project` change the **shape**; `$match`/`$limit`/`$skip`/`$unwind`/`$count` change the **number** of documents; `$sort` changes only the **order**.

## ===== $limit and Pipeline Limits =====
The **`$limit`** stage caps how many documents continue down the pipeline. Fewer documents means less work for later stages.

Key points:
- It limits how many documents go to the **next stage**.
- It **reduces** the amount of data that is processed.
- It is mostly used to limit the **final result**: **pagination** and **top-N** lists.
- It can be placed **anywhere** in the pipeline.
- It takes **one number**: the maximum.

### Syntax
```javascript
// no-run
{ $limit: <positive integer> }
```

| Part | Meaning |
|---|---|
| `$limit` | the stage name |
| `<positive integer>` | the maximum number of documents to output |

### Stages often used with `$limit`
| Stage | Role next to `$limit` |
|---|---|
| `$match` | filter **before** limiting |
| `$group` | group and compute, then limit the groups |
| `$project` | keep only needed fields |
| `$sort` | decide **which** documents are "first" |
| `$skip` | skip some documents before `$limit` → **pagination** |

### Sample data
Ten orders:

| _id | customer | total |
|---|---|---|
| 1 | Asha | 120 |
| 2 | Ravi | 75 |
| 3 | Neha | 300 |
| 4 | Karan | 150 |
| 5 | Meera | 90 |
| 6 | Arjun | 210 |
| 7 | Divya | 180 |
| 8 | Rohit | 95 |
| 9 | Pooja | 260 |
| 10 | Vikram | 130 |

### Example 1: the first 3 orders
```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

printjson(db.orders.aggregate([
  { $sort: { _id: 1 } },
  { $limit: 3 }
]).toArray());
// result:
// [ { _id: 1, customer: 'Asha', total: 120 },
//   { _id: 2, customer: 'Ravi', total: 75 },
//   { _id: 3, customer: 'Neha', total: 300 } ]
```

### Example 2: the first 5 orders
`{ $limit: 5 }` alone returns 5 documents, but **which** 5 is not guaranteed without a `$sort` before it. Always sort first when the order matters.

Typical uses: show a **small set** such as "the 5 latest orders", and save work by processing less data.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

printjson(db.orders.aggregate([
  { $sort: { _id: 1 } },
  { $limit: 5 },
  { $project: { _id: 0, customer: 1 } }
]).toArray());
// result:
// [ { customer: 'Asha' }, { customer: 'Ravi' }, { customer: 'Neha' },
//   { customer: 'Karan' }, { customer: 'Meera' } ]
```

### Example 3: pagination with `$skip` + `$limit`
Formula: **skip = (pageNumber − 1) × pageSize**, then **limit = pageSize**. A fixed `$sort` is required, or pages can overlap or miss documents.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

const pageSize = 4;
function page(pageNumber) {
  return db.orders.aggregate([
    { $sort: { _id: 1 } },
    { $skip: (pageNumber - 1) * pageSize },
    { $limit: pageSize },
    { $project: { _id: 1 } }
  ]).toArray().map(d => d._id);
}
printjson(page(1));
// result: [ 1, 2, 3, 4 ]
printjson(page(2));
// result: [ 5, 6, 7, 8 ]
printjson(page(3));
// result: [ 9, 10 ]
```

The last page is shorter because only 2 documents are left.

### Benefits of `$limit`
- **Better performance**: later stages handle fewer documents.
- **Pagination** for APIs and web pages.
- **Sampling**: take a small subset for testing or analysis. (For a random sample, `$sample: { size: N }` is the right stage — my addition.)
- **Less network traffic** between MongoDB and the app.

### Optimisation techniques
**1. Use an index.** If `$match` and `$sort` come first and an index fits them, MongoDB reads the index in order and can stop after N entries.

**2. Project only what you need.** Smaller documents use less memory and network.

**3. `$match` before `$limit`.** Filter first, then take N from the filtered set.

**4. `$sort` before `$limit`.** That is how you get a real **top-N**. MongoDB then does a **top-N sort**: it keeps only N documents in memory, not all of them. (top-N detail is my addition)

**5. Avoid big in-memory work.** Use indexes, an early `$match` and `$project` so fewer and smaller documents reach memory-heavy stages like `$sort` and `$group`.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  total: 120, status: "completed", orderDate: ISODate("2026-03-01") },
  { _id: 2, customer: "Ravi",  total: 75,  status: "pending",   orderDate: ISODate("2026-03-02") },
  { _id: 3, customer: "Neha",  total: 300, status: "completed", orderDate: ISODate("2026-03-03") },
  { _id: 4, customer: "Karan", total: 150, status: "completed", orderDate: ISODate("2026-03-04") },
  { _id: 5, customer: "Meera", total: 90,  status: "completed", orderDate: ISODate("2026-03-05") },
  { _id: 6, customer: "Arjun", total: 210, status: "cancelled", orderDate: ISODate("2026-03-06") }
]);

// 1. index + $match + $sort + $limit: the 2 latest completed orders
db.orders.createIndex({ status: 1, orderDate: -1 });
printjson(db.orders.aggregate([
  { $match: { status: "completed" } },
  { $sort: { orderDate: -1 } },
  { $limit: 2 },
  { $project: { _id: 0, customer: 1, total: 1 } }   // 2. project only needed fields
]).toArray());
// result: [ { customer: 'Meera', total: 90 }, { customer: 'Karan', total: 150 } ]

// 3. $match before $limit: first 2 orders above 100
printjson(db.orders.aggregate([
  { $match: { total: { $gt: 100 } } },
  { $sort: { _id: 1 } },
  { $limit: 2 },
  { $project: { _id: 1 } }
]).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// 4. $sort before $limit: the top 3 orders by total
printjson(db.orders.aggregate([
  { $sort: { total: -1 } },
  { $limit: 3 },
  { $project: { _id: 0, customer: 1, total: 1 } }
]).toArray());
// result:
// [ { customer: 'Neha', total: 300 }, { customer: 'Arjun', total: 210 },
//   { customer: 'Karan', total: 150 } ]
```

(my addition) The index was created on `{ status: 1, orderDate: -1 }` — the equality field first, then the sort field — so the first pipeline needs **no in-memory sort**. See the ESR rule in the Indexing section.

### Real pipeline limits (my addition)
"Pipeline limits" also means the hard limits MongoDB puts on pipelines:

| Limit | Value |
|---|---|
| Size of each **result document** | 16 MB (the BSON document limit) |
| Memory per stage (`$sort`, `$group`, ...) | 100 MB; above that the stage **spills to disk**. Since 6.0 `allowDiskUse` is **on by default** (`allowDiskUseByDefault`) |
| Number of stages in one pipeline | 1000 |
| `$sort` keys | 32 |
| `$limit` / `$skip` value | positive 64-bit integer |

### One line to remember
`$sort` → `$limit` gives a real top-N; `$sort` → `$skip` → `$limit` gives a page.

## ===== Aggregation Commands =====
Aggregation commands process data through stages to **filter**, **group** and **calculate** results for reports and analytics.

Key points:
- Data goes through **several stages**, like `$match`, `$group`, `$project` and `$sort`.
- They compute **totals, averages, counts** and custom expressions.
- Filtering and transforming happen **on the server**, so the app does less.
- Data from **two collections** can be combined with `$lookup` (like a join).

### Aggregation methods
| Type | Method | Notes |
|---|---|---|
| 1. **Aggregation pipeline** | `db.collection.aggregate()` | documents pass through a list of stages. The main tool |
| 2. **Map-Reduce** (legacy) | `db.collection.mapReduce()` | uses JavaScript `map` and `reduce` functions. **Deprecated** |
| 3. **Single-purpose** | `distinct()`, `countDocuments()`, `estimatedDocumentCount()` | quick answers, no pipeline |

(my addition) Under the hood, `aggregate()` is the **`aggregate` database command**. You can call it directly with `db.runCommand`. The result comes back as a **cursor** document.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 150, category: "Stationery" },
  { _id: 2, name: "Bag",      price: 200, category: "Travel" }
]);

const res = db.runCommand({
  aggregate: "products",
  pipeline: [ { $match: { price: { $gt: 160 } } } ],
  cursor: {}                       // required: ask for a cursor
});
printjson(res.cursor.firstBatch);
// result: [ { _id: 2, name: 'Bag', price: 200, category: 'Travel' } ]
print(res.ok);
// result: 1
```

### Sample data
| _id | name | price | category |
|---|---|---|---|
| 1 | Pen Set | 150 | Stationery |
| 2 | Backpack | 200 | Travel |
| 3 | Notebook | 120 | Stationery |
| 4 | Water Bottle | 180 | Travel |

### `$match`
Filters documents, **like `find()`**. Products above 100:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" },
  { _id: 5, name: "Eraser",       price: 20,  category: "Stationery" }
]);

printjson(db.products.aggregate([
  { $match: { price: { $gt: 100 } } },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Pen Set', price: 150 }, { name: 'Backpack', price: 200 },
//   { name: 'Notebook', price: 120 }, { name: 'Water Bottle', price: 180 } ]
```

`$match` returns **documents**, not counts. Eraser (20) is filtered out.

### `$group`
Groups documents by a key and applies functions like sum, count or average. Products per category:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $group: { _id: "$category", total_products: { $sum: 1 } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', total_products: 2 }, { _id: 'Travel', total_products: 2 } ]
```

### `$project`
Reshapes documents: **include**, **exclude** or **rename** fields. Only name and price, no `_id`:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Pen Set', price: 150 }, { name: 'Backpack', price: 200 },
//   { name: 'Notebook', price: 120 }, { name: 'Water Bottle', price: 180 } ]

// rename: output field "item" takes its value from "name"
printjson(db.products.aggregate([
  { $project: { _id: 0, item: "$name" } }
]).toArray());
// result:
// [ { item: 'Pen Set' }, { item: 'Backpack' }, { item: 'Notebook' }, { item: 'Water Bottle' } ]
```

### `$sort`
Orders by one or more fields. Price, highest first:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $sort: { price: -1 } },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Backpack', price: 200 }, { name: 'Water Bottle', price: 180 },
//   { name: 'Pen Set', price: 150 }, { name: 'Notebook', price: 120 } ]
```

### `$limit`
Caps the number of documents. The **3 most expensive** products:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $sort: { price: -1 } },
  { $limit: 3 },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Backpack', price: 200 }, { name: 'Water Bottle', price: 180 },
//   { name: 'Pen Set', price: 150 } ]
```

If the limit is bigger than the number of documents (say `$limit: 5` here), you simply get **all** 4. (my addition)

### Combining stages
Chain stages to do several steps in one request. **Average price per category**, then rename the fields:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $group: { _id: "$category", avg_price: { $avg: "$price" } } },  // step 1: group + average
  { $project: { _id: 0, category: "$_id", avg_price: 1 } },         // step 2: reshape
  { $sort: { category: 1 } }
]).toArray());
// result:
// [ { avg_price: 135, category: 'Stationery' }, { avg_price: 190, category: 'Travel' } ]
```

Step by step: `$group` puts products into categories and computes the average; `$project` turns `_id` into a readable `category` field.

### Accumulator operators
**Accumulators** compute one value from **all the documents in a group**. They are used inside `$group` (and some also in `$project` / `$setWindowFields`).

| Accumulator | Result |
|---|---|
| `$sum` | total of numeric values (`$sum: 1` counts documents) |
| `$avg` | average of numeric values |
| `$min` | smallest value |
| `$max` | largest value |
| `$addToSet` | array of **unique** values |
| `$push` | array of **all** values, duplicates included |
| `$first` | value from the **first** document of the group |
| `$last` | value from the **last** document of the group |

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery", brand: "Orbit" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel",     brand: "Trek" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery", brand: "Orbit" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel",     brand: "Aqua" }
]);

printjson(db.products.aggregate([
  { $sort: { price: 1 } },                 // so $first / $last are meaningful
  { $group: {
      _id: "$category",
      total:    { $sum: "$price" },
      average:  { $avg: "$price" },
      cheapest: { $min: "$price" },
      dearest:  { $max: "$price" },
      brands:   { $addToSet: "$brand" },
      names:    { $push: "$name" },
      firstName:{ $first: "$name" },
      lastName: { $last: "$name" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', total: 270, average: 135, cheapest: 120, dearest: 150,
//     brands: [ 'Orbit' ], names: [ 'Notebook', 'Pen Set' ],
//     firstName: 'Notebook', lastName: 'Pen Set' },
//   { _id: 'Travel', total: 380, average: 190, cheapest: 180, dearest: 200,
//     brands: [ <'Aqua' and 'Trek', order not fixed> ], names: [ 'Water Bottle', 'Backpack' ],
//     firstName: 'Water Bottle', lastName: 'Backpack' } ]
```

`$addToSet` does **not** keep any order, so the order of `brands` can change from run to run. (my addition)

### One line to remember
`aggregate()` is the main tool; `mapReduce()` is legacy; `countDocuments()`, `estimatedDocumentCount()` and `distinct()` are the quick single-purpose helpers.

## ===== $out =====
**`$out`** is a pipeline stage that **writes the pipeline result into a collection**.

- The target can be a **new** collection, or an **existing** one, which is then **replaced**.
- `$out` must be the **last stage** of the pipeline.
- Later you can just read the saved collection, without running the heavy pipeline again.

### Key features
| Feature | Meaning |
|---|---|
| Stores results | the final output is saved for re-use |
| Creates or replaces | creates the collection if it does not exist; otherwise **overwrites** all its data |
| Speeds up repeated reads | run an expensive pipeline once, read the result many times |
| Supports analytics | good for report and data-warehouse style collections |
| Must be last | no stage may come after `$out` |

### Syntax
```javascript
// no-run
{ $out: "<output-collection>" }                                // same database
{ $out: { db: "<output-db>", coll: "<output-collection>" } }   // any database
```

| Part | Meaning |
|---|---|
| `$out` | the stage |
| `db` | the database to write into |
| `coll` | the collection that will hold the results |

### Example: total items sold per store
Steps:
1. **Aggregate** the sales and **write** the result into a new collection `store_totals`.
2. **Check** the new collection exists (in a script: `db.getCollectionNames()`; in the interactive shell: `show collections`).
3. **Read** the new collection with `find()`.
4. **Understand** it: one document per store, with the total.

```javascript
db.sales.drop();
db.store_totals.drop();
db.sales.insertMany([
  { _id: 1, store: "Pune",  item: "pen",      qty: 10 },
  { _id: 2, store: "Delhi", item: "notebook", qty: 4 },
  { _id: 3, store: "Pune",  item: "bag",      qty: 2 },
  { _id: 4, store: "Delhi", item: "pen",      qty: 6 },
  { _id: 5, store: "Goa",   item: "bottle",   qty: 3 }
]);

// Step 1: aggregate and save. $out returns no documents to the shell.
const out = db.sales.aggregate([
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: "store_totals" }                       // must be the LAST stage
]).toArray();
printjson(out);
// result: []

// Step 2: the collection now exists
print(db.getCollectionNames().includes("store_totals"));
// result: true

// Step 3: read it
printjson(db.store_totals.find().sort({ _id: 1 }).toArray());
// result:
// [ { _id: 'Delhi', itemsSold: 10 }, { _id: 'Goa', itemsSold: 3 },
//   { _id: 'Pune', itemsSold: 12 } ]
```

Step 4: `store_totals` holds a ready-made summary, one document per store.

#### `$out` replaces everything
```javascript
db.sales.drop();
db.store_totals.drop();
db.sales.insertMany([
  { _id: 1, store: "Pune", qty: 10 },
  { _id: 2, store: "Goa",  qty: 3 }
]);
db.store_totals.insertOne({ _id: "OLD", itemsSold: 999 });   // old data in the target

db.sales.aggregate([
  { $match: { store: "Pune" } },
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: "store_totals" }
]);
printjson(db.store_totals.find().toArray());
// result: [ { _id: 'Pune', itemsSold: 10 } ]    <- the "OLD" document is gone
```

#### The `{ db, coll }` form
```javascript
db.sales.drop();
db.sales.insertMany([ { _id: 1, store: "Pune", qty: 10 } ]);

db.sales.aggregate([
  { $group: { _id: "$store", itemsSold: { $sum: "$qty" } } },
  { $out: { db: db.getName(), coll: "store_totals_v2" } }   // current db, by name
]);
printjson(db.store_totals_v2.find().toArray());
// result: [ { _id: 'Pune', itemsSold: 10 } ]
db.store_totals_v2.drop();
```

### Use cases
- **Data warehousing**: keep pre-aggregated data in separate collections.
- **Performance**: build small **summary collections** from huge ones.
- **Pre-computed analytics**: compute once, read many times.
- **Historical snapshots**: save a summary per day/month to follow trends, and keep operational collections small.
- **Periodic reports**: a scheduled job runs the pipeline; the report reads the saved result fast.

### `$out` vs `$merge`
| | `$out` | `$merge` |
|---|---|---|
| Target collection | creates it, or **replaces** it completely | creates it, or **merges** into it |
| Existing data | **lost** (replaced) | **kept**; matching documents are updated, new ones inserted |
| Typical use | a fresh, separate result | **incremental** updates to a summary |

(`$merge` gets a full example in the extra-stages topic, my addition.)

### Best practices
- **No capped collections.** `$out` cannot write into one. Real error from MongoDB 9.0: `namespace '...' is capped so it can't be used for $out`.
- **No sharded output.** The `$out` target cannot be a sharded collection (use `$merge` for that — my addition).
- **Index the output** collection if you will query it.
- **Protect existing data**: `$out` overwrites, so check you are not destroying something important.
- Use **`$merge`** when results should be **combined**, not replaced.

```javascript
// no-run
// Deliberate error: $out not in the last position (run by hand on MongoDB 9.0)
db.sales.aggregate([ { $out: "x" }, { $match: {} } ]);
// MongoServerError: $out can only be the final stage in the pipeline
```

(my addition) `$out` writes into a **temporary** collection first and **renames** it at the end, so readers never see a half-written target. Indexes that existed on the old target are kept.

### One line to remember
`$out` = "save this result as a collection, replacing what was there", and it must be the last stage.

## ===== count() Method =====
`db.collection.count()` returns the number of documents that match a query. It is **deprecated**.

What it does:
- Counts documents that match a **filter**.
- The filter is **optional**; without it, it counts every document.
- Can be called on a **collection** (`db.c.count()`) or on a **cursor** (`db.c.find().count()`).
- `db.c.count(query)` works like `db.c.find(query).count()`.
- Used for quick record counts in reports.

### Features
| Feature | Meaning |
|---|---|
| Counts by condition | counts matching documents, or all if no filter |
| Query options | accepts `limit`, `skip`, `hint` |
| Not in transactions | cannot run inside a multi-document transaction |
| Can be wrong on sharded clusters | without a filter it may count **orphan** documents or miss some during **chunk migration** |
| Better alternatives | `countDocuments()` for exact counts, `estimatedDocumentCount()` for a fast total |

### Syntax
```javascript
// no-run
db.collection.count()                       // all documents
db.collection.count(<query>, <options>)     // matching documents, with options
```

| Parameter | Meaning |
|---|---|
| `query` | filter document. Leave it out to count all documents |
| `limit` | the maximum number to count |
| `skip` | how many matching documents to skip before counting |
| `hint` | the index to use (name or key pattern) |
| `maxTimeMS` | stop if it runs longer than this many milliseconds |
| `readConcern` | the read concern level, e.g. `"majority"` |
| `collation` | language rules for comparing strings (e.g. case-insensitive) |

**Returns:** an integer.

### Is `count()` still in MongoDB 9.0?
On my MongoDB **9.0.4** server with mongosh **2.14**, `count()` still **runs**, but prints a warning (my addition):

```javascript
// no-run
// Deprecated: shown for reference. Real output on MongoDB 9.0.4 / mongosh 2.14:
db.student.count();
// DeprecationWarning: Collection.count() is deprecated. Use countDocuments or estimatedDocumentCount.
db.student.find().count();
// Warning: cursor.count is deprecated and will be removed in the next major version,
//          please use `collection.estimatedDocumentCount` or `collection.countDocuments` instead
```

So in new code always use the modern methods below.

### Examples: old form and modern replacement
Sample data `student`:

| _id | name | age |
|---|---|---|
| 1 | Asha | 17 |
| 2 | Ravi | 19 |
| 3 | Neha | 21 |
| 4 | Karan | 16 |

#### Example 1: count all documents
```javascript
// no-run
// old, deprecated
db.student.count();                 // 4
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({}));        // exact
// result: 4
print(db.student.estimatedDocumentCount());  // fast estimate, no filter
// result: 4
```

#### Example 2: count documents that match a query
Students **older than 18**:

```javascript
// no-run
// old, deprecated
db.student.count({ age: { $gt: 18 } });   // 2
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({ age: { $gt: 18 } }));
// result: 2
```

#### Example 3: `skip` and `limit`
`skip: 1` ignores the first document; `limit: 2` counts at most the next two.

```javascript
// no-run
// old, deprecated
db.student.count({}, { skip: 1, limit: 2 });   // 2
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({}, { skip: 1, limit: 2 }));
// result: 2
print(db.student.countDocuments({}, { skip: 3, limit: 2 }));  // only 1 left after skipping 3
// result: 1
```

#### (my addition) Counting with a pipeline
`countDocuments()` is itself built on a pipeline: `$match` + `$group` with `$sum: 1`. You can write the same thing:

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

printjson(db.student.aggregate([
  { $match: { age: { $gt: 18 } } },
  { $count: "adults" }
]).toArray());
// result: [ { adults: 2 } ]
```

### Best practices
- **Not inside transactions.** `count()` is not allowed in a transaction. Use `countDocuments()` or an `aggregate()` with `$count` there.
- **Use `countDocuments()` instead of `count()`.** `count()` has been deprecated since the 4.0 drivers; `countDocuments()` gives exact results, also on sharded clusters.
- **Use indexes.** A filter on an indexed field counts much faster. `hint` can name the index to use (it also works with `countDocuments`, my addition).

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);
db.student.createIndex({ age: 1 });

print(db.student.countDocuments({ age: { $gte: 17 } }, { hint: { age: 1 } }));
// result: 3
```

| Old | New |
|---|---|
| `db.c.count()` | `db.c.estimatedDocumentCount()` (fast) or `db.c.countDocuments({})` (exact) |
| `db.c.count(filter)` | `db.c.countDocuments(filter)` |
| `db.c.find(filter).count()` | `db.c.countDocuments(filter)` |

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT COUNT(*) FROM student;` | `db.student.countDocuments({})` |
| `SELECT COUNT(*) FROM student WHERE age > 18;` | `db.student.countDocuments({ age: { $gt: 18 } })` |

### One line to remember
`count()` is deprecated: use `countDocuments(filter)` for exact counts and `estimatedDocumentCount()` for a fast total.

## ===== $group =====
**`$group`** puts documents into **groups by a key** and computes values for each group with **accumulators** (`$sum`, `$avg`, `$max` ...). It outputs **one document per group**.

Main ideas:
- Group by **one field**, **several fields**, or a **computed expression**.
- Usually combined with **`$match`** (before), **`$sort`** and **`$project`** (after).
- Turns a large collection into a **small summary**.

### Syntax
```javascript
// no-run
{
  $group: {
    _id: <expression>,                        // the group key
    <field1>: { <accumulator1>: <expression1> },
    <field2>: { <accumulator2>: <expression2> },
    ...
  }
}
```

| Part | Meaning |
|---|---|
| `_id` | the **group key**: a field path (`"$category"`), an expression, a document of fields, or `null` for "one group for everything". **Required** |
| `<field1>`, `<field2>` | names of the output fields |
| `<accumulator>` | the function: `$sum`, `$avg`, `$min`, `$max`, `$push`, ... |
| `<expression>` | what the accumulator works on, e.g. `"$amount"` or `1` |

### Sample data `sales`
| _id | product | category | amount |
|---|---|---|---|
| 1 | Pen | Stationery | 100 |
| 2 | Bag | Travel | 150 |
| 3 | Notebook | Stationery | 120 |
| 4 | Bottle | Travel | 200 |

### Example 1: count all documents
`_id: null` → one group; `$sum: 1` adds 1 for every document.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: null, count: { $sum: 1 } } }
]).toArray());
// result: [ { _id: null, count: 4 } ]
```

### Example 2: distinct values
Group by a field with **no accumulators**. Each unique value appears **once**.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: "$category" } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'Stationery' }, { _id: 'Travel' } ]
```

### Example 3: total amount per category
`$sum` with a **field path** adds up the values of that field.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: "$category", totalAmount: { $sum: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', totalAmount: 220 }, { _id: 'Travel', totalAmount: 350 } ]
```

### Example 4: count, sum and average together
Several accumulators in **one** `$group`:

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: {
      _id: "$category",
      count:         { $sum: 1 },
      totalAmount:   { $sum: "$amount" },
      averageAmount: { $avg: "$amount" },
      maxAmount:     { $max: "$amount" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', count: 2, totalAmount: 220, averageAmount: 110, maxAmount: 120 },
//   { _id: 'Travel',     count: 2, totalAmount: 350, averageAmount: 175, maxAmount: 200 } ]
```

### Example 5: group by `null` for a grand total
```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: null, totalAmount: { $sum: "$amount" } } }
]).toArray());
// result: [ { _id: null, totalAmount: 570 } ]
```

### Grouping by several fields
Put a **document** in `_id`. Each unique combination becomes one group.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, category: "Stationery", city: "Pune",  amount: 100 },
  { _id: 2, category: "Travel",     city: "Pune",  amount: 150 },
  { _id: 3, category: "Stationery", city: "Delhi", amount: 120 },
  { _id: 4, category: "Stationery", city: "Pune",  amount: 80 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: { category: "$category", city: "$city" }, total: { $sum: "$amount" } } },
  { $sort: { "_id.category": 1, "_id.city": 1 } }
]).toArray());
// result:
// [ { _id: { category: 'Stationery', city: 'Delhi' }, total: 120 },
//   { _id: { category: 'Stationery', city: 'Pune' }, total: 180 },
//   { _id: { category: 'Travel', city: 'Pune' }, total: 150 } ]
```

### `$group` with `$match`, `$sort` and `$project`
A full report: only sales of 100 or more (**WHERE**), total per category, keep categories with total above 200 (**HAVING**), sort, and rename fields.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 },
  { _id: 5, product: "Eraser",   category: "Stationery", amount: 10 },
  { _id: 6, product: "Cap",      category: "Clothing",   amount: 180 }
]);

printjson(db.sales.aggregate([
  { $match: { amount: { $gte: 100 } } },                                // WHERE
  { $group: { _id: "$category", total: { $sum: "$amount" } } },        // GROUP BY
  { $match: { total: { $gt: 200 } } },                                  // HAVING
  { $sort: { total: -1 } },                                             // ORDER BY
  { $project: { _id: 0, category: "$_id", total: 1 } }                  // SELECT ... AS
]).toArray());
// result: [ { total: 350, category: 'Travel' }, { total: 220, category: 'Stationery' } ]
```

The same in SQL (my addition):

```sql
-- no-run
SELECT category, SUM(amount) AS total
FROM sales
WHERE amount >= 100
GROUP BY category
HAVING SUM(amount) > 200
ORDER BY total DESC;
```

### One line to remember
`$group` needs an `_id` (the key; `null` = everything); every other field must use an accumulator.

## ===== $lookup =====
**`$lookup`** joins documents from **another collection** inside a pipeline. It works like a SQL **LEFT OUTER JOIN**.

How it behaves:
- Takes each document of the **source** collection and finds matching documents in the **foreign** collection (`from`).
- Matching is done by a **local field** and a **foreign field** (or by a sub-pipeline).
- All matches are put into a **new array field** (`as`).
- If nothing matches, the source document is **still returned**, with an **empty array**.

```
 orders (source)                       customers (from)
 +------------------------+            +---------------------------+
 | _id: 101               |  customer  | _id: 1, name: "Asha"      |
 | customer_id: 1  -------+--- _id ===>| _id: 2, name: "Ravi"      |
 +------------------------+            +---------------------------+
               |
               v   $lookup
 { _id: 101, customer_id: 1, customer_details: [ { _id: 1, name: "Asha", ... } ] }
```

### Why use it
- Combine data from two collections **without copying** it into both.
- Get related data in **one request** instead of many queries.
- Do SQL-style joins on the flexible document model.
- Build **reports** that need several collections.

### Syntax (equality form)
```javascript
// no-run
{
  $lookup: {
    from: "<foreign collection>",
    localField: "<field in the input documents>",
    foreignField: "<field in the foreign documents>",
    as: "<output array field>"
  }
}
```

| Field | Meaning |
|---|---|
| `from` | the other collection (same database) |
| `localField` | field in the current documents to match on |
| `foreignField` | field in `from` documents to match on |
| `as` | name of the new **array** field that holds the matches |

### Sample data
`orders`:

| _id | order_number | customer_id |
|---|---|---|
| 101 | ORD-1 | 1 |
| 102 | ORD-2 | 2 |
| 103 | ORD-3 | 9 (no such customer) |

`customers`:

| _id | name | email |
|---|---|---|
| 1 | Asha | asha@example.com |
| 2 | Ravi | ravi@example.com |

### Example 1: simple equality join
```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 },
  { _id: 103, order_number: "ORD-3", customer_id: 9 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      localField: "customer_id",
      foreignField: "_id",
      as: "customer_details"
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1,
//     customer_details: [ { _id: 1, name: 'Asha', email: 'asha@example.com' } ] },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2,
//     customer_details: [ { _id: 2, name: 'Ravi', email: 'ravi@example.com' } ] },
//   { _id: 103, order_number: 'ORD-3', customer_id: 9, customer_details: [] } ]
```

Order 103 has no matching customer, but it is still in the result with `customer_details: []`. That is the **left outer join** behaviour.

### Example 2: `let` + `pipeline` + `$expr`
The second form is more flexible. You:
1. Define **variables** from the current document with **`let`**.
2. Write a **sub-pipeline** that runs on the `from` collection.
3. Inside it, compare fields with the variables using **`$expr`** and `$$variableName`.

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 },
  { _id: 103, order_number: "ORD-3", customer_id: 9 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      let: { customerId: "$customer_id" },              // variable from the order
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$customerId"] } } },  // $$ = variable
        { $project: { _id: 0, name: 1 } }               // (my addition) shape the matches
      ],
      as: "customer_details"
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1, customer_details: [ { name: 'Asha' } ] },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2, customer_details: [ { name: 'Ravi' } ] },
//   { _id: 103, order_number: 'ORD-3', customer_id: 9, customer_details: [] } ]
```

`$customer_id` (one `$`) is a **field**; `$$customerId` (two `$`) is a **variable**. The `as` array is **always** added, even when empty.

### Example 3: flatten the match with `$mergeObjects`
`$lookup` always gives an **array**. Often there is exactly one match, and you want a single **object**. Take element 0 with **`$arrayElemAt`** and combine with **`$mergeObjects`**.

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "customer_info" } },
  { $addFields: {
      customer_details: {
        $mergeObjects: [ { $arrayElemAt: ["$customer_info", 0] } ]   // first match as an object
      }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1,
//     customer_info: [ { _id: 1, name: 'Asha', email: 'asha@example.com' } ],
//     customer_details: { _id: 1, name: 'Asha', email: 'asha@example.com' } },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2,
//     customer_info: [ { _id: 2, name: 'Ravi', email: 'ravi@example.com' } ],
//     customer_details: { _id: 2, name: 'Ravi', email: 'ravi@example.com' } } ]
```

(my addition) A common trick is to **merge the customer fields into the order itself**, then drop the array:

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([ { _id: 101, order_number: "ORD-1", customer_id: 1 } ]);
db.customers.insertMany([ { _id: 1, name: "Asha", email: "asha@example.com" } ]);

printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" } },
  { $replaceRoot: { newRoot: { $mergeObjects: [ { $arrayElemAt: ["$c", 0] }, "$$ROOT" ] } } },
  { $unset: "c" }
]).toArray());
// result:
// [ { _id: 101, name: 'Asha', email: 'asha@example.com', order_number: 'ORD-1', customer_id: 1 } ]
```

`$$ROOT` is the whole current document. It comes **last** in `$mergeObjects`, so the order's `_id` (101) wins over the customer's `_id` (1).

### Example 4: several joins (a nested `$lookup`)
A `$lookup` sub-pipeline can contain **another** `$lookup`. Here: orders → customers → the products each customer bought. This is a **correlated subquery**: the inner pipeline uses a value from the outer document.

```javascript
db.orders.drop();
db.customers.drop();
db.products.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha" },
  { _id: 2, name: "Ravi" }
]);
db.products.insertMany([
  { _id: "P1", name: "Pen",    customer_id: 1 },
  { _id: "P2", name: "Bag",    customer_id: 1 },
  { _id: "P3", name: "Bottle", customer_id: 2 }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      let: { cid: "$customer_id" },
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$cid"] } } },
        { $lookup: {                                  // join number 2, inside join number 1
            from: "products",
            localField: "_id",
            foreignField: "customer_id",
            as: "products_ordered"
        } },
        { $project: { _id: 0, name: 1, "products_ordered.name": 1 } }
      ],
      as: "customer_details"
  } },
  { $project: { _id: 0, order_number: 1, customer_details: 1 } },
  { $sort: { order_number: 1 } }
]).toArray());
// result:
// [ { order_number: 'ORD-1',
//     customer_details: [ { name: 'Asha', products_ordered: [ { name: 'Pen' }, { name: 'Bag' } ] } ] },
//   { order_number: 'ORD-2',
//     customer_details: [ { name: 'Ravi', products_ordered: [ { name: 'Bottle' } ] } ] } ]
```

### (my addition) More `$lookup` tips
- Since **5.0** you can mix both forms: `localField` + `foreignField` **and** a `pipeline` (the pipeline then only shapes the matches).
- Put an **index** on the `foreignField` (here `customers._id` already has one). Without it, every source document scans the whole foreign collection.
- Join then **`$unwind`** the array to get one flat document per match (like an SQL **INNER JOIN**, because `$unwind` drops documents with empty arrays).

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, customer_id: 1, total: 300 },
  { _id: 102, customer_id: 2, total: 150 },
  { _id: 103, customer_id: 9, total: 90 }
]);
db.customers.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);

// INNER JOIN style: $lookup + $unwind
printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" } },
  { $unwind: "$c" },                       // order 103 has no customer -> dropped
  { $project: { _id: 1, total: 1, customer: "$c.name" } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, total: 300, customer: 'Asha' }, { _id: 102, total: 150, customer: 'Ravi' } ]
```

### SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT * FROM orders o LEFT JOIN customers c ON o.customer_id = c._id` | `$lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" }` |
| `... INNER JOIN ...` | `$lookup` + `$unwind: "$c"` |
| `... JOIN ... ON a.x = b.y AND b.z > 5` | `$lookup` with `let` + `pipeline` + `$expr` |

### One line to remember
`$lookup` is a left outer join that puts the matches into an array; add `$unwind` to make it an inner join.

## ===== $first =====
**`$first`** is an accumulator used inside **`$group`**. It returns the value of a field from the **first document of each group**.

Key points:
- Used inside `$group`.
- Returns **one field's value** from the first document in each group.
- "First" depends on the **order the documents arrive in**. So you almost always put a **`$sort` before `$group`**.
- Useful to pick a **representative** value per group: the oldest, the latest, the cheapest.

### Syntax
```javascript
// no-run
{
  $group: {
    _id: <expression>,
    firstField: { $first: "$fieldName" }
  }
}
```

| Part | Meaning |
|---|---|
| `_id` | the group key |
| `firstField` | your name for the output field |
| `$first: "$fieldName"` | take `fieldName` from the first document of the group |

### Sample data `students`
| _id | name | age | grade |
|---|---|---|---|
| 1 | Asha | 15 | 10 |
| 2 | Ravi | 16 | 10 |
| 3 | Neha | 16 | 11 |
| 4 | Karan | 17 | 11 |
| 5 | Meera | 18 | 12 |
| 6 | Arjun | 17 | 12 |

### Example 1: the oldest student in each grade
Sort by **grade ascending**, then **age descending**. So inside each grade the oldest student comes first, and `$first` picks them.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 },
  { _id: 5, name: "Meera", age: 18, grade: 12 },
  { _id: 6, name: "Arjun", age: 17, grade: 12 }
]);

printjson(db.students.aggregate([
  { $sort: { grade: 1, age: -1 } },
  { $group: { _id: "$grade", oldestStudent: { $first: "$name" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldestStudent: 'Ravi' },
//   { _id: 11, oldestStudent: 'Karan' },
//   { _id: 12, oldestStudent: 'Meera' } ]
```

How it works:
1. `$sort` orders by grade, then by age from high to low.
2. `$group` makes one group per grade.
3. `$first` takes the name from the first (= oldest) document of each group.

### Example 2: several fields — `$first` and `$last`
`$last` is the partner of `$first`: the value from the **last** document of the group. With the **same sort**, `$first` gives the oldest and `$last` the youngest.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 },
  { _id: 5, name: "Meera", age: 18, grade: 12 },
  { _id: 6, name: "Arjun", age: 17, grade: 12 }
]);

printjson(db.students.aggregate([
  { $sort: { grade: 1, age: -1 } },
  { $group: {
      _id: "$grade",
      oldest:    { $first: "$name" },
      oldestAge: { $first: "$age" },
      youngest:  { $last: "$name" },
      youngestAge: { $last: "$age" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldest: 'Ravi',  oldestAge: 16, youngest: 'Asha',  youngestAge: 15 },
//   { _id: 11, oldest: 'Karan', oldestAge: 17, youngest: 'Neha',  youngestAge: 16 },
//   { _id: 12, oldest: 'Meera', oldestAge: 18, youngest: 'Arjun', youngestAge: 17 } ]
```

**Warning:** without the `$sort`, `$first` / `$last` just return whatever document happened to arrive first or last. The result then has **nothing to do with age**. Always sort first if the meaning depends on order.

### (my addition) Other ways to get "first per group"
- `$first: "$$ROOT"` keeps the **whole first document**, not just one field.
- `$top` / `$bottom` (5.2+) take their own `sortBy`, so no separate `$sort` stage is needed. `$topN` / `$firstN` return the first **N** values.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 15, grade: 10 },
  { _id: 2, name: "Ravi",  age: 16, grade: 10 },
  { _id: 3, name: "Neha",  age: 16, grade: 11 },
  { _id: 4, name: "Karan", age: 17, grade: 11 }
]);

printjson(db.students.aggregate([
  { $group: {
      _id: "$grade",
      oldest: { $top: { sortBy: { age: -1 }, output: "$name" } },
      twoYoungest: { $bottomN: { n: 2, sortBy: { age: -1 }, output: "$name" } }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 10, oldest: 'Ravi', twoYoungest: [ 'Ravi', 'Asha' ] },
//   { _id: 11, oldest: 'Karan', twoYoungest: [ 'Karan', 'Neha' ] } ]
```

### SQL ↔ MongoDB (my addition)
In SQL, "first row per group" usually needs a window function:

```sql
-- no-run
SELECT grade, name AS oldest_student
FROM (
  SELECT grade, name, ROW_NUMBER() OVER (PARTITION BY grade ORDER BY age DESC) AS rn
  FROM students
) t
WHERE rn = 1;
```

In MongoDB it is `$sort` + `$group` with `$first`.

### One line to remember
`$first` takes the value from the first document of each group, so sort before you group.

## ===== Map-Reduce =====
**Map-Reduce** is an **old** way to aggregate in MongoDB. It is now **replaced by the aggregation pipeline** and is **deprecated** (since 5.0).

The idea:
- It processes large data sets to aggregate them.
- **map** function: runs once per document and calls **`emit(key, value)`**.
- **reduce** function: gets **one key and an array of all values** emitted for that key, and combines them into one value.
- The result is written into a **new collection** (or returned inline).
- You write your own logic in JavaScript: sum, max, average, anything.

```
 documents          map()                 group by key            reduce()
 {sec:A, m:80} --> emit("A", 80) --\
 {sec:A, m:90} --> emit("A", 90) ---+--> "A": [80, 90]    --> "A": 90
 {sec:B, m:99} --> emit("B", 99) ---+--> "B": [99, 70]    --> "B": 99
 {sec:B, m:70} --> emit("B", 70) --/
```

### Syntax
```javascript
// no-run
db.collection.mapReduce(
  mapFunction,            // function () { emit(key, value); }
  reduceFunction,         // function (key, values) { return result; }
  {
    query: <filter>,      // optional: only these documents are mapped
    out: "<collection>"   // where to store the result ({ inline: 1 } = return it)
  }
)
```

| Part | Meaning |
|---|---|
| **map** | calls `emit(key, value)`. The key works like **GROUP BY** in SQL. Inside it, `this` is the current document |
| **reduce** | receives `(key, values)` and returns one combined value (sum, max, average...) |
| **query** | filters the input documents first |
| **out** | the output collection name, or `{ inline: 1 }` |

### Does it still work in MongoDB 9.0?
I checked on **MongoDB 9.0.4** with mongosh 2.14 (my addition):
- `db.collection.mapReduce()` **still runs**, but mongosh prints a warning:
  `DeprecationWarning: Collection.mapReduce() is deprecated. Use an aggregation instead.`
- The server-side JavaScript **does not have `Array.max`**. Old examples that use it fail. **`Array.sum`** and **`Array.avg`** still exist.

```javascript
// no-run
// Deliberate error: Array.max does not exist in MongoDB 9.0's server JavaScript.
db.marks.mapReduce(
  function () { emit(this.sec, this.marks); },
  function (key, values) { return Array.max(values); },
  { out: "max_marks" }
);
// MongoServerError: Executor error during MapReduce command on namespace: ...marks ::
//   caused by :: Failed to invoke JS function :: ... 'Array.max is not a function' ...
```

So in the runnable examples below I use plain JavaScript `Math.max`.

### Steps: highest marks per section
Sample data:

| _id | sec | marks |
|---|---|---|
| 1 | A | 80 |
| 2 | A | 90 |
| 3 | B | 99 |
| 4 | B | 70 |
| 5 | C | 90 |

1. **Map**: emit `sec` as the key and `marks` as the value.
2. **Reduce**: return the biggest value.
3. **Run** `mapReduce` with `out` = a new collection.
4. **Read** the new collection with `find()`.

```javascript
db.marks.drop();
db.max_marks.drop();
db.marks.insertMany([
  { _id: 1, sec: "A", marks: 80 }, { _id: 2, sec: "A", marks: 90 },
  { _id: 3, sec: "B", marks: 99 }, { _id: 4, sec: "B", marks: 70 },
  { _id: 5, sec: "C", marks: 90 }
]);

// Step 1: map
const mapFn = function () { emit(this.sec, this.marks); };
// Step 2: reduce
const reduceFn = function (key, values) { return Math.max.apply(null, values); };
// Step 3: run (deprecated: mongosh prints a DeprecationWarning)
printjson(db.marks.mapReduce(mapFn, reduceFn, { out: "max_marks" }));
// result: { result: 'max_marks', ok: 1 }
// Step 4: read the output; each document is { _id: <key>, value: <reduced value> }
printjson(db.max_marks.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'A', value: 90 }, { _id: 'B', value: 99 }, { _id: 'C', value: 90 } ]
```

The **modern replacement** is one `$group`:

```javascript
db.marks.drop();
db.marks.insertMany([
  { _id: 1, sec: "A", marks: 80 }, { _id: 2, sec: "A", marks: 90 },
  { _id: 3, sec: "B", marks: 99 }, { _id: 4, sec: "B", marks: 70 },
  { _id: 5, sec: "C", marks: 90 }
]);

printjson(db.marks.aggregate([
  { $group: { _id: "$sec", value: { $max: "$marks" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'A', value: 90 }, { _id: 'B', value: 99 }, { _id: 'C', value: 90 } ]
```

### Examples on an `employee` collection
| _id | name | age | rank |
|---|---|---|---|
| 1 | Asha | 25 | 3 |
| 2 | Ravi | 25 | 5 |
| 3 | Neha | 30 | 2 |
| 4 | Karan | 30 | 4 |
| 5 | Meera | 30 | 6 |
| 6 | Arjun | 35 | 1 |

#### Example 1: sum of ranks per age
Map emits `age` → `rank`; reduce uses `Array.sum`.

```javascript
db.employee.drop();
db.rank_sum.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

db.employee.mapReduce(
  function () { emit(this.age, this.rank); },
  function (key, values) { return Array.sum(values); },
  { out: "rank_sum" }
);
printjson(db.rank_sum.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 8 }, { _id: 30, value: 12 }, { _id: 35, value: 1 } ]
```

Age 35 has only **one** value. MongoDB does **not call reduce** for a key with a single value; it stores the value as it is. (my addition)

#### Example 2: average rank per age
Same map; reduce uses `Array.avg`. I also add a **`query`** to skip rank 6.

```javascript
db.employee.drop();
db.rank_avg.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

db.employee.mapReduce(
  function () { emit(this.age, this.rank); },
  function (key, values) { return Array.avg(values); },
  { query: { rank: { $lt: 6 } }, out: "rank_avg" }
);
printjson(db.rank_avg.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 4 }, { _id: 30, value: 3 }, { _id: 35, value: 1 } ]
```

**Careful (my addition):** averaging inside `reduce` is **only safe for small data**. MongoDB may call `reduce` **several times** for the same key (re-reduce), feeding earlier averages back in, and an "average of averages" is wrong. The correct pattern emits `{ sum, count }` and divides in a `finalize` function. The pipeline's `$avg` has no such trap.

Pipeline replacements for both examples:

```javascript
db.employee.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

// Example 1 -> $group + $sum
printjson(db.employee.aggregate([
  { $group: { _id: "$age", value: { $sum: "$rank" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 25, value: 8 }, { _id: 30, value: 12 }, { _id: 35, value: 1 } ]

// Example 2 -> $match (the query) + $group + $avg, saved like "out" with $out
db.employee.aggregate([
  { $match: { rank: { $lt: 6 } } },
  { $group: { _id: "$age", value: { $avg: "$rank" } } },
  { $out: "rank_avg_pipeline" }
]);
printjson(db.rank_avg_pipeline.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 4 }, { _id: 30, value: 3 }, { _id: 35, value: 1 } ]
db.rank_avg_pipeline.drop();
```

### Map-Reduce → pipeline mapping (my addition)
| Map-Reduce part | Pipeline equivalent |
|---|---|
| `query` | `$match` |
| `map` + `emit(key, value)` | `$group: { _id: <key>, ... }` (plus `$project`/`$unwind` to shape values) |
| `reduce` | accumulators: `$sum`, `$avg`, `$max`, `$push`, or `$accumulator` for custom JS |
| `finalize` | `$project` / `$addFields` after `$group` |
| `sort`, `limit` | `$sort`, `$limit` before `$group` |
| `out: "coll"` | `$out` or `$merge` |
| `out: { inline: 1 }` | just read the cursor |

### When people used Map-Reduce (the old reasons)
- **Large data sets**, when the old pipeline was too slow or limited.
- **Complex logic** that was hard to write as pipeline stages.
- **Custom JavaScript** transformations.
- It was claimed to be **faster** for some large sum / average / max jobs.

Today these reasons are mostly gone (my addition): the pipeline is faster (no JavaScript), it can spill to disk, and `$function` / `$accumulator` allow custom JS when really needed.

### Limitations
- For **simple** aggregations (sum, count, average) the pipeline is **more efficient**.
- Map-Reduce has **more overhead** (JavaScript, extra collections) and is **slower** for simple queries.
- It is **deprecated**: new code should not use it. (my addition)

### One line to remember
Map-Reduce = `emit` in map + combine in reduce; it still runs in 9.0 but is deprecated, so write a `$group` pipeline instead.

## ===== Extra Stages (my addition) =====
These stages are not covered on the source pages, but they are used all the time in real reports. Everything in this topic is (my addition).

### More on `$unwind` (my addition)
The most common pattern is **`$unwind` → `$group`**: open an array, then count or sum its elements across all documents.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", items: [ { sku: "pen", qty: 2 }, { sku: "bag", qty: 1 } ] },
  { _id: 2, customer: "Ravi", items: [ { sku: "pen", qty: 5 } ] },
  { _id: 3, customer: "Neha", items: [ { sku: "bottle", qty: 1 }, { sku: "pen", qty: 1 } ] }
]);

// total quantity sold per SKU
printjson(db.orders.aggregate([
  { $unwind: "$items" },                                   // one doc per line item
  { $group: { _id: "$items.sku", qty: { $sum: "$items.qty" } } },
  { $sort: { qty: -1, _id: 1 } }
]).toArray());
// result: [ { _id: 'pen', qty: 8 }, { _id: 'bag', qty: 1 }, { _id: 'bottle', qty: 1 } ]
```

### More on `$project` and `$addFields` (my addition)
| | `$project` | `$addFields` / `$set` |
|---|---|---|
| Fields you don't mention | **dropped** (in inclusion mode) | **kept** |
| Good for | the final shape of the output | adding a computed field in the middle |

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", price: 120, qty: 3, city: "Pune" },
  { _id: 2, customer: "Ravi", price: 80,  qty: 5, city: "Delhi" }
]);

// $addFields: keeps every field and adds "total"
printjson(db.orders.aggregate([
  { $addFields: { total: { $multiply: ["$price", "$qty"] } } }
]).toArray());
// result:
// [ { _id: 1, customer: 'Asha', price: 120, qty: 3, city: 'Pune', total: 360 },
//   { _id: 2, customer: 'Ravi', price: 80, qty: 5, city: 'Delhi', total: 400 } ]

// $project: only what you list, with computed and renamed fields
printjson(db.orders.aggregate([
  { $project: {
      _id: 0,
      who: { $toUpper: "$customer" },
      total: { $multiply: ["$price", "$qty"] },
      big: { $gte: [ { $multiply: ["$price", "$qty"] }, 400 ] }
  } }
]).toArray());
// result: [ { who: 'ASHA', total: 360, big: false }, { who: 'RAVI', total: 400, big: true } ]
```

### `$facet` — several pipelines on the same input (my addition)
`$facet` runs **several sub-pipelines** on the **same** input documents and returns **one document** with one array per sub-pipeline. Typical use: a search page that needs the results **and** the total count **and** filter counts in one request.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 20,  category: "Stationery" },
  { _id: 2, name: "Notebook", price: 60,  category: "Stationery" },
  { _id: 3, name: "Bag",      price: 900, category: "Travel" },
  { _id: 4, name: "Bottle",   price: 250, category: "Travel" },
  { _id: 5, name: "Cap",      price: 300, category: "Clothing" }
]);

printjson(db.products.aggregate([
  { $facet: {
      firstPage:  [ { $sort: { price: 1 } }, { $limit: 2 }, { $project: { _id: 0, name: 1 } } ],
      totalCount: [ { $count: "n" } ],
      byCategory: [ { $sortByCount: "$category" }, { $sort: { count: -1, _id: 1 } } ]
  } }
]).toArray());
// result:
// [ { firstPage: [ { name: 'Pen' }, { name: 'Notebook' } ],
//     totalCount: [ { n: 5 } ],
//     byCategory: [ { _id: 'Stationery', count: 2 }, { _id: 'Travel', count: 2 },
//                   { _id: 'Clothing', count: 1 } ] } ]
```

### `$bucket` — group into ranges (my addition)
`$bucket` puts documents into **ranges** (buckets) by a numeric (or date) field. You give the **boundaries**; each bucket is `[lower, upper)` — the lower value is included, the upper is not. `default` catches values outside all ranges. `$bucketAuto` picks the boundaries for you.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 20 },
  { _id: 2, name: "Notebook", price: 60 },
  { _id: 3, name: "Bag",      price: 900 },
  { _id: 4, name: "Bottle",   price: 250 },
  { _id: 5, name: "Cap",      price: 300 },
  { _id: 6, name: "Laptop",   price: 55000 }
]);

printjson(db.products.aggregate([
  { $bucket: {
      groupBy: "$price",
      boundaries: [0, 100, 500, 1000],     // buckets: [0,100) [100,500) [500,1000)
      default: "1000+",                    // everything else
      output: { count: { $sum: 1 }, names: { $push: "$name" } }
  } }
]).toArray());
// result:
// [ { _id: 0, count: 2, names: [ 'Pen', 'Notebook' ] },
//   { _id: 100, count: 2, names: [ 'Bottle', 'Cap' ] },
//   { _id: 500, count: 1, names: [ 'Bag' ] },
//   { _id: '1000+', count: 1, names: [ 'Laptop' ] } ]
```

SQL equivalent: `GROUP BY CASE WHEN price < 100 THEN 0 WHEN price < 500 THEN 100 ... END`.

### `$merge` — upsert the result into a collection (my addition)
`$merge` (4.2+) is the flexible version of `$out`. It must also be the **last stage**. For each result document it looks for a match in the target (by `on`, default `_id`) and then:

| Option | Choices |
|---|---|
| `whenMatched` | `"replace"`, `"merge"` (default: merge fields), `"keepExisting"`, `"fail"`, or a pipeline |
| `whenNotMatched` | `"insert"` (default), `"discard"`, `"fail"` |

Example: keep a **daily totals** collection up to date, day after day, without losing old days.

```javascript
db.sales.drop();
db.daily_totals.drop();
db.sales.insertMany([
  { _id: 1, day: "2026-03-01", amount: 100 },
  { _id: 2, day: "2026-03-01", amount: 50 },
  { _id: 3, day: "2026-03-02", amount: 70 }
]);

function refresh() {
  db.sales.aggregate([
    { $group: { _id: "$day", total: { $sum: "$amount" } } },
    { $merge: { into: "daily_totals", on: "_id", whenMatched: "replace", whenNotMatched: "insert" } }
  ]);
}
refresh();
printjson(db.daily_totals.find().sort({ _id: 1 }).toArray());
// result: [ { _id: '2026-03-01', total: 150 }, { _id: '2026-03-02', total: 70 } ]

// new sales arrive; old sales are archived (deleted from "sales")
db.sales.deleteMany({ day: "2026-03-01" });
db.sales.insertMany([ { _id: 4, day: "2026-03-02", amount: 30 }, { _id: 5, day: "2026-03-03", amount: 40 } ]);
refresh();
printjson(db.daily_totals.find().sort({ _id: 1 }).toArray());
// result:
// [ { _id: '2026-03-01', total: 150 },     <- kept ($out would have removed it)
//   { _id: '2026-03-02', total: 100 },     <- replaced with the new total
//   { _id: '2026-03-03', total: 40 } ]     <- inserted
```

### `$setWindowFields` — window functions (my addition)
`$setWindowFields` (5.0+) is MongoDB's version of SQL **window functions** (`OVER (PARTITION BY ... ORDER BY ...)`). Unlike `$group`, it **keeps every document** and **adds** a computed field such as a running total or a rank.

| Part | SQL equivalent |
|---|---|
| `partitionBy` | `PARTITION BY` |
| `sortBy` | `ORDER BY` inside `OVER` |
| `output: { f: { $sum: ..., window: { documents: ["unbounded", "current"] } } }` | `SUM(...) OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| `$rank`, `$denseRank`, `$documentNumber` | `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()` |

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, rep: "Asha", day: ISODate("2026-03-01"), amount: 100 },
  { _id: 2, rep: "Asha", day: ISODate("2026-03-02"), amount: 300 },
  { _id: 3, rep: "Asha", day: ISODate("2026-03-03"), amount: 200 },
  { _id: 4, rep: "Ravi", day: ISODate("2026-03-01"), amount: 250 },
  { _id: 5, rep: "Ravi", day: ISODate("2026-03-02"), amount: 250 }
]);

printjson(db.sales.aggregate([
  { $setWindowFields: {
      partitionBy: "$rep",
      sortBy: { day: 1 },
      output: {
        runningTotal: { $sum: "$amount", window: { documents: ["unbounded", "current"] } }
      }
  } },
  { $setWindowFields: {
      partitionBy: "$rep",
      sortBy: { amount: -1 },
      output: { rankInRep: { $rank: {} } }
  } },
  { $project: { _id: 1, rep: 1, amount: 1, runningTotal: 1, rankInRep: 1 } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 1, rep: 'Asha', amount: 100, runningTotal: 100, rankInRep: 3 },
//   { _id: 2, rep: 'Asha', amount: 300, runningTotal: 400, rankInRep: 1 },
//   { _id: 3, rep: 'Asha', amount: 200, runningTotal: 600, rankInRep: 2 },
//   { _id: 4, rep: 'Ravi', amount: 250, runningTotal: 250, rankInRep: 1 },
//   { _id: 5, rep: 'Ravi', amount: 250, runningTotal: 500, rankInRep: 1 } ]
```

Ravi's two sales have the **same** amount, so both get rank 1 (ties share a rank, like SQL `RANK()`).

### One line to remember
`$facet` = many pipelines at once, `$bucket` = ranges, `$merge` = upsert results, `$setWindowFields` = running totals and ranks without losing rows.

## ===== Mini Project: Sales Analytics (my addition) =====
A small shop "Orbit Stationers" has three collections. We build a report with one pipeline per question, then save a dashboard collection.

```
  customers (_id, name, city)          products (_id, name, category, price)
        ^                                       ^
        | customer_id                           | items.product_id
        |                                       |
  orders (_id, customer_id, date, status, items: [ { product_id, qty } ])
```

Questions:
1. Revenue per **category** (only delivered orders).
2. **Top 2 customers** by spend, with their names and cities.
3. **Monthly revenue** with a running total.
4. Orders by **size band** (small / medium / large).
5. Save everything as a **dashboard** collection with `$merge`.

Every block below re-creates the same data, so each one runs alone.

### Data
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha",  city: "Pune" },
  { _id: "C2", name: "Ravi",  city: "Delhi" },
  { _id: "C3", name: "Neha",  city: "Pune" },
  { _id: "C4", name: "Karan", city: "Mumbai" }
]);
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);
print(db.orders.countDocuments({ status: "delivered" }));
// result: 5
```

The key building block is a **line-item view**: unwind the items, join the product, compute `lineTotal = price × qty`. Questions 1, 3 and 4 all start from it.

### Q1. Revenue per category
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },                       // WHERE
  { $unwind: "$items" },                                     // one doc per line item
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },                                         // exactly one product per item
  { $group: {
      _id: "$p.category",
      revenue: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
      unitsSold: { $sum: "$items.qty" }
  } },
  { $sort: { revenue: -1 } }
]).toArray());
// result:
// [ { _id: 'Bags', revenue: 1800, unitsSold: 2 },
//   { _id: 'Electronics', revenue: 1400, unitsSold: 2 },
//   { _id: 'Stationery', revenue: 720, unitsSold: 22 } ]
```

Check by hand: Stationery = pens (10 + 5) × 20 = 300, notebooks (2 + 5) × 60 = 420 → 720. The cancelled order 4 is not counted.

### Q2. Top 2 customers by spend
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha",  city: "Pune" },
  { _id: "C2", name: "Ravi",  city: "Delhi" },
  { _id: "C3", name: "Neha",  city: "Pune" },
  { _id: "C4", name: "Karan", city: "Mumbai" }
]);
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: {
      _id: "$customer_id",
      spend: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
      orders: { $addToSet: "$_id" }
  } },
  { $sort: { spend: -1 } },
  { $limit: 2 },                                                       // top-N
  { $lookup: { from: "customers", localField: "_id", foreignField: "_id", as: "c" } },
  { $project: {
      _id: 0,
      name: { $first: "$c.name" },             // $first as an array expression
      city: { $first: "$c.city" },
      spend: 1,
      orderCount: { $size: "$orders" }
  } }
]).toArray());
// result:
// [ { spend: 1600, name: 'Karan', city: 'Mumbai', orderCount: 1 },
//   { spend: 1120, name: 'Asha', city: 'Pune', orderCount: 2 } ]
```

Tip: the second `$lookup` runs **after** `$limit`, so it joins only 2 documents, not all customers.

### Q3. Monthly revenue with a running total
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$date" } },   // "2026-01"
      revenue: { $sum: { $multiply: ["$p.price", "$items.qty"] } }
  } },
  { $setWindowFields: {
      sortBy: { _id: 1 },
      output: { runningTotal: { $sum: "$revenue", window: { documents: ["unbounded", "current"] } } }
  } },
  { $project: { _id: 0, month: "$_id", revenue: 1, runningTotal: 1 } }
]).toArray());
// result:
// [ { revenue: 1220, runningTotal: 1220, month: '2026-01' },
//   { revenue: 800, runningTotal: 2020, month: '2026-02' },
//   { revenue: 1900, runningTotal: 3920, month: '2026-03' } ]
```

### Q4. Orders by size band
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$_id", orderTotal: { $sum: { $multiply: ["$p.price", "$items.qty"] } } } },  // back to 1 doc per order
  { $bucket: {
      groupBy: "$orderTotal",
      boundaries: [0, 500, 1000],
      default: "large",
      output: { orders: { $sum: 1 }, ids: { $push: "$_id" } }
  } },
  { $set: { band: { $switch: { branches: [
      { case: { $eq: ["$_id", 0] },   then: "small (<500)" },
      { case: { $eq: ["$_id", 500] }, then: "medium (500-999)" } ],
      default: "large (1000+)" } } } },
  { $set: { ids: { $sortArray: { input: "$ids", sortBy: 1 } } } },
  { $project: { _id: 0, band: 1, orders: 1, ids: 1 } }
]).toArray());
// result:
// [ { orders: 2, ids: [ 1, 5 ], band: 'small (<500)' },
//   { orders: 2, ids: [ 2, 3 ], band: 'medium (500-999)' },
//   { orders: 1, ids: [ 6 ], band: 'large (1000+)' } ]
```

### Q5. Save a dashboard with `$facet` + `$merge`
One pipeline computes several numbers at once and **upserts** them into `dashboard` under today's report key. Running it again just **replaces** that day's document.

```javascript
db.customers.drop(); db.products.drop(); db.orders.drop(); db.dashboard.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

function buildDashboard(reportDay) {
  db.orders.aggregate([
    { $facet: {
        statusCounts: [ { $sortByCount: "$status" } ],
        revenue: [
          { $match: { status: "delivered" } },
          { $unwind: "$items" },
          { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
          { $unwind: "$p" },
          { $group: { _id: null,
                      total: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
                      customers: { $addToSet: "$customer_id" } } }
        ]
    } },
    { $project: {
        _id: reportDay,
        delivered: { $first: { $filter: { input: "$statusCounts", cond: { $eq: ["$$this._id", "delivered"] } } } },
        cancelled: { $first: { $filter: { input: "$statusCounts", cond: { $eq: ["$$this._id", "cancelled"] } } } },
        totalRevenue: { $first: "$revenue.total" },
        activeCustomers: { $size: { $first: "$revenue.customers" } }
    } },
    { $set: { delivered: "$delivered.count", cancelled: "$cancelled.count" } },
    { $merge: { into: "dashboard", whenMatched: "replace", whenNotMatched: "insert" } }
  ]);
}

buildDashboard("2026-03-10");
buildDashboard("2026-03-10");          // run twice: still one document
printjson(db.dashboard.find().toArray());
// result:
// [ { _id: '2026-03-10', delivered: 5, cancelled: 1, totalRevenue: 3920, activeCustomers: 4 } ]
```

What each piece does:
- `$facet` runs the **status count** and the **revenue** sub-pipelines on the same orders.
- `$filter` + `$first` pick one entry out of the `statusCounts` array.
- `$merge` with `_id` = report day makes the job **safe to re-run** (idempotent).

### What I practised in this project
| Need | Stage |
|---|---|
| WHERE | `$match` |
| open line items | `$unwind` |
| JOIN product / customer | `$lookup` (+ `$unwind` for one-to-one) |
| GROUP BY + SUM | `$group` + `$sum` + `$multiply` |
| ORDER BY + LIMIT | `$sort` + `$limit` |
| running total | `$setWindowFields` |
| ranges | `$bucket` |
| several reports in one go | `$facet` |
| save / refresh | `$merge` |

### One line to remember
Build a report in small stages: filter → unwind → join → group → sort → save.

## ===== Summary =====
| Need | Use |
|---|---|
| Quick count | `countDocuments(filter)` / `estimatedDocumentCount()` |
| Unique values | `distinct()` or `$group` with only `_id` |
| Filter | `$match` (early, to use indexes) |
| Group + totals | `$group` with `$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`, `$first`, `$last` |
| Shape fields | `$project`, `$addFields` / `$set`, `$unset` |
| Arrays → documents | `$unwind` |
| Order / page | `$sort`, `$skip`, `$limit` |
| Count per value, sorted | `$sortByCount` |
| Join | `$lookup` |
| Save result | `$out` (replace) / `$merge` (upsert) |
| Computed updates | `updateMany(filter, [ { $set: ... } ])` |
| Legacy | `mapReduce()` (deprecated) and `count()` (deprecated) |

### One line to remember
Aggregation is a pipeline of small stages — `$match` early, `$group` to summarise, `$sort`/`$limit` to rank, `$lookup` to join, `$out`/`$merge` to save — and it replaces both `count()` and `mapReduce()`.

### Practice questions
1. Write a pipeline that returns the **average salary per department**, only for departments with **more than 2 employees**, sorted by average salary (highest first). Which stage plays the role of SQL `HAVING`?

<details><summary>Answer</summary>

```javascript
// no-run
db.employees.aggregate([
  { $group: { _id: "$department", avgSalary: { $avg: "$salary" }, n: { $sum: 1 } } },
  { $match: { n: { $gt: 2 } } },          // HAVING: a $match AFTER $group
  { $sort: { avgSalary: -1 } }
]);
```
The second `$match`, placed **after** `$group`, is the `HAVING`. It filters on the computed field `n`.
</details>

2. You run `{ $group: { _id: "$grade", top: { $first: "$name" } } }` and get a different name each time the data is reloaded. Why, and how do you fix it?

<details><summary>Answer</summary>

`$first` returns the value from whichever document reaches the group **first**. Without a `$sort` stage before `$group`, that order is not defined. Fix: add `{ $sort: { grade: 1, score: -1 } }` (or whatever decides "first") before the `$group`, or use `$top` with its own `sortBy`.
</details>

3. What is the difference between `$out` and `$merge`? A nightly job adds yesterday's totals to a `daily_totals` collection that must keep all older days. Which one do you use?

<details><summary>Answer</summary>

`$out` **replaces** the whole target collection with the pipeline result. `$merge` **upserts** each result document into the target (by `_id` or the `on` field) and leaves other documents alone. For the nightly job, use **`$merge`** (e.g. `whenMatched: "replace", whenNotMatched: "insert"`), because `$out` would delete all the older days.
</details>

4. Old code uses `db.orders.count({ status: "paid" })` and a `mapReduce` that sums `amount` per `customer`. Rewrite both for MongoDB 9.0.

<details><summary>Answer</summary>

```javascript
// no-run
db.orders.countDocuments({ status: "paid" });

db.orders.aggregate([
  { $group: { _id: "$customer", value: { $sum: "$amount" } } }
]);
```
Both old methods still run in 9.0 but print deprecation warnings; `countDocuments()` and a `$group` pipeline are the supported replacements.
</details>
