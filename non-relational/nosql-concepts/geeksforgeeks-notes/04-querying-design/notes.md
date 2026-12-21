# NoSQL Querying and Design
> Source topics: GeeksforGeeks NoSQL tutorial, section 4. Notes are in my own words.

This section has two halves:

| Part | Topics | Main question |
|---|---|---|
| **Querying** | filter, logical and conditional operators | How do I **find** the documents I want? |
| **Design** | design principles, design steps, schema and relationships, denormalization | How do I **shape** documents so the queries are fast? |
| Related topic | migrating from SQL to NoSQL | How do I **move** an existing relational system to NoSQL? |

All runnable examples use **MongoDB** (mongosh), the most common document database.

## ===== Querying in NoSQL =====
**NoSQL** ("Not Only SQL") databases are **non-relational**. They do not force data into fixed tables with fixed columns. They keep data in flexible shapes:

- **documents** (JSON-like objects), for example MongoDB, CouchDB
- **key-value pairs**, for example Redis, DynamoDB
- **columns / wide rows**, for example Cassandra, HBase
- **graphs** (nodes and edges), for example Neo4j

They can hold **structured**, **semi-structured** and **unstructured** data, and they are built for **large volumes**. In a document database, one record is one **JSON-like document**.

This topic shows querying in the document style, because that is where a "query language" looks most different from SQL.

### Query syntax
A NoSQL query (document style) has two parts:
1. **Which collection** to search (a collection is like a table).
2. **Which conditions** a document must meet to be returned. The conditions are written with **filter**, **logical** and **conditional** operators.

### Basic query structure
```javascript
// no-run
db.collection.find({ condition })
```

| Part | Meaning |
|---|---|
| `db` | the current database |
| `collection` | the collection that holds the documents (for example `students`) |
| `find()` | the method that reads documents |
| `{ condition }` | the **filter document**; only documents that match it come back. `{}` means "all documents" |

SQL ↔ MongoDB (my addition):

| SQL | MongoDB |
|---|---|
| `SELECT * FROM students;` | `db.students.find({})` |
| `SELECT * FROM students WHERE city = 'Pune';` | `db.students.find({ city: "Pune" })` |
| `SELECT name FROM students WHERE ...;` | `db.students.find({ ... }, { name: 1, _id: 0 })` (second argument = **projection**) |

### Sample data used in this topic
Every runnable block below creates its own copy of this `students` collection, so each block works alone.

| _id | name | age | city | address.city | skills | status | email | joined |
|---|---|---|---|---|---|---|---|---|
| 1 | Asha | 22 | Pune | Pune | Python, SQL | Active | yes | 2026-01-10 |
| 2 | Ravi | 25 | Delhi | Delhi | Java | Inactive | no | 2025-11-20 |
| 3 | Neha | 25 | Delhi | Noida | Python | Active | yes | 2026-03-15 |
| 4 | Karan | 28 | Mumbai | Mumbai | Go, SQL | Active | no | 2025-08-01 |

## ===== Filtering Operators =====
Filtering operators decide **which values** a field must have. The page groups five of them:

| Operator / style | What it matches |
|---|---|
| **Field match** | one field equals one value |
| **Multiple field match** | several fields must all match (an implicit AND) |
| **Match sub-fields** | a field inside an embedded document, using **dot notation** |
| **`$regex`** | a field whose text matches a regular expression |
| **"starts with" / "ends with"** | text that begins or ends with given letters (see the warning below) |

### Field match, multiple field match, sub-fields, $regex
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 22, city: "Pune",   address: { city: "Pune",   pin: "411001" } },
  { _id: 2, name: "Ravi",  age: 25, city: "Delhi",  address: { city: "Delhi",  pin: "110001" } },
  { _id: 3, name: "Neha",  age: 25, city: "Delhi",  address: { city: "Noida",  pin: "201301" } },
  { _id: 4, name: "Karan", age: 28, city: "Mumbai", address: { city: "Mumbai", pin: "400001" } }
]);

