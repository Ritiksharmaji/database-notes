# MongoDB: An Introduction
> Part of **Introduction to NoSQL and MongoDB** (GeeksforGeeks MongoDB tutorial, section 1). Notes are in my own words.

**MongoDB** is a **document-oriented NoSQL database**. It stores data as flexible documents in **BSON** (Binary JSON) format, which makes saving and reading data fast.

**Licence note:** MongoDB Community Server uses the **SSPL** (Server Side Public License). The **Open Source Initiative (OSI)** does **not** accept SSPL as an open-source licence, because it puts extra conditions on companies that offer MongoDB as a cloud service. So people call it "source-available" rather than strictly "open source".

```
   MongoDB world, from big to small

   Server (mongod)
     └── Database          e.g. school
           └── Collection  e.g. courses        (like a table)
                 └── Document { ... }           (like a row)
                       └── Field: value         (like a column + its value)
```

## A simple MongoDB document
Here is one document that describes an online course:

```javascript
db.courses.drop();

db.courses.insertOne({
  _id: 1,
  title: "MongoDB for Beginners",
  instructor: "Ravi Kumar",
  url: "https://example.com/courses/mongodb",
  tags: ["NoSQL", "Database", "Beginner"],
  published: true,
  enrolled: 1250
});

printjson(db.courses.findOne({ _id: 1 }));
// result: { _id: 1, title: 'MongoDB for Beginners', instructor: 'Ravi Kumar', url: 'https://example.com/courses/mongodb',
//           tags: [ 'NoSQL', 'Database', 'Beginner' ], published: true, enrolled: 1250 }
```

| Field | Type | Meaning |
|---|---|---|
| `_id` | number here | the **unique identifier** of the document (primary key) |
| `title`, `instructor`, `url` | string | text values |
| `tags` | array of strings | several values in one field |
| `published` | boolean | `true` / `false` |
| `enrolled` | number | a count (how many students joined) |

## Working of MongoDB (sharded cluster)
When MongoDB runs as a **sharded cluster** (data split across many servers), these parts work together:

```
            +---------------------+
            | Client application  |   (your Node/Java/Python app)
            +----------+----------+
                       | read / write requests
                       v
            +---------------------+        +---------------------------+
            |  mongos (router)    | <----> | Config servers            |
            |  decides which shard|        | (metadata: which shard    |
            +----+-----------+----+        |  holds which data range)  |
                 |           |             +---------------------------+
        +--------v---+   +---v--------+
        |  Shard A   |   |  Shard B   |     each shard = a replica set
        | +--------+ |   | +--------+ |
        | |PRIMARY | |   | |PRIMARY | |  <- all writes go here
        | +---+----+ |   | +---+----+ |
        |   copy|    |   |   copy|    |
        | +---v----+ |   | +---v----+ |
        | |SECONDARY| |  | |SECONDARY| | <- copies; can serve reads
        | +--------+ |   | +--------+ |
        +------------+   +------------+
```

- **Client application** — sends read and write requests.
- **Query router (`mongos`)** — receives each request and works out **which shard(s)** must handle it.
- **Config servers** — store the cluster **metadata**, such as which shard owns which range of data.
- **Shards** — the data is split **horizontally** across shards. Each shard is a **replica set**.
- **Primary node** — inside a replica set, the primary accepts **all writes**.
- **Secondary nodes** — keep **copies** of the primary's data. They give **high availability** (one can become primary if the primary fails) and can serve **reads**.

You can see a real (one-member) replica set on my machine (my addition):

```javascript
// replset
const s = rs.status();
print("set name:", s.set, "| members:", s.members.length, "| this node:", s.members[0].stateStr);
// result: set name: rs0 | members: 1 | this node: PRIMARY
print(db.hello().isWritablePrimary);
// result: true
```

## CRUD operations
**CRUD** = the four basic things you do with data:

| Letter | Operation | MongoDB methods | SQL (my addition) |
|---|---|---|---|
| C | **Create** (insert) | `insertOne()`, `insertMany()` | `INSERT` |
| R | **Read** (find) | `find()`, `findOne()` | `SELECT` |
| U | **Update** | `updateOne()`, `updateMany()`, `replaceOne()` | `UPDATE` |
| D | **Delete** | `deleteOne()`, `deleteMany()` | `DELETE` |

