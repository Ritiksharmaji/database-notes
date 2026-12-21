# $limit and Pipeline Limits
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

The **`$limit`** stage caps how many documents continue down the pipeline. Fewer documents means less work for later stages.

Key points:
- It limits how many documents go to the **next stage**.
- It **reduces** the amount of data that is processed.
- It is mostly used to limit the **final result**: **pagination** and **top-N** lists.
- It can be placed **anywhere** in the pipeline.
- It takes **one number**: the maximum.

## Syntax
```javascript
// no-run
{ $limit: <positive integer> }
```

| Part | Meaning |
|---|---|
| `$limit` | the stage name |
| `<positive integer>` | the maximum number of documents to output |

## Stages often used with `$limit`
| Stage | Role next to `$limit` |
|---|---|
| `$match` | filter **before** limiting |
| `$group` | group and compute, then limit the groups |
| `$project` | keep only needed fields |
| `$sort` | decide **which** documents are "first" |
| `$skip` | skip some documents before `$limit` → **pagination** |

## Sample data
Ten orders:

| _id | customer | total |
|---|---|---|
| 1 | Asha | 120 |
| 2 | Ravi | 75 |
| 3 | Neha | 300 |
| 4 | Karan | 150 |
| 5 | Meera | 90 |
| 6 | Arjun | 210 |
| 7 | Divya | 180 |
| 8 | Rohit | 95 |
| 9 | Pooja | 260 |
| 10 | Vikram | 130 |

## Example 1: the first 3 orders
```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

printjson(db.orders.aggregate([
  { $sort: { _id: 1 } },
  { $limit: 3 }
]).toArray());
// result:
// [ { _id: 1, customer: 'Asha', total: 120 },
//   { _id: 2, customer: 'Ravi', total: 75 },
//   { _id: 3, customer: 'Neha', total: 300 } ]
```

## Example 2: the first 5 orders
`{ $limit: 5 }` alone returns 5 documents, but **which** 5 is not guaranteed without a `$sort` before it. Always sort first when the order matters.

Typical uses: show a **small set** such as "the 5 latest orders", and save work by processing less data.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

printjson(db.orders.aggregate([
  { $sort: { _id: 1 } },
  { $limit: 5 },
  { $project: { _id: 0, customer: 1 } }
]).toArray());
// result:
// [ { customer: 'Asha' }, { customer: 'Ravi' }, { customer: 'Neha' },
//   { customer: 'Karan' }, { customer: 'Meera' } ]
```

## Example 3: pagination with `$skip` + `$limit`
Formula: **skip = (pageNumber − 1) × pageSize**, then **limit = pageSize**. A fixed `$sort` is required, or pages can overlap or miss documents.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", total: 120 },  { _id: 2, customer: "Ravi", total: 75 },
  { _id: 3, customer: "Neha", total: 300 },  { _id: 4, customer: "Karan", total: 150 },
  { _id: 5, customer: "Meera", total: 90 },  { _id: 6, customer: "Arjun", total: 210 },
  { _id: 7, customer: "Divya", total: 180 }, { _id: 8, customer: "Rohit", total: 95 },
  { _id: 9, customer: "Pooja", total: 260 }, { _id: 10, customer: "Vikram", total: 130 }
]);

const pageSize = 4;
function page(pageNumber) {
  return db.orders.aggregate([
    { $sort: { _id: 1 } },
    { $skip: (pageNumber - 1) * pageSize },
    { $limit: pageSize },
    { $project: { _id: 1 } }
  ]).toArray().map(d => d._id);
}
printjson(page(1));
// result: [ 1, 2, 3, 4 ]
printjson(page(2));
// result: [ 5, 6, 7, 8 ]
printjson(page(3));
// result: [ 9, 10 ]
```

The last page is shorter because only 2 documents are left.

## Benefits of `$limit`
- **Better performance**: later stages handle fewer documents.
- **Pagination** for APIs and web pages.
- **Sampling**: take a small subset for testing or analysis. (For a random sample, `$sample: { size: N }` is the right stage — my addition.)
- **Less network traffic** between MongoDB and the app.

## Optimisation techniques
**1. Use an index.** If `$match` and `$sort` come first and an index fits them, MongoDB reads the index in order and can stop after N entries.

**2. Project only what you need.** Smaller documents use less memory and network.

**3. `$match` before `$limit`.** Filter first, then take N from the filtered set.

**4. `$sort` before `$limit`.** That is how you get a real **top-N**. MongoDB then does a **top-N sort**: it keeps only N documents in memory, not all of them. (top-N detail is my addition)

**5. Avoid big in-memory work.** Use indexes, an early `$match` and `$project` so fewer and smaller documents reach memory-heavy stages like `$sort` and `$group`.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha",  total: 120, status: "completed", orderDate: ISODate("2026-03-01") },
  { _id: 2, customer: "Ravi",  total: 75,  status: "pending",   orderDate: ISODate("2026-03-02") },
  { _id: 3, customer: "Neha",  total: 300, status: "completed", orderDate: ISODate("2026-03-03") },
  { _id: 4, customer: "Karan", total: 150, status: "completed", orderDate: ISODate("2026-03-04") },
  { _id: 5, customer: "Meera", total: 90,  status: "completed", orderDate: ISODate("2026-03-05") },
  { _id: 6, customer: "Arjun", total: 210, status: "cancelled", orderDate: ISODate("2026-03-06") }
]);

// 1. index + $match + $sort + $limit: the 2 latest completed orders
db.orders.createIndex({ status: 1, orderDate: -1 });
printjson(db.orders.aggregate([
  { $match: { status: "completed" } },
  { $sort: { orderDate: -1 } },
  { $limit: 2 },
  { $project: { _id: 0, customer: 1, total: 1 } }   // 2. project only needed fields
]).toArray());
// result: [ { customer: 'Meera', total: 90 }, { customer: 'Karan', total: 150 } ]

// 3. $match before $limit: first 2 orders above 100
printjson(db.orders.aggregate([
  { $match: { total: { $gt: 100 } } },
  { $sort: { _id: 1 } },
  { $limit: 2 },
  { $project: { _id: 1 } }
]).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// 4. $sort before $limit: the top 3 orders by total
printjson(db.orders.aggregate([
  { $sort: { total: -1 } },
  { $limit: 3 },
  { $project: { _id: 0, customer: 1, total: 1 } }
]).toArray());
// result:
// [ { customer: 'Neha', total: 300 }, { customer: 'Arjun', total: 210 },
//   { customer: 'Karan', total: 150 } ]
```

(my addition) The index was created on `{ status: 1, orderDate: -1 }` — the equality field first, then the sort field — so the first pipeline needs **no in-memory sort**. See the ESR rule in the Indexing section.

## Real pipeline limits (my addition)
"Pipeline limits" also means the hard limits MongoDB puts on pipelines:

| Limit | Value |
|---|---|
| Size of each **result document** | 16 MB (the BSON document limit) |
| Memory per stage (`$sort`, `$group`, ...) | 100 MB; above that the stage **spills to disk**. Since 6.0 `allowDiskUse` is **on by default** (`allowDiskUseByDefault`) |
| Number of stages in one pipeline | 1000 |
| `$sort` keys | 32 |
| `$limit` / `$skip` value | positive 64-bit integer |

## One line to remember
`$sort` → `$limit` gives a real top-N; `$sort` → `$skip` → `$limit` gives a page.

---
← [Aggregation Pipeline Stages](04-aggregation-pipeline-stages.md) | [Section overview](README.md) · [Quick view](notes.md) | [Aggregation Commands](06-aggregation-commands.md) →
