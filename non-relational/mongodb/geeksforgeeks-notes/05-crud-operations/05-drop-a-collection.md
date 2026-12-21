# Drop a Collection
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

**Dropping** a collection **permanently removes** the collection, **all its documents** and **all its indexes**. Method: `db.<collection>.drop()`.

- It **cannot be undone**. Use it with care.
- Typical uses: removing **old data** you no longer need, or **restructuring** a database.

## What happens during a drop
- MongoDB takes an **exclusive lock** on that collection while dropping it. Other operations on the same collection **wait** until the drop is done.
- Any open **change stream** on that collection receives a **`drop` event and then an `invalidate` event**, and the stream closes.

## Syntax
```javascript
// no-run   (syntax template)
db.collection_name.drop({ writeConcern: <document> })
```

| Part | Meaning |
|---|---|
| `writeConcern` | **optional**; overrides the default write concern for this one drop |
| return value | `true` in mongosh 2.x when it finishes (older shells/drivers may return a status document like `{ ok: 1 }`, or `false` if there was nothing to drop) |

## Behaviour
1. **Irreversible** — all data in the collection is lost.
2. **Exclusive lock** — other operations on it are blocked until it finishes.
3. **Indexes go too** — every index on the collection is deleted.
4. **System collections** — collections whose names start with `system.` are internal. You must not drop them; MongoDB refuses for most of them.
5. **Missing collection** — dropping a collection that does not exist is **not an error**.

## Examples
```javascript
db.students.drop();
db.teachers.drop();
db.students.insertMany([{ _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }]);
db.students.createIndex({ name: 1 });
db.teachers.insertOne({ _id: 1, name: "Mrs. Iyer" });

print(db.students.getIndexes().length);      // _id_ and name_1
// result: 2

// Example 1: drop the students collection (documents + indexes)
printjson(db.students.drop());
// result: true

// Example 2: drop the teachers collection
printjson(db.teachers.drop());
// result: true

printjson(db.getCollectionNames().filter(n => n === "students" || n === "teachers"));
// result: []

// dropping again (collection no longer exists) is not an error in MongoDB 9
printjson(db.students.drop());
// result: true

// with an explicit write concern
db.logs.insertOne({ msg: "temp" });
printjson(db.logs.drop({ writeConcern: { w: 1 } }));
// result: true
```

## Demo: the change stream sees the drop (my addition)
Change streams need a **replica set**, so this block runs against the 27018 replica set.

```javascript
// replset
db.orders.drop();
db.orders.insertOne({ _id: 1, item: "pen" });

const stream = db.orders.watch();       // start watching the collection
db.orders.drop();

const seen = [];
while (seen.length < 2) {
  const ev = stream.tryNext();
  if (ev) seen.push(ev.operationType);
}
printjson(seen);
// result: [ 'drop', 'invalidate' ]
printjson(stream.isClosed());
// result: true
```

One line to remember: **`drop()` deletes the collection, its documents and its indexes — forever.**

---
← [Create a Database using MongoDB Compass](04-create-a-database-using-mongodb-compass.md) | [Section overview](README.md) · [Quick view](notes.md) | [Drop a Database](06-drop-a-database.md) →
