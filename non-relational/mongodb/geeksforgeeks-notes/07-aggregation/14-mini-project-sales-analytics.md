# Mini Project: Sales Analytics (my addition)
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

A small shop "Orbit Stationers" has three collections. We build a report with one pipeline per question, then save a dashboard collection.

```
  customers (_id, name, city)          products (_id, name, category, price)
        ^                                       ^
        | customer_id                           | items.product_id
        |                                       |
  orders (_id, customer_id, date, status, items: [ { product_id, qty } ])
```

Questions:
1. Revenue per **category** (only delivered orders).
2. **Top 2 customers** by spend, with their names and cities.
3. **Monthly revenue** with a running total.
4. Orders by **size band** (small / medium / large).
5. Save everything as a **dashboard** collection with `$merge`.

Every block below re-creates the same data, so each one runs alone.

## Data
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha",  city: "Pune" },
  { _id: "C2", name: "Ravi",  city: "Delhi" },
  { _id: "C3", name: "Neha",  city: "Pune" },
  { _id: "C4", name: "Karan", city: "Mumbai" }
]);
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);
print(db.orders.countDocuments({ status: "delivered" }));
// result: 5
```

The key building block is a **line-item view**: unwind the items, join the product, compute `lineTotal = price × qty`. Questions 1, 3 and 4 all start from it.

## Q1. Revenue per category
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },                       // WHERE
  { $unwind: "$items" },                                     // one doc per line item
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },                                         // exactly one product per item
  { $group: {
      _id: "$p.category",
      revenue: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
      unitsSold: { $sum: "$items.qty" }
  } },
  { $sort: { revenue: -1 } }
]).toArray());
// result:
// [ { _id: 'Bags', revenue: 1800, unitsSold: 2 },
//   { _id: 'Electronics', revenue: 1400, unitsSold: 2 },
//   { _id: 'Stationery', revenue: 720, unitsSold: 22 } ]
```

Check by hand: Stationery = pens (10 + 5) × 20 = 300, notebooks (2 + 5) × 60 = 420 → 720. The cancelled order 4 is not counted.

## Q2. Top 2 customers by spend
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.customers.insertMany([
  { _id: "C1", name: "Asha",  city: "Pune" },
  { _id: "C2", name: "Ravi",  city: "Delhi" },
  { _id: "C3", name: "Neha",  city: "Pune" },
  { _id: "C4", name: "Karan", city: "Mumbai" }
]);
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: {
      _id: "$customer_id",
      spend: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
      orders: { $addToSet: "$_id" }
  } },
  { $sort: { spend: -1 } },
  { $limit: 2 },                                                       // top-N
  { $lookup: { from: "customers", localField: "_id", foreignField: "_id", as: "c" } },
  { $project: {
      _id: 0,
      name: { $first: "$c.name" },             // $first as an array expression
      city: { $first: "$c.city" },
      spend: 1,
      orderCount: { $size: "$orders" }
  } }
]).toArray());
// result:
// [ { spend: 1600, name: 'Karan', city: 'Mumbai', orderCount: 1 },
//   { spend: 1120, name: 'Asha', city: 'Pune', orderCount: 2 } ]
```

Tip: the second `$lookup` runs **after** `$limit`, so it joins only 2 documents, not all customers.

## Q3. Monthly revenue with a running total
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$date" } },   // "2026-01"
      revenue: { $sum: { $multiply: ["$p.price", "$items.qty"] } }
  } },
  { $setWindowFields: {
      sortBy: { _id: 1 },
      output: { runningTotal: { $sum: "$revenue", window: { documents: ["unbounded", "current"] } } }
  } },
  { $project: { _id: 0, month: "$_id", revenue: 1, runningTotal: 1 } }
]).toArray());
// result:
// [ { revenue: 1220, runningTotal: 1220, month: '2026-01' },
//   { revenue: 800, runningTotal: 2020, month: '2026-02' },
//   { revenue: 1900, runningTotal: 3920, month: '2026-03' } ]
```

## Q4. Orders by size band
```javascript
db.customers.drop(); db.products.drop(); db.orders.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

printjson(db.orders.aggregate([
  { $match: { status: "delivered" } },
  { $unwind: "$items" },
  { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
  { $unwind: "$p" },
  { $group: { _id: "$_id", orderTotal: { $sum: { $multiply: ["$p.price", "$items.qty"] } } } },  // back to 1 doc per order
  { $bucket: {
      groupBy: "$orderTotal",
      boundaries: [0, 500, 1000],
      default: "large",
      output: { orders: { $sum: 1 }, ids: { $push: "$_id" } }
  } },
  { $set: { band: { $switch: { branches: [
      { case: { $eq: ["$_id", 0] },   then: "small (<500)" },
      { case: { $eq: ["$_id", 500] }, then: "medium (500-999)" } ],
      default: "large (1000+)" } } } },
  { $set: { ids: { $sortArray: { input: "$ids", sortBy: 1 } } } },
  { $project: { _id: 0, band: 1, orders: 1, ids: 1 } }
]).toArray());
// result:
// [ { orders: 2, ids: [ 1, 5 ], band: 'small (<500)' },
//   { orders: 2, ids: [ 2, 3 ], band: 'medium (500-999)' },
//   { orders: 1, ids: [ 6 ], band: 'large (1000+)' } ]
```

