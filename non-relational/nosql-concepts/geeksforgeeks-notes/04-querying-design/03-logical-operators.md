# Logical Operators
> Part of **NoSQL Querying and Design** (GeeksforGeeks NoSQL tutorial, section 4). Notes are in my own words.

Logical operators **combine** or **negate** conditions.

| Operator | Returns documents that ... | SQL (my addition) |
|---|---|---|
| **`$and`** | match **all** the listed conditions | `WHERE a AND b` |
| **`$or`** | match **at least one** listed condition | `WHERE a OR b` |
| **`$not`** | do **not** match a condition. It is written **inside a field** | `WHERE NOT (...)` |
| **`$in`** | have a field value equal to **any value in a list** | `WHERE city IN (...)` |
| **`$nin`** | have a field value equal to **none of the values** in a list | `WHERE city NOT IN (...)` |

Strictly, MongoDB calls `$in` and `$nin` **comparison** operators, and it also has a fourth logical operator, **`$nor`** (none of the conditions is true). (my addition)

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 22, city: "Pune",   status: "Active" },
  { _id: 2, name: "Ravi",  age: 25, city: "Delhi",  status: "Inactive" },
  { _id: 3, name: "Neha",  age: 25, city: "Delhi",  status: "Active" },
  { _id: 4, name: "Karan", age: 28, city: "Mumbai", status: "Active" }
]);

// $and: city is Delhi AND age is 25
printjson(db.students.find({ $and: [ { city: "Delhi" }, { age: 25 } ] }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// $or: city is Pune OR city is Mumbai
printjson(db.students.find({ $or: [ { city: "Pune" }, { city: "Mumbai" } ] }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

// $in: city is any of the list
printjson(db.students.find({ city: { $in: [ "Pune", "Mumbai" ] } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 4, name: 'Karan' } ]

// $nin: city is none of the list
printjson(db.students.find({ city: { $nin: [ "Pune", "Mumbai" ] } }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 3, name: 'Neha' } ]

// $not: wraps another operator expression (or a regex)
printjson(db.students.find({ status: { $not: { $eq: "Inactive" } } }, { name: 1 }).toArray());
// result: [ { _id: 1, name: 'Asha' }, { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

printjson(db.students.find({ name: { $not: /^[AN]/ } }, { name: 1 }).toArray());
// result: [ { _id: 2, name: 'Ravi' }, { _id: 4, name: 'Karan' } ]

// $nor (my addition): neither Delhi nor age 22
printjson(db.students.find({ $nor: [ { city: "Delhi" }, { age: 22 } ] }, { name: 1 }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]
```

## Warning: `$not` needs an operator or a regex
The page shows `$not` with a plain string, like `{ status: { $not: "Inactive" } }`. MongoDB rejects that. I ran it on MongoDB 9.0:

```javascript
// no-run
db.students.find({ status: { $not: "Inactive" } })
// MongoServerError: $not argument must be a regex or an object
```

Use `{ $not: { $eq: "Inactive" } }` or simply `{ $ne: "Inactive" }`. A small difference: `$ne` and `$not` **also return documents that have no `status` field at all**. (my addition)

## One line to remember
`$and` = all, `$or` = any, `$nor` = none; `$in` / `$nin` test one field against a list; `$not` wraps another operator, never a plain value.

---
← [Filtering Operators](02-filtering-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [Conditional Operators](04-conditional-operators.md) →
