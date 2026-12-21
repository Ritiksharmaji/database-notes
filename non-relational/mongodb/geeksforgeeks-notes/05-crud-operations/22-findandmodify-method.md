# findAndModify() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`findAndModify()` **finds one document and changes it** (update, remove or upsert) **and returns it**, all in **one atomic step**. This makes **read-modify-write** safe when many users act at the same time.

- Works on **one** document: update, remove or upsert.
- **Atomic** — no other write can sneak in between the find and the change (no race condition).
- Returns the **original** (before) document by default.
- `new: true` → returns the **modified** document.
- Supports a **query filter** and **projection**.
- Good for **counters**, **job queues** and **state changes** (for example "pending" → "processing").

## Syntax
```javascript
// no-run   (syntax template)
db.collection.findAndModify({
  query: <document>,
  sort: <document>,
  remove: <boolean>,
  update: <document or pipeline>,
  new: <boolean>,
  fields: <document>,          // projection (mongosh also accepts 'projection')
  upsert: <boolean>,
  writeConcern: <document>,
  collation: <document>,
  arrayFilters: [ <filter>, ... ]
})
```

| Field | Meaning |
|---|---|
| `remove` | `true` = **delete** the matched document. Needed if there is no `update` |
| `update` | the change (operators or pipeline). Needed if there is no `remove` |
| `query` | the filter; only **one** match is modified |
| `sort` | optional; which document is picked when several match |
| `new` | optional, default `false`; `true` = return the **updated** document (ignored for remove) |
| `fields` / projection | optional; which fields to return |
| `upsert` | optional, default `false`; insert when nothing matches |
| `writeConcern` | optional |
| `collation` | optional string rules |
| `arrayFilters` | optional; which array elements to update |

## Return value
1. By default: the **original** document (before the change).
2. With `new: true`: the **updated** document.
3. Upsert that **inserted** a document with `new: false`: **`null`** (there was no "before").
4. The documentation also says that the same case **with a `sort`** returns an empty document `{}`; in MongoDB 9.0 with mongosh 2.x I got `null` there too (tested, my addition).

## Examples
```javascript
db.coders.drop();
db.coders.insertMany([
  { _id: 1, name: "Priya",  language: "Python", score: 210 },
  { _id: 2, name: "Arjun",  language: "Java",   score: 180 },
  { _id: 3, name: "Vikram", language: "C++",    score: 240 }
]);

// Example 1: update, get the ORIGINAL back (default)
printjson(db.coders.findAndModify({ query: { name: "Priya" }, update: { $inc: { score: 4 } } }));
// result: { _id: 1, name: 'Priya', language: 'Python', score: 210 }    <- before

// Example 2: new: true -> get the UPDATED document
printjson(db.coders.findAndModify({ query: { name: "Priya" }, update: { $inc: { score: 4 } }, new: true }));
// result: { _id: 1, name: 'Priya', language: 'Python', score: 218 }    <- after (210+4+4)

// Example 3: the modern alternative findOneAndUpdate with returnDocument: "after"
printjson(db.coders.findOneAndUpdate({ name: "Arjun" }, { $set: { score: 220 } }, { returnDocument: "after" }));
// result: { _id: 2, name: 'Arjun', language: 'Java', score: 220 }

// Example 4: upsert with updateOne (recommended when you do not need the document back)
printjson(db.coders.updateOne({ name: "Meera" }, { $set: { language: "C#", score: 195 } }, { upsert: true }));
// result: { acknowledged: true, insertedId: ObjectId(...), matchedCount: 0, modifiedCount: 0, upsertedCount: 1 }

// remove: true + sort + fields (my addition): remove the lowest scorer, return name only
printjson(db.coders.findAndModify({ query: {}, sort: { score: 1 }, remove: true, fields: { _id: 0, name: 1 } }));
// result: { name: 'Meera' }

// upsert that inserts, new: false -> null (my addition)
printjson(db.coders.findAndModify({ query: { name: "Karan" }, update: { $set: { score: 100 } }, upsert: true }));
// result: null
print(db.coders.countDocuments());
// result: 4
```

## A counter with findAndModify (my addition)
A classic use: an **auto-increment counter**. Two users calling it at the same time will **never** get the same number, because each call is atomic.

```javascript
db.counters.drop();
function nextId(name) {
  return db.counters.findAndModify({
    query: { _id: name }, update: { $inc: { seq: 1 } }, new: true, upsert: true
  }).seq;
}
print(nextId("invoice"), nextId("invoice"), nextId("invoice"));
// result: 1 2 3
```

## Best practices
1. Use it when you need an **atomic** read + change.
2. Set **`new: true`** when you want to see the **updated** data.
3. Use **`upsert`** to insert when nothing matches.
4. Put an **index** on the query fields so the match is fast.

Today the **`findOneAndUpdate()` / `findOneAndReplace()` / `findOneAndDelete()`** methods are the clearer, recommended way; `findAndModify()` is the older "all-in-one" form. (my addition)

One line to remember: **`findAndModify()` = find + change + return in one atomic step; `new: true` returns the after-image.**

---
← [Query and Projection Operators](21-query-and-projection-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [findOneAndUpdate() Method](23-findoneandupdate-method.md) →
