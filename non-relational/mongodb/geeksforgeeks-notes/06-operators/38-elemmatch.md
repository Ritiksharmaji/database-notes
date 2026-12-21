# $elemMatch (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$elemMatch`** matches a document if **one single array element** satisfies **all** the given conditions together.

Why it is needed: without it, each condition can be satisfied by a **different** element.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", exams: [{ subject: "maths", marks: 92 }, { subject: "art", marks: 40 }] },
  { _id: 2, name: "Ravi", exams: [{ subject: "maths", marks: 55 }, { subject: "art", marks: 95 }] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);

// WITHOUT $elemMatch: "some exam is maths" AND "some exam has marks > 90" - can be different exams
printjson(names({ "exams.subject": "maths", "exams.marks": { $gt: 90 } }));
// result: [ 'Asha', 'Ravi' ]     <- Ravi matched: maths (55) + art (95)

// WITH $elemMatch: the SAME exam must be maths AND above 90
printjson(names({ exams: { $elemMatch: { subject: "maths", marks: { $gt: 90 } } } }));
// result: [ 'Asha' ]

// on an array of numbers: one element must be between 60 and 70
db.scores.drop();
db.scores.insertMany([{ _id: 1, s: [50, 75] }, { _id: 2, s: [65] }]);
printjson(db.scores.find({ s: { $gt: 60, $lt: 70 } }).toArray().map(d => d._id));              // result: [ 1, 2 ]
printjson(db.scores.find({ s: { $elemMatch: { $gt: 60, $lt: 70 } } }).toArray().map(d => d._id)); // result: [ 2 ]
```

---
← [$reverseArray](37-reversearray.md) | [Section overview](README.md) · [Quick view](notes.md) | [$all (my addition)](39-all.md) →
