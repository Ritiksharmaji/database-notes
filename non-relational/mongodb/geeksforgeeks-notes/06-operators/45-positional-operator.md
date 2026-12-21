# Positional operator $
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The **positional operator `$`** updates the **first array element that matched the query**, without knowing its index.

Key points:
- It targets the **first** element that matched the filter.
- You do **not** need to calculate the index.
- It works with arrays of **embedded documents**.
- The update is **atomic** and **in place**.

## Syntax
```javascript
// no-run
db.collection.updateOne(
  { <array>: <condition>, ... },          // the array MUST be in the filter
  { <update operator>: { "<array>.$": <value> } }
)
```
- The **array field must appear in the filter** — that is how `$` knows which element.
- It changes **only the first** matched element.
- Do **not** use it with **upsert**: if an insert happens, `$` has no match and could be taken as a literal field name.
- Old tutorials show it with `update()` and `findAndModify()`; today use **`updateOne()` / `updateMany()` / `findOneAndUpdate()`**.

## Examples: array of values, array of documents, $elemMatch
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["C", "Java", "Go", "Java"],
    articles: [{ language: "Java", tArticles: 40, pArticles: 20 }, { language: "C#", tArticles: 60, pArticles: 25 }] },
  { _id: 2, name: "Ravi",
    articles: [{ language: "Go", tArticles: 15, pArticles: 10 }, { language: "Rust", tArticles: 70, pArticles: 45 },
               { language: "C", tArticles: 50, pArticles: 35 }] }
]);

// 1) change the FIRST "Java" to "Python" (the second "Java" stays)
db.contributors.updateOne({ name: "Asha", language: "Java" }, { $set: { "language.$": "Python" } });
printjson(db.contributors.findOne({ name: "Asha" }).language);
// result: [ 'C', 'Python', 'Go', 'Java' ]

// 2) update a field of the matched embedded document
db.contributors.updateOne({ name: "Asha", "articles.language": "C#" }, { $set: { "articles.$.tArticles": 100 } });
printjson(db.contributors.findOne({ name: "Asha" }).articles[1]);
// result: { language: 'C#', tArticles: 100, pArticles: 25 }

// 3) $elemMatch picks the element; $ updates the FIRST one where pArticles > 30
db.contributors.updateOne(
  { name: "Ravi", articles: { $elemMatch: { pArticles: { $gt: 30 } } } },
  { $set: { "articles.$.tArticles": 250 } }
);
printjson(db.contributors.findOne({ name: "Ravi" }).articles.map(a => a.tArticles));
// result: [ 15, 250, 50 ]     <- Rust (45) was first; C (35) also matched but was not changed
```

Deliberate error (my addition): the array is not in the filter.
```javascript
// no-run
db.contributors.updateOne({ name: "Asha" }, { $set: { "language.$": "Kotlin" } })
// MongoServerError: Plan executor error during update :: caused by :: The positional operator did not
// find the match needed from the query.
```

---
← [$pullAll](44-pullall.md) | [Section overview](README.md) · [Quick view](notes.md) | [All positional operator $[]](46-all-positional-operator.md) →
