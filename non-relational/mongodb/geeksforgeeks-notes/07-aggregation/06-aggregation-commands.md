# Aggregation Commands
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

Aggregation commands process data through stages to **filter**, **group** and **calculate** results for reports and analytics.

Key points:
- Data goes through **several stages**, like `$match`, `$group`, `$project` and `$sort`.
- They compute **totals, averages, counts** and custom expressions.
- Filtering and transforming happen **on the server**, so the app does less.
- Data from **two collections** can be combined with `$lookup` (like a join).

## Aggregation methods
| Type | Method | Notes |
|---|---|---|
| 1. **Aggregation pipeline** | `db.collection.aggregate()` | documents pass through a list of stages. The main tool |
| 2. **Map-Reduce** (legacy) | `db.collection.mapReduce()` | uses JavaScript `map` and `reduce` functions. **Deprecated** |
| 3. **Single-purpose** | `distinct()`, `countDocuments()`, `estimatedDocumentCount()` | quick answers, no pipeline |

(my addition) Under the hood, `aggregate()` is the **`aggregate` database command**. You can call it directly with `db.runCommand`. The result comes back as a **cursor** document.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen",      price: 150, category: "Stationery" },
  { _id: 2, name: "Bag",      price: 200, category: "Travel" }
]);

const res = db.runCommand({
  aggregate: "products",
  pipeline: [ { $match: { price: { $gt: 160 } } } ],
  cursor: {}                       // required: ask for a cursor
});
printjson(res.cursor.firstBatch);
// result: [ { _id: 2, name: 'Bag', price: 200, category: 'Travel' } ]
print(res.ok);
// result: 1
```

## Sample data
| _id | name | price | category |
|---|---|---|---|
| 1 | Pen Set | 150 | Stationery |
| 2 | Backpack | 200 | Travel |
| 3 | Notebook | 120 | Stationery |
| 4 | Water Bottle | 180 | Travel |

## `$match`
Filters documents, **like `find()`**. Products above 100:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" },
  { _id: 5, name: "Eraser",       price: 20,  category: "Stationery" }
]);

printjson(db.products.aggregate([
  { $match: { price: { $gt: 100 } } },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Pen Set', price: 150 }, { name: 'Backpack', price: 200 },
//   { name: 'Notebook', price: 120 }, { name: 'Water Bottle', price: 180 } ]
```

`$match` returns **documents**, not counts. Eraser (20) is filtered out.

## `$group`
Groups documents by a key and applies functions like sum, count or average. Products per category:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $group: { _id: "$category", total_products: { $sum: 1 } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', total_products: 2 }, { _id: 'Travel', total_products: 2 } ]
```

## `$project`
Reshapes documents: **include**, **exclude** or **rename** fields. Only name and price, no `_id`:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Pen Set', price: 150 }, { name: 'Backpack', price: 200 },
//   { name: 'Notebook', price: 120 }, { name: 'Water Bottle', price: 180 } ]

// rename: output field "item" takes its value from "name"
printjson(db.products.aggregate([
  { $project: { _id: 0, item: "$name" } }
]).toArray());
// result:
// [ { item: 'Pen Set' }, { item: 'Backpack' }, { item: 'Notebook' }, { item: 'Water Bottle' } ]
```

## `$sort`
Orders by one or more fields. Price, highest first:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $sort: { price: -1 } },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Backpack', price: 200 }, { name: 'Water Bottle', price: 180 },
//   { name: 'Pen Set', price: 150 }, { name: 'Notebook', price: 120 } ]
```

## `$limit`
Caps the number of documents. The **3 most expensive** products:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $sort: { price: -1 } },
  { $limit: 3 },
  { $project: { _id: 0, name: 1, price: 1 } }
]).toArray());
// result:
// [ { name: 'Backpack', price: 200 }, { name: 'Water Bottle', price: 180 },
//   { name: 'Pen Set', price: 150 } ]
```

If the limit is bigger than the number of documents (say `$limit: 5` here), you simply get **all** 4. (my addition)

## Combining stages
Chain stages to do several steps in one request. **Average price per category**, then rename the fields:

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel" }
]);

printjson(db.products.aggregate([
  { $group: { _id: "$category", avg_price: { $avg: "$price" } } },  // step 1: group + average
  { $project: { _id: 0, category: "$_id", avg_price: 1 } },         // step 2: reshape
  { $sort: { category: 1 } }
]).toArray());
// result:
// [ { avg_price: 135, category: 'Stationery' }, { avg_price: 190, category: 'Travel' } ]
```

Step by step: `$group` puts products into categories and computes the average; `$project` turns `_id` into a readable `category` field.

## Accumulator operators
**Accumulators** compute one value from **all the documents in a group**. They are used inside `$group` (and some also in `$project` / `$setWindowFields`).

| Accumulator | Result |
|---|---|
| `$sum` | total of numeric values (`$sum: 1` counts documents) |
| `$avg` | average of numeric values |
| `$min` | smallest value |
| `$max` | largest value |
| `$addToSet` | array of **unique** values |
| `$push` | array of **all** values, duplicates included |
| `$first` | value from the **first** document of the group |
| `$last` | value from the **last** document of the group |

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, name: "Pen Set",      price: 150, category: "Stationery", brand: "Orbit" },
  { _id: 2, name: "Backpack",     price: 200, category: "Travel",     brand: "Trek" },
  { _id: 3, name: "Notebook",     price: 120, category: "Stationery", brand: "Orbit" },
  { _id: 4, name: "Water Bottle", price: 180, category: "Travel",     brand: "Aqua" }
]);

printjson(db.products.aggregate([
  { $sort: { price: 1 } },                 // so $first / $last are meaningful
  { $group: {
      _id: "$category",
      total:    { $sum: "$price" },
      average:  { $avg: "$price" },
      cheapest: { $min: "$price" },
      dearest:  { $max: "$price" },
      brands:   { $addToSet: "$brand" },
      names:    { $push: "$name" },
      firstName:{ $first: "$name" },
      lastName: { $last: "$name" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', total: 270, average: 135, cheapest: 120, dearest: 150,
//     brands: [ 'Orbit' ], names: [ 'Notebook', 'Pen Set' ],
//     firstName: 'Notebook', lastName: 'Pen Set' },
//   { _id: 'Travel', total: 380, average: 190, cheapest: 180, dearest: 200,
//     brands: [ <'Aqua' and 'Trek', order not fixed> ], names: [ 'Water Bottle', 'Backpack' ],
//     firstName: 'Water Bottle', lastName: 'Backpack' } ]
```

`$addToSet` does **not** keep any order, so the order of `brands` can change from run to run. (my addition)

## One line to remember
`aggregate()` is the main tool; `mapReduce()` is legacy; `countDocuments()`, `estimatedDocumentCount()` and `distinct()` are the quick single-purpose helpers.

---
← [$limit and Pipeline Limits](05-limit-and-pipeline-limits.md) | [Section overview](README.md) · [Quick view](notes.md) | [$out](07-out.md) →
