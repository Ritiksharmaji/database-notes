# count() Method
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

`db.collection.count()` returns the number of documents that match a query. It is **deprecated**.

What it does:
- Counts documents that match a **filter**.
- The filter is **optional**; without it, it counts every document.
- Can be called on a **collection** (`db.c.count()`) or on a **cursor** (`db.c.find().count()`).
- `db.c.count(query)` works like `db.c.find(query).count()`.
- Used for quick record counts in reports.

## Features
| Feature | Meaning |
|---|---|
| Counts by condition | counts matching documents, or all if no filter |
| Query options | accepts `limit`, `skip`, `hint` |
| Not in transactions | cannot run inside a multi-document transaction |
| Can be wrong on sharded clusters | without a filter it may count **orphan** documents or miss some during **chunk migration** |
| Better alternatives | `countDocuments()` for exact counts, `estimatedDocumentCount()` for a fast total |

## Syntax
```javascript
// no-run
db.collection.count()                       // all documents
db.collection.count(<query>, <options>)     // matching documents, with options
```

| Parameter | Meaning |
|---|---|
| `query` | filter document. Leave it out to count all documents |
| `limit` | the maximum number to count |
| `skip` | how many matching documents to skip before counting |
| `hint` | the index to use (name or key pattern) |
| `maxTimeMS` | stop if it runs longer than this many milliseconds |
| `readConcern` | the read concern level, e.g. `"majority"` |
| `collation` | language rules for comparing strings (e.g. case-insensitive) |

**Returns:** an integer.

## Is `count()` still in MongoDB 9.0?
On my MongoDB **9.0.4** server with mongosh **2.14**, `count()` still **runs**, but prints a warning (my addition):

```javascript
// no-run
// Deprecated: shown for reference. Real output on MongoDB 9.0.4 / mongosh 2.14:
db.student.count();
// DeprecationWarning: Collection.count() is deprecated. Use countDocuments or estimatedDocumentCount.
db.student.find().count();
// Warning: cursor.count is deprecated and will be removed in the next major version,
//          please use `collection.estimatedDocumentCount` or `collection.countDocuments` instead
```

So in new code always use the modern methods below.

## Examples: old form and modern replacement
Sample data `student`:

| _id | name | age |
|---|---|---|
| 1 | Asha | 17 |
| 2 | Ravi | 19 |
| 3 | Neha | 21 |
| 4 | Karan | 16 |

### Example 1: count all documents
```javascript
// no-run
// old, deprecated
db.student.count();                 // 4
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({}));        // exact
// result: 4
print(db.student.estimatedDocumentCount());  // fast estimate, no filter
// result: 4
```

### Example 2: count documents that match a query
Students **older than 18**:

```javascript
// no-run
// old, deprecated
db.student.count({ age: { $gt: 18 } });   // 2
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({ age: { $gt: 18 } }));
// result: 2
```

### Example 3: `skip` and `limit`
`skip: 1` ignores the first document; `limit: 2` counts at most the next two.

```javascript
// no-run
// old, deprecated
db.student.count({}, { skip: 1, limit: 2 });   // 2
```

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

print(db.student.countDocuments({}, { skip: 1, limit: 2 }));
// result: 2
print(db.student.countDocuments({}, { skip: 3, limit: 2 }));  // only 1 left after skipping 3
// result: 1
```

### (my addition) Counting with a pipeline
`countDocuments()` is itself built on a pipeline: `$match` + `$group` with `$sum: 1`. You can write the same thing:

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);

printjson(db.student.aggregate([
  { $match: { age: { $gt: 18 } } },
  { $count: "adults" }
]).toArray());
// result: [ { adults: 2 } ]
```

## Best practices
- **Not inside transactions.** `count()` is not allowed in a transaction. Use `countDocuments()` or an `aggregate()` with `$count` there.
- **Use `countDocuments()` instead of `count()`.** `count()` has been deprecated since the 4.0 drivers; `countDocuments()` gives exact results, also on sharded clusters.
- **Use indexes.** A filter on an indexed field counts much faster. `hint` can name the index to use (it also works with `countDocuments`, my addition).

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", age: 17 }, { _id: 2, name: "Ravi", age: 19 },
  { _id: 3, name: "Neha", age: 21 }, { _id: 4, name: "Karan", age: 16 }
]);
db.student.createIndex({ age: 1 });

print(db.student.countDocuments({ age: { $gte: 17 } }, { hint: { age: 1 } }));
// result: 3
```

| Old | New |
|---|---|
| `db.c.count()` | `db.c.estimatedDocumentCount()` (fast) or `db.c.countDocuments({})` (exact) |
| `db.c.count(filter)` | `db.c.countDocuments(filter)` |
| `db.c.find(filter).count()` | `db.c.countDocuments(filter)` |

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT COUNT(*) FROM student;` | `db.student.countDocuments({})` |
| `SELECT COUNT(*) FROM student WHERE age > 18;` | `db.student.countDocuments({ age: { $gt: 18 } })` |

## One line to remember
`count()` is deprecated: use `countDocuments(filter)` for exact counts and `estimatedDocumentCount()` for a fast total.

---
← [$out](07-out.md) | [Section overview](README.md) · [Quick view](notes.md) | [$group](09-group.md) →
