# MongoDB Basics — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 3. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Database, collection and document](01-database-collection-and-document.md) | Database ⊃ collection ⊃ document; created on first insert; unique, non-array `_id`; max 16 MB. |
| 02 | [MongoDB cursor](02-mongodb-cursor.md) | `find()` returns a lazy cursor you read with `next()` / `forEach()` / `toArray()` and shape with `sort()` / `skip()` / `limit()`. |
| 03 | [Data types](03-data-types-in-mongodb.md) | The BSON types you can store, checked with `$type`; `5` and `"5"` never match. |
| 04 | [ObjectId](04-objectid-in-mongodb.md) | 12 bytes = 4 time + 5 random + 3 counter, shown as 24 hex characters. |
| 05 | [MongoDB query](05-mongodb-query.md) | `find(filter)` / `findOne(filter)` with comparison and logical operators. |
| 06 | [JSON](06-json.md) | Plain-text objects and arrays with six value types; `JSON.parse` and `JSON.stringify`. |
| 07 | [BSON](07-bson.md) | Binary JSON: size prefix + typed elements + `0x00`; how MongoDB stores and sends documents. |

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
show dbs                                    // list databases
use libraryDB                               // switch (created on first insert)
db.books.insertOne({ title: "X" })          // first insert creates the collection

db.c.findOne({ author: "Asha" })            // one document or null
db.c.find({ minutes: { $gte: 60, $lte: 120 } })
db.c.find({ author: { $in: ["Asha", "Karan"] } }, { _id: 0, title: 1 })   // filter + projection
db.c.find({ $or: [{ level: "high" }, { lessons: { $gt: 10 } }] })
db.c.find({ extra: { $exists: true } })
db.c.find({ marks: { $type: "string" } })   // type check
db.c.find().sort({ minutes: -1 }).skip(3).limit(3)

const cur = db.c.find();                    // cursor
while (cur.hasNext()) printjson(cur.next());
db.c.find().forEach(d => print(d.title));
db.c.countDocuments({ author: "Asha" })     // not cursor.count()
db.c.estimatedDocumentCount()

ObjectId().getTimestamp()                   // creation time
db.c.findOne({ _id: ObjectId("<24-hex>") }) // query by ObjectId, not the plain string
new Date()  /  NumberInt(5)  /  NumberLong("5")  /  NumberDecimal("19.99")
```

## Operators and types at a glance

| Operator | SQL | | Type | Use for |
|---|---|---|---|---|
| `$eq` / `$ne` | `=` / `<>` | | `int` / `long` | whole numbers |
| `$gt` `$gte` `$lt` `$lte` | `>` `>=` `<` `<=` | | `double` | decimals |
| `$in` / `$nin` | `IN` / `NOT IN` | | `decimal` (Decimal128) | **money**, exact decimals |
| `$exists` | close to `IS NOT NULL` | | `date` | time (`new Date()`) |
| `$and` / `$or` | `AND` / `OR` | | `objectId` | ids |
| `$not` / `$nor` | `NOT` | | `string` | UTF-8 text |

| Level | MongoDB | RDBMS |
|---|---|---|
| container | database | database |
| group of records | collection | table |
| one record | document (BSON) | row |
| one value | field | column |

## JSON vs BSON

| JSON | BSON |
|---|---|
| text, human-readable | binary, machine-friendly |
| six value types | adds ObjectId, Date, Binary, int/long, Decimal128, ... |
| `JSON.parse` / `JSON.stringify` | `mongodump` writes `.bson`, `bsondump` shows it as JSON |
| `mongoimport` / `mongoexport` (may lose type detail) | `mongorestore` (keeps every type) |

```
BSON document:  [ int32 total size ][ type | name\0 | value ] ... [ 0x00 ]
```

## Traps to remember

- **Wrong type = no match:** `"90"` (string) is never `$gt: 80` (number). Store numbers as numbers.
- **`Date()` returns a string;** store `new Date()` or `ISODate(...)`.
- **`_id` rules:** unique, cannot change, cannot be an array; the server moves it to the first position.
- **16 MB per document;** for big files use **GridFS**.
- **`count()` is deprecated:** use `countDocuments()` or `estimatedDocumentCount()`.
- **BSON is not always smaller than JSON;** its win is speed and types.
- **Collection names** must not contain `$` or start with `system.`.

### One line to remember
**A MongoDB server holds databases, databases hold collections, collections hold BSON documents with a unique `_id` (ObjectId by default); `find(filter)` returns a cursor you iterate or shape, and choosing the right BSON type decides whether your queries match.**

**Practice question 1:** You insert `{ _id: 1, marks: "90" }` and then run `db.results.find({ marks: { $gt: 80 } })`. Nothing comes back. Why?
<details><summary>Answer</summary>

`"90"` is a **string**, and `80` is a **number**. MongoDB compares values of different types by type order, so a string is never `$gt` a number in a query. Store marks as numbers:

```javascript
db.results.drop();
db.results.insertMany([{ _id: 1, marks: "90" }, { _id: 2, marks: 90 }]);
printjson(db.results.find({ marks: { $gt: 80 } }).toArray());
// result: [ { _id: 2, marks: 90 } ]
```
</details>

**Practice question 2:** What are the three parts of an ObjectId, and how do you get its creation time?
<details><summary>Answer</summary>

4-byte **timestamp**, 5-byte **random** value, 3-byte **counter**. Call `getTimestamp()`:

```javascript
printjson(ObjectId("64f1a2b3c4d5e6f789012345").getTimestamp());
// result: ISODate('2023-09-01T08:37:07.000Z')
```
</details>

**Practice question 3:** Write a query for tutorials by Asha **or** Karan that are 60 minutes or longer, showing only the titles, longest first.
<details><summary>Answer</summary>

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops", author: "Asha", minutes: 30 },
  { _id: 2, title: "Trees", author: "Karan", minutes: 90 },
  { _id: 3, title: "Graphs", author: "Asha", minutes: 120 },
  { _id: 4, title: "Tries", author: "Ravi", minutes: 60 }
]);
printjson(db.tutorials.find(
  { author: { $in: ["Asha", "Karan"] }, minutes: { $gte: 60 } },
  { _id: 0, title: 1 }
).sort({ minutes: -1 }).toArray());
// result: [ { title: 'Graphs' }, { title: 'Trees' } ]
```
</details>

**Practice question 4:** Why should you not write `db.students.find().count()` in new code, and what do you use instead?
<details><summary>Answer</summary>

`cursor.count()` and `collection.count()` are **deprecated** (they print a warning and can be inaccurate on sharded clusters). Use `db.students.countDocuments(filter)` for an exact count, or `db.students.estimatedDocumentCount()` for a fast total without a filter.
</details>
