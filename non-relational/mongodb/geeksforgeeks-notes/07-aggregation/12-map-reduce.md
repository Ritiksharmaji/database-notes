# Map-Reduce
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

**Map-Reduce** is an **old** way to aggregate in MongoDB. It is now **replaced by the aggregation pipeline** and is **deprecated** (since 5.0).

The idea:
- It processes large data sets to aggregate them.
- **map** function: runs once per document and calls **`emit(key, value)`**.
- **reduce** function: gets **one key and an array of all values** emitted for that key, and combines them into one value.
- The result is written into a **new collection** (or returned inline).
- You write your own logic in JavaScript: sum, max, average, anything.

```
 documents          map()                 group by key            reduce()
 {sec:A, m:80} --> emit("A", 80) --\
 {sec:A, m:90} --> emit("A", 90) ---+--> "A": [80, 90]    --> "A": 90
 {sec:B, m:99} --> emit("B", 99) ---+--> "B": [99, 70]    --> "B": 99
 {sec:B, m:70} --> emit("B", 70) --/
```

## Syntax
```javascript
// no-run
db.collection.mapReduce(
  mapFunction,            // function () { emit(key, value); }
  reduceFunction,         // function (key, values) { return result; }
  {
    query: <filter>,      // optional: only these documents are mapped
    out: "<collection>"   // where to store the result ({ inline: 1 } = return it)
  }
)
```

| Part | Meaning |
|---|---|
| **map** | calls `emit(key, value)`. The key works like **GROUP BY** in SQL. Inside it, `this` is the current document |
| **reduce** | receives `(key, values)` and returns one combined value (sum, max, average...) |
| **query** | filters the input documents first |
| **out** | the output collection name, or `{ inline: 1 }` |

## Does it still work in MongoDB 9.0?
I checked on **MongoDB 9.0.4** with mongosh 2.14 (my addition):
- `db.collection.mapReduce()` **still runs**, but mongosh prints a warning:
  `DeprecationWarning: Collection.mapReduce() is deprecated. Use an aggregation instead.`
- The server-side JavaScript **does not have `Array.max`**. Old examples that use it fail. **`Array.sum`** and **`Array.avg`** still exist.

```javascript
// no-run
// Deliberate error: Array.max does not exist in MongoDB 9.0's server JavaScript.
db.marks.mapReduce(
  function () { emit(this.sec, this.marks); },
  function (key, values) { return Array.max(values); },
  { out: "max_marks" }
);
// MongoServerError: Executor error during MapReduce command on namespace: ...marks ::
//   caused by :: Failed to invoke JS function :: ... 'Array.max is not a function' ...
```

So in the runnable examples below I use plain JavaScript `Math.max`.

## Steps: highest marks per section
Sample data:

| _id | sec | marks |
|---|---|---|
| 1 | A | 80 |
| 2 | A | 90 |
| 3 | B | 99 |
| 4 | B | 70 |
| 5 | C | 90 |

1. **Map**: emit `sec` as the key and `marks` as the value.
2. **Reduce**: return the biggest value.
3. **Run** `mapReduce` with `out` = a new collection.
4. **Read** the new collection with `find()`.

```javascript
db.marks.drop();
db.max_marks.drop();
db.marks.insertMany([
  { _id: 1, sec: "A", marks: 80 }, { _id: 2, sec: "A", marks: 90 },
  { _id: 3, sec: "B", marks: 99 }, { _id: 4, sec: "B", marks: 70 },
  { _id: 5, sec: "C", marks: 90 }
]);

// Step 1: map
const mapFn = function () { emit(this.sec, this.marks); };
// Step 2: reduce
const reduceFn = function (key, values) { return Math.max.apply(null, values); };
// Step 3: run (deprecated: mongosh prints a DeprecationWarning)
printjson(db.marks.mapReduce(mapFn, reduceFn, { out: "max_marks" }));
// result: { result: 'max_marks', ok: 1 }
// Step 4: read the output; each document is { _id: <key>, value: <reduced value> }
printjson(db.max_marks.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 'A', value: 90 }, { _id: 'B', value: 99 }, { _id: 'C', value: 90 } ]
```

The **modern replacement** is one `$group`:

```javascript
db.marks.drop();
db.marks.insertMany([
  { _id: 1, sec: "A", marks: 80 }, { _id: 2, sec: "A", marks: 90 },
  { _id: 3, sec: "B", marks: 99 }, { _id: 4, sec: "B", marks: 70 },
  { _id: 5, sec: "C", marks: 90 }
]);

printjson(db.marks.aggregate([
  { $group: { _id: "$sec", value: { $max: "$marks" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 'A', value: 90 }, { _id: 'B', value: 99 }, { _id: 'C', value: 90 } ]
```

