# $pull
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$pull`** removes **all** array elements that **match a value or a condition**.

Key points:
- It removes **every** matching element, not just the first.
- It works on arrays inside **embedded documents**.
- If nothing matches, the array stays the same (no error).
- Errors can still happen if the field is not an array or the condition is wrong.

## Syntax
```javascript
// no-run
{ $pull: { <field1>: <value | condition>, <field2>: <value | condition>, ... } }
```
- `<field>` — the array to remove from.
- `<value | condition>` — an exact value, or a query condition like `{ $in: [...] }`, `{ $gte: 6 }`, a regex.

## Examples: one value, many values, a condition (regex), array of documents
```javascript
db.contributors.drop();
db.contributors.insertMany([
  { _id: 1, name: "Asha", skills: ["Java", "SQL", "Python", "Go"] },
  { _id: 2, name: "Ravi", skills: ["JavaScript", "Java", "HTML", "React"] },
  { _id: 3, name: "Neha", skills: ["Python", "Excel", "R"] }
]);
const skills = () => db.contributors.find({}, { _id: 0, name: 1, skills: 1 }).sort({ _id: 1 }).toArray();

// 1) remove "Java" from everyone who has it
db.contributors.updateMany({ skills: "Java" }, { $pull: { skills: "Java" } });
// 2) remove "JavaScript" and "Python" with $in
db.contributors.updateMany(
  { skills: { $in: ["JavaScript", "Python"] } },
  { $pull: { skills: { $in: ["JavaScript", "Python"] } } }
);
printjson(skills());
// result: [ { name: 'Asha', skills: [ 'SQL', 'Go' ] },
//           { name: 'Ravi', skills: [ 'HTML', 'React' ] },
//           { name: 'Neha', skills: [ 'Excel', 'R' ] } ]

// 3) condition: remove skills with 1 to 4 characters (regex ^.{1,4}$)
db.contributors.updateMany({}, { $pull: { skills: { $regex: "^.{1,4}$" } } });
printjson(skills());
// result: [ { name: 'Asha', skills: [] }, { name: 'Ravi', skills: [ 'React' ] },
//           { name: 'Neha', skills: [ 'Excel' ] } ]

// 4) (my addition) array of documents: remove every exam with marks below 40
db.students.drop();
db.students.insertOne({ _id: 1, name: "Karan",
  exams: [{ subject: "maths", marks: 35 }, { subject: "art", marks: 80 }, { subject: "music", marks: 20 }] });
db.students.updateOne({ _id: 1 }, { $pull: { exams: { marks: { $lt: 40 } } } });
printjson(db.students.findOne({ _id: 1 }).exams);
// result: [ { subject: 'art', marks: 80 } ]
```

## When to use $pull
- **Clean up** data: remove specific elements.
- Remove elements that match a **condition** (also embedded documents).
- Remove **exact values** or documents with given field values.
- Use with `updateOne()`, `updateMany()`, `findOneAndUpdate()` (older: `findAndModify()`).

---
← [$pop](42-pop.md) | [Section overview](README.md) · [Quick view](notes.md) | [$pullAll](44-pullall.md) →
