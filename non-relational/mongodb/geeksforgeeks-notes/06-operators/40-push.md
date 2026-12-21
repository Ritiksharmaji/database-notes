# $push
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$push`** **adds** values to an array field.

Key behaviours:
- By default the value goes to the **end** of the array. With `$position` it can go to a **specific index**.
- If the array field **does not exist**, it is **created**.
- If you push an **array** without `$each`, the whole array is added as **one element** (a nested array).
- With **`$each`**, each value is added as a **separate** element.

## Syntax
```javascript
// no-run
{ $push: { <field>: <value>, ... } }                               // basic
{ $push: { <field>: { <modifier>: <value>, ... }, ... } }          // with modifiers
```
- `<field>` must be an array (or missing). Dot notation works for embedded arrays.
- `<value>` is the element to add.

## Modifiers
| Modifier | What it does | Needs `$each`? |
|---|---|---|
| `$each` | adds **many** values, each as its own element | – |
| `$position` | inserts at this index instead of the end | yes |
| `$sort` | sorts the array after adding | yes |
| `$slice` | keeps only the first N (or last N with a negative number) elements | yes |

## Order of processing
No matter in which order you write the modifiers, MongoDB always does:
1. **Insert** the new items (at `$position`, or at the end).
2. **Sort** the array (if `$sort` is given).
3. **Slice** the array (if `$slice` is given).
4. **Save** the result.

## Examples: one value, many values, embedded array, many modifiers
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "Python"] },
  { _id: 2, name: "Ravi", language: ["JavaScript"], personal: { semesterMarks: [78, 81] } }
]);
const langs = (n) => db.contributors.findOne({ name: n }).language;

// 1) push one value to the end
db.contributors.updateOne({ name: "Asha" }, { $push: { language: "C++" } });
printjson(langs("Asha"));   // result: [ 'Java', 'Python', 'C++' ]

// 2) push many values with $each
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: { $each: ["C", "Ruby", "Go"] } } });
printjson(langs("Ravi"));   // result: [ 'JavaScript', 'C', 'Ruby', 'Go' ]

// 3) push to an array inside an embedded document
db.contributors.updateOne({ name: "Ravi" }, { $push: { "personal.semesterMarks": { $each: [89, 76.4] } } });
printjson(db.contributors.findOne({ name: "Ravi" }).personal.semesterMarks);   // result: [ 78, 81, 89, 76.4 ]

// 4) many modifiers in one atomic update: add C and Go, sort A-Z, keep the first 4
db.contributors.updateOne({ name: "Asha" }, { $push: { language: { $each: ["C", "Go"], $sort: 1, $slice: 4 } } });
printjson(langs("Asha"));   // result: [ 'C', 'C++', 'Go', 'Java' ]   <- 'Python' was cut by $slice

// (my addition) $position: insert at the front
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: { $each: ["Rust"], $position: 0 } } });
printjson(langs("Ravi"));   // result: [ 'Rust', 'JavaScript', 'C', 'Ruby', 'Go' ]

// (my addition) pushing an array WITHOUT $each adds ONE nested element
db.contributors.updateOne({ name: "Ravi" }, { $push: { language: ["X", "Y"] } });
printjson(langs("Ravi"));   // result: [ 'Rust', 'JavaScript', 'C', 'Ruby', 'Go', [ 'X', 'Y' ] ]

// (my addition) the field does not exist yet -> it is created
db.contributors.updateOne({ name: "Asha" }, { $push: { badges: "first-pr" } });
printjson(db.contributors.findOne({ name: "Asha" }).badges);   // result: [ 'first-pr' ]
```

A common pattern (my addition): **keep only the last N items**, e.g. the 3 most recent logins: `{ $push: { logins: { $each: [newDate], $slice: -3 } } }`.

## When to use $push
- Add elements to the **end** of an array without replacing the document.
- **Start** an array automatically if it does not exist.
- Add **many** values with `$each`.
- Control **position and order** with `$position` and `$sort`, and **cap the size** with `$slice`.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` — atomic, in-place updates.

---
← [$all (my addition)](39-all.md) | [Section overview](README.md) · [Quick view](notes.md) | [$addToSet (my addition)](41-addtoset.md) →
