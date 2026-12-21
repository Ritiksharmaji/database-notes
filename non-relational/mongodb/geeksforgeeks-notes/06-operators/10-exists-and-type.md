# $exists and $type (my addition)
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

These two are **element query operators**. They are not on the pages of this section, but they are needed often next to comparison operators (my addition).

- **`$exists: true`** — the field is present (even if its value is `null`).
- **`$exists: false`** — the field is not present at all.
- **`$type`** — the field has a given BSON type, e.g. `"string"`, `"int"`, `"double"`, `"number"` (any numeric type), `"array"`, `"null"`, `"date"`.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  phone: "98200 11111" },
  { _id: 2, name: "Ravi",  phone: null },
  { _id: 3, name: "Neha" },
  { _id: 4, name: "Karan", phone: 9820022222 }
]);
const names = (filter) => db.students.find(filter).sort({ _id: 1 }).toArray().map(d => d.name);
printjson(names({ phone: { $exists: true } }));     // result: [ 'Asha', 'Ravi', 'Karan' ]
printjson(names({ phone: { $exists: false } }));    // result: [ 'Neha' ]
printjson(names({ phone: null }));                  // result: [ 'Ravi', 'Neha' ]  <- null OR missing
printjson(names({ phone: { $type: "string" } }));   // result: [ 'Asha' ]
printjson(names({ phone: { $type: "number" } }));   // result: [ 'Karan' ]
printjson(names({ phone: { $type: "null" } }));     // result: [ 'Ravi' ]
```

---
← [$in and $nin (my addition)](09-in-and-nin.md) | [Section overview](README.md) · [Quick view](notes.md) | [$regex (my addition)](11-regex.md) →
