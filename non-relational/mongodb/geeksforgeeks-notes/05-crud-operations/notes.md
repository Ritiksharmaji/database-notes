# CRUD Operations — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 5. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [CRUD overview](01-mongodb-crud-operations.md) | Create, Read, Update, Delete on **documents** inside a **collection**. |
| 02 | [Database, collection, document](02-database-collection-and-document.md) | Server → databases → collections (≈ tables) → BSON documents (≈ rows, but nested). |
| 03 | [Create a database and collection](03-create-a-database-and-collection.md) | No `CREATE DATABASE`: `use name` and the first write creates it. |
| 04 | [Create a database in Compass](04-create-a-database-using-mongodb-compass.md) | The free GUI: click to create databases, collections and documents. |
| 05 | [Drop a collection](05-drop-a-collection.md) | `db.c.drop()` removes the collection, its documents and its indexes — no undo. |
| 06 | [Drop a database](06-drop-a-database.md) | `db.dropDatabase()` deletes the current database and everything in it. |
| 07 | [insert() (deprecated)](07-insert-method.md) | Old one-or-many insert; use `insertOne` / `insertMany` now. |
| 08 | [insertOne()](08-insertone-method.md) | Adds exactly one document and returns its `insertedId`. |
| 09 | [insertMany()](09-insertmany-method.md) | Adds an array in one call; ordered by default, stops at the first error. |
| 10 | [update() (deprecated)](10-update-method.md) | Old update that needed `multi: true` for many docs; use `updateOne` / `updateMany`. |
| 11 | [updateOne()](11-updateone-method.md) | Changes the **first** match only, with update operators like `$set`. |
| 12 | [updateMany()](12-updatemany-method.md) | Changes **all** matches; each doc is atomic, the whole set is not. |
| 13 | [replaceOne()](13-replace-documents.md) | Swaps the whole document; only `_id` survives. |
| 14 | [deleteOne()](14-deleteone-method.md) | Removes the first matching document. |
| 15 | [deleteMany()](15-deletemany-method.md) | Removes every match; `{}` empties the collection but keeps it. |
| 16 | [find()](16-find-method.md) | Returns a **cursor** of matches, with filter, projection and options. |
| 17 | [findOne()](17-findone-method.md) | Returns one document (or `null`), not a cursor; no sort. |
| 18 | [Query embedded documents](18-query-embedded-documents.md) | Reach nested fields with dot notation: `"name.first"`. |
| 19 | [Query an array](19-query-an-array.md) | Dot notation, `$elemMatch`, `$all`, `$in`, `$slice`, `$unwind`. |
| 20 | [Null or missing fields](20-query-for-null-or-missing-fields.md) | `{f: null}` matches null **or** missing; `$exists` / `$type` split them. |
| 21 | [Query and projection operators](21-query-and-projection-operators.md) | Query operators pick documents (WHERE); projection picks fields (SELECT list). |
| 22 | [findAndModify()](22-findandmodify-method.md) | Atomic find + update/remove/upsert that returns the document. |
| 23 | [findOneAndUpdate()](23-findoneandupdate-method.md) | Atomic update that returns the doc — "before" by default. |
| 24 | [findOneAndReplace()](24-findoneandreplace-method.md) | Atomic full replacement that returns the doc; `_id` stays. |
| 25 | [findOneAndDelete()](25-findoneanddelete-method.md) | Deletes one doc and gives it back (logs, job queues). |
| 26 | [Which method should I use?](26-which-update-delete-method-should-i-use.md) | A decision table for update/replace/delete and their return values. |
| 27 | [SQL ↔ MongoDB mapping](27-sql-mongodb-crud-mapping.md) | Every common SQL statement next to its mongosh form. |
| 28 | [Mini project: library catalogue](28-mini-project-library-catalogue.md) | One script that uses every method of the section. |

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
use college                                   // switch; created on first write
db.createCollection("students")               // optional: insert also creates it
db.students.drop()                            // collection + indexes gone
db.dropDatabase()                             // current database gone

db.c.insertOne({ name: "Asha", age: 20 })
db.c.insertMany([{...}, {...}], { ordered: false })   // keep going after errors

db.c.find({ age: { $gte: 18 } }, { _id: 0, name: 1 })  // filter, projection
db.c.findOne({ _id: 1 })                      // a document or null
db.c.find({ "address.city": "Pune" })         // embedded field
db.c.find({ comments: { $elemMatch: { user: "Asha", likes: { $gt: 2 } } } })
db.c.find({ email: null })                    // null OR missing

