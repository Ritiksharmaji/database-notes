# Comparison query operators (overview)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**Comparison query operators** filter documents by comparing a field with a value. They can match an **exact value** or a **range** of values. They work with **numbers, strings and dates**.

Main ideas:
1. **Exact match** — `$eq` keeps equal values; `$ne` keeps values that are *not* equal.
2. **Many values** — `$in` keeps values that are in a list; `$nin` keeps values that are *not* in the list.
3. **Range** — `$gt`, `$gte`, `$lt`, `$lte` keep values above or below a limit.
4. **Many types** — the same operators work on numbers, strings (alphabetical order) and dates (time order).
5. **Better filtering** — the more exactly you filter, the fewer documents come back, and the query is faster and more accurate.

| Operator | Meaning | Math sign |
|---|---|---|
| `$eq` | equal to | `=` |
| `$ne` | not equal to | `≠` |
| `$gt` | greater than | `>` |
| `$gte` | greater than or equal to | `≥` |
| `$lt` | less than | `<` |
| `$lte` | less than or equal to | `≤` |
| `$in` | equal to **any** value in a list | `∈` |
| `$nin` | equal to **none** of the values in a list | `∉` |

All eight have the same shape: `{ <field>: { <$operator>: <value> } }`.

## All eight on one small collection
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  branch: "CSE", stipend: 60000, joiningYear: 2022 },
  { _id: 2, name: "Ravi",  branch: "ECE", stipend: 48000, joiningYear: 2023 },
  { _id: 3, name: "Neha",  branch: "CSE", stipend: 52000, joiningYear: 2024 },
  { _id: 4, name: "Karan", branch: "ME",  stipend: 45000, joiningYear: 2023 }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

printjson(names({ name: { $nin: ["Asha", "Karan"] } }));   // name is NOT Asha or Karan
// result: [ 'Ravi', 'Neha' ]
printjson(names({ name: { $in: ["Asha", "Karan"] } }));    // name is Asha OR Karan
// result: [ 'Asha', 'Karan' ]
printjson(names({ stipend: { $lt: 50000 } }));             // stipend below 50000
// result: [ 'Ravi', 'Karan' ]
printjson(names({ branch: { $eq: "CSE" } }));              // branch is CSE
// result: [ 'Asha', 'Neha' ]
printjson(names({ branch: { $ne: "CSE" } }));              // branch is not CSE
// result: [ 'Ravi', 'Karan' ]
printjson(names({ stipend: { $gt: 50000 } }));             // stipend above 50000
// result: [ 'Asha', 'Neha' ]
printjson(names({ joiningYear: { $gte: 2023 } }));         // joined in 2023 or later
// result: [ 'Ravi', 'Neha', 'Karan' ]
printjson(names({ joiningYear: { $lte: 2023 } }));         // joined in 2023 or earlier
// result: [ 'Asha', 'Ravi', 'Karan' ]
```

---
← [The three kinds of operators (read this first)](01-the-three-kinds-of-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [$eq (equal to)](03-eq.md) →
