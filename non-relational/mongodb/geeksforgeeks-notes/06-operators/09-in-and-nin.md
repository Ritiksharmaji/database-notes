# $in and $nin (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

The overview shows one example of each. More detail (my addition):
- **`$in`** — the field equals **any one** of the values in the list. It is a short way to write many `$or` conditions on **the same field**.
- **`$nin`** — the field equals **none** of the values. Like `$ne`, it **also matches documents where the field is missing**.
- On an **array field**, `$in` matches if **any element** is in the list.
- The list can contain **regular expressions**: `{ name: { $in: [/^A/, /^K/] } }`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  city: "Pune",   clubs: ["music"] },
  { _id: 2, name: "Ravi",  city: "Delhi",  clubs: ["chess", "music"] },
  { _id: 3, name: "Neha",  city: "Mumbai", clubs: ["dance"] },
  { _id: 4, name: "Karan",                 clubs: [] }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ city: { $in: ["Pune", "Delhi"] } }));     // result: [ 'Asha', 'Ravi' ]
printjson(names({ city: { $nin: ["Pune", "Delhi"] } }));    // result: [ 'Neha', 'Karan' ]  (Karan has no city)
printjson(names({ clubs: { $in: ["chess", "dance"] } }));   // result: [ 'Ravi', 'Neha' ]
printjson(names({ name: { $in: [/^A/, /^K/] } }));          // result: [ 'Asha', 'Karan' ]
```

---
← [$lte (less than or equal) (my addition)](08-lte.md) | [Section overview](README.md) · [Quick view](notes.md) | [$exists and $type (my addition)](10-exists-and-type.md) →
