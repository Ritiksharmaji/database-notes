# $rename
> Part of **MongoDB Operators** (GeeksforGeeks MongoDB tutorial, section 6). Notes are in my own words.

**`$rename`** changes the **name** of a field. The value stays the same.

Key points:
- Renames fields **without changing data**.
- Works with **dot notation** for nested fields.
- Several renames can happen in **one** update.

## Features
- **Schema refactoring** — clean up and standardise field names.
- **Nested fields** — works inside embedded documents. It **cannot** rename fields **inside array elements**.
- **Safe behaviour** — if the old field is **missing**, nothing happens. If the **new name already exists**, that field is **overwritten**.

## Syntax
```javascript
// no-run
{ $rename: { <oldField>: <newField>, <oldField2>: <newField2>, ... } }
```
- `<oldField>` — the current name.
- `<newField>` — the new name; it **must differ** from the old one.
- Use dot notation (`"a.b"`) for embedded fields.

## Examples: one document, all documents, embedded field, missing field
```javascript
db.employees.drop();
db.employees.insertMany([
  { _id: 1, name: { first: "Asha", last: "Rao" },  experienceYear: 3, department: "Sales",
    personal: { contactInfo: "98200 11111" } },
  { _id: 2, name: { first: "Ravi", middle: "K", last: "Menon" }, experienceYear: 5, department: "Ops",
    personal: { contactInfo: "98200 22222" } }
]);

// 1) rename one field in one document
db.employees.updateOne({ "name.first": "Asha" }, { $rename: { experienceYear: "experience" } });
printjson(db.employees.findOne({ _id: 1 }, { _id: 0, experience: 1, experienceYear: 1 }));
// result: { experience: 3 }

// 2) rename a field in all documents
const r = db.employees.updateMany({}, { $rename: { department: "unit" } });
print(r.modifiedCount);                                         // result: 2

// 3) rename a field inside an embedded document
db.employees.updateOne({ "name.first": "Ravi" },
  { $rename: { "personal.contactInfo": "personal.phoneNumber" } });
printjson(db.employees.findOne({ _id: 2 }).personal);
// result: { phoneNumber: '98200 22222' }

// 4) the field is missing in some documents: create it first, then rename
db.employees.updateMany({ "name.middle": { $exists: false } }, { $set: { "name.middle": "" } });
db.employees.updateMany({}, { $rename: { "name.middle": "name.middleName" } });
printjson(db.employees.find({}, { _id: 0, name: 1 }).sort({ "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha', last: 'Rao', middleName: '' } },
//           { name: { first: 'Ravi', last: 'Menon', middleName: 'K' } } ]
```

Why step 4 has two parts: `$rename` does nothing when the old field is missing. So Asha would get no `middleName` without the first `$set`.

Deliberate error (my addition):
```javascript
// no-run
db.employees.updateOne({ _id: 1 }, { $rename: { experience: "experience" } })
// MongoServerError: The source and target field for $rename must differ: experience: "experience"
```

## When to use $rename
- **Schema evolution** — names change during a migration or when the app changes.
- **Standardisation** — one naming style across the collection (e.g. all camelCase).
- **Refactoring** — restructure data for consistency or easier queries.

---
← [$mul (multiply a stored field)](30-mul.md) | [Section overview](README.md) · [Quick view](notes.md) | [$set and $unset (my addition)](32-set-and-unset.md) →
