# $gte (greater than or equal) (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The overview shows `$gte` with one example. More detail (my addition):
- `$gte` is like `$gt`, but the **limit value itself also matches**.
- Use `$gte` for "at least" rules: "pass mark is 40 or more".

```javascript
db.results.drop();
db.results.insertMany([
  { _id: 1, name: "Asha", marks: 40 },
  { _id: 2, name: "Ravi", marks: 39 },
  { _id: 3, name: "Neha", marks: 75 }
]);
printjson(db.results.find({ marks: { $gt: 40 } }).toArray().map(d => d.name));   // result: [ 'Neha' ]
printjson(db.results.find({ marks: { $gte: 40 } }).toArray().map(d => d.name));  // result: [ 'Asha', 'Neha' ]
```

---
← [$gt (greater than)](05-gt.md) | [Section overview](README.md) · [Quick view](notes.md) | [$lt (less than)](07-lt.md) →
