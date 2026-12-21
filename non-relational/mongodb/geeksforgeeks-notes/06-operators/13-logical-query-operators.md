# Logical query operators (overview)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**Logical query operators** join **several conditions** into one filter. With them you can write complex, precise searches.

Key points:
- They **combine** many conditions in one query.
- They allow **complex and conditional** searches ("this AND that", "this OR that", "NOT this").
- They make results more **precise**.
- They are used a lot for **advanced filtering and analysis**.

| Operator | Logic | Returns documents that… | Syntax |
|---|---|---|---|
| `$and` | AND | match **all** conditions | `{ $and: [ {c1}, {c2}, ... ] }` |
| `$or` | OR | match **at least one** condition | `{ $or: [ {c1}, {c2}, ... ] }` |
| `$nor` | NOT OR | match **none** of the conditions | `{ $nor: [ {c1}, {c2}, ... ] }` |
| `$not` | NOT | do **not** match one operator expression | `{ field: { $not: { <operator-expr> } } }` |

Note the shapes: `$and`, `$or`, `$nor` are **top-level** and take an **array**. `$not` sits **inside one field** and takes an **operator expression**.

## All four on one collection
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", joiningYear: 2018, salary: 3000 },
  { _id: 2, name: "Ravi",  branch: "ECE", joiningYear: 2017, salary: 1800 },
  { _id: 3, name: "Neha",  branch: "CSE", joiningYear: 2020, salary: 2500 }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// $and: branch is CSE AND joined in 2018
printjson(names({ $and: [{ branch: "CSE" }, { joiningYear: 2018 }] }));   // result: [ 'Asha' ]
// $nor: salary is NOT 3000 AND branch is NOT ECE
printjson(names({ $nor: [{ salary: 3000 }, { branch: "ECE" }] }));        // result: [ 'Neha' ]
// $or: branch is ECE OR joined in 2017... or 2020
printjson(names({ $or: [{ branch: "ECE" }, { joiningYear: 2020 }] }));    // result: [ 'Ravi', 'Neha' ]
// $not: salary is NOT greater than 2000
printjson(names({ salary: { $not: { $gt: 2000 } } }));                    // result: [ 'Ravi' ]
```

Old tutorials end queries with `.pretty()`. In mongosh, output is already pretty, so `.pretty()` is not needed (my addition).

---
← [$cmp (compare two values)](12-cmp.md) | [Section overview](README.md) · [Quick view](notes.md) | [$and (AND operator)](14-and.md) →
