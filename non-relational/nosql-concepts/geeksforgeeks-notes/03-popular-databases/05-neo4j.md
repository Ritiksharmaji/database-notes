# Neo4j
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**Neo4j** is an **open-source graph database** (NoSQL) built to store, manage and query **highly connected data**. Relational systems like MySQL keep data in tables and must join them; Neo4j's **graph model** makes walking complex relationships fast.

Three building blocks:
- **Nodes**: entities such as people, products, places.
- **Relationships**: links between nodes that say how they relate.
- **Properties**: key-value pairs with extra details on nodes and relationships.

## A business as a graph
The page shows a whole organisation as a graph with four layers. My version for a college:

```text
   PEOPLE              PROCESS                 APPLICATION            INFRASTRUCTURE
 (Admissions) --RUNS--> (Enrol students) --USES--> (Student portal) --RUNS_ON--> (Web servers)
 (Accounts)   --RUNS--> (Collect fees)   --USES--> (ERP)            --RUNS_ON--> (Data centre)
 (Faculty)    --RUNS--> (Teach courses)  --USES--> (LMS)            --RUNS_ON--> (Cloud storage)
                              |
                         SUPPORTS
                              v
                   (Goal: better results)
```
Idea: **people** use **applications**, which run on **infrastructure**, to carry out **processes** that serve the organisation's **goals**. Asking "which goals break if the data centre fails?" is just following edges.

## Neo4j architecture
| Component | Job |
|---|---|
| **Storage engine** | stores nodes, relationships and properties efficiently on disk (native graph storage) |
| **Query engine** | parses, plans and optimises **Cypher** queries |
| **Transaction manager** | enforces **ACID** and keeps data consistent |
| **Index manager** | indexes to find **starting nodes** quickly |
| **Cluster manager** | replication, high availability and fault tolerance |

## Features
1. **High performance and scalability**: native graph storage handles huge graphs (billions of nodes and relationships) and complex queries.
2. **Cypher query language**: expressive, graph-shaped syntax for create, read, update and delete.
3. **ACID compliance**: transactions are reliable even during failures.
4. **Flexible schema**: add new labels, properties or relationship types **without downtime**.

## Core concepts
1. **Nodes**: objects like Person, Customer, Product, City, Movie.
   ```text
   (:Student { name: "Asha", age: 21 })
   ```
2. **Relationships**: always connect **two nodes**, always have a **direction** and a **type**, and may have properties.
   ```text
   (Asha)-[:FRIEND_OF]->(Ravi)
   ```
3. **Properties** on nodes and on relationships:
   ```text
   (:Book { title: "Learning SQL", price: 499 })                    <- node properties
   (Asha)-[:BOUGHT { on: date("2026-03-15") }]->(:Book)             <- relationship property
   ```

## Cypher query language
**Cypher** is Neo4j's **declarative** language. Its patterns look like ASCII art: `(node)-[:REL]->(node)`. (Illustration only; Neo4j is not installed here.)

```text
// no-run (Cypher)

// 1. create a node
CREATE (:Student { name: "Karan", age: 23 });

// 2. create a relationship between two existing nodes
MATCH (k:Student { name: "Karan" }), (a:Student { name: "Asha" })
CREATE (k)-[:FRIEND_OF]->(a);

// 3. read nodes
MATCH (s:Student) RETURN s;

// 4. update a property
MATCH (s:Student { name: "Karan" }) SET s.age = 24;

// 5. delete a node AND all its relationships
MATCH (s:Student { name: "Karan" }) DETACH DELETE s;
```
Note on step 5: plain `DELETE` fails if the node still has relationships. **`DETACH DELETE`** removes the relationships first, then the node.

### The same five steps in MongoDB (my addition)
```javascript
db.students.drop()
db.students.insertOne({ _id: "Asha", age: 21, friends: [] })

// 1. create a "node"
db.students.insertOne({ _id: "Karan", age: 23, friends: [] })
// 2. create a "relationship" (store the edge as a reference)
db.students.updateOne({ _id: "Karan" }, { $addToSet: { friends: "Asha" } })
// 3. read
printjson(db.students.find().sort({ _id: 1 }).toArray())
// result:
// [
//   { _id: 'Asha', age: 21, friends: [] },
//   { _id: 'Karan', age: 23, friends: [ 'Asha' ] }
// ]
// 4. update a property
db.students.updateOne({ _id: "Karan" }, { $set: { age: 24 } })
// 5. "DETACH DELETE": remove edges that point to Karan, then Karan
db.students.updateMany({}, { $pull: { friends: "Karan" } })
db.students.deleteOne({ _id: "Karan" })
print(db.students.countDocuments())
// result: 1
```
In MongoDB **you** must clean up dangling references; Neo4j does it for you with `DETACH DELETE`.

## How Neo4j differs from a relational database
| Relational | Neo4j |
|---|---|
| **tables** with primary and foreign keys | **nodes** and **relationships** |
| a link is a **foreign key**; reading it needs a **JOIN** at query time | a link is **stored directly** as a relationship; reading it is a pointer hop |
| deep links (friends of friends of friends) = many self-joins | `-[:FRIEND_OF*3]->` |

```sql
-- no-run (SQL, for comparison): friends of friends of Asha
SELECT DISTINCT s3.name
FROM students s1
JOIN friendships f1 ON f1.a = s1.id
JOIN friendships f2 ON f2.a = f1.b
JOIN students s3    ON s3.id = f2.b
WHERE s1.name = 'Asha';
```

## Advantages
1. Shows **connected** and **semi-structured** data naturally.
2. **High performance**, **scalability** and **flexibility**; one of the most widely used graph databases.
3. **Fast traversal** of connected data with a simple model.

## Limitations
1. **OLAP** (big analytical, whole-data-set) support is weak.
2. Graph databases are still an area of **active research**, so tools and standards are younger.

**One line to remember:** Neo4j stores nodes and directed, typed relationships with properties, and queries them with Cypher patterns instead of joins.

---
← [CouchDB](04-couchdb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Firebase](06-firebase.md) →
