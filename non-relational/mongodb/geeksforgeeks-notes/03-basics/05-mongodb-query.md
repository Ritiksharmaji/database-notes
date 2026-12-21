# MongoDB Query
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

A **query** asks MongoDB for the documents in a collection that **match some conditions**. The query is written as a **JavaScript-style object**, not as SQL text.
- A query says **which data** you want.
- The syntax looks like JavaScript objects.
- **`find()`** is the most used query method.
- It supports simple conditions and advanced ones (ranges, AND/OR, existence...).
- It is used for both basic and complex data retrieval.

## How a query works
You call `db.collection.find(filter)`. The filter uses **query operators** such as `$eq`, `$gte`, `$lte`, `$in`, `$or`, `$and`.

```javascript
// no-run
// syntax template
db.collection_name.find({ field: value })

// example: every tutorial written by Asha
db.tutorials.find({ author: "Asha" })
```

## What a query returns
`find()` returns a **cursor** to the matching documents (see the Cursor topic). You can iterate it, format it (`.pretty()` in the old shell), or it is simply **empty** if nothing matched. `findOne()` returns **one document or `null`**.

## Practice data
A `tutorials` collection: each tutorial has a `title`, `author`, `level`, `minutes` and `lessons`. One tutorial has **no `level`** but an extra **`quiz`** field.

| _id | title | author | level | minutes | lessons | extra |
|---|---|---|---|---|---|---|
| 1 | Loops | Asha | basic | 30 | 6 | |
| 2 | Arrays | Asha | basic | 25 | 4 | |
| 3 | Stacks | Ravi | easy | 45 | 8 | |
| 4 | Queues | Ravi | medium | 40 | 3 | |
| 5 | Trees | Karan | high | 90 | 8 | |
| 6 | Graphs | Asha | high | 120 | 12 | |
| 7 | Heaps | Karan | very high | 60 | 14 | |
| 8 | Tries | Ravi | *(none)* | 60 | 14 | quiz: 20 |

## Basic query operations
### 1. One document: `findOne()`
Returns the **first** matching document, or **`null`** if none match.

### 2. All documents: `find()`
With no filter (or `{}`), returns **every** document, as a cursor.

### 3. Equality: `$eq`
`{ field: { $eq: value } }` — same as the short form `{ field: value }`.

### 4. Greater / less than: `$gte`, `$lte` (and `$gt`, `$lt`)
```javascript
// no-run
// syntax templates
db.collection_name.find({ field: { $gte: value } })
db.collection_name.find({ field: { $lte: value } })
```

