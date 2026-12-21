# MongoDB Operators — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 6. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable mongosh examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [The three kinds of operators](01-the-three-kinds-of-operators.md) | Query operators select, update operators change, expression operators compute. |
| 02 | [Comparison operators (overview)](02-comparison-query-operators.md) | Exact match, many values or a range: `$eq $ne $in $nin $gt $gte $lt $lte`. |
| 03 | [$eq](03-eq.md) | Field is exactly equal to the value (same as `{ f: v }`). |
| 04 | [$ne](04-ne.md) | Not equal — and it **also matches a missing field**. |
| 05 | [$gt](05-gt.md) | Strictly greater than a threshold. |
| 06 | [$gte](06-gte.md) | Greater than **or equal**: the limit itself matches. |
| 07 | [$lt](07-lt.md) | Strictly less than a threshold. |
| 08 | [$lte](08-lte.md) | Less than or equal; `$gte` + `$lte` = inclusive range (SQL `BETWEEN`). |
| 09 | [$in and $nin](09-in-and-nin.md) | Equals any one of a list / none of a list (`$nin` also matches missing). |
| 10 | [$exists and $type](10-exists-and-type.md) | Field present or not; field has a given BSON type. |
| 11 | [$regex](11-regex.md) | Pattern match on strings, like a stronger SQL `LIKE`. |
| 12 | [$cmp](12-cmp.md) | Expression: compares two values and gives `-1`, `0` or `1`. |
| 13 | [Logical operators (overview)](13-logical-query-operators.md) | Combine conditions: `$and`, `$or`, `$not`, `$nor`. |
| 14 | [$and](14-and.md) | All conditions must match; implicit with commas, explicit when keys repeat. |
| 15 | [$or](15-or.md) | At least one condition in the array must match. |
| 16 | [$not](16-not.md) | Flips one operator on one field; also matches a missing field. |
| 17 | [$nor](17-nor.md) | Matches only documents that fail **every** condition. |
| 18 | [$add](18-add.md) | Adds numbers; number + date adds milliseconds. |
| 19 | [$subtract](19-subtract.md) | First minus second; date − date gives milliseconds. |
| 20 | [$multiply](20-multiply.md) | Multiplies two or more numbers inside a pipeline. |
| 21 | [$divide](21-divide.md) | `[dividend, divisor]`; first divided by second. |
| 22 | [$abs](22-abs.md) | Absolute value: negatives become positive. |
| 23 | [$floor](23-floor.md) | Rounds **down**: `7.9 → 7`, `-2.1 → -3`. |
| 24 | [Field update operators (overview)](24-field-update-operators.md) | Change only some fields, atomically per document. |
| 25 | [$currentDate](25-currentdate.md) | Sets a field to the server's current Date (or Timestamp). |
| 26 | [$setOnInsert](26-setoninsert.md) | Sets fields only when an upsert **inserts** a new document. |
| 27 | [$max](27-max.md) | Updates only if the new value is **bigger** (high-water mark). |
| 28 | [$min](28-min.md) | Updates only if the new value is **smaller** (low-water mark). |
| 29 | [$inc](29-inc.md) | Atomic add/subtract on a number; creates the field if missing. |
| 30 | [$mul](30-mul.md) | Multiplies the **stored** number in place. |
| 31 | [$rename](31-rename.md) | Renames a field; the value stays. |
| 32 | [$set and $unset](32-set-and-unset.md) | Set a field (create if missing) / remove a field. |
| 33 | [$isArray](33-isarray.md) | Expression: `true` if the value is an array. |
| 34 | [$size](34-size.md) | Expression: array length; errors on a non-array. |
| 35 | [$arrayElemAt](35-arrayelemat.md) | Element at an index; `-1` is the last one. |
| 36 | [$concatArrays](36-concatarrays.md) | Joins several arrays into one, keeping order. |
| 37 | [$reverseArray](37-reversearray.md) | Returns the array in reverse order. |
| 38 | [$elemMatch](38-elemmatch.md) | **One** array element must satisfy all conditions together. |
| 39 | [$all](39-all.md) | Array contains all listed values, in any order. |
| 40 | [$push](40-push.md) | Appends to an array; `$each`, `$position`, `$slice`, `$sort` modifiers. |
| 41 | [$addToSet](41-addtoset.md) | Appends only if the value is not already there. |
| 42 | [$pop](42-pop.md) | Removes the first (`-1`) or last (`1`) element. |
| 43 | [$pull](43-pull.md) | Removes every element matching a value or condition. |
| 44 | [$pullAll](44-pullall.md) | Removes every occurrence of the listed exact values. |
| 45 | [Positional $](45-positional-operator.md) | Updates the **first** element that matched the query. |
| 46 | [All positional $[]](46-all-positional-operator.md) | Updates **every** element of the array. |
| 47 | [Filtered $[id] + arrayFilters](47-filtered-positional-identifier-with-arrayfilters.md) | Updates every element that passes a condition. |
| 48 | [$concat](48-concat.md) | Joins strings; `null` if any part is null or missing. |
| 49 | [$strcasecmp](49-strcasecmp.md) | Case-insensitive string compare: `-1`, `0`, `1`. |
| 50 | [$toUpper](50-toupper.md) | Uppercase; null/missing gives `""`. |
| 51 | [$toLower](51-tolower.md) | Lowercase; handy to normalise text. |
| 52 | [$substrCP](52-substrcp.md) | Substring counted in characters (code points), safe for Unicode. |

