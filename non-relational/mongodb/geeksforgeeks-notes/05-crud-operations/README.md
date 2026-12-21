# CRUD Operations

GeeksforGeeks MongoDB tutorial — section 05. Notes are in my own words.

This section is about the four basic actions on data in MongoDB, plus creating and dropping databases and collections, and the main ways to **query** documents.

| Letter | Action | Main mongosh methods |
|---|---|---|
| **C** | Create | `insertOne()`, `insertMany()` (old: `insert()`) |
| **R** | Read | `find()`, `findOne()` + query and projection operators |
| **U** | Update | `updateOne()`, `updateMany()`, `replaceOne()` (old: `update()`) |
| **D** | Delete | `deleteOne()`, `deleteMany()` (old: `remove()`) |
| (combined) | read + write in one atomic step | `findOneAndUpdate()`, `findOneAndReplace()`, `findOneAndDelete()`, `findAndModify()` |
| (structure) | create / drop containers | `use`, `db.createCollection()`, `db.coll.drop()`, `db.dropDatabase()` |

How to run the examples: every ```javascript block below is a complete mongosh script. Save it as `x.js` and run `mongosh --quiet "mongodb://127.0.0.1:27017/<some_test_db>" x.js`. Blocks that start with `// no-run` are syntax templates, shell-only commands, deliberate errors or app code. (my addition)

## Topics

- [x] MongoDB CRUD Operations (overview) → [`01-mongodb-crud-operations.md`](01-mongodb-crud-operations.md)
- [x] Database, Collection and Document → [`02-database-collection-and-document.md`](02-database-collection-and-document.md)
- [x] Create a Database and Collection (mongosh) → [`03-create-a-database-and-collection.md`](03-create-a-database-and-collection.md)
- [x] Create a Database using MongoDB Compass → [`04-create-a-database-using-mongodb-compass.md`](04-create-a-database-using-mongodb-compass.md)
- [x] Drop a Collection → [`05-drop-a-collection.md`](05-drop-a-collection.md)
- [x] Drop a Database → [`06-drop-a-database.md`](06-drop-a-database.md)
- [x] insert() Method (deprecated) → [`07-insert-method.md`](07-insert-method.md)
- [x] insertOne() Method → [`08-insertone-method.md`](08-insertone-method.md)
- [x] insertMany() Method → [`09-insertmany-method.md`](09-insertmany-method.md)
- [x] update() Method (deprecated) → [`10-update-method.md`](10-update-method.md)
- [x] updateOne() Method → [`11-updateone-method.md`](11-updateone-method.md)
- [x] updateMany() Method → [`12-updatemany-method.md`](12-updatemany-method.md)
- [x] Replace Documents (replaceOne) → [`13-replace-documents.md`](13-replace-documents.md)
- [x] deleteOne() Method → [`14-deleteone-method.md`](14-deleteone-method.md)
- [x] deleteMany() Method → [`15-deletemany-method.md`](15-deletemany-method.md)
- [x] find() Method → [`16-find-method.md`](16-find-method.md)
- [x] findOne() Method → [`17-findone-method.md`](17-findone-method.md)
- [x] Query Embedded Documents → [`18-query-embedded-documents.md`](18-query-embedded-documents.md)
- [x] Query an Array → [`19-query-an-array.md`](19-query-an-array.md)
- [x] Query for Null or Missing Fields → [`20-query-for-null-or-missing-fields.md`](20-query-for-null-or-missing-fields.md)
- [x] Query and Projection Operators → [`21-query-and-projection-operators.md`](21-query-and-projection-operators.md)
- [x] findAndModify() Method → [`22-findandmodify-method.md`](22-findandmodify-method.md)
- [x] findOneAndUpdate() Method → [`23-findoneandupdate-method.md`](23-findoneandupdate-method.md)
- [x] findOneAndReplace() Method → [`24-findoneandreplace-method.md`](24-findoneandreplace-method.md)
- [x] findOneAndDelete() Method → [`25-findoneanddelete-method.md`](25-findoneanddelete-method.md)
- [x] Which update/delete method should I use? (my addition) → [`26-which-update-delete-method-should-i-use.md`](26-which-update-delete-method-should-i-use.md)
- [x] SQL ↔ MongoDB CRUD mapping (my addition) → [`27-sql-mongodb-crud-mapping.md`](27-sql-mongodb-crud-mapping.md)
- [x] Mini project: Library Catalogue (my addition) → [`28-mini-project-library-catalogue.md`](28-mini-project-library-catalogue.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
