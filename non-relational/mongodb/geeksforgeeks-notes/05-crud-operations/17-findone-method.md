# findOne() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`findOne()` returns **one** document — the first that matches. Use it when you need **only one** result.

- Returns **one** document. **Which** one is not guaranteed if many match (natural order); `findOne()` has **no sort**, so use `find().sort(...).limit(1)` if order matters. (the workaround is my addition)
- Returns **`null`** when nothing matches.
- Supports **projection**.
- Less work than `find()` when you only need one document.
- Unlike `find()`, it returns the **document itself**, not a cursor. (my addition)

## Syntax
```javascript
// no-run   (syntax template)
db.collection.findOne(query, projection)
```

| Part | Meaning |
|---|---|
| `query` | the filter; `{}` matches any document |
| `projection` | optional; include / exclude fields |

## Examples
```javascript
db.coders.drop();
db.coders.insertMany([
  { _id: 1, name: "Priya",  language: "C++" },
  { _id: 2, name: "Arjun",  language: "Python" },
  { _id: 3, name: "Vikram", language: "Python" }
]);

// Example 1: empty query -> the first document
printjson(db.coders.findOne({}));
// result: { _id: 1, name: 'Priya', language: 'C++' }

// Example 2: by a field value
printjson(db.coders.findOne({ name: "Arjun" }));
// result: { _id: 2, name: 'Arjun', language: 'Python' }

// Example 3: include only some fields (and hide _id)
printjson(db.coders.findOne({ name: "Vikram" }, { _id: 0, name: 1, language: 1 }));
// result: { name: 'Vikram', language: 'Python' }

// Example 4: exclude one field
printjson(db.coders.findOne({ name: "Priya" }, { _id: 0 }));
// result: { name: 'Priya', language: 'C++' }

// Example 5: keep the result in a variable; two Python coders, the first one is returned
const coder = db.coders.findOne({ language: "Python" });
print(coder.name);
// result: Arjun

// no match -> null
printjson(db.coders.findOne({ language: "Rust" }));
// result: null

// "first by some order" (my addition)
printjson(db.coders.find({ language: "Python" }).sort({ name: -1 }).limit(1).toArray()[0]);
// result: { _id: 3, name: 'Vikram', language: 'Python' }
```

One line to remember: **`findOne()` gives one document or `null` — no cursor, no sort.**

---
← [find() Method](16-find-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Query Embedded Documents](18-query-embedded-documents.md) →
