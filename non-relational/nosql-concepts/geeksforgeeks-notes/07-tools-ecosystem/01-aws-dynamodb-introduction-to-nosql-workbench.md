# AWS DynamoDB: Introduction to NoSQL Workbench
> Part of **NoSQL Tools and Ecosystem** (GeeksforGeeks NoSQL tutorial, section 7). Notes are in my own words.


## What it is
**NoSQL Workbench** is a free **desktop application** with a graphical screen. It runs on **Windows, macOS and Linux**. You use it to **design, see and manage data models for Amazon DynamoDB**, so that the model can grow to a very large scale.

**DynamoDB** itself is AWS's fully managed **key-value and document** database. (my addition)

## The key idea: design for access patterns
Designing a NoSQL table is **not** the same as designing a relational table.

| Relational (SQL) design | DynamoDB / NoSQL design |
|---|---|
| Start from the **entities** (students, courses) | Start from the **questions the app will ask** (access patterns) |
| **Normalize**: split data into many tables | **Denormalize**: put data that is read together in the same place |
| Join tables at query time | Avoid joins; one request should get the answer |
| Schema first, queries later | Queries first, then the keys and indexes that serve them |

An **access pattern** is one concrete read or write the app needs, for example "get all orders of customer Asha, newest first".

With NoSQL Workbench you build and **test this design before you write any code** and before you create anything in your AWS account.

## Why people use it
- **Visual design**: you can see the whole data model, including the **partition key** and **sort key** of each table.
- **Checking access patterns**: you can confirm that one table (a **single-table design**) can answer every query the app needs.
- **Code generation**: it writes ready code for operations in **Python, Node.js (JavaScript) and Java**.
- **Saving money**: you can test against **DynamoDB Local** (a version of DynamoDB that runs on your own computer), so you pay nothing to AWS while you develop.

## Key words (my addition)
| Term | Meaning |
|---|---|
| **Partition key (PK)** | The main key. DynamoDB hashes it to decide which storage partition holds the item. |
| **Sort key (SK)** | Optional second key. Items with the same PK are stored sorted by SK, so you can ask for ranges ("all SK starting with `ORDER#`"). |
| **Item** | One record (like a row or a document). |
| **GSI (Global Secondary Index)** | A second view of the table with a **different PK/SK**, for another access pattern. |
| **Single-table design** | Many entity types (customer, order, payment) stored in **one** table, told apart by key prefixes. |
| **Facet** | A saved "view" in the Workbench that shows the table as one entity type would see it. |

## Core features

### 1. Data Modeler
Here you create and manage the **table schema** in a visual way.
- Give the **table name**, the **partition key** and the **sort key**.
- Add **Global Secondary Indexes (GSIs)** for extra query patterns.
- **Add or import sample data** so you can test with real-looking items.
- Shape the tables around the **access patterns** of the app.
- It fully supports **single-table design**.

### 2. Visualizer
Here you **look at** the model with data in it.
- It shows how items are **grouped under each partition key**.
- You can **check your access patterns** against the sample data.
- You can create **facets** to act out a particular query.
- You can **switch between the base table and its GSIs** to see each view.
- It makes the unusual NoSQL layout **easier to understand**.

A picture of what the Visualizer shows for a single-table design (my own data):

```
Table: SchoolApp            PK               SK                    other attributes
-------------------------------------------------------------------------------------
partition STUDENT#S1   | STUDENT#S1  | PROFILE              | name=Asha, city=Pune
                       | STUDENT#S1  | ENROLL#2026-01#DB101 | course=Databases, fee=4000
                       | STUDENT#S1  | ENROLL#2026-02#JS201 | course=JavaScript, fee=3000
-------------------------------------------------------------------------------------
partition STUDENT#S2   | STUDENT#S2  | PROFILE              | name=Ravi, city=Delhi
                       | STUDENT#S2  | ENROLL#2026-01#DB101 | course=Databases, fee=4000
-------------------------------------------------------------------------------------
GSI1 (PK = course, SK = PK)  ->  "all students in Databases"
```

### 3. Operation Builder
Here you **build real requests** with a form instead of typing code.
- Supported operations include **PutItem** (insert), **UpdateItem** (change), **Query** (read by key) and **Scan** (read the whole table).
- It **generates SDK code** for **Python, Node.js and Java** that you can paste into your app.
- It makes writing and testing queries **simpler**.
- It cuts down **hand-written code** and makes development **faster**.

