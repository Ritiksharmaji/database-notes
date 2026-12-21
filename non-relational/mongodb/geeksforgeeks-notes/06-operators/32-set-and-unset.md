# $set and $unset (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

Not on these pages, but you need them with every other update operator (my addition):
- **`$set`** — sets a field to a value (creates it if missing).
- **`$unset`** — removes a field completely. The value you give (`""` or `1`) is ignored.

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", city: "Pune", tempFlag: true });
db.students.updateOne({ _id: 1 }, { $set: { city: "Mumbai", "address.pin": "400001" }, $unset: { tempFlag: "" } });
printjson(db.students.findOne({ _id: 1 }));
// result: { _id: 1, name: 'Asha', city: 'Mumbai', address: { pin: '400001' } }
```

One line to remember: **update operators change only the fields you name — `$inc`/`$mul` do math, `$max`/`$min` change only when bigger/smaller, `$setOnInsert` acts only on an upsert insert.**

---

# Part 5 — Array expression operators

All operators in this part are **aggregation expressions**. They **read** arrays and return a new value; the stored array is **not** changed.

---
← [$rename](31-rename.md) | [Section overview](README.md) · [Quick view](notes.md) | [$isArray](33-isarray.md) →
