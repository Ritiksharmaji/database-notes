# $all (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$all`** matches arrays that contain **all** the listed values, in **any order** (and maybe more values).

| Filter | Matches when the array… |
|---|---|
| `{ tags: "a" }` | contains "a" |
| `{ tags: { $in: ["a", "b"] } }` | contains "a" **or** "b" |
| `{ tags: { $all: ["a", "b"] } }` | contains "a" **and** "b" (any order) |
| `{ tags: ["a", "b"] }` | is **exactly** `["a", "b"]` in this order |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", skills: ["java", "sql", "git"] },
  { _id: 2, name: "Ravi", skills: ["sql", "java"] },
  { _id: 3, name: "Neha", skills: ["java"] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ skills: { $all: ["java", "sql"] } }));   // result: [ 'Asha', 'Ravi' ]
printjson(names({ skills: { $in: ["java", "sql"] } }));    // result: [ 'Asha', 'Ravi', 'Neha' ]
printjson(names({ skills: ["java", "sql"] }));             // result: []   <- exact order does not exist
```

One line to remember: **use `$elemMatch` when several conditions must hold for the same element, and `$all` when the array must contain every listed value.**

---

# Part 7 — Array update operators

These operators **change arrays stored in documents**. They go in the update part of `updateOne()`, `updateMany()`, `findOneAndUpdate()`.

---
← [$elemMatch (my addition)](38-elemmatch.md) | [Section overview](README.md) · [Quick view](notes.md) | [$push](40-push.md) →
