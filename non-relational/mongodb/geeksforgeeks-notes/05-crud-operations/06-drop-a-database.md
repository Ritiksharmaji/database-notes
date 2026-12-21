# Drop a Database
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

**Dropping a database** permanently deletes the database and **every collection and document inside it**. Method: `db.dropDatabase()`.

- **Irreversible** — there is no undo.
- Useful to **clean up** unused or test databases.
- Needs **care**, because data is lost.

Quick reminder of the model: MongoDB stores **BSON documents**; collections have a **flexible schema**; it **scales horizontally**; it is built for **fast queries**. A database groups related collections, and one server can hold many databases.

## Why would you drop a database?
1. **Data clean-up and performance**
   - removes clutter that makes management and operations slower;
   - frees disk space taken by old or unused data;
   - may help performance indirectly (less data to back up, cache and scan), depending on the workload.
2. **Development and testing**
   - reset the environment before a fresh test run;
   - remove the temporary data that piles up after many runs;
   - start clean, so old settings do not affect new tests.
3. **Security and compliance**
   - permanently remove **sensitive** data;
   - help meet privacy laws such as **GDPR** (EU), **HIPAA** (US health data) and **CCPA** (California);
   - stop anyone from reading old or confidential data.
4. **Storage management**
   - unused databases still use **disk space** and cost money;
   - they add **admin work**;
   - they make **backup and restore slower** because there is more data.

## Steps (interactive mongosh)
```javascript
// no-run   (interactive shell helpers; never drop a database you are not sure about)
show dbs                 // Step 1: list databases and sizes (empty ones are hidden)
db                       //         check which database you are in now
use old_testdb           // Step 2: switch to the database you want to delete
db.dropDatabase()        // Step 3: drop it
// { ok: 1, dropped: 'old_testdb' }
show dbs                 // Step 4: verify - old_testdb is no longer listed
```

`db.dropDatabase()` always drops the **current** database:
- If you never ran `use`, the current database is **`test`**, so `test` is what gets dropped.
- To delete a database you are **not** in, first switch to it with `use <name>`, then drop.
- Other databases on the same server are **not affected**.

The output has two fields: **`ok: 1`** (success) and **`dropped`** (the name of the database that was removed).

## Runnable version on the current database
This script creates two collections in the **current** test database, drops the whole database, and checks that it is gone:

```javascript
db.students.drop();
db.courses.drop();
db.students.insertOne({ _id: 1, name: "Asha" });
db.courses.insertOne({ _id: 1, title: "DBMS" });

function isListed() {
  return db.adminCommand({ listDatabases: 1, nameOnly: true, filter: { name: db.getName() } })
           .databases.length === 1;
}
print("before: " + isListed());
// result: before: true

const res = db.dropDatabase();
print(res.ok + " " + (res.dropped === db.getName()));
// result: 1 true        (the real output is { ok: 1, dropped: '<current db name>' })

print("after: " + isListed());
// result: after: false
print(db.students.countDocuments());
// result: 0
```

## Precautions before dropping
1. **Back up** first if the data may be needed later, for example with `mongodump`.
2. **Check the name** of the current database (`db`) before you run `db.dropDatabase()`.
3. **Permissions** — your user needs a role that allows `dropDatabase` (for example `dbAdmin` on that database, or a cluster admin role).

```bash
# back up one database to a folder before dropping it (my addition: example names)
mongodump --uri="mongodb://127.0.0.1:27017" --db=old_testdb --out=./backup-before-drop
```

One line to remember: **`db.dropDatabase()` deletes the database you are currently in, with all its collections — check `db` first.**

---
← [Drop a Collection](05-drop-a-collection.md) | [Section overview](README.md) · [Quick view](notes.md) | [insert() Method (deprecated)](07-insert-method.md) →
