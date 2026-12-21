# Listening for Changes to a Collection
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

Apps often need to react the moment data changes (a new chat message, an order status update). Asking the database again and again ("polling") wastes work. MongoDB can instead **push** change events to you.

Key points:
- **Real-time** change tracking makes apps responsive.
- **Event-driven**, so no polling.
- **Change streams** are the main, high-level tool.
- **Oplog tailing** is the older, low-level tool.

## Tracking changes
- React to **events** instead of polling → less load on the server.
- Change streams deliver **inserts, updates, replaces and deletes**.
- The **`watch()`** method subscribes to changes on a **collection** (or a whole database / deployment).
- Oplog tailing reads the raw replication log.

## 1. Change streams
- Added in **MongoDB 3.6**.
- A **continuous feed** of change events — a live view of what changes.
- They need a **replica set** or sharded cluster, because they are built on the oplog. On a standalone server `watch()` fails. (my addition)

How to use them:
1. **Create** a change stream with `watch()` on a collection.
2. **Subscribe** to event types: `insert`, `update`, `replace`, `delete`, `invalidate` (the stream can no longer continue, e.g. the collection was dropped), and others.
3. **React** to each event — update app state, send a notification, and so on.

In Node.js you listen with an event handler:
```javascript
// no-run
// Node.js driver
const stream = db.collection("orders").watch();
stream.on("change", (event) => {
  console.log(event.operationType, event.documentKey);
  // if insert -> show new order; if update -> refresh status; if delete -> remove from screen
});
```

What this does:
- creates the stream,
- listens for every change,
- runs the callback once per event,
- lets the app react in real time.

### Runnable change stream in mongosh
A mongosh **script** cannot sit and wait forever, so I open the stream, make some changes, then read the events with **`tryNext()`** (returns the next event, or `null` if none is ready yet) in a short loop. (my addition)

```javascript
// replset
db.orders.drop();
db.createCollection("orders");

const stream = db.orders.watch();          // 1) open the stream

db.orders.insertOne({ _id: 1, customer: "Asha", status: "placed" });   // 2) make changes
db.orders.updateOne({ _id: 1 }, { $set: { status: "shipped" } });
db.orders.deleteOne({ _id: 1 });

let seen = 0;                               // 3) read up to 3 events
for (let i = 0; i < 50 && seen < 3; i++) {
  const ev = stream.tryNext();
  if (ev === null) { sleep(100); continue; }
  seen++;
  print(ev.operationType + " _id=" + ev.documentKey._id);
  if (ev.operationType === "insert") printjson(ev.fullDocument);
  if (ev.operationType === "update") printjson(ev.updateDescription.updatedFields);
}
stream.close();
// result:
// insert _id=1
// { _id: 1, customer: 'Asha', status: 'placed' }
// update _id=1
// { status: 'shipped' }
// delete _id=1
```

## 2. The `watch()` method
`watch()` opens a change stream and gives real-time notifications. Useful to start actions or alerts when data changes.

```javascript
// no-run
collection.watch(pipeline, options)
```
| Part | Meaning |
|---|---|
| `collection` | the collection to watch (also `db.watch()` for a database, `db.getMongo().watch()` for everything — my addition) |
| `pipeline` | optional aggregation stages (`$match`, `$project`, ...) to **filter or reshape** events |
| `options` | optional settings, e.g. `fullDocument: "updateLookup"` (include the whole updated document) or `resumeAfter` (continue after a saved token — my addition) |

**Example: a chat app watching new messages** (Node.js):
```javascript
// no-run
// Node.js driver
const { MongoClient } = require("mongodb");
const client = new MongoClient("mongodb://127.0.0.1:27018/?replicaSet=rs0");
await client.connect();
const messages = client.db("chatapp").collection("messages");

const stream = messages.watch([{ $match: { operationType: "insert" } }]);
stream.on("change", (ev) => console.log("new message:", ev.fullDocument));
// Example event:
// { operationType: 'insert',
//   fullDocument: { _id: ..., text: 'hi Ravi', from: 'Neha', sentAt: ... },
//   ns: { db: 'chatapp', coll: 'messages' },
//   documentKey: { _id: ... } }
```

