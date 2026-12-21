# MongoDB Exercises, Interview Questions and Cheat Sheet — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 12. Notes are in my own words.

A one-page summary of this section for revision. The exercises (with runnable answers), the interview questions and the full cheat sheet are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Part 1: Exercises](01-part-1-exercises.md) | 30 hands-on exercises in three levels, each with a hidden runnable answer. |
| 02 | [Part 2: Interview questions](02-part-2-interview-questions.md) | 40 short Q&As from basics to replication, sharding and security. |
| 03 | [Part 3: Cheat sheet](03-part-3-cheat-sheet.md) | One-page reference of mongosh, CRUD, operators, stages, indexes and SQL mapping. |

## What the section contains

| Part | Level / group | Covers |
|---|---|---|
| Exercises 1–10 | Easy | insert and count, filter/project/sort/limit, `$in`/`$nin`, AND + OR, `$set`/`$inc`/`$mul`, deletes, upsert counter, null vs missing, regex |
| Exercises 11–20 | Medium | array queries, `$elemMatch`, `$push`/`$addToSet`/`$pull`, positional `$`, `arrayFilters`, `$match → $group → $sort`, `$unwind`, dates by month, `$cond`/`$switch` |
| Exercises 21–30 | Hard | `$lookup` (basic, anti-join, pipeline), `$facet`/`$bucket`, top N per group, `explain()`, ESR + covered query, unique index, `$jsonSchema`, money transfer transaction |
| Questions A–B (1–13) | Basics, CRUD | BSON, `_id`, 16 MB limit, upsert, projection, pagination |
| Questions C–D (14–24) | Indexes, aggregation | index types, ESR, covered and TTL, slow queries, pipeline, `$lookup`, map-reduce |
| Questions E (25–29) | Data modeling | embed vs reference, unbounded arrays, patterns, validation, capped collections |
| Questions F–G (30–40) | Cluster, ops | replica sets, read/write concern, sharding, ACID, WiredTiger, backup, security, change streams |

## Topic map: where to revise each idea

| Idea | Main section |
|---|---|
| CRUD methods, null vs missing | section 05 CRUD |
| query / update / array operators | section 06 Operators |
| pipeline stages, `$lookup`, `$group` | section 07 Aggregation |
| index types, `explain()`, ESR | section 08 Indexing |
| transactions, modeling, `$jsonSchema` | section 09 Transactions and modeling |
| replica sets, sharding, concerns | section 10 Replication and sharding |
| auth and roles | section 11 Security |

## Operators by group (from the cheat sheet)

| Kind | Group | Operators |
|---|---|---|
| query | comparison | `$eq $ne $gt $gte $lt $lte $in $nin` |
| query | logical / element | `$and $or $nor $not` / `$exists $type` |
| query | evaluation / array / geo | `$regex $expr $text` / `$all $elemMatch $size` / `$near $geoWithin` |
| update | field | `$set $unset $inc $mul $rename $min $max $currentDate $setOnInsert` |
| update | array | `$push $addToSet $pop $pull $pullAll`, positional `$ $[] $[id]` |
| stage | shape / filter / group | `$project $set $unset` / `$match` / `$group` |
| stage | order / join / save | `$sort $skip $limit` / `$lookup $unwind` / `$out $merge` |

## Relational vs MongoDB in one table

| | Relational | MongoDB |
|---|---|---|
| unit | row in a table | document in a collection |
| schema | fixed, set first | flexible, optional validation |
| related data | separate tables + JOIN | often embedded; `$lookup` when needed |
| scaling | mostly vertical | horizontal via sharding |
| transactions | always | single-document atomic; multi-document since 4.0 |

## The 10 most important points to revise

1. **16 MB** is the max document size; bigger files go to **GridFS**.
2. **`insertMany` is ordered** by default; `{ ordered: false }` keeps going after errors.
3. **`updateOne` changes fields** with operators; **`replaceOne` swaps the whole document** (except `_id`); **upsert** inserts when nothing matches.
4. **Projection:** do not mix include (1) and exclude (0), except for `_id`.
5. **Pagination:** `skip` gets slow for big values; prefer keyset paging on `_id`.
6. **Indexes** speed reads but cost disk, RAM and write time; order compound keys **E → S → R**; a **covered query** reads 0 documents.
7. **`$match` early** in a pipeline — only a leading `$match`/`$sort` can use an index; `$lookup` is a left outer join that returns an array.
8. **Embed** what is read together and bounded; **reference** what is shared or grows without limit.
9. **Replica set** = primary + secondaries + elections; **read preference** = which member, **read concern** = how committed, **write concern** = how many confirm (`"majority"` default since 5.0).
10. **Single-document writes are atomic**; multi-document transactions exist since 4.0 / 4.2, need a replica set and abort after 60 seconds by default.

### One line to remember
Practise CRUD → operators → arrays → aggregation → `$lookup` → indexes with `explain()`, and in interviews always connect your answer to a **trade-off** (embed vs reference, index speed vs write cost, ranged vs hashed).

**Practice question 1:** Your query `find({ status: "paid" }).sort({ createdAt: -1 })` shows a `SORT` stage in `explain()`. Which index removes it?
<details><summary>Answer</summary>

`db.orders.createIndex({ status: 1, createdAt: -1 })`. Equality field (`status`) first, then the sort field. The index already holds the documents in the right order, so no in-memory sort is needed.
</details>

**Practice question 2:** Why does `{ "tests.subject": "math", "tests.score": { $gt: 90 } }` return too many documents?
<details><summary>Answer</summary>

Each condition can be satisfied by a **different** array element. Use `{ tests: { $elemMatch: { subject: "math", score: { $gt: 90 } } } }` so both apply to the same element.
</details>

**Practice question 3:** What is the MongoDB version of `SELECT city, COUNT(*) FROM users GROUP BY city HAVING COUNT(*) > 10`?
<details><summary>Answer</summary>

```javascript
// no-run
db.users.aggregate([
  { $group: { _id: "$city", n: { $sum: 1 } } },
  { $match: { n: { $gt: 10 } } }
])
```
A `$match` **after** `$group` acts as `HAVING`.
</details>
