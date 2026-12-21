# Filtered positional $[<identifier>] with arrayFilters (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The `$[]` page shows one nested example with `$[m]`. This part explains the idea fully (my addition).

**`$[<identifier>]`** updates **only the elements that match a condition**, and it updates **all** of them (not only the first, like `$`).
- `<identifier>` is a name you choose, starting with a **lowercase letter** (`$[low]`, `$[e]`).
- The condition goes in the **third argument**: `{ arrayFilters: [ { <identifier>: <condition> } ] }`.
- For arrays of documents, write the condition with the field: `{ "e.marks": { $lt: 40 } }`.

| Placeholder | Updates |
|---|---|
| `$` | the **first** element that matched the **query** |
| `$[]` | **all** elements |
| `$[x]` + `arrayFilters` | **all** elements that match the **filter for x** |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", exams: [{ subject: "maths", marks: 35 }, { subject: "art", marks: 80 }, { subject: "music", marks: 38 }] },
  { _id: 2, name: "Ravi", exams: [{ subject: "maths", marks: 90 }] }
]);
// grace marks: +5 for every exam below 40, and mark it
db.students.updateMany({},
  { $inc: { "exams.$[low].marks": 5 }, $set: { "exams.$[low].grace": true } },
  { arrayFilters: [{ "low.marks": { $lt: 40 } }] }
);
printjson(db.students.findOne({ _id: 1 }).exams);
// result: [ { subject: 'maths', marks: 40, grace: true }, { subject: 'art', marks: 80 },
//           { subject: 'music', marks: 43, grace: true } ]
printjson(db.students.findOne({ _id: 2 }).exams);
// result: [ { subject: 'maths', marks: 90 } ]
```

One line to remember: **`$push`/`$addToSet` add, `$pop`/`$pull`/`$pullAll` remove; `$` changes the first match, `$[]` all elements, `$[x]` the elements that pass `arrayFilters`.**

---

# Part 8 — String expression operators

All operators in this part are **aggregation expressions**. They return a new string (or number) and do **not** change stored data.

---
← [All positional operator $[]](46-all-positional-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [$concat](48-concat.md) →
