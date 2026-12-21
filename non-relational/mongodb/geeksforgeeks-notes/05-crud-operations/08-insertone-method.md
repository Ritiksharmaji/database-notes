# insertOne() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`insertOne()` adds **exactly one** document per call.

- Values can be any BSON type: strings, numbers, arrays, nested documents, dates...
- It returns the new document's **`_id`**.
- If the collection does not exist, it is **created**.

## Syntax
```javascript
// no-run   (syntax template)
db.collection_name.insertOne(<document>, { writeConcern: <document> })
```

| Part | Meaning |
|---|---|
| `collection_name` | the target collection (created automatically if missing) |
| `<document>` | the document to insert, as key–value pairs |
| `writeConcern` | optional; your own write guarantee (for example "confirmed by a majority of nodes") |

## Return value
| Field | Meaning |
|---|---|
| `acknowledged` | `true` if the write was acknowledged (it is `false` only with `w: 0`) |
| `insertedId` | the `_id` of the new document |

## Examples
```javascript
db.results.drop();

// Example 1: no _id -> MongoDB creates a unique ObjectId
const a = db.results.insertOne({ name: "Neha", marks: 410 });
print(a.acknowledged + " " + a.insertedId.constructor.name);
// result: true ObjectId

// Example 2: own _id (any unique value, here a string)
printjson(db.results.insertOne({ _id: "STU102", name: "Ravi", marks: 260 }));
// result: { acknowledged: true, insertedId: 'STU102' }

// Example 3: custom write concern
printjson(db.results.insertOne(
  { _id: "STU103", name: "Meera", marks: 420 },
  { writeConcern: { w: 1, j: true, wtimeout: 5000 } }
));
// result: { acknowledged: true, insertedId: 'STU103' }

// a document with an array and a nested document
printjson(db.results.insertOne({
  _id: "STU104", name: "Karan",
  subjects: ["DBMS", "OS"],
  address: { city: "Pune", pin: "411001" }
}));
// result: { acknowledged: true, insertedId: 'STU104' }
```

## Write concern options
| Option | Meaning |
|---|---|
| `w` | how many nodes must confirm the write (`1`, `2`, ... or `"majority"`) |
| `j` | `true` = the write must be in the **journal** on disk |
| `wtimeout` | maximum time (ms) to wait for that confirmation |

`w: 1` waits for **one** node (the primary). To wait for several nodes you need a **replica set** and `w: 2` or `w: "majority"`. (my addition)

## Common errors
1. **Duplicate `_id`** → a **duplicate key error** (E11000). The driver class is often called `MongoServerError` with `code: 11000` (some drivers call it `DuplicateKeyError`).
2. **Write concern error** → the write concern could not be met (for example not enough nodes, or `wtimeout` passed).

```javascript
db.results.drop();
db.results.insertOne({ _id: "STU102", name: "Ravi" });
try {
  db.results.insertOne({ _id: "STU102", name: "Someone else" });
} catch (e) {
  print("caught " + e.name + ", code " + e.code);
}
// result: caught MongoServerError, code 11000
```

A write concern that cannot be met. On a **standalone** server, asking for 2 nodes fails at once (run by hand):

```javascript
// no-run   (deliberate error on the standalone server)
db.results.insertOne({ name: "Asha" }, { writeConcern: { w: 2, wtimeout: 1000 } })
// MongoServerError: cannot use 'w' > 1 when a host is not replicated
```

One line to remember: **`insertOne()` adds one document and returns `{ acknowledged, insertedId }`.**

---
← [insert() Method (deprecated)](07-insert-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [insertMany() Method](09-insertmany-method.md) →
