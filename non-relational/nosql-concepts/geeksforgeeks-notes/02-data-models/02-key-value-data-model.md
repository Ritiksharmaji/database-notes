# Key-Value Data Model
> Part of **NoSQL Data Models** (GeeksforGeeks NoSQL tutorial, section 2). Notes are in my own words.

A **key-value database** stores every piece of data as a **pair**: a **unique key** and **one value**. The design is very simple, handles large distributed data well, and suits **high-performance** apps.

## Components
| Component | Meaning | Example (my data) |
|---|---|---|
| **Key** | a **unique id**; the database jumps straight to the value, no scanning | `student:S1` |
| **Value** | the data for that key: text, number, JSON, image bytes, anything; no fixed structure | `{"name":"Asha","city":"Pune","age":21}` |
| **Key-value pair** | key + value together; you add, change and read data through pairs | `student:S1 -> {...}` |

```text
key            value
student:S1  -> {"name":"Asha","city":"Pune","age":21}
student:S2  -> {"name":"Ravi","city":"Delhi","age":22}
student:S3  -> {"name":"Neha","city":"Pune","age":20}
```

## How a key-value database works (5 steps)
1. **Store data** as pairs: `101 → Asha`, `102 → Ravi`, `103 → Neha`.
2. **Request data** by giving a key, for example `102`.
3. **Locate the key**: an internal **index (usually a hash table)** finds the pair directly, without scanning everything.
4. **Return the value**: `Ravi`.
5. **Update or delete**: the key stays, the value changes (`102 → Karan`). Or the pair is removed (`103` deleted, so it no longer exists).

```text
          hash("102")
GET 102 ------------> bucket 7 ---> [102 | Ravi]  ---> "Ravi"
                     (no scan of other keys)
```

### Demo: a key-value store inside MongoDB (my addition)
MongoDB is a document database, but a collection with only `_id` (the key) and `v` (the value) behaves like a key-value store, because `_id` always has a unique index.

```javascript
db.kv.drop()

// Step 1: store pairs
db.kv.insertMany([
  { _id: 101, v: "Asha" },
  { _id: 102, v: "Ravi" },
  { _id: 103, v: "Neha" }
])

// Steps 2-4: GET by key (uses the _id index, no scan)
print(db.kv.findOne({ _id: 102 }).v)
// result: Ravi

// Step 5a: update the value, key stays the same
db.kv.updateOne({ _id: 102 }, { $set: { v: "Karan" } })
print(db.kv.findOne({ _id: 102 }).v)
// result: Karan

// Step 5b: delete a pair
db.kv.deleteOne({ _id: 103 })
printjson(db.kv.findOne({ _id: 103 }))
// result: null

// "PUT" that inserts or overwrites (upsert), like SET in Redis
db.kv.replaceOne({ _id: 104 }, { v: "Meera" }, { upsert: true })
printjson(db.kv.find().sort({ _id: 1 }).toArray())
// result: [ { _id: 101, v: 'Asha' }, { _id: 102, v: 'Karan' }, { _id: 104, v: 'Meera' } ]
```

The same steps as real key-value commands (Redis syntax, illustration only):
```bash
# no-run (Redis CLI, not installed here)
SET 101 "Asha"
GET 102        # "Ravi"
SET 102 "Karan"
DEL 103
```

## Uses of the key-value model
| Use | Key → value (my examples) | Why key-value fits |
|---|---|---|
| **Caching** | `course:C1 → {"title":"DBMS","credits":4}` | keeps hot data in memory, fewer trips to the main database |
| **Session management** | `sess:7f3a → "S1 logged in, theme=dark"` | each request reads its session by id, keeps users logged in |
| **User profiles** | `user:S2 → {"name":"Ravi","email":"ravi@example.com"}` | the user id is the natural key |
| **Shopping carts** | `cart:S3 → ["notebook","pen","calculator"]` | quick read at checkout |
| **Configuration** | `theme → dark`, `language → Hindi`, `timezone → UTC+5:30` | settings loaded at app start |
| **IoT** | `sensor:LAB-2 → 27.5 °C` | latest reading per device id |

## Example: three students as key-value pairs
```text
{
  "S1": { "name": "Asha", "age": 21, "city": "Pune"  },
  "S2": { "name": "Ravi", "age": 22, "city": "Delhi" },
  "S3": { "name": "Neha", "age": 20, "city": "Pune"  }
}
lookup "S2"  ->  { "name": "Ravi", "age": 22, "city": "Delhi" }
```
The **keys** identify each record; the **values** hold the details.

## Key-value databases
| Database | Note |
|---|---|
| **Couchbase** | key-value core plus **SQL-like queries** (SQL++) and text search |
| **Amazon DynamoDB** | very scalable, fully managed cloud key-value store |
| **Riak** | built for distributed, fault-tolerant apps |
| **Aerospike** | open-source, tuned for real-time workloads |
| **Berkeley DB** | fast embedded key-value library that scales |
| **Redis** (my addition) | in-memory key-value store with rich data types |

## Advantages
1. **Efficient key access**: unique keys give very fast retrieval.
2. **Low latency**: reads and writes are quick.
3. **Horizontal scalability**: keys are easy to spread over many nodes (for example by hashing the key).
4. **Schema flexibility**: any kind of value, no predefined schema.
5. **High availability**: data stays reachable in distributed setups.

## Limitations
1. **Limited queries**: only lookups **by key** are efficient. "All students in Pune" means reading every value.
2. **No relationships**: links between entities are not supported natively.
3. **Data redundancy**: related data may need to be **copied** into several pairs (for example the student name in the session value and in the profile value).

**One line to remember:** key-value = a giant distributed dictionary; perfect for "get by id", useless for "search by content".

---
← [Aggregate Data Model](01-aggregate-data-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Document Data Model (Document Databases)](03-document-data-model.md) →
