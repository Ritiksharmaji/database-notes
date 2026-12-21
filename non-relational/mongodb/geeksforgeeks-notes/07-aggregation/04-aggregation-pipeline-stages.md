# Aggregation Pipeline Stages
> Part of **Aggregation** (GeeksforGeeks MongoDB tutorial, section 7). Notes are in my own words.

The pipeline is a **multi-stage** framework:
- Data moves through the stages in the **order you write them**.
- Each stage does **one job**: filter, group, sort or transform.
- The output of one stage is the input of the next.
- So complex processing is broken into **small, simple steps**.
- The most common stages are `$match`, `$group`, `$sort`, `$project` and `$limit`.

## Syntax
```javascript
// no-run
db.<collection_name>.aggregate(pipeline, options)

db.<collection_name>.aggregate([
  { <stage1> },
  { <stage2> },
  ...
])
```

| Part | Meaning |
|---|---|
| `db.<collection_name>` | the collection to read from |
| `.aggregate()` | starts the aggregation |
| `pipeline` | an **array** of stages; each stage is one `{ }` document |
| `options` | optional settings, for example `{ allowDiskUse: true }`, `{ collation: ... }`, `{ maxTimeMS: 5000 }` (example options are my addition) |

The stages run **one after another**, in array order.

## Sample data for this topic
All examples below use this `staff` collection (one block per example, so each block re-creates it).

| _id | name.first | name.last | salary | skills | address.phone.type |
|---|---|---|---|---|---|
| 1 | Asha | Rao | 52000 | Java, SQL | mobile |
| 2 | Ravi | Kumar | 61000 | Python | home |
| 3 | Neha | Shah | 45000 | Java, Go, SQL | mobile |
| 4 | Karan | Mehta | 78000 | (empty array) | mobile |
| 5 | Meera | Iyer | 58000 | Python, SQL | home |

## 1. `$addFields`
Adds **new fields** to each document. The output has **all the old fields plus the new ones**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha",  last: "Rao" },   salary: 52000 },
  { _id: 2, name: { first: "Ravi",  last: "Kumar" }, salary: 61000 }
]);

printjson(db.staff.aggregate([
  { $addFields: { isActive: true } }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' }, salary: 52000, isActive: true },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' }, salary: 61000, isActive: true } ]
```

The collection itself is **not changed**. Only the pipeline output has the new field. (my addition — a common confusion)

## 2. `$set`
`$set` (added in **MongoDB 4.2**) is another name (**alias**) for `$addFields`. It adds new fields or **overwrites** existing ones. You may not use it to change `_id` to a new value in a way that breaks the document (in an **update** pipeline, `_id` cannot be changed at all).

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha",  last: "Rao" },   salary: 52000 },
  { _id: 2, name: { first: "Ravi",  last: "Kumar" }, salary: 61000 }
]);

printjson(db.staff.aggregate([
  { $set: { company: "Orbit Labs", salary: { $add: ["$salary", 1000] } } }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' }, salary: 53000, company: 'Orbit Labs' },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' }, salary: 62000, company: 'Orbit Labs' } ]
```

`salary` already existed, so it was **overwritten**; `company` was new, so it was **added**.

## 3. `$unset`
Removes fields from the output (added in **MongoDB 4.2**). Use **dot notation** for a field inside an embedded document.

Two forms:
```javascript
// no-run
{ $unset: "<field>" }                      // one field
{ $unset: [ "<field1>", "<field2>", ... ] } // several fields
```

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" }, salary: 52000,
    address: { city: "Pune",  phone: { type: "mobile", no: "98000" } } },
  { _id: 2, name: { first: "Ravi", last: "Kumar" }, salary: 61000,
    address: { city: "Delhi", phone: { type: "home",   no: "11000" } } }
]);

// one embedded field
printjson(db.staff.aggregate([
  { $unset: "address.phone.type" },
  { $project: { _id: 1, address: 1 } }
]).toArray());
// result:
// [ { _id: 1, address: { city: 'Pune', phone: { no: '98000' } } },
//   { _id: 2, address: { city: 'Delhi', phone: { no: '11000' } } } ]