## Where the `$` sits

```
db.students.updateMany(
    { marks: { $lt: 40 } },          <-- QUERY operator   { field: { $op: v } }
    { $inc: { marks: 5 } }           <-- UPDATE operator  { $op: { field: v } }
)
db.students.aggregate([
    { $project: { total: { $add: ["$marks", "$bonus"] } } }   <-- EXPRESSION { $op: [...] }
])
```

## Syntax cheat sheet (mongosh)

```javascript
// no-run  (templates)
// --- query operators (in a filter) ---
{ age: { $gte: 18, $lte: 60 } }               // range
{ city: { $in: ["Pune", "Delhi"] } }          // any of a list
{ email: { $exists: true, $type: "string" } }
{ name: { $regex: /^a/i } }
{ $or: [ { age: { $lt: 18 } }, { vip: true } ] }
{ marks: { $not: { $gt: 40 } } }
{ exams: { $elemMatch: { subject: "maths", marks: { $gte: 90 } } } }
{ tags: { $all: ["db", "nosql"] } }
{ $expr: { $gt: [ { $size: "$tags" }, 2 ] } } // expression inside a filter

// --- update operators (second argument) ---
{ $set: { city: "Pune" }, $unset: { tempFlag: "" } }
{ $inc: { stock: -1 }, $mul: { price: 1.1 }, $rename: { "nm": "name" } }
{ $max: { best: 95 }, $min: { lowestPrice: 199 }, $currentDate: { updatedAt: true } }
{ $setOnInsert: { createdAt: new Date() } }            // with { upsert: true }
{ $push: { log: { $each: [a, b], $slice: -10 } } }     // keep last 10
{ $addToSet: { clubs: "chess" }, $pop: { queue: -1 } }
{ $pull: { scores: { $lt: 40 } }, $pullAll: { tags: ["x", "y"] } }
{ $set: { "exams.$.passed": false } }                   // first matched element
{ $set: { "exams.$[].checked": true } }                 // every element
{ $set: { "exams.$[e].passed": false } }, { arrayFilters: [ { "e.marks": { $lt: 40 } } ] }

// --- expression operators (inside a pipeline stage) ---
{ $add: ["$a", "$b"] }   { $subtract: ["$end", "$start"] }   { $divide: ["$x", "$y"] }
{ $arrayElemAt: ["$items", -1] }   { $concatArrays: ["$a", "$b"] }   { $isArray: "$f" }
{ $concat: ["$first", " ", "$last"] }   { $substrCP: ["$name", 0, 3] }   { $toUpper: "$code" }
```

## Look-alikes: which one do I need?

