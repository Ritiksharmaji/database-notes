# $setOnInsert (detail)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

- Only has an effect when the update has **`upsert: true`** and **no document matched**, so a **new** one is inserted.
- When a document **does** match, `$setOnInsert` does **nothing**.
- Typical use: set **default values** and a **createdAt** date only once, while `$set` / `$inc` update the rest every time. (my addition)

```javascript
db.visits.drop();
const visit = (page) => db.visits.updateOne(
  { page: page },
  { $inc: { count: 1 }, $setOnInsert: { firstSeen: ISODate("2026-03-15"), owner: "Asha" } },
  { upsert: true }
);
visit("/home"); visit("/home"); visit("/about");
printjson(db.visits.find({}, { _id: 0 }).sort({ page: 1 }).toArray());
// result: [ { page: '/about', count: 1, firstSeen: ISODate('2026-03-15T00:00:00.000Z'), owner: 'Asha' },
//           { page: '/home',  count: 2, firstSeen: ISODate('2026-03-15T00:00:00.000Z'), owner: 'Asha' } ]
// The second visit to /home only increased count; $setOnInsert was skipped.
```

---
← [$currentDate (detail)](25-currentdate.md) | [Section overview](README.md) · [Quick view](notes.md) | [$max (update operator)](27-max.md) →