## Examples on an `employee` collection
| _id | name | age | rank |
|---|---|---|---|
| 1 | Asha | 25 | 3 |
| 2 | Ravi | 25 | 5 |
| 3 | Neha | 30 | 2 |
| 4 | Karan | 30 | 4 |
| 5 | Meera | 30 | 6 |
| 6 | Arjun | 35 | 1 |

### Example 1: sum of ranks per age
Map emits `age` → `rank`; reduce uses `Array.sum`.

```javascript
db.employee.drop();
db.rank_sum.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

db.employee.mapReduce(
  function () { emit(this.age, this.rank); },
  function (key, values) { return Array.sum(values); },
  { out: "rank_sum" }
);
printjson(db.rank_sum.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 8 }, { _id: 30, value: 12 }, { _id: 35, value: 1 } ]
```

Age 35 has only **one** value. MongoDB does **not call reduce** for a key with a single value; it stores the value as it is. (my addition)

### Example 2: average rank per age
Same map; reduce uses `Array.avg`. I also add a **`query`** to skip rank 6.

```javascript
db.employee.drop();
db.rank_avg.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

db.employee.mapReduce(
  function () { emit(this.age, this.rank); },
  function (key, values) { return Array.avg(values); },
  { query: { rank: { $lt: 6 } }, out: "rank_avg" }
);
printjson(db.rank_avg.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 4 }, { _id: 30, value: 3 }, { _id: 35, value: 1 } ]
```

**Careful (my addition):** averaging inside `reduce` is **only safe for small data**. MongoDB may call `reduce` **several times** for the same key (re-reduce), feeding earlier averages back in, and an "average of averages" is wrong. The correct pattern emits `{ sum, count }` and divides in a `finalize` function. The pipeline's `$avg` has no such trap.

Pipeline replacements for both examples:

```javascript
db.employee.drop();
db.employee.insertMany([
  { _id: 1, name: "Asha",  age: 25, rank: 3 }, { _id: 2, name: "Ravi",  age: 25, rank: 5 },
  { _id: 3, name: "Neha",  age: 30, rank: 2 }, { _id: 4, name: "Karan", age: 30, rank: 4 },
  { _id: 5, name: "Meera", age: 30, rank: 6 }, { _id: 6, name: "Arjun", age: 35, rank: 1 }
]);

// Example 1 -> $group + $sum
printjson(db.employee.aggregate([
  { $group: { _id: "$age", value: { $sum: "$rank" } } },
  { $sort: { _id: 1 } }
]).toArray());
// result: [ { _id: 25, value: 8 }, { _id: 30, value: 12 }, { _id: 35, value: 1 } ]

// Example 2 -> $match (the query) + $group + $avg, saved like "out" with $out
db.employee.aggregate([
  { $match: { rank: { $lt: 6 } } },
  { $group: { _id: "$age", value: { $avg: "$rank" } } },
  { $out: "rank_avg_pipeline" }
]);
printjson(db.rank_avg_pipeline.find().sort({ _id: 1 }).toArray());
// result: [ { _id: 25, value: 4 }, { _id: 30, value: 3 }, { _id: 35, value: 1 } ]
db.rank_avg_pipeline.drop();
```

## Map-Reduce → pipeline mapping (my addition)
| Map-Reduce part | Pipeline equivalent |
|---|---|
| `query` | `$match` |
| `map` + `emit(key, value)` | `$group: { _id: <key>, ... }` (plus `$project`/`$unwind` to shape values) |
| `reduce` | accumulators: `$sum`, `$avg`, `$max`, `$push`, or `$accumulator` for custom JS |
| `finalize` | `$project` / `$addFields` after `$group` |
| `sort`, `limit` | `$sort`, `$limit` before `$group` |
| `out: "coll"` | `$out` or `$merge` |
| `out: { inline: 1 }` | just read the cursor |

## When people used Map-Reduce (the old reasons)
- **Large data sets**, when the old pipeline was too slow or limited.
- **Complex logic** that was hard to write as pipeline stages.
- **Custom JavaScript** transformations.
- It was claimed to be **faster** for some large sum / average / max jobs.

Today these reasons are mostly gone (my addition): the pipeline is faster (no JavaScript), it can spill to disk, and `$function` / `$accumulator` allow custom JS when really needed.

## Limitations
- For **simple** aggregations (sum, count, average) the pipeline is **more efficient**.
- Map-Reduce has **more overhead** (JavaScript, extra collections) and is **slower** for simple queries.
- It is **deprecated**: new code should not use it. (my addition)

## One line to remember
Map-Reduce = `emit` in map + combine in reduce; it still runs in 9.0 but is deprecated, so write a `$group` pipeline instead.

---
← [$first](11-first.md) | [Section overview](README.md) · [Quick view](notes.md) | [Extra Stages (my addition)](13-extra-stages.md) →
