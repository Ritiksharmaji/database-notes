# $pop
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$pop`** removes the **first** or the **last** element of an array.

Key points:
- Removes **one** element: either from the **front** or the **back**.
- Changes the array **in place** with `updateOne()`, `updateMany()` or `findOneAndUpdate()` (older: `findAndModify()`).
- It does not keep a fixed size by itself; for a rolling list you need extra logic (or `$push` with `$slice`).
- It is one of the **array update operators**.

## Syntax
```javascript
// no-run
{ $pop: { <field>: <-1 | 1>, ... } }
```

| Value | Removes |
|---|---|
| `-1` | the **first** element |
| `1` | the **last** element |

The field must be an array (dot notation works for nested arrays).

## Examples: first, last, nested
```javascript
db.logs.drop();
db.logs.insertMany([
  { _id: 1, user: "Asha", recentActions: ["login", "view", "edit"] },
  { _id: 2, user: "Ravi", recentActions: ["login", "upload", "logout"] },
  { _id: 3, user: "Neha", activity: { history: ["signup", "login", "comment"] } }
]);

// 1) remove the first item
db.logs.updateOne({ user: "Asha" }, { $pop: { recentActions: -1 } });
printjson(db.logs.findOne({ user: "Asha" }).recentActions);   // result: [ 'view', 'edit' ]

// 2) remove the last item
db.logs.updateOne({ user: "Ravi" }, { $pop: { recentActions: 1 } });
printjson(db.logs.findOne({ user: "Ravi" }).recentActions);   // result: [ 'login', 'upload' ]

// 3) remove the first item of a nested array
db.logs.updateOne({ user: "Neha" }, { $pop: { "activity.history": -1 } });
printjson(db.logs.findOne({ user: "Neha" }).activity.history); // result: [ 'login', 'comment' ]
```

A queue (FIFO) pattern (my addition): `$push` new items at the end, `$pop: -1` the oldest from the front.

---
← [$addToSet (my addition)](41-addtoset.md) | [Section overview](README.md) · [Quick view](notes.md) | [$pull](43-pull.md) →
