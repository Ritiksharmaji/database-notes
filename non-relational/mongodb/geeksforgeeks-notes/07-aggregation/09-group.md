# $group
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**`$group`** puts documents into **groups by a key** and computes values for each group with **accumulators** (`$sum`, `$avg`, `$max` ...). It outputs **one document per group**.

Main ideas:
- Group by **one field**, **several fields**, or a **computed expression**.
- Usually combined with **`$match`** (before), **`$sort`** and **`$project`** (after).
- Turns a large collection into a **small summary**.

## Syntax
```javascript
// no-run
{
  $group: {
    _id: <expression>,                        // the group key
    <field1>: { <accumulator1>: <expression1> },
    <field2>: { <accumulator2>: <expression2> },
    ...
  }
}
```

| Part | Meaning |
|---|---|
| `_id` | the **group key**: a field path (`"$category"`), an expression, a document of fields, or `null` for "one group for everything". **Required** |
| `<field1>`, `<field2>` | names of the output fields |
| `<accumulator>` | the function: `$sum`, `$avg`, `$min`, `$max`, `$push`, ... |
| `<expression>` | what the accumulator works on, e.g. `"$amount"` or `1` |

## Sample data `sales`
| _id | product | category | amount |
|---|---|---|---|
| 1 | Pen | Stationery | 100 |
| 2 | Bag | Travel | 150 |
| 3 | Notebook | Stationery | 120 |
| 4 | Bottle | Travel | 200 |

## Example 1: count all documents
`_id: null` → one group; `$sum: 1` adds 1 for every document.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: null, count: { $sum: 1 } } }
]).toArray());
// result: [ { _id: null, count: 4 } ]
```

## Example 2: distinct values
Group by a field with **no accumulators**. Each unique value appears **once**.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: "$category" } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'Stationery' }, { _id: 'Travel' } ]
```

## Example 3: total amount per category
`$sum` with a **field path** adds up the values of that field.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: "$category", totalAmount: { $sum: "$amount" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', totalAmount: 220 }, { _id: 'Travel', totalAmount: 350 } ]
```

## Example 4: count, sum and average together
Several accumulators in **one** `$group`:

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: {
      _id: "$category",
      count:         { $sum: 1 },
      totalAmount:   { $sum: "$amount" },
      averageAmount: { $avg: "$amount" },
      maxAmount:     { $max: "$amount" }
  } },
  { $sort: { _id: 1 } }
]).toArray());
// result:
// [ { _id: 'Stationery', count: 2, totalAmount: 220, averageAmount: 110, maxAmount: 120 },
//   { _id: 'Travel',     count: 2, totalAmount: 350, averageAmount: 175, maxAmount: 200 } ]
```

## Example 5: group by `null` for a grand total
```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: null, totalAmount: { $sum: "$amount" } } }
]).toArray());
// result: [ { _id: null, totalAmount: 570 } ]
```

## Grouping by several fields
Put a **document** in `_id`. Each unique combination becomes one group.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, category: "Stationery", city: "Pune",  amount: 100 },
  { _id: 2, category: "Travel",     city: "Pune",  amount: 150 },
  { _id: 3, category: "Stationery", city: "Delhi", amount: 120 },
  { _id: 4, category: "Stationery", city: "Pune",  amount: 80 }
]);

printjson(db.sales.aggregate([
  { $group: { _id: { category: "$category", city: "$city" }, total: { $sum: "$amount" } } },
  { $sort: { "_id.category": 1, "_id.city": 1 } }
]).toArray());
// result:
// [ { _id: { category: 'Stationery', city: 'Delhi' }, total: 120 },
//   { _id: { category: 'Stationery', city: 'Pune' }, total: 180 },
//   { _id: { category: 'Travel', city: 'Pune' }, total: 150 } ]
```

## `$group` with `$match`, `$sort` and `$project`
A full report: only sales of 100 or more (**WHERE**), total per category, keep categories with total above 200 (**HAVING**), sort, and rename fields.

```javascript
db.sales.drop();
db.sales.insertMany([
  { _id: 1, product: "Pen",      category: "Stationery", amount: 100 },
  { _id: 2, product: "Bag",      category: "Travel",     amount: 150 },
  { _id: 3, product: "Notebook", category: "Stationery", amount: 120 },
  { _id: 4, product: "Bottle",   category: "Travel",     amount: 200 },
  { _id: 5, product: "Eraser",   category: "Stationery", amount: 10 },
  { _id: 6, product: "Cap",      category: "Clothing",   amount: 180 }
]);

printjson(db.sales.aggregate([
  { $match: { amount: { $gte: 100 } } },                                // WHERE
  { $group: { _id: "$category", total: { $sum: "$amount" } } },        // GROUP BY
  { $match: { total: { $gt: 200 } } },                                  // HAVING
  { $sort: { total: -1 } },                                             // ORDER BY
  { $project: { _id: 0, category: "$_id", total: 1 } }                  // SELECT ... AS
]).toArray());
// result: [ { total: 350, category: 'Travel' }, { total: 220, category: 'Stationery' } ]
```

The same in SQL (my addition):

```sql
-- no-run
SELECT category, SUM(amount) AS total
FROM sales
WHERE amount >= 100
GROUP BY category
HAVING SUM(amount) > 200
ORDER BY total DESC;
```

## One line to remember
`$group` needs an `_id` (the key; `null` = everything); every other field must use an accumulator.

---
← [count() Method](08-count-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [$lookup](10-lookup.md) →
