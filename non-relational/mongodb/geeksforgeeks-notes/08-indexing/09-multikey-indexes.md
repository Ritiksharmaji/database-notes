# Multikey Indexes
> Part of **Indexing** (GeeksforGeeks MongoDB tutorial, section 8). Notes are in my own words.

A **multikey index** is an index on a field that holds an **array**. MongoDB makes it **automatically** when it sees an array value.
- The array field and **each element** in it are indexed.
- Queries on **array elements** become fast.
- You can look up **one value** inside an array efficiently.

## How it is created
When you index a field that contains arrays, MongoDB creates **one index entry per array element**. This supports:
- **equality** and "contains" (membership) queries on elements,
- **sorting** by array values using the index.

```javascript
// no-run
db.Collection_name.createIndex({ field_name: 1 / -1 })   // the same syntax as any index
```

```
 { _id: 1, language: ["Java", "SQL"] }      index entries:  "Go"     -> _id 2
 { _id: 2, language: ["Go", "Java"] }                       "Java"   -> _id 1
                                                            "Java"   -> _id 2
                                                            "SQL"    -> _id 1
```

## Example 1: index a simple array
```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "SQL"],  details: [ { age: 20, branch: "CSE" } ] },
  { _id: 2, name: "Ravi", language: ["Go", "Java"],   details: [ { age: 22, branch: "IT" }, { age: 23, branch: "ECE" } ] }
]);

print(db.student.createIndex({ language: 1 }));
// result: language_1

const e = db.student.find({ language: "Go" }).explain("executionStats");
print(e.queryPlanner.winningPlan.inputStage.stage, e.queryPlanner.winningPlan.inputStage.isMultiKey);
// result: IXSCAN true
printjson(db.student.getIndexes().map(i => i.name));
// result: [ '_id_', 'language_1' ]
```

`isMultiKey: true` in the plan confirms MongoDB turned it into a multikey index.

## Example 2: index fields inside an array of embedded documents
`details` is an **array of sub-documents**. Indexing `details.age` and `details.branch` makes a **compound multikey** index. Only **one** array is involved (`details`), so this is allowed.

```javascript
db.student.drop();
db.student.insertMany([
  { _id: 1, name: "Asha", language: ["Java", "SQL"], details: [ { age: 20, branch: "CSE" } ] },
  { _id: 2, name: "Ravi", language: ["Go", "Java"],  details: [ { age: 22, branch: "IT" }, { age: 23, branch: "ECE" } ] }
]);

print(db.student.createIndex({ "details.age": 1, "details.branch": 1 }));
// result: details.age_1_details.branch_1
printjson(db.student.find({ "details.branch": "ECE" }, { _id: 0, name: 1 }).toArray());
// result: [ { name: 'Ravi' } ]
```

## Limitations
| Limitation | Detail |
|---|---|
| **One array per compound multikey** | in a compound index, at most **one** indexed field may be an array **in the same document** ("parallel arrays" are not allowed) |
| **Not a shard key** | a multikey index cannot be the shard key index, and shard key values cannot be arrays |
| **No `$expr`** | multikey indexes cannot support queries written with `$expr` |
| **Inserts can be rejected** | if a document would make a compound index have two array fields, the insert/update **fails** |

The "parallel arrays" error, live:

```javascript
db.student.drop();
db.student.createIndex({ language: 1, hobbies: 1 });
db.student.insertOne({ _id: 1, language: ["Java", "Go"], hobbies: "chess" });   // OK: only one array
try {
  db.student.insertOne({ _id: 2, language: ["Java"], hobbies: ["chess", "music"] }); // two arrays
} catch (e) {
  print(e.message);
}
// result: cannot index parallel arrays [hobbies] [language]
```

## Important points
- Multikey indexes make **array queries** fast by indexing every element.
- They **cannot** be shard key indexes.
- **Hashed** indexes can **not** be multikey (an array value in a hashed field is rejected — my addition).
- `$expr` queries cannot use them.
- When you match an **entire array** (`{ language: ["Java", "SQL"] }`), MongoDB uses the index to find documents containing the **first element**, then checks the whole array on those documents.

## One line to remember
Index an array field and MongoDB makes a multikey index automatically — one entry per element — but never two array fields in one compound index.

---
← [Compound Indexes](08-compound-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Text Indexes](10-text-indexes.md) →