## Q5. Save a dashboard with `$facet` + `$merge`
One pipeline computes several numbers at once and **upserts** them into `dashboard` under today's report key. Running it again just **replaces** that day's document.

```javascript
db.customers.drop(); db.products.drop(); db.orders.drop(); db.dashboard.drop();
db.products.insertMany([
  { _id: "P1", name: "Gel Pen",     category: "Stationery", price: 20 },
  { _id: "P2", name: "Notebook",    category: "Stationery", price: 60 },
  { _id: "P3", name: "Backpack",    category: "Bags",       price: 900 },
  { _id: "P4", name: "Desk Lamp",   category: "Electronics", price: 700 }
]);
db.orders.insertMany([
  { _id: 1, customer_id: "C1", date: ISODate("2026-01-05"), status: "delivered", items: [ { product_id: "P1", qty: 10 }, { product_id: "P2", qty: 2 } ] },
  { _id: 2, customer_id: "C2", date: ISODate("2026-01-20"), status: "delivered", items: [ { product_id: "P3", qty: 1 } ] },
  { _id: 3, customer_id: "C1", date: ISODate("2026-02-03"), status: "delivered", items: [ { product_id: "P4", qty: 1 }, { product_id: "P1", qty: 5 } ] },
  { _id: 4, customer_id: "C3", date: ISODate("2026-02-14"), status: "cancelled", items: [ { product_id: "P3", qty: 2 } ] },
  { _id: 5, customer_id: "C3", date: ISODate("2026-03-01"), status: "delivered", items: [ { product_id: "P2", qty: 5 } ] },
  { _id: 6, customer_id: "C4", date: ISODate("2026-03-09"), status: "delivered", items: [ { product_id: "P3", qty: 1 }, { product_id: "P4", qty: 1 } ] }
]);

function buildDashboard(reportDay) {
  db.orders.aggregate([
    { $facet: {
        statusCounts: [ { $sortByCount: "$status" } ],
        revenue: [
          { $match: { status: "delivered" } },
          { $unwind: "$items" },
          { $lookup: { from: "products", localField: "items.product_id", foreignField: "_id", as: "p" } },
          { $unwind: "$p" },
          { $group: { _id: null,
                      total: { $sum: { $multiply: ["$p.price", "$items.qty"] } },
                      customers: { $addToSet: "$customer_id" } } }
        ]
    } },
    { $project: {
        _id: reportDay,
        delivered: { $first: { $filter: { input: "$statusCounts", cond: { $eq: ["$$this._id", "delivered"] } } } },
        cancelled: { $first: { $filter: { input: "$statusCounts", cond: { $eq: ["$$this._id", "cancelled"] } } } },
        totalRevenue: { $first: "$revenue.total" },
        activeCustomers: { $size: { $first: "$revenue.customers" } }
    } },
    { $set: { delivered: "$delivered.count", cancelled: "$cancelled.count" } },
    { $merge: { into: "dashboard", whenMatched: "replace", whenNotMatched: "insert" } }
  ]);
}

buildDashboard("2026-03-10");
buildDashboard("2026-03-10");          // run twice: still one document
printjson(db.dashboard.find().toArray());
// result:
// [ { _id: '2026-03-10', delivered: 5, cancelled: 1, totalRevenue: 3920, activeCustomers: 4 } ]
```

What each piece does:
- `$facet` runs the **status count** and the **revenue** sub-pipelines on the same orders.
- `$filter` + `$first` pick one entry out of the `statusCounts` array.
- `$merge` with `_id` = report day makes the job **safe to re-run** (idempotent).

## What I practised in this project
| Need | Stage |
|---|---|
| WHERE | `$match` |
| open line items | `$unwind` |
| JOIN product / customer | `$lookup` (+ `$unwind` for one-to-one) |
| GROUP BY + SUM | `$group` + `$sum` + `$multiply` |
| ORDER BY + LIMIT | `$sort` + `$limit` |
| running total | `$setWindowFields` |
| ranges | `$bucket` |
| several reports in one go | `$facet` |
| save / refresh | `$merge` |

---
← [Extra Stages (my addition)](13-extra-stages.md) | [Section overview](README.md) · [Quick view](notes.md)
