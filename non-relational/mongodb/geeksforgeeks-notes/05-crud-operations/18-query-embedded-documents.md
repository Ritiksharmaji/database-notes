# Query Embedded Documents
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

An **embedded document** is a document **inside** another document. Related data lives **in one record**, so you do not need joins.

- Related fields are **grouped** in one document.
- You avoid **joins** across collections.
- Reads can be **faster** (one document read instead of several), depending on data size and access pattern.
- You can query **nested fields directly**.

Query embedded documents with the normal `find(filter, projection)`. Both arguments are optional; it returns a **cursor**.

```
   student document
   +-------------------------------------------+
   | _id: 1                                    |
   | name:   { first, middle, last }   <------ embedded document
   | branch: "CSE"                             |
   | course: { title, mode, fee }      <------ embedded document
   +-------------------------------------------+
```

## Sample data and all examples
```javascript
db.learners.drop();
db.learners.insertMany([
  { _id: 1, name: { first: "Asha",  middle: "K", last: "Rao"   }, branch: "CSE",
    course: { title: "Java Backend", mode: "online", fee: 12000 } },
  { _id: 2, name: { first: "Ravi",  middle: "S", last: "Patil" }, branch: "ECE",
    course: { title: "Data Science", mode: "offline", fee: 15000 } },
  { _id: 3, name: { first: "Neha",  middle: "R", last: "Shah"  }, branch: "CSE",
    course: { title: "GATE Prep",    mode: "online", fee: 8000 } }
]);

// Example 1: match a WHOLE embedded document - exact fields, exact order
printjson(db.learners.find({ name: { first: "Asha", middle: "K", last: "Rao" } }, { _id: 1 }).toArray());
// result: [ { _id: 1 } ]

// ... a missing field or a different order does NOT match
print(db.learners.countDocuments({ name: { first: "Asha", last: "Rao" } }));
// result: 0
print(db.learners.countDocuments({ name: { last: "Rao", middle: "K", first: "Asha" } }));
// result: 0

// Example 2: dot notation - one field inside the embedded document
printjson(db.learners.find({ "course.title": "Java Backend" }, { _id: 0, "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha' } } ]

// Example 3.1: $in - first name is Asha OR Neha
printjson(db.learners.find({ "name.first": { $in: ["Asha", "Neha"] } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 3 } ]

// Example 3.2: $and - both conditions must be true
printjson(db.learners.find({ $and: [ { "course.title": "GATE Prep" }, { "name.first": "Neha" } ] }, { _id: 1 }).toArray());
// result: [ { _id: 3 } ]

// Example 4: projection on nested fields - only first and last name of CSE students
printjson(db.learners.find({ branch: "CSE" }, { _id: 0, "name.first": 1, "name.last": 1 }).toArray());
// result: [ { name: { first: 'Asha', last: 'Rao' } }, { name: { first: 'Neha', last: 'Shah' } } ]

// comparison on a nested number (my addition)
printjson(db.learners.find({ "course.fee": { $gte: 12000 } }, { _id: 1 }).toArray());
// result: [ { _id: 1 }, { _id: 2 } ]
```

**Why does Example 1 need the exact order?** A filter like `{ name: {...} }` compares the **whole embedded document** byte by byte (as BSON). Dot notation (`"name.first"`) does not care about order or other fields, so it is usually what you want. (explanation is my addition)

The two `$and` conditions are on different fields, so they could also be written as one object: `{ "course.title": "GATE Prep", "name.first": "Neha" }` (implicit AND). (my addition)

## Best practices
1. **Index** nested fields you search often, for example `createIndex({ "course.title": 1 })`.
2. Use **projection** to fetch only the fields you need.
3. **Avoid very deep nesting**; flatter documents are easier to query and index.
4. Use **`$exists`** to check whether a (nested) field is present before relying on it:

```javascript
db.learners.drop();
db.learners.insertMany([
  { _id: 1, name: { first: "Asha" },  course: { title: "Java", mentor: "Mr. Rao" } },
  { _id: 2, name: { first: "Karan" }, course: { title: "Python" } }
]);
printjson(db.learners.find({ "course.mentor": { $exists: true } }, { _id: 0, "name.first": 1 }).toArray());
// result: [ { name: { first: 'Asha' } } ]
```

One line to remember: **use dot notation (`"a.b"`) for nested fields; matching a whole sub-document needs every field in the same order.**

---
← [findOne() Method](17-findone-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Query an Array](19-query-an-array.md) →
