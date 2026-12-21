# insertMany() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`insertMany()` inserts **many documents in one operation**.

- It adds many documents at once.
- It is usually **faster** than many single inserts (fewer network round trips). How much faster depends on batch size, network and workload.
- Good for **large data loads**.

## Syntax
```javascript
// no-run   (syntax template)
db.collection_name.insertMany(
  [ <document1>, <document2>, ... ],
  { writeConcern: <document>, ordered: <boolean> }
)
```

| Parameter | Meaning |
|---|---|
| array of documents | **required** |
| `writeConcern` | optional; overrides the default |
| `ordered` | optional; `true` (default) = insert in order, **stop at first error**; `false` = **unordered**, continue after errors |

## Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` when the write concern is acknowledged, `false` with `w: 0` |
| `insertedIds` | object: array position → `_id` of each inserted document |

## Examples
```javascript
db.students.drop();

// Example 1: three documents, no _id -> three ObjectIds
const r = db.students.insertMany([
  { name: "Asha",  age: 20 },
  { name: "Ravi",  age: 21 },
  { name: "Neha",  age: 19 }
]);
print(Object.keys(r.insertedIds).join(","));
// result: 0,1,2

// Example 2: own _id values
printjson(db.students.insertMany([
  { _id: "stu200", name: "Karan", age: 22 },
  { _id: "stu201", name: "Meera", age: 20 }
]));
// result: { acknowledged: true, insertedIds: { '0': 'stu200', '1': 'stu201' } }

print(db.students.countDocuments());
// result: 5
```

## Error handling
A bulk insert can fail with a **bulk write error** (in mongosh / Node: `MongoBulkWriteError`), for example because of a **duplicate `_id`**. Things to watch:

1. **Duplicate key errors** — do not repeat values in `_id` or other **unique** fields. Use `{ ordered: false }` if you want the **other** documents to still be inserted.
2. **Validation errors** — documents must pass the collection's **schema validation** rules.
3. **Network problems** — add **retry logic** for short network failures.
4. **Error details** — read the error object (`writeErrors`, each with an `index` and a message) to see **which** document failed and why.

Catching it in mongosh (my addition: shows ordered vs unordered side by side):

```javascript
db.students.drop();
db.students.insertOne({ _id: "stu201", name: "Meera" });   // already there

// ORDERED (default): stops at the first error
try {
  db.students.insertMany([
    { _id: "stu202", name: "Priya" },
    { _id: "stu201", name: "Duplicate" },   // error here
    { _id: "stu203", name: "Arjun" }        // never tried
  ]);
} catch (e) {
  print(e.name + " inserted=" + e.result.insertedCount + " failedIndex=" + e.writeErrors[0].index);
}
// result: MongoBulkWriteError inserted=1 failedIndex=1
printjson(db.students.find({}, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'stu201' }, { _id: 'stu202' } ]
```

The same pattern in a Node.js app (driver code, not a mongosh script):

```javascript
// no-run   (Node.js driver code)
const docs = [ { _id: "stu204", name: "Vikram" }, { _id: "stu201", name: "Dup" } ];

students.insertMany(docs, { ordered: false })
  .then(result => console.log("Inserted:", result.insertedCount))
  .catch(err => {
    if (err.name === "MongoBulkWriteError") {
      for (const we of err.writeErrors) {
        console.log(`Document at index ${we.index} failed: ${we.errmsg}`);
      }
    } else {
      console.error("Unexpected error:", err);
    }
  });
```

## Unordered inserts
With `ordered: false`:
- MongoDB **keeps inserting** the rest even if some documents fail.
- One bad document does **not stop** the whole batch.
- Very useful for **bulk loads** where a few duplicates are expected.
- At the end you still get an error that lists the failed documents. (my addition)

```javascript
db.students.drop();
db.students.insertOne({ _id: "stu201", name: "Meera" });

try {
  db.students.insertMany([
    { _id: "stu203", name: "Arjun" },
    { _id: "stu201", name: "Duplicate" },   // fails
    { _id: "stu206", name: "Priya" }        // still inserted
  ], { ordered: false });
} catch (e) {
  print("inserted=" + e.result.insertedCount + " errors=" + e.writeErrors.length);
}
// result: inserted=2 errors=1
printjson(db.students.find({}, { _id: 1 }).sort({ _id: 1 }).toArray());
// result: [ { _id: 'stu201' }, { _id: 'stu203' }, { _id: 'stu206' } ]
```

One line to remember: **`insertMany()` is ordered by default (stops at the first error); `ordered: false` skips bad documents and keeps going.**

---
← [insertOne() Method](08-insertone-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [update() Method (deprecated)](10-update-method.md) →
