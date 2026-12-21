# The pipeline picture
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

Before the details, here is the main idea in one diagram. Documents flow from the collection through the **stages** in order. Each stage gets the **output of the stage before it**.

```
  collection: orders (many documents)
        |
        v
 +--------------+   keeps only matching docs        (like SQL WHERE)
 |   $match     |
 +--------------+
        |
        v
 +--------------+   one output doc per group key    (like SQL GROUP BY)
 |   $group     |   + accumulators: $sum, $avg ...
 +--------------+
        |
        v
 +--------------+   filter the groups               (like SQL HAVING)
 |   $match     |
 +--------------+
        |
        v
 +--------------+   order the groups                (like SQL ORDER BY)
 |   $sort      |
 +--------------+
        |
        v
 +--------------+   keep the first N                (like SQL LIMIT)
 |   $limit     |
 +--------------+
        |
        v
   result cursor  --> sent to the application
   (or saved with $out / $merge as the LAST stage)
```

## SQL ↔ aggregation stages (my addition)
| SQL clause | Aggregation stage | Note |
|---|---|---|
| `WHERE` | `$match` (before `$group`) | uses normal query operators like `$gt`, `$in` |
| `GROUP BY` | `$group` | the group key goes in `_id` |
| `COUNT(*)`, `SUM()`, `AVG()`, `MIN()`, `MAX()` | `$sum: 1`, `$sum`, `$avg`, `$min`, `$max` inside `$group` | called **accumulators** |
| `HAVING` | `$match` **after** `$group` | filters on the computed fields |
| `ORDER BY` | `$sort` | `1` = ascending, `-1` = descending |
| `LIMIT` / `OFFSET` | `$limit` / `$skip` | |
| `SELECT col1, col2` / `AS` | `$project`, `$addFields`, `$set` | also computes new fields |
| `JOIN` (`LEFT OUTER JOIN`) | `$lookup` | matches come back as an **array** |
| `SELECT DISTINCT` | `$group` with only `_id`, or `distinct()` | |
| `CREATE TABLE ... AS SELECT` | `$out` | replaces the target collection |
| `INSERT ... ON CONFLICT DO UPDATE` / `MERGE` | `$merge` | upsert results into a collection |
| window functions `OVER (...)` | `$setWindowFields` | running totals, ranks |

## One line to remember
A pipeline is a list of stages; each stage takes documents in and passes documents out to the next one.

---
[Section overview](README.md) · [Quick view](notes.md) | [Aggregation in MongoDB](02-aggregation-in-mongodb.md) →
