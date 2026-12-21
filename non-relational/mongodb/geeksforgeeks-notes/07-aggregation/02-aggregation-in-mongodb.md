# Aggregation in MongoDB
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**Aggregation** = sending documents through a series of **stages** that **filter**, **change**, **group** and **calculate**, so that the result is computed **inside the database**.

Why do it in the database?
- The work runs **step by step**, one stage after another.
- The calculation happens **on the server**, so the client (your app) does less work and less data travels over the network.
- You can **reshape** documents into exactly the form a report or dashboard needs.

## Ways to aggregate
MongoDB gives you more than one tool. You choose by how complex the analysis is.

| Approach | Methods | When to use |
|---|---|---|
| **Single-purpose aggregation** | `countDocuments()`, `estimatedDocumentCount()`, `distinct()` (and the old `count()`) | a quick count or a list of unique values |
| **Aggregation pipeline** | `db.collection.aggregate([...])` | almost everything else: grouping, joins, reports |
| **Map-Reduce** (old) | `db.collection.mapReduce(...)` | legacy code only; deprecated, see the Map-Reduce topic |

### 1. Single-purpose aggregation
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

### 2. The aggregation pipeline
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

### The five basic stages on one collection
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

## Using aggregation: the four steps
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

## What affects aggregation speed
- **How complex** the pipeline is (number and type of stages).
- **How much data** goes through it.
- **Server hardware**: CPU, RAM, disk.
- **Indexes**: a `$match` or `$sort` at the **start** of the pipeline can use an index, which is much faster.

Points to keep in mind:
- The framework is built for **large data** and complex work.
- Good **query design** and **indexes** make it faster.
- **Server configuration** decides how well it scales.
- Results differ for every workload, so **measure** (for example with `explain()`) and tune. (`explain()` as the measuring tool is my addition.)

## One line to remember
Use `countDocuments()` / `distinct()` for quick answers, and `aggregate([...])` for everything with grouping, reshaping or joining.

---
← [The pipeline picture](01-the-pipeline-picture.md) | [Section overview](README.md) · [Quick view](notes.md) | [Update with an Aggregation Pipeline](03-update-with-an-aggregation-pipeline.md) →
