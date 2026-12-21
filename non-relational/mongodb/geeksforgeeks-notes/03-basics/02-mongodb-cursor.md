# MongoDB Cursor
> Part of **MongoDB Basics** (GeeksforGeeks MongoDB tutorial, section 3). Notes are in my own words.

A **cursor** is an object that **points to the result set** of a query. `find()` does **not** return all documents at once; it returns a cursor, and you walk through the results with it.
- A cursor is **created automatically** when you run `find()` (and `aggregate()`).
- You can let mongosh **iterate it automatically**, or iterate it **by hand**.
- It fetches results in **batches**, so it does **not load everything into memory** — good for large data.
- It has many **methods** to read, shape and tune the results.
- An idle cursor on the server is **closed after 10 minutes** of inactivity (default), so do not keep one open and unused.

```
  db.students.find()  -->  CURSOR  --batch 1-->  doc, doc, doc ...
                             |      --batch 2-->  doc, doc ...     (fetched when needed)
                             v
                hasNext()? next() / forEach() / toArray()
```

## Setup for the examples
A `students` collection with three students:

```javascript
db.students.drop();

db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha",  course: "BCA" },
  { _id: 2, studentId: 2, name: "Ravi",  course: "BSc" },
  { _id: 3, studentId: 3, name: "Neha",  course: "BCA" }
]);

// In the interactive shell you would just type: db.students.find().pretty()
printjson(db.students.find().toArray());
// result: [ { _id: 1, studentId: 1, name: 'Asha', course: 'BCA' },
//           { _id: 2, studentId: 2, name: 'Ravi', course: 'BSc' },
//           { _id: 3, studentId: 3, name: 'Neha', course: 'BCA' } ]
```

## Iterating a cursor by hand
In the **interactive** shell, a cursor that is not saved in a variable is printed automatically, **20 documents at a time** (type `it` for the next 20). In scripts, or when you want control, iterate it yourself.

### 1. Save the cursor in a variable
```javascript
// no-run
// interactive shell
var mycursor = db.students.find({ studentId: 3 })
mycursor          // typing the variable name prints the results (up to 20)
```

In a script, print it explicitly:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var mycursor = db.students.find({ studentId: 3 });
printjson(mycursor.toArray());
// result: [ { _id: 3, studentId: 3, name: 'Neha' } ]
```

### 2. `hasNext()` and `next()` in a loop
`hasNext()` says whether another document is waiting; `next()` returns it and moves forward.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var mycursor = db.students.find({ studentId: { $gt: 1 } });
while (mycursor.hasNext()) {
  printjson(mycursor.next());        // print(tojson(...)) does the same thing
}
// result: { _id: 2, studentId: 2, name: 'Ravi' }
//         { _id: 3, studentId: 3, name: 'Neha' }
```
- The filter `studentId > 1` already removed Asha, so the loop starts at Ravi.
- `printjson(x)` and `print(tojson(x))` both print a document.

### 3. `forEach()`
Runs a function **for every document**, without writing the loop yourself.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

db.students.find({ studentId: 3 }).forEach(printjson);
// result: { _id: 3, studentId: 3, name: 'Neha' }

db.students.find().forEach(s => print(s.studentId + ": " + s.name));
// result: 1: Asha
//         2: Ravi
//         3: Neha
```

### 4. `toArray()`, and 5. reading by index
`toArray()` loads **all** remaining results into a normal JavaScript array. Then you can use `[0]`, `[1]`, `.length`... Use it only when the result is small.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

var docs = db.students.find().toArray();
var first = docs[0];
printjson(first);
// result: { _id: 1, studentId: 1, name: 'Asha' }
print(docs.length, docs[2].name);
// result: 3 Neha
```

## Commonly used cursor methods
### 1. Counting: `count()` is deprecated — use `countDocuments()`
The source's heading says `count()` but its example calls `find().countDocuments()`. In current mongosh, **`countDocuments()` is a collection method, not a cursor method**, so that example fails:

```javascript
// no-run
// deliberate error (real message)
db.students.find().countDocuments()
// TypeError: db.students.find().countDocuments is not a function

// deprecated forms (still work in mongosh 2.x but print a deprecation warning)
db.students.find().count()
db.students.count()
```

Modern replacements:

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", course: "BCA" }, { _id: 2, name: "Ravi", course: "BSc" }, { _id: 3, name: "Neha", course: "BCA" }
]);

print(db.students.countDocuments());                    // exact count, all documents
// result: 3
print(db.students.countDocuments({ course: "BCA" }));   // exact count with a filter
// result: 2
print(db.students.estimatedDocumentCount());            // fast count from metadata, no filter
// result: 3
print(db.students.find({ course: "BCA" }).itcount());   // cursor method: iterate and count
// result: 2
```

### 2. `limit()`
Return at most N documents.

```javascript
// no-run
// syntax template
db.collection_name.find().limit(<number>)
```

### 3. `sort()`
`1` = ascending, `-1` = descending.

```javascript
// no-run
// syntax template
db.collection_name.find().sort({ field: 1 or -1 })
```

### 4. `toArray()` and 5. `next()`
`find().toArray()` gives an array of all results. `find().next()` gives the **first** document of the cursor.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, studentId: 1, name: "Asha" }, { _id: 2, studentId: 2, name: "Ravi" }, { _id: 3, studentId: 3, name: "Neha" }
]);

// limit: first two documents
printjson(db.students.find().limit(2).toArray());
// result: [ { _id: 1, studentId: 1, name: 'Asha' }, { _id: 2, studentId: 2, name: 'Ravi' } ]

// sort: by studentId, highest first
printjson(db.students.find({}, { _id: 0, name: 1 }).sort({ studentId: -1 }).toArray());
// result: [ { name: 'Neha' }, { name: 'Ravi' }, { name: 'Asha' } ]

// next: first document of the cursor
printjson(db.students.find().next());
// result: { _id: 1, studentId: 1, name: 'Asha' }
```

Note (my addition): without `sort()`, MongoDB does **not promise any order**. "First document" with `next()` or `limit()` is only stable if you sort.

## Other cursor methods
| Method | What it does |
|---|---|
| `addOption(flag)` | adds a low-level **wire-protocol flag** to change how the query behaves (legacy; prefer the named methods) |
| `allowDiskUse()` | lets a big **sort** spill to **temporary files on disk** when it needs more than the **100 MB** memory limit (needs a `sort()`) |
| `allowPartialResults()` | on a sharded cluster, return what the **available shards** have instead of an error when some are down |
| `batchSize(n)` | how many documents are sent to the client **in each network batch** |
| `close()` | closes the cursor and frees its server resources |
| `tryNext()` (my addition) | returns the next document or `null` without waiting (useful for tailable cursors) |
| `isClosed()` | `true` if the cursor is closed |
| `collation({...})` | language rules for comparing strings (case-insensitive, accents...) |
| `comment("text")` | attaches a note that appears in **logs** and the **profiler** (`system.profile`), to trace a query |
| `explain()` | shows the **query plan** (index used, documents examined) |
| `forEach(fn)` | runs a function for every document |
| `hasNext()` | `true` if more documents can be read |
| `hint({...})` | **forces** the query to use a specific index |
| `isExhausted()` | `true` when the cursor is closed **and** no documents are left in the batch |
| `itcount()` | walks the cursor and returns **how many** documents it had (uses up the cursor) |
| `map(fn)` | applies a function to each document and returns the results **as an array** |
| `max({...})` | **exclusive upper** bound on an index (needs `hint()`) |
| `maxTimeMS(ms)` | stop the query with an error if it runs **longer than** this many milliseconds |
| `min({...})` | **inclusive lower** bound on an index (needs `hint()`) |
| `next()` | returns the next document |
| `noCursorTimeout()` | the server will **not close** this cursor after 10 idle minutes (you must close it yourself) |
| `objsLeftInBatch()` | how many documents are left in the **current batch** on the client |
| `pretty()` | pretty-print results (in mongosh output is already pretty; kept for compatibility) |
| `readConcern(level)` | the **read concern** for this find (`"local"`, `"majority"`, ...) |
| `readPref(mode)` | the **read preference**: which replica set member to read from (`"primary"`, `"secondary"`, ...) |
| `returnKey()` | return only the **index keys**, not the full documents (in mongosh write `returnKey(true)`) |
| `showRecordId()` | add the storage engine's internal **record id** (`$recordId`) to each result |
| `skip(n)` | skip the first n documents |
| `tailable()` | make a **tailable** cursor on a **capped** collection — it stays open and waits for new documents, like `tail -f` |