### 5. Field exists: `$exists`
`{ field: { $exists: true } }` — documents that **have** the field; `false` — documents that **do not**.

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  level: "basic",     minutes: 30,  lessons: 6 },
  { _id: 2, title: "Arrays", author: "Asha",  level: "basic",     minutes: 25,  lessons: 4 },
  { _id: 3, title: "Stacks", author: "Ravi",  level: "easy",      minutes: 45,  lessons: 8 },
  { _id: 4, title: "Queues", author: "Ravi",  level: "medium",    minutes: 40,  lessons: 3 },
  { _id: 5, title: "Trees",  author: "Karan", level: "high",      minutes: 90,  lessons: 8 },
  { _id: 6, title: "Graphs", author: "Asha",  level: "high",      minutes: 120, lessons: 12 },
  { _id: 7, title: "Heaps",  author: "Karan", level: "very high", minutes: 60,  lessons: 14 },
  { _id: 8, title: "Tries",  author: "Ravi",                      minutes: 60,  lessons: 14, quiz: 20 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

// 1. findOne: the first document
printjson(db.tutorials.findOne());
// result: { _id: 1, title: 'Loops', author: 'Asha', level: 'basic', minutes: 30, lessons: 6 }

// 1b. findOne with a filter, and with no match
print(db.tutorials.findOne({ author: "Karan" }).title);
// result: Trees
printjson(db.tutorials.findOne({ author: "Meera" }));
// result: null

// 2. find: all documents
printjson(titles({}));
// result: [ 'Loops', 'Arrays', 'Stacks', 'Queues', 'Trees', 'Graphs', 'Heaps', 'Tries' ]

// 3. $eq: author is Karan
printjson(titles({ author: { $eq: "Karan" } }));
// result: [ 'Trees', 'Heaps' ]

// 4. $gte: 61 minutes or more
printjson(titles({ minutes: { $gte: 61 } }));
// result: [ 'Trees', 'Graphs' ]

// 4b. $lte: 30 minutes or less
printjson(titles({ minutes: { $lte: 30 } }));
// result: [ 'Loops', 'Arrays' ]

// 5. $exists: only documents that have a quiz field
printjson(titles({ quiz: { $exists: true } }));
// result: [ 'Tries' ]

// 5b. and the ones WITHOUT a level
printjson(titles({ level: { $exists: false } }));
// result: [ 'Tries' ]
```

## Advanced query techniques
### 1. AND conditions: `$and`
`$and` takes an **array** of conditions; a document must match **all** of them.
- "Asha **and** basic" gives Loops and Arrays.
- Graphs is **not** included: it is by Asha but its level is `high`.
- Basic tutorials by **other** authors would also be excluded.
- Short form (my addition): putting two fields in one filter object is already an AND: `{ author: "Asha", level: "basic" }`.

### 2. AND together with OR
- `$and` = **all** conditions must be true.
- `$or` = **at least one** condition must be true.
- Example: "(by Asha **and** basic) **or** (by Ravi **and** medium)".

### 3. OR conditions: `$or`
Returns documents that match **any** of the conditions. Example: "by Ravi **or** level high".

### 4. Limit the number of results: `limit()`
`limit(n)` is added **after** `find()` and caps the result at n documents.

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  level: "basic",     minutes: 30,  lessons: 6 },
  { _id: 2, title: "Arrays", author: "Asha",  level: "basic",     minutes: 25,  lessons: 4 },
  { _id: 3, title: "Stacks", author: "Ravi",  level: "easy",      minutes: 45,  lessons: 8 },
  { _id: 4, title: "Queues", author: "Ravi",  level: "medium",    minutes: 40,  lessons: 3 },
  { _id: 5, title: "Trees",  author: "Karan", level: "high",      minutes: 90,  lessons: 8 },
  { _id: 6, title: "Graphs", author: "Asha",  level: "high",      minutes: 120, lessons: 12 },
  { _id: 7, title: "Heaps",  author: "Karan", level: "very high", minutes: 60,  lessons: 14 },
  { _id: 8, title: "Tries",  author: "Ravi",                      minutes: 60,  lessons: 14, quiz: 20 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

// 1. $and: by Asha AND basic
printjson(titles({ $and: [{ author: "Asha" }, { level: "basic" }] }));
// result: [ 'Loops', 'Arrays' ]

// 2. (Asha AND basic) OR (Ravi AND medium)
printjson(titles({ $or: [
  { $and: [{ author: "Asha" }, { level: "basic" }] },
  { $and: [{ author: "Ravi" }, { level: "medium" }] }
] }));
// result: [ 'Loops', 'Arrays', 'Queues' ]

// 3. $or: by Ravi OR level high
printjson(titles({ $or: [{ author: "Ravi" }, { level: "high" }] }));
// result: [ 'Stacks', 'Queues', 'Trees', 'Graphs', 'Tries' ]

// 4. limit: only 2 of Ravi's tutorials
printjson(db.tutorials.find({ author: "Ravi" }).sort({ _id: 1 }).limit(2).map(d => d.title));
// result: [ 'Stacks', 'Queues' ]
```

## Query operator reference
| Operator | Meaning | SQL (my addition) |
|---|---|---|
| `$eq` | equal to | `=` |
| `$ne` | not equal to | `<>` |
| `$gt` | greater than | `>` |
| `$gte` | greater than or equal | `>=` |
| `$lt` | less than | `<` |
| `$lte` | less than or equal | `<=` |
| `$in` | equal to **any** value in a list | `IN (...)` |
| `$nin` | equal to **none** of the values in a list | `NOT IN (...)` |
| `$exists` | the field is present (or not) | (no direct equivalent; closest is `IS NOT NULL`) |
| `$or` | at least one condition is true | `OR` |
| `$and` (my addition) | all conditions are true | `AND` |
| `$not`, `$nor` (my addition) | negate a condition / none of the conditions | `NOT` |

The operators the advanced examples did not use yet:

```javascript
db.tutorials.drop();
db.tutorials.insertMany([
  { _id: 1, title: "Loops",  author: "Asha",  minutes: 30 },
  { _id: 2, title: "Stacks", author: "Ravi",  minutes: 45 },
  { _id: 3, title: "Trees",  author: "Karan", minutes: 90 },
  { _id: 4, title: "Tries",  author: "Ravi",  minutes: 60 }
]);
const titles = (filter) => db.tutorials.find(filter).sort({ _id: 1 }).map(d => d.title);

printjson(titles({ author: { $ne: "Ravi" } }));                    // not Ravi
// result: [ 'Loops', 'Trees' ]
printjson(titles({ minutes: { $gt: 30, $lt: 90 } }));               // between, exclusive
// result: [ 'Stacks', 'Tries' ]
printjson(titles({ author: { $in: ["Asha", "Karan"] } }));          // Asha or Karan
// result: [ 'Loops', 'Trees' ]
printjson(titles({ author: { $nin: ["Asha", "Karan"] } }));         // neither
// result: [ 'Stacks', 'Tries' ]
printjson(titles({ $nor: [{ author: "Ravi" }, { minutes: { $gte: 90 } }] }));  // not Ravi AND not >= 90
// result: [ 'Loops' ]
```

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT * FROM tutorials` | `db.tutorials.find()` |
| `SELECT * FROM tutorials LIMIT 1` | `db.tutorials.findOne()` |
| `... WHERE author = 'Asha'` | `find({ author: "Asha" })` |
| `... WHERE minutes >= 61` | `find({ minutes: { $gte: 61 } })` |
| `... WHERE author = 'Asha' AND level = 'basic'` | `find({ author: "Asha", level: "basic" })` |
| `... WHERE author = 'Ravi' OR level = 'high'` | `find({ $or: [{ author: "Ravi" }, { level: "high" }] })` |
| `... WHERE quiz IS NOT NULL` | `find({ quiz: { $exists: true, $ne: null } })` |
| `SELECT title FROM ...` | `find({}, { title: 1, _id: 0 })` |
| `... ORDER BY minutes DESC LIMIT 2` | `find().sort({ minutes: -1 }).limit(2)` |

One line to remember: **`find(filter)` returns a cursor, `findOne(filter)` one document or null; the filter is an object built from operators like `$eq`, `$gte`, `$in`, `$exists`, `$and`, `$or`.**

---
← [ObjectId in MongoDB](04-objectid-in-mongodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [JSON](06-json.md) →