// several fields
printjson(db.staff.aggregate([
  { $unset: ["salary", "address"] }
]).toArray());
// result:
// [ { _id: 1, name: { first: 'Asha', last: 'Rao' } },
//   { _id: 2, name: { first: 'Ravi', last: 'Kumar' } } ]
```

## 4. `$project`
`$project` decides the **shape** of each output document. It can **include** fields, **exclude** `_id`, **add** new computed fields, or **replace** the value of a field.

| Specification | Meaning |
|---|---|
| `field: 1` or `true` | include this field |
| `_id: 0` or `false` | hide `_id` (it is shown by default) |
| `field: <expression>` | add a new field, or replace the value |
| `field: 0` or `false` | exclude this field. If you exclude any field other than `_id`, you **cannot** include or compute other fields in the same `$project` |

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },   salary: 52000, skills: ["Java", "SQL"] },
  { _id: 2, name: { first: "Ravi", last: "Kumar" }, salary: 61000, skills: ["Python"] }
]);

printjson(db.staff.aggregate([
  { $project: { _id: 0, "name.first": 1, "name.last": 1, salary: 1 } }
]).toArray());
// result:
// [ { name: { first: 'Asha', last: 'Rao' }, salary: 52000 },
//   { name: { first: 'Ravi', last: 'Kumar' }, salary: 61000 } ]
```

Mixing **include** and **exclude** (other than `_id`) is an error:

```javascript
// no-run
// Deliberate error, run by hand on MongoDB 9.0:
db.staff.aggregate([ { $project: { salary: 1, skills: 0 } } ]);
// MongoServerError: Invalid $project :: caused by :: Cannot do exclusion on field skills in inclusion projection
```

## 5. `$count`
Counts the documents that reach this stage and returns **one document** with that count in a field **you name**.

```javascript
// no-run
{ $count: "<output_field_name>" }
```

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Asha" },  salary: 52000 },
  { _id: 2, name: { first: "Ravi" },  salary: 61000 },
  { _id: 3, name: { first: "Neha" },  salary: 45000 },
  { _id: 4, name: { first: "Karan" }, salary: 78000 },
  { _id: 5, name: { first: "Meera" }, salary: 58000 }
]);

printjson(db.staff.aggregate([ { $count: "staff_count" } ]).toArray());
// result: [ { staff_count: 5 } ]

// count only after a filter
printjson(db.staff.aggregate([
  { $match: { salary: { $gte: 55000 } } },
  { $count: "well_paid" }
]).toArray());
// result: [ { well_paid: 3 } ]

// the single-purpose method returns just a number, with no field name
print(db.staff.countDocuments({}));
// result: 5
```

## 6. `$unwind`
`$unwind` **opens up an array**: it outputs **one document per array element**. Each output document is a copy of the original, but the array field holds **one element** instead of the whole array.

- If the field is **not an array** (a plain value), it is treated like an array with one element.
- If the field is **missing**, `null` or an **empty array**, the document is **dropped** — unless `preserveNullAndEmptyArrays: true`.

Options (full form):

| Option | Meaning |
|---|---|
| `path` | the array field, with `$` in front, e.g. `"$skills"` |
| `includeArrayIndex` | name of a new field that stores the element's **position** (0, 1, 2…). For a non-array value it is `null` |
| `preserveNullAndEmptyArrays` | `true` = keep documents whose array is missing, `null` or empty. Default `false` |

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha",  skills: ["Java", "SQL"] },
  { _id: 2, name: "Ravi",  skills: ["Python"] },
  { _id: 3, name: "Neha",  skills: ["Java", "Go", "SQL"] },
  { _id: 4, name: "Karan", skills: [] },
  { _id: 5, name: "Meera", skills: "Python" }      // not an array
]);

// short form; skip the first 3 docs first, like a mini page
printjson(db.staff.aggregate([
  { $sort: { _id: 1 } },
  { $skip: 3 },
  { $unwind: "$skills" }
]).toArray());
// result: Karan (empty array) is dropped; Meera's plain value counts as one element
// [ { _id: 5, name: 'Meera', skills: 'Python' } ]

// full form with both options
printjson(db.staff.aggregate([
  { $match: { _id: { $in: [1, 4, 5] } } },
  { $sort: { _id: 1 } },
  { $unwind: { path: "$skills", includeArrayIndex: "pos", preserveNullAndEmptyArrays: true } }
]).toArray());
// result:
// [ { _id: 1, name: 'Asha', skills: 'Java', pos: Long('0') },
//   { _id: 1, name: 'Asha', skills: 'SQL', pos: Long('1') },
//   { _id: 4, name: 'Karan', pos: null },
//   { _id: 5, name: 'Meera', skills: 'Python', pos: null } ]
```

Notes on the output:
- Asha's two skills became **two documents**, with positions 0 and 1 (stored as 64-bit `Long`).
- Karan was **kept** because of `preserveNullAndEmptyArrays: true`; his `skills` field is gone.
- Meera's `skills` is a plain string, so `pos` is `null`.

