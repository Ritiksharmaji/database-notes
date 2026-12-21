# $and (AND operator)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$and`** joins conditions so that a document must match **all** of them.

Key points:
- It returns documents that match **every** condition.
- It is useful for **precise, complex** filters.
- All conditions are checked together; speed depends on **query planning** and **index** use.
- It can be **explicit** (`$and`) or **implicit** (just list the conditions with commas).
- The explicit form is **needed** in some cases: when you repeat the **same field** or the **same operator** (like two `$or`), because a JavaScript object cannot hold the same key twice.

## Syntax
```javascript
// no-run
{ $and: [ { <expression1> }, { <expression2> }, ..., { <expressionN> } ] }   // explicit
{ <expression1>, <expression2>, ..., <expressionN> }                         // implicit
```

## When to use it
- To filter documents that must meet **several criteria at the same time**.
- To build **complex queries** where every condition must be true.
- To combine conditions on the **same field**, or with **different operators**.

## Examples
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", joiningYear: 2018, personal: { state: "Kerala", age: 25 } },
  { _id: 2, name: "Ravi",  branch: "ECE", joiningYear: 2017, personal: { state: "Punjab", age: 31 } },
  { _id: 3, name: "Neha",  branch: "CSE", joiningYear: 2017, personal: { state: "Kerala", age: 28 } },
  { _id: 4, name: "Karan", joiningYear: 2019, personal: { state: "Goa", age: 25 } }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) match values: branch CSE AND joined 2018 (explicit and implicit)
printjson(names({ $and: [{ branch: "CSE" }, { joiningYear: 2018 }] }));   // result: [ 'Asha' ]
printjson(names({ branch: "CSE", joiningYear: 2018 }));                   // result: [ 'Asha' ]

// 2) many conditions on the SAME field: branch equals CSE AND branch exists
printjson(names({ $and: [{ branch: { $eq: "CSE" } }, { branch: { $exists: true } }] }));
// result: [ 'Asha', 'Neha' ]
printjson(names({ branch: { $eq: "CSE", $exists: true } }));             // short form, same result
// result: [ 'Asha', 'Neha' ]

// 3) the SAME operator twice: two $or groups must both be true
printjson(names({
  $and: [
    { $or: [{ branch: "ECE" }, { joiningYear: 2017 }] },
    { $or: [{ "personal.state": "Kerala" }, { "personal.age": 25 }] }
  ]
}));
// result: [ 'Neha' ]
// Ravi passes group 1 but not group 2. Asha/Karan pass group 2 but not group 1.
```

Why example 3 needs `$and` (my addition): `{ $or: [...], $or: [...] }` has the key `$or` twice. JavaScript keeps only the **last** one, so the first group would silently disappear.

## Advantages
- **Precise filtering** — only documents that pass every condition come back.
- **Better performance** — more conditions narrow the result early (especially with indexes).
- **Complex logic** — works with `$or`, `$gt`, `$lt`, `$in` and others.

---
← [Logical query operators (overview)](13-logical-query-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [$or (OR operator)](15-or.md) →
