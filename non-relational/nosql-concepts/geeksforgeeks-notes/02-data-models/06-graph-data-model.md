# Graph Data Model (Graph Databases)
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

A **graph database** stores data as **nodes**, **relationships (edges)** and **properties**. It is built to represent and query **connected data**.
- Designed for **interconnected** data.
- Examples: **Neo4j**, **Amazon Neptune**, **JanusGraph**.
- Relationships are **stored as edges**, so the database can **jump directly** from one node to the next (no join needed at query time).

## Components
Instead of tables, a graph has:

| Component | Meaning | Example (my data) |
|---|---|---|
| **Node (vertex)** | an entity: person, customer, product, city; can carry properties | a Student node for Asha |
| **Relationship (edge)** | connects two nodes and says **how** they are related | `FRIEND_OF`, `ENROLLED_IN`, `TEACHES`, `LIVES_IN` |
| **Property** | key-value details on a node **or** a relationship | Asha: `age 21`; `ENROLLED_IN`: `grade "A"` |
| **Label** | a category for nodes (Student, Course, Teacher); a node can have **more than one** | Asha is `:Student:Person` |
| **Relationship type** | the meaning of an edge; makes traversal precise and efficient | follow only `FRIEND_OF` edges |

```text
 (:Student {name:"Asha", age:21}) -[:FRIEND_OF {since:2024}]-> (:Student {name:"Ravi"})
   \_____ node + label + properties ___/ \__ relationship + type + property __/
```

## Example: walking a graph (4 steps)
**Step 1: identify the nodes.** Asha, Ravi, Neha, Meera (students), DBMS and Networks (courses), and the city Pune.

**Step 2: identify the relationships.**
- Asha is `FRIEND_OF` Ravi, and Ravi is `FRIEND_OF` Neha.
- Asha is `ENROLLED_IN` DBMS; Neha is `ENROLLED_IN` Networks.
- Asha `LIVES_IN` Pune.
- Meera has **no** relationships yet (a node can be alone).

**Step 3: identify the properties.**
| Node | Properties |
|---|---|
| Asha | age 21, city Pune |
| Ravi | age 22, city Delhi |
| Neha | age 20, city Pune |
| Meera | age 23, city Chennai |
| DBMS | credits 4, dept CS |
| Networks | credits 3, dept CS |

**Step 4: traverse the graph.** Follow edges, no JOINs:
- Asha's friends → **Ravi**.
- Friends of Asha's friends → **Neha**.
- Courses Asha takes → **DBMS**.

```text
          FRIEND_OF            FRIEND_OF
 (Asha) ------------> (Ravi) ------------> (Neha)
   |   \                                     |
   |    \ LIVES_IN                           | ENROLLED_IN
   |     v                                   v
   |    (Pune)                            (Networks)
   | ENROLLED_IN
   v
 (DBMS)                (Meera)   <- no edges
```

The same traversal in **Cypher** (Neo4j's language; illustration only):
```text
// no-run (Cypher)
MATCH (a:Student {name: "Asha"})-[:FRIEND_OF]->(f) RETURN f.name;                 // Ravi
MATCH (a:Student {name: "Asha"})-[:FRIEND_OF*2]->(ff) RETURN ff.name;            // Neha
MATCH (a:Student {name: "Asha"})-[:ENROLLED_IN]->(c:Course) RETURN c.title;      // DBMS
```

### Graph traversal in MongoDB with `$graphLookup` (my addition)
MongoDB is not a graph database, but its **`$graphLookup`** stage can follow links recursively, which is enough for simple "friends of friends" questions:

```javascript
db.people.drop()
db.people.insertMany([
  { _id: "Asha",  friends: ["Ravi"] },
  { _id: "Ravi",  friends: ["Neha"] },
  { _id: "Neha",  friends: [] },
  { _id: "Meera", friends: [] }
])

printjson(db.people.aggregate([
  { $match: { _id: "Asha" } },
  { $graphLookup: {
      from: "people",
      startWith: "$friends",
      connectFromField: "friends",
      connectToField: "_id",
      as: "network",
      depthField: "hops"
  } },
  { $unwind: "$network" },
  { $project: { _id: 0, name: "$network._id", hops: { $toInt: { $add: ["$network.hops", 1] } } } },
  { $sort: { hops: 1 } }
]).toArray())
// result: [ { name: 'Ravi', hops: 1 }, { name: 'Neha', hops: 2 } ]
```

| SQL | Cypher | MongoDB (my addition) |
|---|---|---|
| self-JOIN on a `friendships` table, once per hop (or a recursive CTE) | `-[:FRIEND_OF*1..2]->` | `$graphLookup` with `maxDepth` |

## Uses of graph databases
- **Social networks**: who is connected to whom, friend suggestions.
- **Recommendation systems**: "students who took DBMS also took Networks", movies, products, friends.
- **Fraud detection**: spot suspicious **rings** (many accounts sharing one phone or card).
- **Knowledge graphs**: linked facts for search and analysis.

## Advantages
1. **High performance** on relationship queries (each hop just follows a stored edge).
2. **Efficient for connected data**: handles complex networks well.
3. **Flexible model**: add new nodes, labels and relationship types without changing a schema.

## Limitations
1. **Database-specific query languages**: Cypher, Gremlin, SPARQL; many are vendor-specific, so code is **less portable**. (my addition: **GQL** became an ISO standard in 2024 to fix this.)
2. **Poor fit for transaction-heavy apps**: less efficient for huge volumes of **simple** transactions (like millions of payment rows).
3. **Needs special knowledge**: developers must learn graph thinking and traversal.

**One line to remember:** a graph database stores the links themselves, so "who is connected to whom, how many hops away" is fast and natural.

---
← [Columnar (Column-Family) Data Model](05-columnar-data-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [One Data Set, Four Models (my addition)](07-one-data-set-four-models.md) →
