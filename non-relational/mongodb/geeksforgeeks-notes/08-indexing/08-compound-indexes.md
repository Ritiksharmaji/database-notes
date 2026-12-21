# Compound Indexes
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

A **compound index** holds **several fields** in **one** index structure.
1. It stores the **combined** values of the fields in **sorted** order (by the first field, then the second inside it, and so on).
2. It speeds up queries that **filter or sort** on several fields.
3. It can **cover** a query, if the query uses only indexed fields.
4. It avoids full scans — but **how well** it works depends on the **order of the fields** in the index.

## Syntax
```javascript
// no-run
db.collection.createIndex({ <field1>: <type1>, <field2>: <type2>, ... })
```
- `<field1>`, `<field2>`… are the indexed fields.
- `<type>` is the order: `1` ascending, `-1` descending.

How a compound index on `{ manufacturer: 1, price: -1 }` is laid out:

```
 manufacturer ->   amul             |  lays                    |  parle
 price (desc) ->   60   40   20     |  50   30   20   10       |  25   10
                   ^ sorted by manufacturer first, then price (high to low) inside each
```

## Sample data `products`
| _id | product | manufacturer | price | rating |
|---|---|---|---|---|
| 1 | chips | lays | 20 | 4 |
| 2 | chips | lays | 50 | 5 |
| 3 | biscuits | parle | 10 | 3 |
| 4 | biscuits | parle | 25 | 4 |
| 5 | butter | amul | 60 | 5 |
| 6 | chips | lays | 50 | 3 |

## Example 1: manufacturer + price
```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 2, product: "chips",    manufacturer: "lays",  price: 50, rating: 5 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 4, product: "biscuits", manufacturer: "parle", price: 25, rating: 4 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 },
  { _id: 6, product: "chips",    manufacturer: "lays",  price: 50, rating: 3 }
]);

print(db.products.createIndex({ manufacturer: 1, price: -1 }));
// result: manufacturer_1_price_-1
```

## Example 2: three fields
Entries are sorted by `product`, then `manufacturer` inside each product, then `price`.

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 }
]);

print(db.products.createIndex({ product: 1, manufacturer: 1, price: 1 }));
// result: product_1_manufacturer_1_price_1
```

## Index prefixes (my addition, needed to understand the sort rules)
A **prefix** is the index's fields **from the start, without gaps**. For `{ a: 1, b: 1, c: 1 }` the prefixes are `{ a }`, `{ a, b }` and `{ a, b, c }`. A query on `b` alone or `c` alone **cannot** use the index efficiently, because the index is sorted by `a` first.

```javascript
db.t.drop();
const docs = [];
for (let i = 1; i <= 5000; i++) docs.push({ _id: i, a: i % 50, b: i % 7, c: i });
db.t.insertMany(docs);
db.t.createIndex({ a: 1, b: 1, c: 1 });

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function show(label, cursor) {
  const e = cursor.explain("executionStats");
  print(label, JSON.stringify(stages(e.queryPlanner.winningPlan)), "docs=" + e.executionStats.totalDocsExamined);
}
show("a      :", db.t.find({ a: 3 }));
// result: a      : ["FETCH","IXSCAN"] docs=100
show("a,b    :", db.t.find({ a: 3, b: 2 }));
// result: a,b    : ["FETCH","IXSCAN"] docs=14
show("b only :", db.t.find({ b: 2 }));
// result: b only : ["COLLSCAN"] docs=5000
```

## Sorting with compound indexes
- `sort()` can use an index, because the index is **already sorted**.
- The sort keys must match an index **prefix** — in the **same directions**, or **all directions reversed**.
- If no index fits, MongoDB does a **blocking in-memory sort** (a `SORT` stage): it must read all matching documents before returning the first one.
- When the sort fits a prefix, results come straight from the index with **no extra sort stage**.

For an index `{ a: 1, b: -1, c: 1 }`:

| Sort | Uses prefix | OK? |
|---|---|---|
| `sort({ a: 1 })` | `{ a: 1 }` | yes |
| `sort({ a: -1 })` | `{ a: 1 }` read backwards | yes |
| `sort({ a: 1, b: -1 })` | `{ a: 1, b: -1 }` | yes |
| `sort({ a: -1, b: 1 })` | `{ a: 1, b: -1 }` read backwards | yes |
| `sort({ a: 1, b: -1, c: 1 })` | the whole index | yes |
| `sort({ a: 1, b: 1 })` (my addition) | directions mix differently | **no** → in-memory `SORT` |
| `sort({ b: -1 })` (my addition) | not a prefix | **no** |

Proof with `explain` (my addition):

```javascript
db.t.drop();
const docs = [];
for (let i = 1; i <= 2000; i++) docs.push({ _id: i, a: i % 10, b: i % 13, c: i % 17 });
db.t.insertMany(docs);
db.t.createIndex({ a: 1, b: -1, c: 1 });

function stages(plan) {
  const out = []; let p = plan.queryPlan || plan;
  while (p) { out.push(p.stage); p = p.inputStage || (p.inputStages && p.inputStages[0]); }
  return out;
}
function plan(sortSpec) {
  return JSON.stringify(stages(db.t.find({ a: { $gte: 0 } }).sort(sortSpec).explain().queryPlanner.winningPlan));
}
print(plan({ a: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: -1, b: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: 1, b: -1, c: 1 }));
// result: ["FETCH","IXSCAN"]
print(plan({ a: 1, b: 1 }));
// result: ["FETCH","SORT","IXSCAN"]
```

The last plan has an extra `SORT` stage: the index was used to **find** the entries, but the **order** had to be computed in memory.

## Equality on the first field, sort on the rest
If the query has an **equality** on the leading field, you can **sort by the next fields** and still use the index. Index `{ manufacturer: 1, price: -1, rating: 1 }`, query "lays products, by price high→low, then rating":

```javascript
db.products.drop();
db.products.insertMany([
  { _id: 1, product: "chips",    manufacturer: "lays",  price: 20, rating: 4 },
  { _id: 2, product: "chips",    manufacturer: "lays",  price: 50, rating: 5 },
  { _id: 3, product: "biscuits", manufacturer: "parle", price: 10, rating: 3 },
  { _id: 4, product: "biscuits", manufacturer: "parle", price: 25, rating: 4 },
  { _id: 5, product: "butter",   manufacturer: "amul",  price: 60, rating: 5 },
  { _id: 6, product: "chips",    manufacturer: "lays",  price: 50, rating: 3 }
]);
db.products.createIndex({ manufacturer: 1, price: -1, rating: 1 });

const cur = db.products.find({ manufacturer: "lays" }, { _id: 1, price: 1, rating: 1 }).sort({ price: -1, rating: 1 });
printjson(cur.toArray());
// result:
// [ { _id: 6, price: 50, rating: 3 }, { _id: 2, price: 50, rating: 5 }, { _id: 1, price: 20, rating: 4 } ]

const w = db.products.find({ manufacturer: "lays" }).sort({ price: -1, rating: 1 }).explain().queryPlanner.winningPlan;
print(w.stage, w.inputStage.stage);     // no SORT stage
// result: FETCH IXSCAN
```

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `CREATE INDEX ON products (manufacturer, price DESC);` | `createIndex({ manufacturer: 1, price: -1 })` |
| "leftmost column" rule of multicolumn B-trees | index **prefix** rule |
| `Sort` node in `EXPLAIN` | `SORT` stage in `explain()` |

## One line to remember
A compound index helps only queries/sorts that use a **prefix** of it, in the same directions or all reversed — so field order matters.

---
← [Single Field Indexes](07-single-field-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Multikey Indexes](09-multikey-indexes.md) →
