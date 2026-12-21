# $not (NOT operator)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$not`** reverses (negates) **one condition** on **one field**. It returns documents that do **not** match the expression.

Key points:
- It flips the logic of **another operator** — it cannot stand alone.
- Usually paired with `$gt`, `$eq`, `$in`, `$ne`, `$regex` and similar.
- It returns documents where the condition is **not met**, **including documents where the field is missing**.
- With a **regular expression**, it excludes values that match a pattern.

## Syntax
```javascript
// no-run
{ field: { $not: { <operator-expression> } } }
```

| Part | Meaning |
|---|---|
| `field` | the field the condition is on |
| `<operator-expression>` | the condition to reverse, e.g. `{ $gt: 2000 }`, `{ $in: [...] }`, or a regex `/^A/` |

## Examples: value, embedded field, array, regex
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha",  salary: 3000, personal: { age: 24 }, language: ["Java", "C"] },
  { _id: 2, name: "Ravi",  salary: 1800, personal: { age: 30 }, language: ["Perl"] },
  { _id: 3, name: "Neha",  salary: 2000, personal: { age: 24 }, language: ["Go", "Rust"] },
  { _id: 4, name: "Karan",                                      language: ["Python"] }   // no salary, no personal
]);
const names = (filter) => db.contributors.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// 1) salary NOT greater than 2000
printjson(names({ salary: { $not: { $gt: 2000 } } }));
// result: [ 'Ravi', 'Neha', 'Karan' ]    <- Karan has no salary, so he matches too
// (my addition) compare with $lte, which needs the field to exist:
printjson(names({ salary: { $lte: 2000 } }));
// result: [ 'Ravi', 'Neha' ]

// 2) embedded field: age NOT equal to 24
printjson(names({ "personal.age": { $not: { $eq: 24 } } }));
// result: [ 'Ravi', 'Karan' ]

// 3) array: language is neither Java nor Perl (no element is in the list)
printjson(names({ language: { $not: { $in: ["Java", "Perl"] } } }));
// result: [ 'Neha', 'Karan' ]

// 4) regex: name does NOT start with K
printjson(names({ name: { $not: /^K/ } }));
// result: [ 'Asha', 'Ravi', 'Neha' ]
```

Deliberate error (my addition): `$not` needs an operator expression or a regex, not a plain value.
```javascript
// no-run
db.contributors.find({ salary: { $not: 2000 } })
// MongoServerError: $not argument must be a regex or an object
```
Use `$ne` for "not equal to one value".

## Behaviour with different data types
- **Arrays** — the negation is applied to the array as a whole: the document matches only if **no element** satisfies the inner condition.
- **null / missing fields** — a document matches if the field is **missing**, or if its value does not satisfy the condition.
- So results with arrays and missing fields can be **surprising**. Add `$exists: true` if you want to skip missing fields.

## Best practices
- **Always pair** `$not` with another operator (`$gt`, `$lt`, `$eq`, `$in`, `$regex` …) so it is clear what is negated.
- **Test performance**, especially with `$regex` or complex filters — negations often cannot use indexes well.
- **Keep it simple** — avoid deeply nested `$not` conditions.

---
← [$or (OR operator)](15-or.md) | [Section overview](README.md) · [Quick view](notes.md) | [$nor (NOR operator)](17-nor.md) →
