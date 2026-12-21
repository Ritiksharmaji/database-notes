# All positional operator $[]
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The **all positional operator `$[]`** updates **every element** of an array, in every matched document.

Key points:
- It changes **all** elements of the named array.
- Works with arrays of **embedded documents** and with **nested arrays**.
- Changes values **in place**, without replacing the whole array.
- Use it when positions are unknown and **every** element must change.

## Syntax
```javascript
// no-run
{ <update operator>: { "<array>.$[]": <value> } }
```

## Examples: all numbers, a field in every document, with a filter, nested arrays
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", points: [10, 20, 30],
    articles: [{ lang: "Java", tArticles: 40 }, { lang: "Go", tArticles: 25 }],
    marks: [{ firstsemester: [78, 85] }, { firstsemester: [60, 92] }] },
  { _id: 2, name: "Ravi", points: [100, 5],
    articles: [{ lang: "C", tArticles: 30 }],
    marks: [{ firstsemester: [80, 81] }] }
]);
const show = (f) => db.contributors.find({}, { _id: 0, name: 1, [f]: 1 }).sort({ name: 1 }).toArray();

// 1) add 5 to every element of "points"
db.contributors.updateMany({}, { $inc: { "points.$[]": 5 } });
printjson(show("points"));
// result: [ { name: 'Asha', points: [ 15, 25, 35 ] }, { name: 'Ravi', points: [ 105, 10 ] } ]

// 2) subtract 10 from tArticles in every element of "articles"
db.contributors.updateMany({}, { $inc: { "articles.$[].tArticles": -10 } });
printjson(db.contributors.find({}, { _id: 0, "articles.tArticles": 1 }).sort({ name: 1 }).toArray());
// result: [ { articles: [ { tArticles: 30 }, { tArticles: 15 } ] }, { articles: [ { tArticles: 20 } ] } ]

// 3) only in documents whose points do NOT contain 105, add 20 to every point
db.contributors.updateMany({ points: { $nin: [105] } }, { $inc: { "points.$[]": 20 } });
printjson(show("points"));
// result: [ { name: 'Asha', points: [ 35, 45, 55 ] }, { name: 'Ravi', points: [ 105, 10 ] } ]

// 4) nested arrays: $[] for the outer array, $[m] + arrayFilters for the inner one:
//    add 3 to every first-semester mark that is <= 80
db.contributors.updateMany({},
  { $inc: { "marks.$[].firstsemester.$[m]": 3 } },
  { arrayFilters: [{ m: { $lte: 80 } }] }
);
printjson(show("marks"));
// result: [ { name: 'Asha', marks: [ { firstsemester: [ 81, 85 ] }, { firstsemester: [ 63, 92 ] } ] },
//           { name: 'Ravi', marks: [ { firstsemester: [ 83, 81 ] } ] } ]
```

## Usage notes
- Updates **all** elements of an array in one operation, also **nested** arrays.
- Good for bulk changes on **embedded documents** and multi-level arrays.
- **Upsert**: if the update may insert, the filter must have an **exact equality match on the array field**; otherwise the upsert fails.
- Old tutorials use `update()` / `findAndModify()`; today use **`updateOne()` / `updateMany()`**.

---
← [Positional operator $](45-positional-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [Filtered positional $[<identifier>] with arrayFilters (my addition)](47-filtered-positional-identifier-with-arrayfilters.md) →
