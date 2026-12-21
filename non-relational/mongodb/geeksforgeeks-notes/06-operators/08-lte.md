# $lte (less than or equal) (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The overview shows `$lte` with one example. More detail (my addition): `$lte` is `$lt` **plus** the limit value. `$gte` + `$lte` together make an **inclusive range**, like SQL `BETWEEN`.

```javascript
db.results.drop();
db.results.insertMany([
  { _id: 1, name: "Asha", marks: 60 },
  { _id: 2, name: "Ravi", marks: 75 },
  { _id: 3, name: "Neha", marks: 76 },
  { _id: 4, name: "Karan", marks: 59 }
]);
// like SQL: WHERE marks BETWEEN 60 AND 75
printjson(db.results.find({ marks: { $gte: 60, $lte: 75 } }).toArray().map(d => d.name));
// result: [ 'Asha', 'Ravi' ]
```

---
← [$lt (less than)](07-lt.md) | [Section overview](README.md) · [Quick view](notes.md) | [$in and $nin (my addition)](09-in-and-nin.md) →
