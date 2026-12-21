# Extra Stages (my addition)
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

These stages are not covered on the source pages, but they are used all the time in real reports. Everything in this topic is (my addition).

## More on `$unwind` (my addition)
The most common pattern is **`$unwind` → `$group`**: open an array, then count or sum its elements across all documents.

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", items: [ { sku: "pen", qty: 2 }, { sku: "bag", qty: 1 } ] },
  { _id: 2, customer: "Ravi", items: [ { sku: "pen", qty: 5 } ] },
  { _id: 3, customer: "Neha", items: [ { sku: "bottle", qty: 1 }, { sku: "pen", qty: 1 } ] }
]);

// total quantity sold per SKU
printjson(db.orders.aggregate([
  { $unwind: "$items" },                                   // one doc per line item
  { $group: { _id: "$items.sku", qty: { $sum: "$items.qty" } } },
  { $sort: { qty: -1, _id: 1 } }
]).toArray());
// result: [ { _id: 'pen', qty: 8 }, { _id: 'bag', qty: 1 }, { _id: 'bottle', qty: 1 } ]
```

## More on `$project` and `$addFields` (my addition)
| | `$project` | `$addFields` / `$set` |
|---|---|---|
| Fields you don't mention | **dropped** (in inclusion mode) | **kept** |
| Good for | the final shape of the output | adding a computed field in the middle |

```javascript
db.orders.drop();
db.orders.insertMany([
  { _id: 1, customer: "Asha", price: 120, qty: 3, city: "Pune" },
  { _id: 2, customer: "Ravi", price: 80,  qty: 5, city: "Delhi" }
]);

// $addFields: keeps every field and adds "total"
printjson(db.orders.aggregate([
  { $addFields: { total: { $multiply: ["$price", "$qty"] } } }
]).toArray());
// result:
// [ { _id: 1, customer: 'Asha', price: 120, qty: 3, city: 'Pune', total: 360 },
//   { _id: 2, customer: 'Ravi', price: 80, qty: 5, city: 'Delhi', total: 400 } ]

// $project: only what you list, with computed and renamed fields
printjson(db.orders.aggregate([
  { $project: {
      _id: 0,
      who: { $toUpper: "$customer" },
      total: { $multiply: ["$price", "$qty"] },
      big: { $gte: [ { $multiply: ["$price", "$qty"] }, 400 ] }
  } }
]).toArray());
// result: [ { who: 'ASHA', total: 360, big: false }, { who: 'RAVI', total: 400, big: true } ]
```

## `$facet` — several pipelines on the same input (my addition)
`$facet` runs **several sub-pipelines** on the **same** input documents and returns **one document** with one array per sub-pipeline. Typical use: a search page that needs the results **and** the total count **and** filter counts in one request.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 20,  category: "Stationery" },
  { _id: 2, name: "Notebook", price: 60,  category: "Stationery" },
  { _id: 3, name: "Bag",      price: 900, category: "Travel" },
  { _id: 4, name: "Bottle",   price: 250, category: "Travel" },
  { _id: 5, name: "Cap",      price: 300, category: "Clothing" }
]);

printjson(db.products.aggregate([
  { $facet: {
      firstPage:  [ { $sort: { price: 1 } }, { $limit: 2 }, { $project: { _id: 0, name: 1 } } ],
      totalCount: [ { $count: "n" } ],
      byCategory: [ { $sortByCount: "$category" }, { $sort: { count: -1, _id: 1 } } ]
  } }
]).toArray());
// result:
// [ { firstPage: [ { name: 'Pen' }, { name: 'Notebook' } ],
//     totalCount: [ { n: 5 } ],
//     byCategory: [ { _id: 'Stationery', count: 2 }, { _id: 'Travel', count: 2 },
//                   { _id: 'Clothing', count: 1 } ] } ]
```

## `$bucket` — group into ranges (my addition)
`$bucket` puts documents into **ranges** (buckets) by a numeric (or date) field. You give the **boundaries**; each bucket is `[lower, upper)` — the lower value is included, the upper is not. `default` catches values outside all ranges. `$bucketAuto` picks the boundaries for you.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 20 },
  { _id: 2, name: "Notebook", price: 60 },
  { _id: 3, name: "Bag",      price: 900 },
  { _id: 4, name: "Bottle",   price: 250 },
  { _id: 5, name: "Cap",      price: 300 },
  { _id: 6, name: "Laptop",   price: 55000 }
]);