```javascript
db.students.drop();

// Create
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   marks: 82 },
  { _id: 2, name: "Ravi",  city: "Delhi",  marks: 74 },
  { _id: 3, name: "Neha",  city: "Pune",   marks: 91 }
]);

// Read: students from Pune
printjson(db.students.find({ city: "Pune" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Neha' } ]

// Update: Ravi's marks become 79
printjson(db.students.updateOne({ name: "Ravi" }, { $set: { marks: 79 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// Delete: remove Neha
printjson(db.students.deleteOne({ name: "Neha" }));
// result: { acknowledged: true, deletedCount: 1 }

printjson(db.students.find().toArray());
// result: [ { _id: 1, name: 'Asha', city: 'Pune', marks: 82 }, { _id: 2, name: 'Ravi', city: 'Delhi', marks: 79 } ]
```

## Features of the MongoDB database
- **Document oriented** — related data lives **together in one document** (for example an order and its items), instead of being split into many tables.
- **Indexing** — indexes let MongoDB find matching documents **without scanning the whole collection**. This matters a lot when the collection is large.
- **Scalability** — **sharding** spreads data over many servers, and you can add new machines when you need more capacity.
- **Replication and high availability** — several **copies** of the data on different servers give **redundancy** and **fault tolerance**.
- **Aggregation** — summarise data, like SQL `GROUP BY`, with operators such as `$sum`, `$avg`, `$min` and `$max`.

Indexing and aggregation in action (my addition):

```javascript
db.orders.drop();

db.orders.insertMany([
  { _id: 1, customer: "Asha",  amount: 500 },
  { _id: 2, customer: "Ravi",  amount: 300 },
  { _id: 3, customer: "Asha",  amount: 700 },
  { _id: 4, customer: "Karan", amount: 200 }
]);

// Aggregation: total, average, min and max per customer (like GROUP BY)
printjson(db.orders.aggregate([
  { $group: { _id: "$customer", total: { $sum: "$amount" }, avg: { $avg: "$amount" },
              min: { $min: "$amount" }, max: { $max: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [
//   { _id: 'Asha',  total: 1200, avg: 600, min: 500, max: 700 },
//   { _id: 'Karan', total: 200,  avg: 200, min: 200, max: 200 },
//   { _id: 'Ravi',  total: 300,  avg: 300, min: 300, max: 300 }
// ]

// Indexing: without an index the plan is a collection scan; with one it is an index scan
print(db.orders.find({ customer: "Asha" }).explain().queryPlanner.winningPlan.stage);
// result: COLLSCAN
db.orders.createIndex({ customer: 1 });
const plan = db.orders.find({ customer: "Asha" }).explain().queryPlanner.winningPlan;
print(plan.stage, "->", plan.inputStage.stage);
// result: FETCH -> IXSCAN
```

`COLLSCAN` = read every document. `IXSCAN` = use the index to jump to the matching ones.

## Real-world applications of MongoDB
- **Websites and apps** — online shops keep **product catalogues**, **user profiles** and **order history**.
- **Real-time analytics** — companies watch user activity and sales **as they happen**, for example which product is selling most during a festival sale.
- **Content management and personalisation** — manage changing content and give **personal suggestions**, for example recommending films based on what a user watched.
- **Big data and IoT** — store large amounts of loosely structured data from **sensors**, **logs** and **social feeds**.

## Language support (official drivers)
MongoDB has official **drivers** (client libraries) for many languages, including:
**C, C++, C#, Go, Java, Node.js, Perl, PHP, Python, Ruby, Rust, Scala** and **Erlang**. (Some older ones, like Perl, are now community-maintained rather than official. — my addition)

**Note:** unlike a relational database, MongoDB **does not force a fixed schema**. This makes it easy to change the data shape as the application changes. (You can still add rules with **schema validation** if you want them. — my addition)

One line to remember: **MongoDB = BSON documents in collections, with indexes, aggregation, replica sets for safety and sharding for scale.**

---
← [Types of NoSQL Databases](03-types-of-nosql-databases.md) | [Section overview](README.md) · [Quick view](notes.md) | [How MongoDB Works](05-how-mongodb-works.md) →
