# $nor (NOR operator)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$nor`** returns documents that match **none** of the given conditions. It is the **opposite of `$or`**.

Key points:
- **Logical NOR** — a document matches only if it **fails every** condition.
- **Inverse of `$or`** — any document that matches even one condition is excluded.
- Takes an **array of expressions**.
- Great for **exclusion filters** — remove several unwanted cases in one query.
- Works with other operators: `$gt`, `$lt`, `$in`, `$regex` …
- **Missing fields** — a document without the field can still match, because the condition is not true for it.
- **Index use** — speed depends on which fields in the conditions are indexed.

## Syntax
```javascript
// no-run
{ $nor: [ { <expression1> }, { <expression2> }, ..., { <expressionN> } ] }
```
Each expression is a condition the document must **not** satisfy.

## Examples: values, embedded fields, arrays
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  salary: 3000, branch: "CSE", personal: { age: 24, state: "Kerala" }, language: ["Java", "C"] },
  { _id: 2, name: "Ravi",  salary: 2500, branch: "ECE", personal: { age: 29, state: "Goa" },    language: ["Go"] },
  { _id: 3, name: "Neha",  salary: 2800, branch: "ME",  personal: { age: 26, state: "Punjab" }, language: ["C++"] },
  { _id: 4, name: "Karan",               branch: "CSE",                                         language: ["Python"] }
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary is not 3000 AND branch is not ECE
printjson(names({ $nor: [{ salary: 3000 }, { branch: "ECE" }] }));
// result: [ 'Neha', 'Karan' ]          <- Karan has no salary: "salary is 3000" is false for him

// 2) embedded: age is not 24 AND state is not Goa
printjson(names({ $nor: [{ "personal.age": 24 }, { "personal.state": "Goa" }] }));
// result: [ 'Neha', 'Karan' ]

// 3) array: knows neither Java nor C++
printjson(names({ $nor: [{ language: { $in: ["Java", "C++"] } }] }));
// result: [ 'Ravi', 'Karan' ]
```

## When to use $nor
- To **exclude** documents that match any of several conditions.
- To apply **NOT** to a whole group of combined expressions.
- To filter out records that fail all the given criteria.
- To exclude **categories or statuses** (e.g. not "cancelled" and not "refunded").
- To ignore certain **flags or values** across different fields.
- For **complex exclusion logic**.

## Advantages
- **Flexible filtering** — handles complex negative conditions, more than a single `$not` can.
- **Exclusion logic** — removes documents that match any condition in the list.
- **Complex queries** — combine with `$eq`, `$gt`, `$lt`, `$in` and others.

## $not vs $nor vs $ne (my addition)
| Operator | Works on | Example | Missing field matches? |
|---|---|---|---|
| `$ne` | one field, one value | `{ city: { $ne: "Pune" } }` | yes |
| `$not` | one field, one operator expression | `{ marks: { $not: { $gt: 50 } } }` | yes |
| `$nor` | many conditions, many fields | `{ $nor: [ {a: 1}, {b: {$gt: 5}} ] }` | yes |

One line to remember: **`$and` = all, `$or` = at least one, `$nor` = none, `$not` = flip one condition — and the negative ones also match missing fields.**

---

# Part 3 — Arithmetic expression operators

All arithmetic operators in this part are **aggregation expressions**. They **calculate** values in stages like `$project`, `$addFields` and `$group`. They do **not** change stored data. (To change stored numbers, see `$inc` and `$mul` in Part 4.)

---
← [$not (NOT operator)](16-not.md) | [Section overview](README.md) · [Quick view](notes.md) | [$add](18-add.md) →
