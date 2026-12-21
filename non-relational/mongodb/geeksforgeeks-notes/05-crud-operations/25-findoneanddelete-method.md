# findOneAndDelete() Method
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

`findOneAndDelete()` **deletes one** matching document **and returns it**. Useful when you need the deleted data, for example for **logging, auditing** or a **job queue**.

- Deletes **one** document; which one is undefined if many match — use **`sort`** to decide.
- Returns the **deleted document**, or **`null`** if nothing matched.
- Supports `projection`, `sort`, write concern and more.
- Good for **audit logs** and **follow-up work** after deleting.

## Syntax
```javascript
// no-run   (syntax template)
db.collection.findOneAndDelete(selection_criteria,
  { projection, sort, maxTimeMS, collation, writeConcern, hint })
```

| Option | Meaning |
|---|---|
| `selection_criteria` | filter; the first match is deleted |
| `projection` | which fields of the deleted document to return |
| `sort` | which document is deleted when several match |
| `maxTimeMS` | time limit |
| `collation` | case / accent rules |
| `writeConcern` | acknowledgement level |

## Examples
```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha",  age: 17 },
  { _id: 2, name: "Ravi",  age: 19 },
  { _id: 3, name: "Neha",  age: 17 },
  { _id: 4, name: "Karan", age: 20 },
  { _id: 5, name: "Meera", age: 17 }
]);

// Example 1: delete by name, get the document back
printjson(db.students.findOneAndDelete({ name: "Ravi" }));
// result: { _id: 2, name: 'Ravi', age: 19 }

// Example 2: several age-17 students -> sort picks which one (here: highest _id)
printjson(db.students.findOneAndDelete({ age: 17 }, { sort: { _id: -1 } }));
// result: { _id: 5, name: 'Meera', age: 17 }

// Example 3: no match -> null
printjson(db.students.findOneAndDelete({ name: "Priya" }));
// result: null

// Example 4: by _id with a write concern
printjson(db.students.findOneAndDelete({ _id: 4 }, { writeConcern: { w: "majority", wtimeout: 5000 } }));
// result: { _id: 4, name: 'Karan', age: 20 }

// Example 5: empty filter + sort by name -> the alphabetically first is deleted
printjson(db.students.findOneAndDelete({}, { sort: { name: 1 }, projection: { _id: 0, name: 1 } }));
// result: { name: 'Asha' }

printjson(db.students.find().toArray());
// result: [ { _id: 3, name: 'Neha', age: 17 } ]
```

If you only need to **know** that it was deleted (not the data), `deleteOne()` is simpler and returns just `{ acknowledged, deletedCount }`.

## A tiny job queue (my addition)
```javascript
db.jobs.drop();
db.jobs.insertMany([
  { _id: 1, task: "send email",   priority: 2 },
  { _id: 2, task: "make invoice", priority: 1 },
  { _id: 3, task: "resize photo", priority: 3 }
]);
// each worker takes the most urgent job; two workers never get the same job
const job = db.jobs.findOneAndDelete({}, { sort: { priority: 1 } });
print("working on: " + job.task);
// result: working on: make invoice
```

## Best practices
1. Use **projection** to return only needed fields.
2. Give a **sort** when several documents can match.
3. Handle the **`null`** case (nothing deleted).
4. **Index** the fields you filter on.
5. Use a **write concern** for critical deletes.

One line to remember: **`findOneAndDelete()` removes one document and returns it (or `null`); `sort` chooses which one.**

---
← [findOneAndReplace() Method](24-findoneandreplace-method.md) | [Section overview](README.md) · [Quick view](notes.md) | [Which update/delete method should I use? (my addition)](26-which-update-delete-method-should-i-use.md) →
