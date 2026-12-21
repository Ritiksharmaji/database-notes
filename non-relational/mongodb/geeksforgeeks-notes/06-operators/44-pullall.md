# $pullAll
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$pullAll`** removes **all occurrences** of the **listed values** from an array.

Key points:
- It matches **exact values** (no conditions). `$pull` takes conditions; `$pullAll` takes a list of values.
- Works only on array fields, in updates.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` (older: `findAndModify()`).

## Syntax
```javascript
// no-run
{ $pullAll: { <field1>: [ <value1>, <value2>, ... ], ... } }
```
The value **must be an array** of the elements to remove.

Note: every matching value is removed; the order of the list does not matter, because matching is by value.

## Examples: top-level array, embedded array
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "C#", "Go", "Python", "Java"] },
  { _id: 2, name: "Ravi", personal: { semesterMarks: [71, 88, 72, 71, 90] } }
]);

// 1) remove Java, C# and Python (both copies of Java go)
db.contributors.updateOne({ name: "Asha" }, { $pullAll: { language: ["Java", "C#", "Python"] } });
printjson(db.contributors.findOne({ name: "Asha" }).language);
// result: [ 'Go' ]

// 2) remove 71 and 72 from an embedded array
db.contributors.updateOne({ name: "Ravi" }, { $pullAll: { "personal.semesterMarks": [71, 72] } });
printjson(db.contributors.findOne({ name: "Ravi" }).personal.semesterMarks);
// result: [ 88, 90 ]
```

| `$pull` | `$pullAll` (my addition) |
|---|---|
| `{ $pull: { a: { $in: [1, 2] } } }` | `{ $pullAll: { a: [1, 2] } }` |
| takes a value **or a condition** | takes a **list of exact values** |

---
← [$pull](43-pull.md) | [Section overview](README.md) · [Quick view](notes.md) | [Positional operator $](45-positional-operator.md) →
