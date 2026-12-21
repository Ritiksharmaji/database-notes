# CouchDB
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**Apache CouchDB** is an **open-source document database**, maintained by the **Apache Software Foundation**. It stores data as **JSON documents** made of key-value pairs, lists and maps.

## Key features
- **Flexible document model**: schema-less JSON documents.
- **Querying**: filter, map and query data (using **views** built with map/reduce functions, and the **Mango** JSON query language; my addition).
- **RESTful API**: you talk to it over **HTTP**.
- **Simple HTTP methods**: `GET`, `PUT`, `POST` and `DELETE` do the CRUD work.

## Data model
- A **database** is the outermost container: a set of **independent documents**.
- Each document holds its own data and its **own schema**.
- Each document has **revision metadata** (`_rev`). Revisions help **merge differences** that build up while copies are **disconnected**.
- CouchDB uses **MVCC** (multi-version concurrency control): writers **do not lock** the database; each update creates a new revision.

```text
Document "S1" over time (MVCC)
  _rev 1-a1f  { name: "Asha", city: "Pune" }
  _rev 2-c7d  { name: "Asha", city: "Mumbai" }      <- an update must send _rev "1-a1f";
                                                      if someone else already wrote 2-..., you get 409 Conflict
```

## A simple document
```text
{
  "_id": "S1",
  "name": "Asha Kulkarni",
  "age": 21,
  "email": "asha@example.com",
  "city": "Pune"
}
```
- **`_id`**: the document's unique id.
- **Fields**: key-value pairs with the real data.
- **JSON format**: stored as JSON.
- **Flexible schema**: documents in the same database can have different fields.

## CRUD over HTTP (my addition)
```bash
# no-run (CouchDB not installed here; default port 5984)
curl -X PUT  http://admin:pass@127.0.0.1:5984/college                       # create database
curl -X PUT  http://admin:pass@127.0.0.1:5984/college/S1 \
     -H 'Content-Type: application/json' -d '{"name":"Asha","city":"Pune"}'  # create doc -> {"ok":true,"id":"S1","rev":"1-..."}
curl         http://admin:pass@127.0.0.1:5984/college/S1                    # read
curl -X PUT  http://admin:pass@127.0.0.1:5984/college/S1 \
     -d '{"_rev":"1-...","name":"Asha","city":"Mumbai"}'                     # update (needs current _rev)
curl -X DELETE "http://admin:pass@127.0.0.1:5984/college/S1?rev=2-..."      # delete
```

### Optimistic concurrency like `_rev`, in MongoDB (my addition)
MongoDB does not need `_rev`, but you can copy the idea with a version field: update only if the version is still the one you read.

```javascript
db.college.drop()
db.college.insertOne({ _id: "S1", name: "Asha", city: "Pune", rev: 1 })

// writer A read rev 1 and updates -> succeeds, rev becomes 2
printjson(db.college.updateOne({ _id: "S1", rev: 1 }, { $set: { city: "Mumbai" }, $inc: { rev: 1 } }).modifiedCount)
// result: 1

// writer B also read rev 1 earlier -> no match, so its stale write is refused (like 409 Conflict)
printjson(db.college.updateOne({ _id: "S1", rev: 1 }, { $set: { city: "Nagpur" }, $inc: { rev: 1 } }).modifiedCount)
// result: 0
printjson(db.college.findOne({ _id: "S1" }))
// result: { _id: 'S1', name: 'Asha', city: 'Mumbai', rev: 2 }
```

## Advantages
1. **Schema-less**: no fixed schema needed.
2. **Easy replication**: **master-master** (multi-master) replication and sync between servers.
3. **RESTful API**: works over HTTP/HTTPS, so it plugs into web apps easily.
4. **Offline-first**: apps can work **offline** and **sync** when the connection returns (my addition: the browser library **PouchDB** syncs with CouchDB).

```text
  Phone (PouchDB)  <==== sync when online ====>  CouchDB server A  <== master-master ==>  CouchDB server B
  works offline                                   accepts writes                        accepts writes
```

## Limitations
1. **No native joins** between documents.
2. **Limited querying**: complex queries are harder than in SQL.
3. **Eventual consistency**: replicas may not match **right away**.
4. **Poor for highly relational data**: many linked entities perform badly.

**One line to remember:** CouchDB is a JSON document store you talk to over HTTP, built for multi-master replication and offline-first sync.

---
← [Redis](03-redis.md) | [Section overview](README.md) · [Quick view](notes.md) | [Neo4j](05-neo4j.md) →