## 7. `$limit`
Passes only the **first N** documents to the next stage. N must be a **positive 64-bit integer**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan" }, { _id: 5, name: "Meera" }
]);

printjson(db.staff.aggregate([
  { $limit: 2 },
  { $count: "staff_count" }
]).toArray());
// result: [ { staff_count: 2 } ]
```

## 8. `$sort`
Orders documents by one or more fields. `1` = ascending, `-1` = descending. With several fields, the sort goes **left to right**: the second field is only used when the first field is equal (a **tie**).

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: { first: "Neha" },  dept: "IT" },
  { _id: 2, name: { first: "Asha" },  dept: "HR" },
  { _id: 3, name: { first: "Ravi" },  dept: "IT" },
  { _id: 4, name: { first: "Karan" }, dept: "HR" }
]);

// ascending by first name
printjson(db.staff.aggregate([
  { $sort: { "name.first": 1 } },
  { $project: { _id: 0, n: "$name.first" } }
]).toArray());
// result: [ { n: 'Asha' }, { n: 'Karan' }, { n: 'Neha' }, { n: 'Ravi' } ]

// descending by first name
printjson(db.staff.aggregate([
  { $sort: { "name.first": -1 } },
  { $project: { _id: 0, n: "$name.first" } }
]).toArray());
// result: [ { n: 'Ravi' }, { n: 'Neha' }, { n: 'Karan' }, { n: 'Asha' } ]

// two keys: dept ascending, then name descending inside each dept
printjson(db.staff.aggregate([
  { $sort: { dept: 1, "name.first": -1 } },
  { $project: { _id: 0, dept: 1, n: "$name.first" } }
]).toArray());
// result:
// [ { dept: 'HR', n: 'Karan' }, { dept: 'HR', n: 'Asha' },
//   { dept: 'IT', n: 'Ravi' },  { dept: 'IT', n: 'Neha' } ]
```

A `$sort` can have **at most 32 keys**. With 33 keys, MongoDB 9.0 says: `too many compound keys`.

## 9. `$sortByCount`
Groups by an expression, **counts** each group, and **sorts by the count, highest first**. It is a short form of:

```javascript
// no-run
{ $group: { _id: <expression>, count: { $sum: 1 } } },
{ $sort: { count: -1 } }
```

Example: how many people have each skill. `$unwind` first, so that each skill is its own document.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha",  skills: ["Java", "SQL"] },
  { _id: 2, name: "Ravi",  skills: ["Python"] },
  { _id: 3, name: "Neha",  skills: ["Java", "Go", "SQL"] },
  { _id: 4, name: "Karan", skills: [] },
  { _id: 5, name: "Meera", skills: ["Python", "SQL"] }
]);

printjson(db.staff.aggregate([
  { $unwind: "$skills" },
  { $sortByCount: "$skills" },
  { $sort: { count: -1, _id: 1 } }   // (my addition) break ties by name for a stable order
]).toArray());
// result:
// [ { _id: 'SQL', count: 3 }, { _id: 'Java', count: 2 },
//   { _id: 'Python', count: 2 }, { _id: 'Go', count: 1 } ]
```

## 10. `$skip`
Skips the first N documents and passes **the rest** on. N is a **positive 64-bit integer**.

```javascript
db.staff.drop();
db.staff.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan" }, { _id: 5, name: "Meera" }
]);

printjson(db.staff.aggregate([
  { $sort: { _id: 1 } },
  { $skip: 3 }
]).toArray());
// result: [ { _id: 4, name: 'Karan' }, { _id: 5, name: 'Meera' } ]
```

## Stage summary
| Stage | Changes the number of documents? | Changes the shape? |
|---|---|---|
| `$addFields` / `$set` | no | yes (adds/overwrites) |
| `$unset` | no | yes (removes) |
| `$project` | no | yes |
| `$count` | yes → 1 document | yes |
| `$unwind` | yes → more (or fewer) | yes |
| `$limit`, `$skip` | yes → fewer | no |
| `$sort` | no | no (only the order) |
| `$sortByCount` | yes → one per group | yes |

## One line to remember
`$set`/`$addFields`/`$unset`/`$project` change the **shape**; `$match`/`$limit`/`$skip`/`$unwind`/`$count` change the **number** of documents; `$sort` changes only the **order**.

---
← [Update with an Aggregation Pipeline](03-update-with-an-aggregation-pipeline.md) | [Section overview](README.md) · [Quick view](notes.md) | [$limit and Pipeline Limits](05-limit-and-pipeline-limits.md) →