Many of them in one runnable script (my addition):

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha" }, { _id: 2, name: "Ravi" }, { _id: 3, name: "Neha" }, { _id: 4, name: "Karan" }
]);
db.students.createIndex({ name: 1 });

// skip + limit = paging (page 2 with 2 per page)
printjson(db.students.find().sort({ _id: 1 }).skip(2).limit(2).toArray());
// result: [ { _id: 3, name: 'Neha' }, { _id: 4, name: 'Karan' } ]

// map: transform every document, get an array back
printjson(db.students.find().sort({ _id: 1 }).map(s => s.name.toUpperCase()));
// result: [ 'ASHA', 'RAVI', 'NEHA', 'KARAN' ]

// hint + min (inclusive) + max (exclusive) on the name index
printjson(db.students.find().hint({ name: 1 }).min({ name: "B" }).max({ name: "N" }).toArray());
// result: [ { _id: 4, name: 'Karan' } ]

// returnKey: only the index key
// (in mongosh pass true: returnKey(true) -- a bare returnKey() did not change the result in my test)
printjson(db.students.find({ name: "Asha" }).hint({ name: 1 }).returnKey(true).toArray());
// result: [ { name: 'Asha' } ]

// showRecordId: adds the internal record id
printjson(Object.keys(db.students.find({ _id: 1 }).showRecordId().next()));
// result: [ '_id', 'name', '$recordId' ]

// batchSize + objsLeftInBatch + isExhausted
const c = db.students.find().sort({ _id: 1 }).batchSize(3);
c.next();
print(c.objsLeftInBatch(), c.isExhausted());
// result: 2 false

// isClosed: becomes true once the cursor has been read to the end
c.toArray();
print(c.isClosed(), c.isExhausted());
// result: true true
// (c.close() closes a cursor early; free cursors you stop reading half-way)

// collation: case-insensitive match
print(db.students.find({ name: "asha" }).collation({ locale: "en", strength: 2 }).itcount());
// result: 1

// comment + maxTimeMS + readPref + readConcern just change how the query runs
print(db.students.find().comment("report page").maxTimeMS(500).readPref("primary").readConcern("local").itcount());
// result: 4

// allowDiskUse needs a sort
print(db.students.find().sort({ name: 1 }).allowDiskUse().next().name);
// result: Asha

// explain: which plan was chosen
print(db.students.find({ name: "Ravi" }).explain().queryPlanner.winningPlan.inputStage.stage);
// result: IXSCAN
```

A tailable cursor needs a **capped** collection:

```javascript
db.log.drop();
db.createCollection("log", { capped: true, size: 4096 });
db.log.insertMany([{ _id: 1, msg: "start" }, { _id: 2, msg: "login Asha" }]);

const t = db.log.find().tailable();
// (mongosh first prints a warning that next() can block on a tailable cursor)
print(t.next().msg);
// result: start
print(t.next().msg);
// result: login Asha
print(t.isClosed());
// result: false     <- still open, waiting for new documents
t.close();
// Careful: a loop like while (t.hasNext()) never ends on a tailable cursor -- hasNext() waits
// for new documents. mongosh also prints a warning about this; use tryNext() to poll instead.
```

One line to remember: **`find()` returns a lazy cursor; read it with `next()`/`forEach()`/`toArray()`, shape it with `sort()`/`skip()`/`limit()`, and count with `countDocuments()`.**

---
← [Database, Collection and Document](01-database-collection-and-document.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Types in MongoDB](03-data-types-in-mongodb.md) →