The main fields of a change event:
| Field | Meaning |
|---|---|
| `operationType` | `insert`, `update`, `replace`, `delete`, `drop`, `invalidate`, ... |
| `fullDocument` | the whole new document (for inserts; for updates only with `updateLookup`) |
| `ns` | namespace: `{ db, coll }` |
| `documentKey` | the `_id` (and shard key) of the changed document |
| `updateDescription` | for updates: `updatedFields` and `removedFields` (my addition) |
| `_id` | the **resume token** — save it to continue later (my addition) |

Runnable version with a pipeline filter and `updateLookup` (my addition):
```javascript
// replset
db.messages.drop();
db.createCollection("messages");

const stream = db.messages.watch(
  [ { $match: { operationType: { $in: ["insert", "update"] } } },
    { $project: { operationType: 1, "fullDocument.text": 1, ns: 1 } } ],
  { fullDocument: "updateLookup" }
);

db.messages.insertOne({ _id: 1, from: "Neha", text: "hi Ravi" });
db.messages.insertOne({ _id: 2, from: "Ravi", text: "hello" });
db.messages.updateOne({ _id: 1 }, { $set: { text: "hi Ravi!" } });
db.messages.deleteOne({ _id: 2 });          // filtered out by $match

let seen = 0;
for (let i = 0; i < 50 && seen < 3; i++) {
  const ev = stream.tryNext();
  if (ev === null) { sleep(100); continue; }
  seen++;
  print(ev.operationType + " | " + ev.ns.coll + " | " + ev.fullDocument.text);
}
stream.close();
// result:
// insert | messages | hi Ravi
// insert | messages | hello
// update | messages | hi Ravi!
```
With `updateLookup`, the update event carries the **current** full document, looked up when the event is read. If that document was deleted in the meantime, `fullDocument` is `null`. (my addition)

## 3. Oplog tailing
- The **oplog** (`local.oplog.rs`) is a **capped collection** that records every write that changes data.
- **Tailing** = keep reading the oplog for new entries and react to them.

Steps:
1. **Connect** to the oplog in the **`local`** database.
2. **Query** it continuously for new entries (using a **tailable** cursor, which stays open and waits for new data — my addition).
3. **React** to each entry based on its operation type (`op`: `i` insert, `u` update, `d` delete).

```javascript
// no-run
// Reads the internal "local" database. Shown only as a concept.
const oplog = db.getSiblingDB("local").oplog.rs;

// the newest entry
printjson(oplog.find().sort({ $natural: -1 }).limit(1).toArray());

// a tailable cursor waits for new entries (Node.js driver style):
// const cursor = oplog.find({ ts: { $gt: lastTs } }, { tailable: true, awaitData: true });
// for await (const entry of cursor) { console.log(entry.op, entry.ns, entry.o); }
```
Note (my addition): a normal `find()` cursor does **not** emit "change" events; you need a **tailable** cursor. The oplog format is internal and can change between versions, and reading it needs extra privileges. **Prefer change streams**: they are documented, filterable, resumable and work across shards.

| | Change streams | Oplog tailing |
|---|---|---|
| Level | high-level API | low-level, internal format |
| Filtering | aggregation pipeline | your own code |
| Resume after crash | resume token | track `ts` yourself |
| Sharded clusters | yes, one stream | must tail every shard |

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `LISTEN` / `NOTIFY`, triggers | change streams (`watch()`) |
| logical decoding of the WAL | oplog tailing |

## One line to remember
`collection.watch()` gives a **live, resumable feed** of changes; it needs a **replica set** and replaces fragile oplog tailing.

---
← [Replication and Sharding: Overview](01-replication-and-sharding-overview.md) | [Section overview](README.md) · [Quick view](notes.md) | [Replica Set Members](03-replica-set-members.md) →
