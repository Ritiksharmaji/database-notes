# Aggregation — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 7. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [The pipeline picture](01-the-pipeline-picture.md) | Documents flow through stages in order; each stage feeds the next. |
| 02 | [Aggregation in MongoDB](02-aggregation-in-mongodb.md) | Filter, reshape, group and calculate **on the server**, not in the app. |
| 03 | [Update with a pipeline](03-update-with-an-aggregation-pipeline.md) | Since 4.2 an update can be `[ { $set: ... } ]`, computed from the document's own fields. |
| 04 | [Pipeline stages](04-aggregation-pipeline-stages.md) | Tour of `$addFields`, `$set`, `$unset`, `$project`, `$count`, `$unwind`, `$sort`, `$skip` and more. |
| 05 | [$limit and pipeline limits](05-limit-and-pipeline-limits.md) | Cap documents for top-N and paging; plus the real limits (16 MB doc, 100 MB per stage). |
| 06 | [Aggregation commands](06-aggregation-commands.md) | `aggregate()`, `countDocuments()`, `distinct()` and the core stages with accumulators. |
| 07 | [$out](07-out.md) | Writes the result to a collection, **replacing** it; must be the last stage. |
| 08 | [count() method](08-count-method.md) | Deprecated; use `countDocuments()` or `estimatedDocumentCount()`. |
| 09 | [$group](09-group.md) | One output document per key, with accumulators like `$sum` and `$avg`. |
| 10 | [$lookup](10-lookup.md) | Left outer join to another collection; matches land in an array. |
| 11 | [$first](11-first.md) | Value from the first document of each group — sort before grouping. |
| 12 | [Map-Reduce](12-map-reduce.md) | Old `emit` + `reduce` style; deprecated since 5.0, use the pipeline. |
| 13 | [Extra stages](13-extra-stages.md) | `$unwind` patterns, `$facet`, `$bucket`, `$merge`, `$setWindowFields`. |
| 14 | [Mini project: sales analytics](14-mini-project-sales-analytics.md) | A shop report: revenue, top customers, running totals, a saved dashboard. |

## The pipeline

```
collection ──> $match ──> $unwind ──> $lookup ──> $group ──> $sort ──> $limit ──> $out / $merge
               (WHERE)    (array →    (JOIN)      (GROUP BY) (ORDER BY) (LIMIT)   (save)
                           docs)
```

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
db.orders.aggregate([
  { $match: { status: "paid" } },                       // filter early (can use indexes)
  { $unwind: "$items" },                                // one doc per array element
  { $lookup: { from: "products", localField: "items.product_id",
               foreignField: "_id", as: "product" } },  // join -> array
  { $group: { _id: "$customer_id",
              total: { $sum: "$amount" }, n: { $sum: 1 },
              avg: { $avg: "$amount" }, firstDate: { $first: "$date" } } },
  { $match: { total: { $gt: 1000 } } },                 // HAVING
  { $sort: { total: -1 } }, { $skip: 0 }, { $limit: 5 },
  { $project: { _id: 0, customer: "$_id", total: 1 } },
  { $merge: { into: "dashboard" } }                     // or { $out: "report" }
])

{ $group: { _id: null, grand: { $sum: "$amount" } } }   // grand total
{ $group: { _id: { city: "$city", year: "$year" } } }   // several keys
{ $sortByCount: "$category" }                           // count per value, sorted
{ $facet: { byCity: [...], byMonth: [...] } }           // several pipelines at once
{ $bucket: { groupBy: "$amount", boundaries: [0, 100, 500], default: "big" } }