// 1. Field match: one field = one value
printjson(db.students.find({ name: "Neha" }, { name: 1 }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]

// 2. Multiple field match: all pairs must match (implicit AND)
printjson(db.students.find({ city: "Delhi", age: 25 }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// Same query written with an explicit $and
printjson(db.students.find({ $and: [ { city: "Delhi" }, { age: 25 } ] }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// 3. Sub-field match: dot notation reaches inside the embedded "address" document.
//    The path must be in quotes.
printjson(db.students.find({ "address.city": "Noida" }, { name: 1 }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]

// 4. $regex: names that begin with "K"
printjson(db.students.find({ name: { $regex: "^K" } }, { name: 1 }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]
```

Notes:
- Writing `{ city: "Delhi", age: 25 }` is the same as `$and` with the two conditions. You need the explicit `$and` only when the **same field** appears twice, or when you combine two `$or` groups. (my addition)
- A `$regex` that starts with `^` (anchored at the start) and is case-sensitive can use an index. A regex like `/vi$/` (ends with) must scan every value. (my addition)

### Warning: `$startsWith` and `$endsWith` are not MongoDB operators
The page lists `$startsWith` and `$endsWith` as query operators. MongoDB has **no such query operators**. I ran them on MongoDB 9.0 and got an error:

```javascript
// no-run
db.students.find({ name: { $startsWith: "As" } })
// MongoServerError: unknown operator: $startsWith
db.students.find({ name: { $endsWith: "vi" } })
// MongoServerError: unknown operator: $endsWith
```

The working way is `$regex` with `^` (starts with) or `$` (ends with):

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" },
  { _id: 3, name: "Neha" }, { _id: 4, name: "Karan" }
]);

// "starts with As"
printjson(db.students.find({ name: { $regex: "^As" } }).toArray());
// result: [ { _id: 1, name: 'Asha' } ]

// "ends with vi"
printjson(db.students.find({ name: { $regex: "vi$" } }).toArray());
// result: [ { _id: 2, name: 'Ravi' } ]

// case-insensitive "starts with ne" (option "i")
printjson(db.students.find({ name: { $regex: "^ne", $options: "i" } }).toArray());
// result: [ { _id: 3, name: 'Neha' } ]
```

(`$startsWith`-like checks do exist as **string expressions inside aggregation**, for example `$indexOfCP` or `$regexMatch`, but not as `find()` operators.) (my addition)

### One line to remember
Plain `{ field: value }` pairs are an AND; dot notation reaches into sub-documents; for "starts with / ends with" use `$regex` with `^` / `$`.

## ===== Logical Operators =====
Logical operators **combine** or **negate** conditions.

| Operator | Returns documents that ... | SQL (my addition) |
|---|---|---|
| **`$and`** | match **all** the listed conditions | `WHERE a AND b` |
| **`$or`** | match **at least one** listed condition | `WHERE a OR b` |
| **`$not`** | do **not** match a condition. It is written **inside a field** | `WHERE NOT (...)` |
| **`$in`** | have a field value equal to **any value in a list** | `WHERE city IN (...)` |
| **`$nin`** | have a field value equal to **none of the values** in a list | `WHERE city NOT IN (...)` |

Strictly, MongoDB calls `$in` and `$nin` **comparison** operators, and it also has a fourth logical operator, **`$nor`** (none of the conditions is true). (my addition)

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 22, city: "Pune",   status: "Active" },
  { _id: 2, name: "Ravi",  age: 25, city: "Delhi",  status: "Inactive" },
  { _id: 3, name: "Neha",  age: 25, city: "Delhi",  status: "Active" },
  { _id: 4, name: "Karan", age: 28, city: "Mumbai", status: "Active" }
]);

// $and: city is Delhi AND age is 25
printjson(db.students.find({ $and: [ { city: "Delhi" }, { age: 25 } ] }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// $or: city is Pune OR city is Mumbai
printjson(db.students.find({ $or: [ { city: "Pune" }, { city: "Mumbai" } ] }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

// $in: city is any of the list
printjson(db.students.find({ city: { $in: [ "Pune", "Mumbai" ] } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

// $nin: city is none of the list
printjson(db.students.find({ city: { $nin: [ "Pune", "Mumbai" ] } }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// $not: wraps another operator expression (or a regex)
printjson(db.students.find({ status: { $not: { $eq: "Inactive" } } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

printjson(db.students.find({ name: { $not: /^[AN]/ } }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 4, name: 'Karan' } ]

// $nor (my addition): neither Delhi nor age 22
printjson(db.students.find({ $nor: [ { city: "Delhi" }, { age: 22 } ] }, { name: 1 }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]
```

### Warning: `$not` needs an operator or a regex
The page shows `$not` with a plain string, like `{ status: { $not: "Inactive" } }`. MongoDB rejects that. I ran it on MongoDB 9.0:

```javascript
// no-run
db.students.find({ status: { $not: "Inactive" } })
// MongoServerError: $not argument must be a regex or an object
```

Use `{ $not: { $eq: "Inactive" } }` or simply `{ $ne: "Inactive" }`. A small difference: `$ne` and `$not` **also return documents that have no `status` field at all**. (my addition)

### One line to remember
`$and` = all, `$or` = any, `$nor` = none; `$in` / `$nin` test one field against a list; `$not` wraps another operator, never a plain value.

## ===== Conditional Operators =====
Conditional (comparison and element) operators compare a field with a value, check if a field exists, look inside arrays, or compare dates.

| Operator | True when the field ... | SQL (my addition) |
|---|---|---|
| **`$gt`** | is **greater than** the value | `>` |
| **`$gte`** | is **greater than or equal** | `>=` |
| **`$lt`** | is **less than** | `<` |
| **`$lte`** | is **less than or equal** | `<=` |
| **`$ne`** | is **not equal** | `<>` / `!=` |
| **`$exists`** | is **present** (`true`) or **missing** (`false`) in the document | `IS NOT NULL` (close, not the same) |
| **`$elemMatch`** | is an **array** and **at least one element** meets all the given conditions | `EXISTS (subquery)` on a child table |
| **date comparison** | is a **date** before / after a given date | `WHERE joined > DATE '2026-01-01'` |

```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: "Asha",  salary: 52000, status: "Active",   email: "asha@ex.com",
    skills: [ { name: "Python", level: 4 }, { name: "SQL", level: 3 } ], joined: ISODate("2026-01-10") },
  { _id: 2, name: "Ravi",  salary: 45000, status: "Inactive",
    skills: [ { name: "Java", level: 5 } ],                               joined: ISODate("2025-11-20") },
  { _id: 3, name: "Neha",  salary: 50000, status: "Active",   email: "neha@ex.com",
    skills: [ { name: "Python", level: 2 } ],                             joined: ISODate("2026-03-15") },
  { _id: 4, name: "Karan", salary: 78000, status: "Active",
    skills: [ { name: "Go", level: 4 }, { name: "SQL", level: 5 } ],     joined: ISODate("2025-08-01") }
]);
const p = { name: 1 };

printjson(db.employees.find({ salary: { $gt: 50000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

printjson(db.employees.find({ salary: { $gte: 50000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

printjson(db.employees.find({ salary: { $lt: 50000 } }, p).toArray());
// result: [ { _id: 2, name: 'Ravi' } ]

printjson(db.employees.find({ salary: { $lte: 50000 } }, p).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// a range: two operators on one field = AND (my addition)
printjson(db.employees.find({ salary: { $gte: 45000, $lte: 52000 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

printjson(db.employees.find({ status: { $ne: "Inactive" } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

// $exists: only documents that HAVE an email field
printjson(db.employees.find({ email: { $exists: true } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' } ]

// $elemMatch: ONE array element must have name Python AND level >= 3
printjson(db.employees.find({ skills: { $elemMatch: { name: "Python", level: { $gte: 3 } } } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' } ]

// Without $elemMatch the two conditions may be met by DIFFERENT elements (my addition):
// Karan has SQL level 5, but no Python at all; Neha has Python but only level 2.
printjson(db.employees.find({ "skills.name": "Python", "skills.level": { $gte: 3 } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' } ]
printjson(db.employees.find({ "skills.name": "SQL", "skills.level": { $gte: 5 } }, p).toArray());
// result: [ { _id: 4, name: 'Karan' } ]

// Dates: compare with an ISODate value
printjson(db.employees.find({ joined: { $gt: ISODate("2026-01-01") } }, p).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' } ]
```

### About `$date`
The page writes the date filter as `{ joined: { $gt: { $date: "2026-01-01" } } }`. `$date` is **not a query operator**. It is the **Extended JSON** way to write a date inside plain JSON text, where there is no `ISODate()` function. (my addition)

| Where you type the filter | How to write a date |
|---|---|
| mongosh / a driver | `ISODate("2026-01-01")` or `new Date("2026-01-01")` |
| plain JSON text: Compass filter bar, `mongoexport --query`, REST APIs | `{ "$date": "2026-01-01T00:00:00Z" }` |

In mongosh, `{ $date: ... }` is **not** turned into a date. MongoDB compares the field with an **object**, so the query silently returns nothing. I ran it on MongoDB 9.0:

```javascript
// no-run
db.employees.find({ joined: { $gt: { $date: "2026-01-01" } } })
// result: no documents (no error) - the value is treated as an object, not a date
```

### One line to remember
`$gt / $gte / $lt / $lte / $ne` compare values, `$exists` checks if a field is there, `$elemMatch` forces all conditions onto the **same** array element, and dates are compared with `ISODate(...)`.

## ===== NoSQL Database Design =====
**NoSQL database design** is the job of deciding how data is stored in a NoSQL database so the application can read and write it **fast** and **at scale**. Key ideas:

- It uses **flexible schemas** and **non-relational models**.
- It handles **large volumes** of structured, semi-structured and unstructured data.
- It aims at good **read and write performance** at scale.
- The schema can **change over time** as requirements change.
- It can use any of the four models: **document**, **key-value**, **column-family**, **graph**.

The big change from SQL design (my addition):

| Relational design | NoSQL design |
|---|---|
| start from the **data** (entities, normal forms) | start from the **queries** (access patterns) |
| avoid duplication (normalize) | duplicate when it makes reads faster (denormalize) |
| joins at read time | data already together; few or no joins |
| one schema fits many queries | the schema is shaped for the main queries |

### Principles of NoSQL database design

#### 1. Design around the application's queries
Decide the structure **after** you know how the application reads data. If two things are almost always shown together, store them together.
Example: the "My account" page shows a customer **and** their latest orders, so keep recent orders with the customer. One lookup instead of two.

#### 2. Use denormalization
**Duplicate** related data instead of splitting it across many tables/collections, so a read needs fewer lookups.
Example: keep the customer details and that customer's orders in **one document** instead of two collections.

#### 3. Embed related data
Put frequently read related data **inside** the parent document (nested object or array).

```javascript
db.customers.drop();
db.customers.insertOne({
  _id: "C101", name: "Asha", city: "Pune",
  orders: [                                   // embedded orders
    { orderId: 501, amount: 1200 },
    { orderId: 502, amount: 450 }
  ]
});

// One query returns the customer AND the orders
printjson(db.customers.findOne({ _id: "C101" }));
// result: { _id: 'C101', name: 'Asha', city: 'Pune', orders: [ { orderId: 501, amount: 1200 }, { orderId: 502, amount: 450 } ] }
```

#### 4. Use references for large relationships
When the related data is **big**, **grows without limit**, or is **shared** by many records, store only its **ID** (a reference).
Example: many products share one category, so each product keeps `categoryId` and the category lives once in its own collection.

```javascript
db.categories.drop();
db.products.drop();
db.categories.insertOne({ _id: "CAT1", name: "Books", taxRate: 5 });
db.products.insertMany([
  { _id: "P1", title: "Learn SQL",   price: 499, categoryId: "CAT1" },   // reference
  { _id: "P2", title: "Learn Mongo", price: 599, categoryId: "CAT1" }
]);

// Follow the reference with $lookup (like a SQL JOIN)
printjson(db.products.aggregate([
  { $match: { _id: "P1" } },
  { $lookup: { from: "categories", localField: "categoryId", foreignField: "_id", as: "category" } },
  { $project: { title: 1, "category.name": 1 } }
]).toArray());
// result: [ { _id: 'P1', title: 'Learn SQL', category: [ { name: 'Books' } ] } ]
```

If the tax rate changes, you update **one** category document, not every product.

#### 5. Pick the right data model

| Model | Good for |
|---|---|
| **Document** | user profiles, product catalogs, blogs and CMS content |
| **Key-value** | caching, login sessions, shopping carts |
| **Column-family** | analytics, IoT sensor data, time-series data |
| **Graph** | social networks, recommendation engines |

### Steps to design a NoSQL database
1. **Analyze the application's requirements.** List the business needs, the data and how it is related, what users do, and the expected load. Example: an online bookshop must store books, customers and orders and handle thousands of orders a day.
2. **Identify the access patterns.** Which queries run most often? Is the load **read-heavy** or **write-heavy**? What searches and reports are needed? Example: if users mostly browse by category, the design must make "books in category X" fast.
3. **Choose the NoSQL model.** Document, key-value, column-family or graph. Example: a "friends of friends" feature fits a graph database.
4. **Design the schema.** Even with a flexible schema, agree on a **logical structure** (field names, types, which fields are required). It keeps the data consistent and the code easy to maintain. In MongoDB you can enforce it with a `$jsonSchema` validator (my addition, shown below).
5. **Choose between embedding and referencing.**
   - **Embed** when the data is read together, the relationship is **one-to-few**, and read speed matters most.
   - **Reference** when the data changes often, the relationship is **many-to-many**, or the data set is large.
   - Example: embed a shipping address snapshot in an order (it is always shown with the order); store only `customerId` if customer details change often.
6. **Design for data distribution.** Choose a **partition / shard key** that spreads data **evenly**, avoids **hotspots** (one server getting all the traffic), and matches the main queries. Example: shard orders by `customerId` (or a hash of `orderId`) so the load is balanced across servers.
7. **Test and optimize.** Measure query speed, watch CPU/RAM/disk, add or fix **indexes**, and refine the schema. Example: if "books by category" is slow, add an index on `category`.

Step 4 and step 7 in MongoDB (my addition):

```javascript
db.books.drop();
// Step 4: a logical structure, enforced by a validator
db.createCollection("books", {
  validator: { $jsonSchema: {
    bsonType: "object",
    required: [ "title", "category", "price" ],
    properties: {
      title:    { bsonType: "string" },
      category: { bsonType: "string" },
      price:    { bsonType: [ "int", "double" ], minimum: 0 }
    }
  } }
});
db.books.insertMany([
  { _id: 1, title: "SQL Basics",   category: "Databases", price: 399 },
  { _id: 2, title: "Mongo Guide",  category: "Databases", price: 499 },
  { _id: 3, title: "Java Primer",  category: "Programming", price: 450 }
]);
try {
  db.books.insertOne({ _id: 4, title: "No price book", category: "Misc" });
} catch (e) { print(e.message); }
// result: Document failed validation

// Step 7: index the field used by the most common query, then check the plan
db.books.createIndex({ category: 1 });
const plan = db.books.find({ category: "Databases" }).explain();
print(plan.queryPlanner.winningPlan.inputStage?.stage ?? plan.queryPlanner.winningPlan.stage);
// result: IXSCAN
```

`IXSCAN` means the query used the index. Without it you would see `COLLSCAN` (read every document).

### Data modeling techniques

| Technique | Idea | Best for | Example |
|---|---|---|---|
| **Embedded data model** | related data in the **same** document | one-to-one, one-to-many, data read together | customer → orders |
| **Referenced data model** | related data in **separate** documents, linked by IDs | big data, many-to-many, data that changes often | student ↔ course |
| **Aggregate-oriented modeling** | group everything that is read and written **together** into one **aggregate** (one document) | document stores; business entities | Customer, Order, Cart |
| **Relationship modeling** | express 1:1, 1:N and N:M with embedding or referencing, as needed | any design | user–passport (1:1), author–books (1:N), students–courses (N:M) |
| **Hierarchical (tree) modeling** | parent–child structure | categories, file systems, company org charts | Electronics → Phones → Android |

A simple tree with **parent references** (my addition):

```javascript
db.categories.drop();
db.categories.insertMany([
  { _id: "Electronics", parent: null },
  { _id: "Phones",      parent: "Electronics" },
  { _id: "Android",     parent: "Phones" },
  { _id: "Laptops",     parent: "Electronics" }
]);

// children of Electronics
printjson(db.categories.find({ parent: "Electronics" }).toArray());
// result: [ { _id: 'Phones', parent: 'Electronics' }, { _id: 'Laptops', parent: 'Electronics' } ]

// all ancestors of Android, using $graphLookup (walks the tree)
printjson(db.categories.aggregate([
  { $match: { _id: "Android" } },
  { $graphLookup: { from: "categories", startWith: "$parent", connectFromField: "parent",
                    connectToField: "_id", as: "path", depthField: "level" } },
  { $project: { ancestors: { $sortArray: { input: "$path", sortBy: { level: 1 } } } } },
  { $project: { ancestors: "$ancestors._id" } }
]).toArray());
// result: [ { _id: 'Android', ancestors: [ 'Phones', 'Electronics' ] } ]
```

### CAP theorem and NoSQL design
In a distributed system, when a **network partition** happens (servers cannot talk to each other), you can keep only **two** of these three:

| Letter | Property | Meaning |
|---|---|---|
| **C** | Consistency | every read gets the **latest** write |
| **A** | Availability | every request gets a **response** |
| **P** | Partition tolerance | the system **keeps working** even when the network splits |

NoSQL databases are distributed, so P is a must. They therefore lean to **CP** (stay correct, may refuse some requests) or **AP** (always answer, may return old data). The choice depends on the application. (CAP is covered in full in section 5.)

```
            Consistency
               /\
              /  \
         CP  /    \  CA (single server only)
            /      \
           /________\
 Partition tolerance   Availability
               AP
```

### Advantages of NoSQL design
- **High scalability**: data is spread over many servers (horizontal scaling).
- **Flexible schema**: documents with different shapes can live together; no fixed schema needed up front.
- **Better performance**: embedding removes joins, so reads (and many writes) are faster.
- **Handles big data**: works with structured, semi-structured and unstructured data.

### Limitations
- **Data duplication**: denormalized copies use more storage.
- **Harder consistency**: all copies of duplicated data must be kept in sync.
- **Design is harder up front**: a good model needs a careful study of the access patterns. If the queries change a lot later, the model may need a redesign. (my addition)

### One line to remember
Design NoSQL around the **queries**: embed what is read together, reference what is big, shared or changing, and pick a shard key that spreads the load.

## ===== Schema Design and Relationships in Document Databases =====
A **document database** stores data as **documents** in formats like **JSON**, **BSON** (binary JSON, used by MongoDB) or **XML**. **Schema design** decides how documents are **organized** and how they are **related**, so data is stored and read efficiently. Key points:

- It supports **one-to-one**, **one-to-many** and **many-to-many** relationships.
- It balances **embedding** and **referencing** based on the queries.
- It tries to **avoid queries that hop across many documents** when reading.

### Schema design in document databases
Document databases have a **flexible schema**: documents in the **same collection can have different fields**.

#### Main components
| Component | What it is | Relational cousin (my addition) |
|---|---|---|
| **Document** | the basic unit of storage; JSON-like (BSON in MongoDB); made of **field: value** pairs | a row |
| **Collection** | a group of related documents; documents **do not need the same structure** | a table |

#### Example of a document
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

#### Advantages of a flexible schema
- It is **easy to change and extend** the structure (just start writing the new field).
- It suits applications that **change quickly**.
- It needs **fewer complex schema migrations** (no `ALTER TABLE` on a huge table).
- It supports **nested and hierarchical** data naturally.

### Relationships in document databases
A **relationship** says how pieces of data are connected. Document databases **use joins much less** than relational ones. They model relationships in two ways: **embedding** or **referencing**.

#### Embedded relationships
- The related data sits **inside the same document**.
- Best when the related data is **usually read together**.
- **Fewer queries**, so **faster reads**.
- Example: the student's address is embedded in the student document.

#### Referenced relationships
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

### Common relationship types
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

### Embedding vs referencing

| Point | Embedding | Referencing |
|---|---|---|
| Where the data is | inside the **same** document | in **separate** documents |
| Number of queries | **one** query gets everything | may need **several** queries (or `$lookup`) |
| Duplication | can **duplicate** data | **less** duplication |
| Best for | data that is **read together** often | data that is **large** or **shared** |
| Strength | **faster reads** | **easier updates** and maintenance |
| Limit (my addition) | one MongoDB document can be at most **16 MB**; an array that grows forever will hit it | each extra hop costs a round trip or a `$lookup` |

### One line to remember
Embed when the child **belongs to** and is **read with** the parent; reference when it is **big, shared or many-to-many**.

## ===== Denormalization of Data in MongoDB =====
**Denormalization** means storing related data **together** (often with some **copies**) so reads are faster. Key points:

- It **speeds up reads** because related data is already in one place.
- It **cuts down joins** (`$lookup`) and the number of queries.
- It can be done in two ways:
  1. **Embedded documents** (put the child data inside the parent), or
  2. **References plus some duplicated fields** (keep the ID, but also copy the fields you read most, like a name). This second style is often called the **extended reference pattern**. (my addition: the name)

### Example: a shop with customers and orders
The page compares the two designs for a user with two orders. My version uses the customer Neha.

#### 1. Normalized design (references)
- `customers` and `orders` are **separate collections**, linked by IDs.
- The customer keeps an array of order IDs; each order keeps `customer_id` pointing back.
- To show a customer with her orders, you need `$lookup` (MongoDB's version of a SQL **JOIN**). It works, but it adds **work at read time**.

```javascript
db.customers.drop();
db.orders.drop();

db.customers.insertOne({ _id: 1, name: "Neha", email: "neha@ex.com", order_ids: [ 101, 102 ] });
db.orders.insertMany([
  { _id: 101, customer_id: 1, date: ISODate("2026-03-15"), total: 750 },
  { _id: 102, customer_id: 1, date: ISODate("2026-04-02"), total: 1200 }
]);

// JOIN-like read: match the order_ids array against orders._id
printjson(db.customers.aggregate([
  { $match: { _id: 1 } },
  { $lookup: { from: "orders", localField: "order_ids", foreignField: "_id", as: "order_details" } }
]).toArray());
// result: [ { _id: 1, name: 'Neha', email: 'neha@ex.com', order_ids: [ 101, 102 ],
//             order_details: [
//               { _id: 101, customer_id: 1, date: ISODate('2026-03-15T00:00:00.000Z'), total: 750 },
//               { _id: 102, customer_id: 1, date: ISODate('2026-04-02T00:00:00.000Z'), total: 1200 } ] } ]
```

#### 2. Denormalized design (embedding)
- The orders live **inside** the customer document in an `orders` array.
- A plain `find` by `_id` returns the customer **and** all her orders. No second query, no `$lookup`.

```javascript
db.customers.drop();
db.customers.insertOne({
  _id: 1, name: "Neha", email: "neha@ex.com",
  orders: [
    { order_id: 101, date: ISODate("2026-03-15"), total: 750 },
    { order_id: 102, date: ISODate("2026-04-02"), total: 1200 }
  ]
});

printjson(db.customers.find({ _id: 1 }).toArray());
// result: [ { _id: 1, name: 'Neha', email: 'neha@ex.com',
//             orders: [ { order_id: 101, date: ISODate('2026-03-15T00:00:00.000Z'), total: 750 },
//                       { order_id: 102, date: ISODate('2026-04-02T00:00:00.000Z'), total: 1200 } ] } ]
```

SQL ↔ MongoDB (my addition):

| Need | SQL (normalized) | MongoDB normalized | MongoDB denormalized |
|---|---|---|---|
| customer + orders | `SELECT ... FROM customers c JOIN orders o ON o.customer_id = c.id` | `aggregate([$match, $lookup])` | `find({ _id: 1 })` |
| add an order | `INSERT INTO orders ...` | `insertOne` into `orders` (+ push ID) | `updateOne({_id:1}, { $push: { orders: {...} } })` |

### The trade-off, shown in code (my addition)
Here the **product name is copied into every order** (extended reference). Reads are easy, but when the product is renamed, **every copy** must be updated, or the data becomes **inconsistent**.

```javascript
db.products.drop();
db.orders.drop();

db.products.insertOne({ _id: "P1", name: "USB Cable", price: 199 });
db.orders.insertMany([
  { _id: 1, customer: "Asha",  product: { id: "P1", name: "USB Cable" }, qty: 2 },   // copy of name
  { _id: 2, customer: "Ravi",  product: { id: "P1", name: "USB Cable" }, qty: 1 },
  { _id: 3, customer: "Karan", product: { id: "P1", name: "USB Cable" }, qty: 5 }
]);

// Fast read: no $lookup needed to show the product name
printjson(db.orders.find({ customer: "Ravi" }, { _id: 0, "product.name": 1, qty: 1 }).toArray());
// result: [ { product: { name: 'USB Cable' }, qty: 1 } ]

// The product is renamed in the master collection...
db.products.updateOne({ _id: "P1" }, { $set: { name: "USB-C Cable" } });

// ...but the copies are now stale (inconsistent)
print(db.orders.countDocuments({ "product.name": "USB Cable" }));
// result: 3

// Fix: update every copy too (one updateMany here; in real life this may touch millions of docs)
const r = db.orders.updateMany({ "product.id": "P1" }, { $set: { "product.name": "USB-C Cable" } });
print(r.modifiedCount);
// result: 3
```

Note: for **orders**, keeping the **old** name can actually be correct (the invoice should show what was bought at the time). Copy data on purpose, and decide per field whether copies must follow the master. (my addition)

### Advantages of denormalization
- **Faster reads**: related data comes back in **one** query.
- **Simpler queries**: fewer `$lookup` stages.
- Fits **read-heavy** work, like dashboards and analytics.
- **Scales better** and gives **lower latency** in large systems (no cross-server joins).
- **Better caching**: the data you need sits together, so the working set is smaller.

### Disadvantages
- **More duplicated data**, so more storage.
- **Harder updates**: a change may have to be made in many places.
- **Risk of inconsistency** if some copies are not updated.
- **Bigger documents** can make **writes slower**.
- You must design carefully to stay under the **document size limit** (16 MB in MongoDB).

### Best practices
1. **Embed** data that is **small** and **read often**.
2. **Do not embed** data that is **large** or **changes often**.
3. Use **references**, and add **copies of the fields you read most** (extended reference).
4. **Watch document sizes** and **tune indexes**.
5. Denormalize **only** when it gives a **clear speed benefit**.

### One line to remember
Denormalization buys **fast, simple reads** by paying with **storage and harder updates**; copy only the fields you read often and change rarely.

## ===== Related topic: Strategies for Migrating from SQL to NoSQL =====
Many older systems run on an RDBMS (Oracle, SQL Server, MySQL) with SQL for transactions. Today NoSQL is common too, either **instead of** or **alongside** the RDBMS. Moving data and code from SQL to NoSQL needs a plan.

### Six migration strategies
1. **Study the current SQL schema and data model.** Find problems before moving: which relationships must change, which tables should be **merged (denormalized)**, which should be **split**.
2. **Choose the right NoSQL database.** Each type (document, key-value, column, graph) is strong at different things; match it to how the app stores and reads data.
3. **Find the data access patterns.** NoSQL is tuned for access patterns, not for "any query". The patterns decide the data model.
4. **Plan the data move.** **Export** from SQL into a format the NoSQL database can **import** (often JSON or CSV), then import it.
5. **Change the application code.** Data access code, the query language and in-memory data structures may all need to change.
6. **Test the new system.** Check read/write times, query performance and reliability, to confirm the expected gains.

With careful planning, a team gets NoSQL's **scalability**, **performance** and **flexibility**.

A tiny end-to-end version of steps 1, 4 and 6 (my addition): two SQL tables (`students`, `enrolments`) become one collection with embedded enrolments.

```bash
# Step 4 (export side), PostgreSQL: one JSON document per student, enrolments nested
psql -At -d school -c "
  SELECT json_build_object(
           '_id', s.id, 'name', s.name,
           'enrolments', COALESCE(json_agg(json_build_object('course', e.course, 'grade', e.grade))
                                  FILTER (WHERE e.course IS NOT NULL), '[]'))
  FROM students s LEFT JOIN enrolments e ON e.student_id = s.id
  GROUP BY s.id, s.name;" > students.jsonl

# Step 4 (import side): load the JSON lines into MongoDB
mongoimport --db school --collection students --file students.jsonl
```

```javascript
// What the imported data looks like, and a test query (step 6)
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", enrolments: [ { course: "DBMS", grade: "A" }, { course: "Java", grade: "B" } ] },
  { _id: 2, name: "Ravi", enrolments: [ { course: "DBMS", grade: "B" } ] },
  { _id: 3, name: "Neha", enrolments: [] }
]);

// Old SQL: SELECT s.name FROM students s JOIN enrolments e ON ... WHERE e.course = 'DBMS';
printjson(db.students.find({ "enrolments.course": "DBMS" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Asha' }, { name: 'Ravi' } ]

// Check row counts match the source (step 6): 3 students, 3 enrolments
printjson(db.students.aggregate([
  { $group: { _id: null, students: { $sum: 1 }, enrolments: { $sum: { $size: "$enrolments" } } } },
  { $project: { _id: 0 } }
]).toArray());
// result: [ { students: 3, enrolments: 3 } ]
```

### Advantages of NoSQL (when moving from SQL)
1. **Freedom from the strict relational model.** No forced foreign keys, joins or object-relational mapping (ORM). Document databases (MongoDB, CouchDB) keep an object's data **encapsulated** in one document and still give many RDBMS-like features.
2. **Simpler data shapes.** A list (for example an array of numbers or tags) can be stored **as part of one entity**, instead of a child table and a join.
3. **Indexes for fast reads.** NoSQL databases index fields for quick lookups (the page names **RavenDB**'s indexing as an example).
4. **String keys instead of number IDs.** A natural, unique string can be the key. Example: no two users share an email, so the email can be the key; login becomes a direct key lookup.
5. **Relationships are still possible.** Some NoSQL databases (RavenDB, for example) support relationships, so you do not have to drop them all at once.

### NoSQL alternatives to RDBMS features
1. **ACID transactions.** Some NoSQL databases support transactions and atomic writes (the page names RavenDB; MongoDB has multi-document ACID transactions since 4.0, covered in section 5 (my addition)).
2. **Denormalization instead of keys and joins.** Store related data together. Example: a blog post document that holds the article, its comments, likes and shares, so the whole page loads in one read.
3. **Consistency through BASE.** **BASE** = **B**asically **A**vailable, **S**oft state, **E**ventually consistent. The page says RavenDB gives ACID for writes and reads by ID, but BASE-style (eventually consistent) **queries**, and offers "wait" options (`WaitForIndexesAfterSaveChanges()`, `WaitForNonStaleResults`) when you need fresh results. It says MongoDB can reach a similar effect by **blocking writes**. In modern MongoDB the usual tools are **write concern `majority`** plus **read concern `majority`/`linearizable`** or **causally consistent sessions** (my addition; see section 5).

### Important factors when migrating
1. **Redesign the schema.** Change only the **data layer and schema** to fit NoSQL; the **business logic** should not need to change.
2. **Refactor.** Move data logic and the RDBMS schema into a model tuned for NoSQL.
3. **Host first, then tune.** Deploy on the chosen technology, then optimize performance where needed.

### Terminology mapping: Couchbase vs SQL Server
(The page writes "Couchdatabase"; the product is **Couchbase**.)

| Couchbase | SQL Server | Note |
|---|---|---|
| **Cluster** | Server | gives scalability and high availability |
| **Bucket** | Database | has a **built-in cache** for speed |
| **Scope** | Schema | `dbo` is SQL Server's default schema |
| **Collection** | Table | flexible; no fixed columns or constraints |
| **Document** | Row | stored as **JSON** |
| **N1QL** (now **SQL++**) | T-SQL | SQL-like queries over JSON, without strict table mapping |
| **Document key** | Primary key | unique inside a collection |
| **Index** | Index | built on JSON fields |

The same mapping for MongoDB (my addition):

| MongoDB | SQL |
|---|---|
| deployment / replica set / sharded cluster | server |
| database | database |
| collection | table |
| document | row |
| field | column |
| `_id` | primary key |
| embedded document / `$lookup` | join |
| MQL / aggregation pipeline | SQL |

### Data type mapping: SQL Server → JSON

| SQL Server types | JSON type | Note |
|---|---|---|
| `char`, `varchar`, `nvarchar`, ... | **string** | text, including special characters |
| `int`, `decimal`, `float`, `real`, ... | **number** | |
| `bit` | **boolean** | true / false |
| `date`, `datetime`, `time`, ... | **string** | dates become text in plain JSON |

Keep this mapping in mind, refactor, and redesign the schema where needed. In MongoDB, prefer real BSON types over plain JSON ones: `Date` for dates (so range queries and sorting work) and `Decimal128` for money (no rounding errors). (my addition)

### JSON as the bridge
- **JSON** is the main strength of document stores: it is **portable** across clouds and fits **web and mobile** apps.
- **REST services** usually answer in JSON, so their data can go **straight** into collections.
- Data already in an RDBMS can be moved using the mapping above, at low cost, for faster reads later.
- NoSQL databases ship **import tools that accept JSON** (for example `mongoimport`), so JSON is the main path between RDBMS and NoSQL. **XML** is partly supported too.

### Conclusion
NoSQL is a strong choice, especially on cloud platforms like **AWS** and **Azure** where it is widely used, so a **planned, step-by-step** migration is recommended. Not every system should move: strongly relational, heavily transactional data (accounting, banking ledgers) is often best left in SQL. (my addition)

### One line to remember
Migrate by **access patterns**, not table by table: study the schema, pick the right NoSQL type, reshape (denormalize) the data, move it via JSON, change the code, then test.

## ===== Section summary =====

| Topic | Key idea |
|---|---|
| Querying | `find(filter)`: field match, dot notation, `$regex`; `$and/$or/$not/$in/$nin`; `$gt...$lte`, `$ne`, `$exists`, `$elemMatch`, dates with `ISODate` |
| Design principles | query-first, denormalize, embed, reference big/shared data, right model |
| Design steps | requirements → access patterns → model → schema → embed/reference → shard key → test |
| Schema & relationships | flexible schema; 1:1, 1:N, N:M via embedding or referencing |
| Denormalization | faster reads, but duplicates and harder updates |
| SQL → NoSQL | six strategies, term and type mappings, JSON as the bridge |

### One line to remember
In NoSQL you **design for the questions you ask**: queries decide the shape of the documents, and embedding vs referencing is the central trade-off between fast reads and easy updates.

**Practice question 1:** A `students` collection has documents like `{ name: "Asha", marks: [ { subject: "DBMS", score: 91 }, { subject: "Java", score: 55 } ] }`. Write a query for students who scored **at least 90 in DBMS** (in the same array element).
<details><summary>Answer</summary>

Use `$elemMatch` so both conditions apply to **one** element:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", marks: [ { subject: "DBMS", score: 91 }, { subject: "Java", score: 55 } ] },
  { _id: 2, name: "Ravi", marks: [ { subject: "DBMS", score: 60 }, { subject: "Java", score: 95 } ] }
]);
printjson(db.students.find({ marks: { $elemMatch: { subject: "DBMS", score: { $gte: 90 } } } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' } ]
```

Without `$elemMatch`, `{ "marks.subject": "DBMS", "marks.score": { $gte: 90 } }` would also return Ravi (DBMS from one element, 95 from another).
</details>

**Practice question 2:** A blog shows each post with its **last 5 comments**, but popular posts get **50,000 comments**. Embed or reference the comments?
<details><summary>Answer</summary>

**Reference** the full comment list (a `comments` collection with `post_id`), because embedding 50,000 comments makes the document huge and could pass the 16 MB limit. For speed you can **also embed a copy of the latest 5 comments** in the post (a denormalized "subset"), so the main page still loads in one read.
</details>

**Practice question 3:** Why does `db.c.find({ status: { $not: "Inactive" } })` fail, and what are two correct versions?
<details><summary>Answer</summary>

`$not` must wrap an **operator expression** or a **regex**, not a plain value. Correct: `{ status: { $not: { $eq: "Inactive" } } }` or `{ status: { $ne: "Inactive" } }`. (Both also return documents with no `status` field.)
</details>

**Practice question 4:** Name two disadvantages of denormalization and one best practice that limits them.
<details><summary>Answer</summary>

Disadvantages: more storage (duplicated data), and harder updates with a risk of inconsistent copies (also bigger, slower-to-write documents). Best practice: copy only **small** fields that are **read often and change rarely**, and keep a reference (ID) to the master document.
</details>