db.c.updateOne({ _id: 1 }, { $set: { age: 21 } }, { upsert: true })
db.c.updateMany({ city: "Pune" }, { $inc: { visits: 1 } })
db.c.replaceOne({ _id: 1 }, { name: "Asha", age: 21 })  // no $ operators

db.c.deleteOne({ _id: 1 })
db.c.deleteMany({ status: "old" })

db.c.findOneAndUpdate(filter, update, { returnDocument: "after", sort: {...} })
db.c.findOneAndReplace(filter, newDoc, { returnDocument: "after" })
db.c.findOneAndDelete(filter, { sort: { createdAt: 1 } })
```

## Which method when

| You want to... | Method | Returns |
|---|---|---|
| change some fields of one doc | `updateOne()` | counts (`matchedCount`, `modifiedCount`) |
| change some fields of all matches | `updateMany()` | counts |
| swap the whole document | `replaceOne()` | counts |
| change / swap one doc **and see it** | `findOneAndUpdate()` / `findOneAndReplace()` | the document |
| delete one / all matches | `deleteOne()` / `deleteMany()` | `deletedCount` |
| delete one doc **and keep its data** | `findOneAndDelete()` | the document |
| empty a collection, keep indexes | `deleteMany({})` | `deletedCount` |
| remove the collection and indexes | `drop()` | `true` in mongosh 2.x |

| Query | Matches |
|---|---|
| `{ f: null }` | `f` is null **or** missing |
| `{ f: { $exists: false } }` | `f` is missing |
| `{ f: { $type: "null" } }` | `f` exists and is null |

## Traps to remember

- **`updateOne` changes only the first match**, even if many match. Use `updateMany` for all.
- **`replaceOne` drops every field you do not repeat.** It takes a plain document; `updateOne` needs `$` operators.
- **`insertMany` is ordered by default:** it stops at the first error (for example a duplicate `_id`). `ordered: false` skips bad docs and continues.
- **`findOneAnd...` returns the "before" document by default.** Ask for `returnDocument: "after"` (Mongoose: `new: true`).
- **`findOne` has no sort.** If order matters, use `find().sort(...).limit(1)`.
- **Dot notation on an array of objects** can match conditions on **different** elements; use `$elemMatch` when one element must meet all conditions.
- **`updateMany` is not one atomic unit:** each document is atomic, the set is not.
- **`use db` creates nothing** until the first write, and empty databases do not show in `show dbs`.
- **`drop()` and `dropDatabase()` cannot be undone.** Back up first.

### One line to remember
**Create with `insertOne/insertMany`, read with `find/findOne` (+ operators and projection), change with `updateOne/updateMany/replaceOne`, remove with `deleteOne/deleteMany` — and use the `findOneAnd...` methods when you need the document back atomically.**

### Practice questions
1. A collection has 3 documents with `city: "Pune"`. What does `db.c.updateOne({ city: "Pune" }, { $set: { zone: "W" } })` change, and what do you write to change all three?
<details><summary>Answer</summary>

Only the **first** matching document gets `zone: "W"` (`matchedCount: 1, modifiedCount: 1`). To change all three use `db.c.updateMany({ city: "Pune" }, { $set: { zone: "W" } })`.
</details>

2. What is the difference between `db.c.updateOne({ _id: 1 }, { $set: { age: 30 } })` and `db.c.replaceOne({ _id: 1 }, { age: 30 })`?
<details><summary>Answer</summary>

`updateOne` with `$set` changes **only** `age`; every other field stays. `replaceOne` replaces the **whole document**: afterwards it is just `{ _id: 1, age: 30 }`, and all other fields are gone. `replaceOne` does not accept `$` operators, and `updateOne` requires them.
</details>

3. Documents: `{ _id: 1, email: null }`, `{ _id: 2 }`, `{ _id: 3, email: "a@x.com" }`. Which `_id`s do `{ email: null }`, `{ email: { $exists: false } }` and `{ email: { $type: "null" } }` return?
<details><summary>Answer</summary>

- `{ email: null }` → **1 and 2** (null **or** missing)
- `{ email: { $exists: false } }` → **2** only
- `{ email: { $type: "null" } }` → **1** only
</details>

4. Why does `deleteMany({})` leave something behind that `drop()` removes, and when would you pick `findOneAndDelete()` over `deleteOne()`?
<details><summary>Answer</summary>

`deleteMany({})` removes all documents but **keeps the collection, its indexes and its options/validator**; `drop()` removes the collection **with** its indexes. Pick `findOneAndDelete()` when you need the **deleted document's data** (for logging, a job queue, undo), because `deleteOne()` only returns `{ acknowledged, deletedCount }`.
</details>