| Operation | SQL idea (my addition) | MongoDB idea (my addition) |
|---|---|---|
| `PutItem` | `INSERT` (or replace) | `insertOne()` / `replaceOne({..}, {..}, {upsert:true})` |
| `UpdateItem` | `UPDATE ... WHERE pk = ?` | `updateOne()` |
| `Query` | `SELECT ... WHERE pk = ? AND sk BETWEEN ...` | `find({pk: ..., sk: {$gte: .., $lt: ..}})` |
| `Scan` | `SELECT *` with no index | `find({})` (full collection scan) |

The code the Operation Builder gives you looks roughly like this (my own example, Python + boto3):

```python
# no-run  (example of generated SDK code; needs AWS credentials or DynamoDB Local)
import boto3
from boto3.dynamodb.conditions import Key

table = boto3.resource("dynamodb", endpoint_url="http://localhost:8000").Table("SchoolApp")
resp = table.query(
    KeyConditionExpression=Key("PK").eq("STUDENT#S1") & Key("SK").begins_with("ENROLL#")
)
print(resp["Items"])
```

## Running DynamoDB Local (my addition)
DynamoDB Local is how the Workbench lets you test for free. It ships as a Docker image.

```bash
# run DynamoDB Local on port 8000 (needs Docker)
docker run -p 8000:8000 amazon/dynamodb-local

# create a table against the local endpoint with the AWS CLI
aws dynamodb create-table --table-name SchoolApp \
  --attribute-definitions AttributeName=PK,AttributeType=S AttributeName=SK,AttributeType=S \
  --key-schema AttributeName=PK,KeyType=HASH AttributeName=SK,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --endpoint-url http://localhost:8000
```

## Accessing the DynamoDB console
When the design is ready, you create the real table in AWS.

1. **Find DynamoDB**: sign in to the **AWS Management Console**, then type **DynamoDB** in the services search box.
2. **Open the dashboard**: open the **DynamoDB dashboard**. From here you can **create tables** and use the other DynamoDB features (indexes, backups, streams and so on).

**Cost warning**: AWS charges for resources that keep running. **Delete every table and service you created** before you leave, if you were only practising.

## Benefits of NoSQL Workbench
- Makes database design **less complex**.
- **Saves development time**.
- Finds **schema problems early**, before they reach production.
- Makes DynamoDB **friendlier for beginners**.
- Helps you **really understand** NoSQL design thinking.
- **Lowers AWS cost**, because testing happens locally.

## The same single-table idea in MongoDB (my addition)
MongoDB does not need PK/SK, but you can copy the idea to see how a "Query by PK + SK prefix" works. A compound index on `{pk: 1, sk: 1}` plays the role of DynamoDB's key.

```javascript
db.school_app.drop();
db.school_app.insertMany([
  { _id: 1, pk: "STUDENT#S1", sk: "PROFILE",              name: "Asha", city: "Pune" },
  { _id: 2, pk: "STUDENT#S1", sk: "ENROLL#2026-01#DB101", course: "Databases",  fee: 4000 },
  { _id: 3, pk: "STUDENT#S1", sk: "ENROLL#2026-02#JS201", course: "JavaScript", fee: 3000 },
  { _id: 4, pk: "STUDENT#S2", sk: "PROFILE",              name: "Ravi", city: "Delhi" },
  { _id: 5, pk: "STUDENT#S2", sk: "ENROLL#2026-01#DB101", course: "Databases",  fee: 4000 }
]);
db.school_app.createIndex({ pk: 1, sk: 1 });

// Access pattern: "all enrollments of student S1, oldest first"
printjson(
  db.school_app.find(
    { pk: "STUDENT#S1", sk: { $regex: "^ENROLL#" } },
    { _id: 0, sk: 1, course: 1 }
  ).sort({ sk: 1 }).toArray()
);
// result: [
//   { sk: 'ENROLL#2026-01#DB101', course: 'Databases' },
//   { sk: 'ENROLL#2026-02#JS201', course: 'JavaScript' }
// ]

// The index is used (IXSCAN), just like a DynamoDB Query uses the key
const plan = db.school_app.find({ pk: "STUDENT#S1", sk: { $regex: "^ENROLL#" } }).explain();
print(JSON.stringify(plan.queryPlanner.winningPlan).includes("IXSCAN"));
// result: true
```

**One line to remember:** NoSQL Workbench lets you design a DynamoDB table **around your queries**, see it with sample data, and generate code, all on your own computer before paying AWS.

---
[Section overview](README.md) · [Quick view](notes.md) | [Integration Databases in NoSQL](02-integration-databases-in-nosql.md) →
