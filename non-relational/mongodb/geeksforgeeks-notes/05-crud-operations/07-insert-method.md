# insert() Method (deprecated)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`insert()` was the **old** way to add **one or many** documents. If no `_id` is given, one is generated.

Key points:
- Adds **one document** or an **array** of documents.
- Generates `_id` automatically if you leave it out.
- If you give your own `_id`, it must be **unique**.
- Can be used inside **multi-document transactions**.
- **Deprecated in mongosh.** Use **`insertOne()`** or **`insertMany()`** instead. In mongosh 2.x it still runs but prints `DeprecationWarning: Collection.insert() is deprecated. Use insertOne, insertMany, or bulkWrite.` (the exact warning is my addition)

## Syntax (old form)
```javascript
// no-run   (deprecated method)
db.collection_name.insert(
  <document or [document1, document2, ...]>,
  { writeConcern: <document>, ordered: <boolean> }
)
```

| Parameter | Meaning |
|---|---|
| document | one document, or an array of documents (key–value pairs, like JSON objects) |
| `writeConcern` | optional; only when you want something other than the default write concern |
| `ordered` | optional; `true` (default) = insert in order and **stop at the first error**; `false` = unordered, keep going after an error |

**Return type:** in the old shell, a single insert returned a **`WriteResult`** and an array returned a **`BulkWriteResult`**. In mongosh it returns `{ acknowledged, insertedIds }`. (mongosh part is my addition)

## The old examples
```javascript
// no-run   (deprecated: same data as the modern block below)
db.marks.insert({ name: "Asha", marks: 480 })                        // 1: no _id -> generated
db.marks.insert([ { name: "Ravi", marks: 520 },                     // 2: many documents
                  { name: "Neha", marks: 410 },
                  { name: "Karan", marks: 455 } ])
db.marks.insert({ _id: 102, name: "Meera", marks: 390 })             // 3: own _id
```

## The same with modern methods
```javascript
db.marks.drop();

// Example 1: one document without _id -> MongoDB generates an ObjectId
const r1 = db.marks.insertOne({ name: "Asha", marks: 480 });
print(r1.insertedId instanceof ObjectId);
// result: true

// Example 2: several documents, each gets its own ObjectId
const r2 = db.marks.insertMany([
  { name: "Ravi",  marks: 520 },
  { name: "Neha",  marks: 410 },
  { name: "Karan", marks: 455 }
]);
print(Object.keys(r2.insertedIds).length);
// result: 3

// Example 3: own _id
printjson(db.marks.insertOne({ _id: 102, name: "Meera", marks: 390 }));
// result: { acknowledged: true, insertedId: 102 }

// the same _id again -> duplicate key error
try {
  db.marks.insertOne({ _id: 102, name: "Vikram", marks: 300 });
} catch (e) {
  print(e.code + " " + e.errmsg.split(" dup key")[0]);
}
// result: 11000 E11000 duplicate key error collection: <db>.marks index: _id_
```

## Behaviours of insert (also true for insertOne/insertMany)
**1. Write concern** — tells MongoDB **how much confirmation** you want before the write counts as done.
- Default: acknowledged once the **primary** has the write.
- Set it as an option, for example `{ writeConcern: { w: 1, j: true } }`.
- `w: 1` → acknowledged after the **primary** confirms.
- `j: true` → acknowledged only after the write is in the **on-disk journal**.

**2. Collection creation**
- **Implicit**: inserting into a missing collection creates it (the usual way).
- **Explicit**: `db.createCollection()` first, then insert (less common; used when you need options).

**3. The `_id` field**
- It is the **primary key** of the document.
- It must be **unique** in the collection.
- It is **generated** (an `ObjectId`) if you leave it out.
- A **duplicate** `_id` gives an **error** (code `11000`).

```javascript
db.visitors.drop();
db.guests.drop();

// write concern: primary confirms + journaled
printjson(db.visitors.insertOne({ _id: 1, name: "Priya", age: 25 }, { writeConcern: { w: 1, j: true } }));
// result: { acknowledged: true, insertedId: 1 }

// explicit creation, then insert
db.createCollection("guests");
printjson(db.guests.insertOne({ _id: 1, name: "Arjun", age: 30 }));
// result: { acknowledged: true, insertedId: 1 }
```

One line to remember: **`insert()` is old — use `insertOne()` for one document and `insertMany()` for an array.**

---
← [Drop a Database](06-drop-a-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [insertOne() Method](08-insertone-method.md) →
