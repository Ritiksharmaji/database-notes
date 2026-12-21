# $regex (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$regex`** matches **string** fields against a **regular expression** (a text pattern). It is like SQL `LIKE`, but more powerful. It is used later in this section with `$not` and `$pull`, so here is the basic idea (my addition).

| Pattern | Meaning | SQL `LIKE` |
|---|---|---|
| `^A` | starts with A | `'A%'` |
| `a$` | ends with a | `'%a'` |
| `ar` | contains "ar" | `'%ar%'` |
| `$options: "i"` | ignore upper/lower case | `ILIKE` (PostgreSQL) |

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" },
  { _id: 3, name: "Karan" }, { _id: 4, name: "arjun" }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ name: { $regex: "^A" } }));                    // result: [ 'Asha' ]
printjson(names({ name: { $regex: "^a", $options: "i" } }));     // result: [ 'Asha', 'arjun' ]
printjson(names({ name: /ar/ }));                                // result: [ 'Karan', 'arjun' ]  (short form)
```

A pattern that starts with `^` and is case-sensitive can use an index. Other patterns usually have to scan. (my addition)

---
← [$exists and $type (my addition)](10-exists-and-type.md) | [Section overview](README.md) · [Quick view](notes.md) | [$cmp (compare two values)](12-cmp.md) →
