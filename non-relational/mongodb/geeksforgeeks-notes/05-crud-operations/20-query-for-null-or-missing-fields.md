# Query for Null or Missing Fields
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

Real data is often **incomplete**. Two different situations:

| Case | Meaning | Example |
|---|---|---|
| **null field** | the field **exists**, but its value is `null` | `{ email: null }` |
| **missing field** | the field **does not exist** in the document | `{ name: "Asha" }` (no `email` key at all) |

Tools: **`$eq`** / plain equality to match `null`, **`$exists`** to check presence, **`$ne`**, and **`$or`** to combine conditions.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  email: "asha@example.com", phone: "98200-11111" },
  { _id: 2, name: "Ravi",  email: null,               phone: "98200-22222" },
  { _id: 3, name: "Neha",  email: "neha@example.com", phone: null },
  { _id: 4, name: "Karan", email: null,               phone: null },
  { _id: 5, name: "Meera" }                                   // no email, no phone (my addition)
]);

// Null values: { $eq: null } matches null AND missing
printjson(db.students.find({ email: { $eq: null } }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 4 }, { _id: 5 } ]

// Missing fields: $exists: false
printjson(db.students.find({ remarks: { $exists: false } }, { _id: 1 }).toArray());
// result: all five documents, because nobody has a 'remarks' field
printjson(db.students.find({ email: { $exists: false } }, { _id: 1 }).toArray());
// result: [ { _id: 5 } ]

// Null OR missing in email OR phone
printjson(db.students.find({ $or: [
  { email: { $exists: false } }, { email: null },
  { phone: { $exists: false } }, { phone: null }
] }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 3 }, { _id: 4 }, { _id: 5 } ]

// ONLY real null values, not missing ones (my addition): BSON type "null"
printjson(db.students.find({ email: { $type: "null" } }, { _id: 1 }).toArray());
// result: [ { _id: 2 }, { _id: 4 } ]

// has a real value: not null and not missing (my addition)
printjson(db.students.find({ email: { $ne: null } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]
```

Notes:
- `{ email: null }` and `{ email: { $eq: null } }` behave the same: **null or missing**.
- In the `$or` above, `{ email: null }` already covers "missing", so the `$exists: false` parts are extra (they make the intent clear). (my addition)
- You can also combine checks with **`$and`** and **`$not`**.

| You want | Filter |
|---|---|
| null **or** missing | `{ f: null }` |
| only missing | `{ f: { $exists: false } }` |
| only null | `{ f: { $type: "null" } }` |
| has a real value | `{ f: { $ne: null } }` |

One line to remember: **`{ field: null }` finds null *and* missing; use `$exists` or `$type: "null"` to tell them apart.**

---
← [Query an Array](19-query-an-array.md) | [Section overview](README.md) · [Quick view](notes.md) | [Query and Projection Operators](21-query-and-projection-operators.md) →
