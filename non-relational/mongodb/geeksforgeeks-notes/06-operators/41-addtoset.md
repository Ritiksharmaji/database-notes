# $addToSet (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$addToSet`** adds a value **only if it is not already in the array**. It treats the array like a **set** (no duplicates). It also accepts `$each`. (my addition)

```javascript
db.students.drop();
db.students.insertOne({ _id: 1, name: "Asha", clubs: ["music"] });
db.students.updateOne({ _id: 1 }, { $addToSet: { clubs: "music" } });                       // already there: no change
db.students.updateOne({ _id: 1 }, { $addToSet: { clubs: { $each: ["chess", "music", "art"] } } });
printjson(db.students.findOne({ _id: 1 }).clubs);
// result: [ 'music', 'chess', 'art' ]
```

| `$push` | `$addToSet` |
|---|---|
| always adds (duplicates allowed) | adds only if missing |
| supports `$each`, `$position`, `$sort`, `$slice` | supports only `$each` |

---
← [$push](40-push.md) | [Section overview](README.md) · [Quick view](notes.md) | [$pop](42-pop.md) →