printjson(db.products.aggregate([
  { $bucket: {
      groupBy: "$price",
      boundaries: [0, 100, 500, 1000],     // buckets: [0,100) [100,500) [500,1000)
      default: "1000+",                    // everything else
      output: { count: { $sum: 1 }, names: { $push: "$name" } }
  } }
]).toArray());
// result:
// [ { _id: 0, count: 2, names: [ 'Pen', 'Notebook' ] },
//   { _id: 100, count: 2, names: [ 'Bottle', 'Cap' ] },
//   { _id: 500, count: 1, names: [ 'Bag' ] },
//   { _id: '1000+', count: 1, names: [ 'Laptop' ] } ]
```

SQL equivalent: `GROUP BY CASE WHEN price < 100 THEN 0 WHEN price < 500 THEN 100 ... END`.

## `$merge` — upsert the result into a collection (my addition)
`$merge` (4.2+) is the flexible version of `$out`. It must also be the **last stage**. For each result document it looks for a match in the target (by `on`, default `_id`) and then:

| Option | Choices |
|---|---|
| `whenMatched` | `"replace"`, `"merge"` (default: merge fields), `"keepExisting"`, `"fail"`, or a pipeline |
| `whenNotMatched` | `"insert"` (default), `"discard"`, `"fail"` |

Example: keep a **daily totals** collection up to date, day after day, without losing old days.

```javascript
db.sales.drop();
db.daily_totals.drop();
db.sales.insertMany([
  { _id: 1, day: "2026-03-01", amount: 100 },
  { _id: 2, day: "2026-03-01", amount: 50 },
  { _id: 3, day: "2026-03-02", amount: 70 }
]);

function refresh() {
  db.sales.aggregate([
    { $group: { _id: "$day", total: { $sum: "$amount" } } },
    { $merge: { into: "daily_totals", on: "_id", whenMatched: "replace", whenNotMatched: "insert" } }
  ]);
}
refresh();
printjson(db.daily_totals.find().sort({ _id: 1 }).toArray());
// result: [ { _id: '2026-03-01', total: 150 }, { _id: '2026-03-02', total: 70 } ]

// new sales arrive; old sales are archived (deleted from "sales")
db.sales.deleteMany({ day: "2026-03-01" });
db.sales.insertMany([ { _id: 4, day: "2026-03-02", amount: 30 }, { _id: 5, day: "2026-03-03", amount: 40 } ]);
refresh();
printjson(db.daily_totals.find().sort({ _id: 1 }).toArray());
// result:
// [ { _id: '2026-03-01', total: 150 },     <- kept ($out would have removed it)
//   { _id: '2026-03-02', total: 100 },     <- replaced with the new total
//   { _id: '2026-03-03', total: 40 } ]     <- inserted
```

## `$setWindowFields` — window functions (my addition)
`$setWindowFields` (5.0+) is MongoDB's version of SQL **window functions** (`OVER (PARTITION BY ... ORDER BY ...)`). Unlike `$group`, it **keeps every document** and **adds** a computed field such as a running total or a rank.

| Part | SQL equivalent |
|---|---|
| `partitionBy` | `PARTITION BY` |
| `sortBy` | `ORDER BY` inside `OVER` |
| `output: { f: { $sum: ..., window: { documents: ["unbounded", "current"] } } }` | `SUM(...) OVER (... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| `$rank`, `$denseRank`, `$documentNumber` | `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()` |

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, rep: "Asha", day: ISODate("2026-03-01"), amount: 100 },
  { _id: 2, rep: "Asha", day: ISODate("2026-03-02"), amount: 300 },
  { _id: 3, rep: "Asha", day: ISODate("2026-03-03"), amount: 200 },
  { _id: 4, rep: "Ravi", day: ISODate("2026-03-01"), amount: 250 },
  { _id: 5, rep: "Ravi", day: ISODate("2026-03-02"), amount: 250 }
]);

printjson(db.sales.aggregate([
  { $setWindowFields: {
      partitionBy: "$rep",
      sortBy: { day: 1 },
      output: {
        runningTotal: { $sum: "$amount", window: { documents: ["unbounded", "current"] } }
      }
  } },
  { $setWindowFields: {
      partitionBy: "$rep",
      sortBy: { amount: -1 },
      output: { rankInRep: { $rank: {} } }
  } },
  { $project: { _id: 1, rep: 1, amount: 1, runningTotal: 1, rankInRep: 1 } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 1, rep: 'Asha', amount: 100, runningTotal: 100, rankInRep: 3 },
//   { _id: 2, rep: 'Asha', amount: 300, runningTotal: 400, rankInRep: 1 },
//   { _id: 3, rep: 'Asha', amount: 200, runningTotal: 600, rankInRep: 2 },
//   { _id: 4, rep: 'Ravi', amount: 250, runningTotal: 250, rankInRep: 1 },
//   { _id: 5, rep: 'Ravi', amount: 250, runningTotal: 500, rankInRep: 1 } ]
```

Ravi's two sales have the **same** amount, so both get rank 1 (ties share a rank, like SQL `RANK()`).

## One line to remember
`$facet` = many pipelines at once, `$bucket` = ranges, `$merge` = upsert results, `$setWindowFields` = running totals and ranks without losing rows.

---
← [Map-Reduce](12-map-reduce.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini Project: Sales Analytics (my addition)](14-mini-project-sales-analytics.md) →
