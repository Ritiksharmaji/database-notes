# MongoDB CRUD Operations (overview)
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

**CRUD** means **C**reate, **R**ead, **U**pdate and **D**elete. These are the four basic things you do with **documents** inside a **collection**.

```
                 +-------------------------------+
                 |        collection: books      |
                 |  { _id, title, author, ... }  |
                 +-------------------------------+
   CREATE  ---->  insertOne / insertMany        (add new documents)
   READ    <----  find / findOne                (get documents back)
   UPDATE  ---->  updateOne / updateMany /      (change documents
                  replaceOne                     that already exist)
   DELETE  ---->  deleteOne / deleteMany        (remove documents)
```

## 1. Create operations
- They **add new documents** to a collection.
- If the collection does **not exist yet**, MongoDB **creates it automatically** on the first insert.
- If you do not give an `_id`, MongoDB **generates a unique `_id`** (an `ObjectId`).
- You can insert **one** document or **many** documents in one call.

## 2. Read operations
- They **fetch documents** from a collection.
- You can **filter** (which documents), **project** (which fields), **sort** and **limit** the result.
- They are how you look at and analyse the stored data.

## 3. Update operations
- They change **one** or **many** documents that match a filter.
- They use **update operators** such as `$set` (set a field), `$inc` (add to a number) and `$unset` (remove a field).
- A document can also be **replaced completely** (`replaceOne()`).

## 4. Delete operations
- They remove documents that match a condition.
- You can remove **one** document or **many** documents.
- With an **empty filter** `{}`, `deleteMany()` removes **every** document in the collection.

## All four in one script
We use a `students` collection. The examples follow the same order as above: create the collection, insert, read, update, replace, delete.

```javascript
db.students.drop();

// C: create the collection explicitly (optional, insert would also create it)
printjson(db.createCollection("students"));
// result: { ok: 1 }

// C: insert one document
printjson(db.students.insertOne({ _id: 1, name: "Asha", age: 20, course: "BCA", year: 1 }));
// result: { acknowledged: true, insertedId: 1 }

// C: insert many documents
printjson(db.students.insertMany([
  { _id: 2, name: "Ravi",  age: 21, course: "BCA", year: 1 },
  { _id: 3, name: "Neha",  age: 19, course: "BSc", year: 1 },
  { _id: 4, name: "Karan", age: 22, course: "BCA", year: 1 }
]));
// result: { acknowledged: true, insertedIds: { '0': 2, '1': 3, '2': 4 } }

// R: read all documents
printjson(db.students.find().toArray());
// result: the 4 documents above (Asha, Ravi, Neha, Karan)

// R: read one document
printjson(db.students.findOne({ name: "Neha" }));
// result: { _id: 3, name: 'Neha', age: 19, course: 'BSc', year: 1 }

// U: update one document (Asha's age)
printjson(db.students.updateOne({ name: "Asha" }, { $set: { age: 21 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }

// U: update many documents (everyone moves to year 2)
printjson(db.students.updateMany({}, { $set: { year: 2 } }));
// result: { acknowledged: true, insertedId: null, matchedCount: 4, modifiedCount: 4, upsertedCount: 0 }

// U: replace one whole document
printjson(db.students.replaceOne({ _id: 4 }, { name: "Karan Mehta", age: 22, course: "MCA" }));
// result: { acknowledged: true, insertedId: null, matchedCount: 1, modifiedCount: 1, upsertedCount: 0 }
printjson(db.students.findOne({ _id: 4 }));
// result: { _id: 4, name: 'Karan Mehta', age: 22, course: 'MCA' }   <- 'year' is gone

// D: delete one document
printjson(db.students.deleteOne({ name: "Ravi" }));
// result: { acknowledged: true, deletedCount: 1 }

// D: delete many documents (empty filter = all remaining)
printjson(db.students.deleteMany({}));
// result: { acknowledged: true, deletedCount: 3 }
```

**About `pretty()`:** in the old `mongo` shell, `find().pretty()` printed documents on many lines with indentation. In **mongosh** the output is already formatted, so `pretty()` still exists but changes nothing. (my addition)

One line to remember: **insert = create, find = read, update/replace = update, delete = delete; all work on documents inside a collection.**

---
[Section overview](README.md) · [Quick view](notes.md) | [Database, Collection and Document](02-database-collection-and-document.md) →
