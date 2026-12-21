# $lookup
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**`$lookup`** joins documents from **another collection** inside a pipeline. It works like a SQL **LEFT OUTER JOIN**.

How it behaves:
- Takes each document of the **source** collection and finds matching documents in the **foreign** collection (`from`).
- Matching is done by a **local field** and a **foreign field** (or by a sub-pipeline).
- All matches are put into a **new array field** (`as`).
- If nothing matches, the source document is **still returned**, with an **empty array**.

```
 orders (source)                       customers (from)
 +------------------------+            +---------------------------+
 | _id: 101               |  customer  | _id: 1, name: "Asha"      |
 | customer_id: 1  -------+--- _id ===>| _id: 2, name: "Ravi"      |
 +------------------------+            +---------------------------+
               |
               v   $lookup
 { _id: 101, customer_id: 1, customer_details: [ { _id: 1, name: "Asha", ... } ] }
```

## Why use it
- Combine data from two collections **without copying** it into both.
- Get related data in **one request** instead of many queries.
- Do SQL-style joins on the flexible document model.
- Build **reports** that need several collections.

## Syntax (equality form)
```javascript
// no-run
{
  $lookup: {
    from: "<foreign collection>",
    localField: "<field in the input documents>",
    foreignField: "<field in the foreign documents>",
    as: "<output array field>"
  }
}
```

| Field | Meaning |
|---|---|
| `from` | the other collection (same database) |
| `localField` | field in the current documents to match on |
| `foreignField` | field in `from` documents to match on |
| `as` | name of the new **array** field that holds the matches |

## Sample data
`orders`:

| _id | order_number | customer_id |
|---|---|---|
| 101 | ORD-1 | 1 |
| 102 | ORD-2 | 2 |
| 103 | ORD-3 | 9 (no such customer) |

`customers`:

| _id | name | email |
|---|---|---|
| 1 | Asha | asha@example.com |
| 2 | Ravi | ravi@example.com |

## Example 1: simple equality join
```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 },
  { _id: 103, order_number: "ORD-3", customer_id: 9 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      localField: "customer_id",
      foreignField: "_id",
      as: "customer_details"
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1,
//     customer_details: [ { _id: 1, name: 'Asha', email: 'asha@example.com' } ] },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2,
//     customer_details: [ { _id: 2, name: 'Ravi', email: 'ravi@example.com' } ] },
//   { _id: 103, order_number: 'ORD-3', customer_id: 9, customer_details: [] } ]
```

Order 103 has no matching customer, but it is still in the result with `customer_details: []`. That is the **left outer join** behaviour.

## Example 2: `let` + `pipeline` + `$expr`
The second form is more flexible. You:
1. Define **variables** from the current document with **`let`**.
2. Write a **sub-pipeline** that runs on the `from` collection.
3. Inside it, compare fields with the variables using **`$expr`** and `$$variableName`.

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 },
  { _id: 103, order_number: "ORD-3", customer_id: 9 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      let: { customerId: "$customer_id" },              // variable from the order
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$customerId"] } } },  // $$ = variable
        { $project: { _id: 0, name: 1 } }               // (my addition) shape the matches
      ],
      as: "customer_details"
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1, customer_details: [ { name: 'Asha' } ] },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2, customer_details: [ { name: 'Ravi' } ] },
//   { _id: 103, order_number: 'ORD-3', customer_id: 9, customer_details: [] } ]
```

`$customer_id` (one `$`) is a **field**; `$$customerId` (two `$`) is a **variable**. The `as` array is **always** added, even when empty.

## Example 3: flatten the match with `$mergeObjects`
`$lookup` always gives an **array**. Often there is exactly one match, and you want a single **object**. Take element 0 with **`$arrayElemAt`** and combine with **`$mergeObjects`**.

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha", email: "asha@example.com" },
  { _id: 2, name: "Ravi", email: "ravi@example.com" }
]);

printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "customer_info" } },
  { $addFields: {
      customer_details: {
        $mergeObjects: [ { $arrayElemAt: ["$customer_info", 0] } ]   // first match as an object
      }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, order_number: 'ORD-1', customer_id: 1,
//     customer_info: [ { _id: 1, name: 'Asha', email: 'asha@example.com' } ],
//     customer_details: { _id: 1, name: 'Asha', email: 'asha@example.com' } },
//   { _id: 102, order_number: 'ORD-2', customer_id: 2,
//     customer_info: [ { _id: 2, name: 'Ravi', email: 'ravi@example.com' } ],
//     customer_details: { _id: 2, name: 'Ravi', email: 'ravi@example.com' } } ]
```

