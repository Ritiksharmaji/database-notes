# NoSQL Database Design
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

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

## Principles of NoSQL database design

### 1. Design around the application's queries
Decide the structure **after** you know how the application reads data. If two things are almost always shown together, store them together.
Example: the "My account" page shows a customer **and** their latest orders, so keep recent orders with the customer. One lookup instead of two.

### 2. Use denormalization
**Duplicate** related data instead of splitting it across many tables/collections, so a read needs fewer lookups.
Example: keep the customer details and that customer's orders in **one document** instead of two collections.

### 3. Embed related data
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

### 4. Use references for large relationships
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

### 5. Pick the right data model

| Model | Good for |
|---|---|
| **Document** | user profiles, product catalogs, blogs and CMS content |
| **Key-value** | caching, login sessions, shopping carts |
| **Column-family** | analytics, IoT sensor data, time-series data |
| **Graph** | social networks, recommendation engines |

## Steps to design a NoSQL database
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

## Data modeling techniques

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

## CAP theorem and NoSQL design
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

## Advantages of NoSQL design
- **High scalability**: data is spread over many servers (horizontal scaling).
- **Flexible schema**: documents with different shapes can live together; no fixed schema needed up front.
- **Better performance**: embedding removes joins, so reads (and many writes) are faster.
- **Handles big data**: works with structured, semi-structured and unstructured data.

## Limitations
- **Data duplication**: denormalized copies use more storage.
- **Harder consistency**: all copies of duplicated data must be kept in sync.
- **Design is harder up front**: a good model needs a careful study of the access patterns. If the queries change a lot later, the model may need a redesign. (my addition)

## One line to remember
Design NoSQL around the **queries**: embed what is read together, reference what is big, shared or changing, and pick a shard key that spreads the load.

---
← [Conditional Operators](04-conditional-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [Schema Design and Relationships in Document Databases](06-schema-design-and-relationships-in-document.md) →