db.c.updateMany({}, [ { $set: { salary: { $multiply: ["$salary", 1.1] } } } ])
db.c.countDocuments({ status: "paid" });  db.c.estimatedDocumentCount();  db.c.distinct("city")
```

## SQL ↔ aggregation

| SQL | Stage |
|---|---|
| `WHERE` | `$match` before `$group` |
| `GROUP BY` + `COUNT/SUM/AVG/MIN/MAX` | `$group` with accumulators |
| `HAVING` | `$match` after `$group` |
| `ORDER BY` / `LIMIT` / `OFFSET` | `$sort` / `$limit` / `$skip` |
| `SELECT col AS x` | `$project`, `$addFields` / `$set` |
| `LEFT OUTER JOIN` | `$lookup` |
| `CREATE TABLE ... AS SELECT` | `$out` |
| `MERGE` / upsert | `$merge` |
| window functions `OVER (...)` | `$setWindowFields` |

## Traps to remember

- **Put `$match` early** so less data flows on and indexes can help.
- **`$first` / `$last` depend on order:** add a `$sort` before `$group`.
- **`$lookup` always returns an array** (empty if no match); `$unwind` it to flatten.
- **`$out` replaces the whole target collection** and must be the last stage; use `$merge` to keep old data.
- **Update pipelines allow only a few stages:** `$set`/`$addFields`, `$project`, `$unset`, `$replaceRoot`/`$replaceWith` — not `$group`, `$sort`, `$lookup` or `$match`.
- **Limits:** each result document max 16 MB; each stage gets 100 MB of memory, then spills to disk (`allowDiskUse` on by default since 6.0).
- **`count()` and `mapReduce()` are deprecated**; use `countDocuments()` and the pipeline.

### One line to remember
Build a report in small stages: filter → unwind → join → group → sort → save.

## ===== Summary =====
| Need | Use |
|---|---|
| Quick count | `countDocuments(filter)` / `estimatedDocumentCount()` |
| Unique values | `distinct()` or `$group` with only `_id` |
| Filter | `$match` (early, to use indexes) |
| Group + totals | `$group` with `$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`, `$first`, `$last` |
| Shape fields | `$project`, `$addFields` / `$set`, `$unset` |
| Arrays → documents | `$unwind` |
| Order / page | `$sort`, `$skip`, `$limit` |
| Count per value, sorted | `$sortByCount` |
| Join | `$lookup` |
| Save result | `$out` (replace) / `$merge` (upsert) |
| Computed updates | `updateMany(filter, [ { $set: ... } ])` |
| Legacy | `mapReduce()` (deprecated) and `count()` (deprecated) |

### One line to remember
Aggregation is a pipeline of small stages — `$match` early, `$group` to summarise, `$sort`/`$limit` to rank, `$lookup` to join, `$out`/`$merge` to save — and it replaces both `count()` and `mapReduce()`.

### Practice questions
1. Write a pipeline that returns the **average salary per department**, only for departments with **more than 2 employees**, sorted by average salary (highest first). Which stage plays the role of SQL `HAVING`?

<details><summary>Answer</summary>

```javascript
// no-run
db.employees.aggregate([
  { $group: { _id: "$department", avgSalary: { $avg: "$salary" }, n: { $sum: 1 } } },
  { $match: { n: { $gt: 2 } } },          // HAVING: a $match AFTER $group
  { $sort: { avgSalary: -1 } }
]);
```
The second `$match`, placed **after** `$group`, is the `HAVING`. It filters on the computed field `n`.
</details>

2. You run `{ $group: { _id: "$grade", top: { $first: "$name" } } }` and get a different name each time the data is reloaded. Why, and how do you fix it?

<details><summary>Answer</summary>

`$first` returns the value from whichever document reaches the group **first**. Without a `$sort` stage before `$group`, that order is not defined. Fix: add `{ $sort: { grade: 1, score: -1 } }` (or whatever decides "first") before the `$group`, or use `$top` with its own `sortBy`.
</details>

3. What is the difference between `$out` and `$merge`? A nightly job adds yesterday's totals to a `daily_totals` collection that must keep all older days. Which one do you use?

<details><summary>Answer</summary>

`$out` **replaces** the whole target collection with the pipeline result. `$merge` **upserts** each result document into the target (by `_id` or the `on` field) and leaves other documents alone. For the nightly job, use **`$merge`** (e.g. `whenMatched: "replace", whenNotMatched: "insert"`), because `$out` would delete all the older days.
</details>

4. Old code uses `db.orders.count({ status: "paid" })` and a `mapReduce` that sums `amount` per `customer`. Rewrite both for MongoDB 9.0.

<details><summary>Answer</summary>

```javascript
// no-run
db.orders.countDocuments({ status: "paid" });

db.orders.aggregate([
  { $group: { _id: "$customer", value: { $sum: "$amount" } } }
]);
```
Both old methods still run in 9.0 but print deprecation warnings; `countDocuments()` and a `$group` pipeline are the supported replacements.
</details>