(my addition) A common trick is to **merge the customer fields into the order itself**, then drop the array:

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([ { _id: 101, order_number: "ORD-1", customer_id: 1 } ]);
db.customers.insertMany([ { _id: 1, name: "Asha", email: "asha@example.com" } ]);

printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" } },
  { $replaceRoot: { newRoot: { $mergeObjects: [ { $arrayElemAt: ["$c", 0] }, "$$ROOT" ] } } },
  { $unset: "c" }
]).toArray());
// result:
// [ { _id: 101, name: 'Asha', email: 'asha@example.com', order_number: 'ORD-1', customer_id: 1 } ]
```

`$$ROOT` is the whole current document. It comes **last** in `$mergeObjects`, so the order's `_id` (101) wins over the customer's `_id` (1).

## Example 4: several joins (a nested `$lookup`)
A `$lookup` sub-pipeline can contain **another** `$lookup`. Here: orders → customers → the products each customer bought. This is a **correlated subquery**: the inner pipeline uses a value from the outer document.

```javascript
db.orders.drop();
db.customers.drop();
db.products.drop();
db.orders.insertMany([
  { _id: 101, order_number: "ORD-1", customer_id: 1 },
  { _id: 102, order_number: "ORD-2", customer_id: 2 }
]);
db.customers.insertMany([
  { _id: 1, name: "Asha" },
  { _id: 2, name: "Ravi" }
]);
db.products.insertMany([
  { _id: "P1", name: "Pen",    customer_id: 1 },
  { _id: "P2", name: "Bag",    customer_id: 1 },
  { _id: "P3", name: "Bottle", customer_id: 2 }
]);

printjson(db.orders.aggregate([
  { $lookup: {
      from: "customers",
      let: { cid: "$customer_id" },
      pipeline: [
        { $match: { $expr: { $eq: ["$_id", "$$cid"] } } },
        { $lookup: {                                  // join number 2, inside join number 1
            from: "products",
            localField: "_id",
            foreignField: "customer_id",
            as: "products_ordered"
        } },
        { $project: { _id: 0, name: 1, "products_ordered.name": 1 } }
      ],
      as: "customer_details"
  } },
  { $project: { _id: 0, order_number: 1, customer_details: 1 } },
  { $sort: { order_number: 1 } }
]).toArray());
// result:
// [ { order_number: 'ORD-1',
//     customer_details: [ { name: 'Asha', products_ordered: [ { name: 'Pen' }, { name: 'Bag' } ] } ] },
//   { order_number: 'ORD-2',
//     customer_details: [ { name: 'Ravi', products_ordered: [ { name: 'Bottle' } ] } ] } ]
```

## (my addition) More `$lookup` tips
- Since **5.0** you can mix both forms: `localField` + `foreignField` **and** a `pipeline` (the pipeline then only shapes the matches).
- Put an **index** on the `foreignField` (here `customers._id` already has one). Without it, every source document scans the whole foreign collection.
- Join then **`$unwind`** the array to get one flat document per match (like an SQL **INNER JOIN**, because `$unwind` drops documents with empty arrays).

```javascript
db.orders.drop();
db.customers.drop();
db.orders.insertMany([
  { _id: 101, customer_id: 1, total: 300 },
  { _id: 102, customer_id: 2, total: 150 },
  { _id: 103, customer_id: 9, total: 90 }
]);
db.customers.insertMany([ { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" } ]);

// INNER JOIN style: $lookup + $unwind
printjson(db.orders.aggregate([
  { $lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" } },
  { $unwind: "$c" },                       // order 103 has no customer -> dropped
  { $project: { _id: 1, total: 1, customer: "$c.name" } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 101, total: 300, customer: 'Asha' }, { _id: 102, total: 150, customer: 'Ravi' } ]
```

## SQL ↔ MongoDB (my addition)
| SQL | MongoDB |
|---|---|
| `SELECT * FROM orders o LEFT JOIN customers c ON o.customer_id = c._id` | `$lookup: { from: "customers", localField: "customer_id", foreignField: "_id", as: "c" }` |
| `... INNER JOIN ...` | `$lookup` + `$unwind: "$c"` |
| `... JOIN ... ON a.x = b.y AND b.z > 5` | `$lookup` with `let` + `pipeline` + `$expr` |

## One line to remember
`$lookup` is a left outer join that puts the matches into an array; add `$unwind` to make it an inner join.

---
← [$group](09-group.md) | [Section overview](README.md) · [Quick view](notes.md) | [$first](11-first.md) →