| Need | Use | Not |
|---|---|---|
| change a stored number | `$inc`, `$mul` (update) | `$add`, `$multiply` (only compute) |
| array length in a filter | `{ f: { $size: 3 } }` or `$expr` + `$size` | — |
| one element meets all conditions | `$elemMatch` | plain dot notation |
| array has all of these values | `$all` | `$in` (any one of them) |
| remove by condition | `$pull` | `$pullAll` (exact values only) |
| add without duplicates | `$addToSet` | `$push` |
| update first / all / some elements | `$` / `$[]` / `$[id]` + `arrayFilters` | — |
| repeat the same field in one filter | explicit `$and` | implicit commas (keys clash) |

## Traps to remember

- **Negative operators match missing fields:** `$ne`, `$nin`, `$not` and `$nor` all return documents where the field does not exist. Add `$exists: true` if you do not want them.
- **`$not` needs an operator** after it; it cannot stand alone.
- **`$push` of an array without `$each`** adds the whole array as one nested element.
- **`$size` (expression) errors on a non-array**; check with `$isArray` first.
- **`$concat` returns `null`** if any part is null or missing; wrap parts in `$ifNull`.
- **`$toUpper` / `$toLower` return `""`** for null or missing input, not `null`.
- **`$mul` and `$inc` need numbers**; a string field causes an error.
- **`$setOnInsert` does nothing** unless the update is an upsert that inserts.
- **`$substrCP` counts characters**, not bytes, so Hindi or emoji text is not cut in half.

### One line to remember
**Look at where the `$` sits: inside a field in a filter it is a query operator, at the top of an update it is an update operator, and inside a pipeline with `"$field"` arguments it is an expression that only calculates.**

### Practice questions
1. You want to give every student a 10% raise in their stored `stipend`. Which operator do you use, `$multiply` or `$mul`? Why?
<details><summary>Answer</summary>

`$mul`, inside `updateMany({}, { $mul: { stipend: 1.1 } })`. `$mul` is an **update** operator and changes the stored value. `$multiply` is an **aggregation expression**; it only calculates a value in a pipeline and does not change the document (unless you use it inside an update-with-pipeline, `[{ $set: { stipend: { $multiply: ["$stipend", 1.1] } } }]`).
</details>

2. Collection `orders` has documents `{ status: "paid" }`, `{ status: "cancelled" }` and `{ }` (no status). What does each filter return: (a) `{ status: { $ne: "cancelled" } }`, (b) `{ status: { $nin: ["cancelled", "refunded"] } }`, (c) `{ $nor: [ { status: "cancelled" } ] }`?
<details><summary>Answer</summary>

All three return **two** documents: the `"paid"` one **and** the one with no status. Negative operators (`$ne`, `$nin`, `$nor`, `$not`) also match documents where the field is **missing**. Add `status: { $exists: true }` to skip them.
</details>

3. A document has `exams: [ { subject: "maths", marks: 35 }, { subject: "art", marks: 30 } ]`. What is the difference between `{ $set: { "exams.$.passed": false } }` (with filter `{ "exams.marks": { $lt: 40 } }`), `{ $set: { "exams.$[].passed": false } }` and `{ $set: { "exams.$[e].passed": false } }` with `arrayFilters: [ { "e.marks": { $lt: 40 } } ]`?
<details><summary>Answer</summary>

- `$` updates only the **first** element that matched the query — here only maths.
- `$[]` updates **every** element, with no condition — both maths and art (it would also change passing exams).
- `$[e]` updates **every element that passes the array filter** — here both, because both are below 40; an exam with 75 would be left alone.
</details>

4. Why does `{ $concat: ["$first", " ", "$middle", " ", "$last"] }` give `null` for some people, and how do you fix it? And what does `$toUpper` return for a missing field?
<details><summary>Answer</summary>

`$concat` returns `null` if **any** argument is `null` or missing — people without a `middle` field get `null`. Fix it with `{ $ifNull: ["$middle", ""] }` (or a placeholder). `$toUpper` (and `$toLower`) return an **empty string `""`** for `null` or missing input, not `null`.
</details>
