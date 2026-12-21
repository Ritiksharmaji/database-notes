# MongoDB Basics

GeeksforGeeks MongoDB tutorial — section 03. Notes are in my own words.

This section covers the building blocks you use in every MongoDB program: **databases, collections and documents**, the **cursor** that `find()` gives back, the **data types**, the **ObjectId**, how to write a **query**, and the two formats behind it all: **JSON** and **BSON**.

| Topic | What you learn |
|---|---|
| Database, collection, document | the hierarchy, naming rules, 16 MB limit, `_id`, how they are created |
| Cursor | iterating results by hand, `next()`, `forEach()`, `toArray()`, cursor methods |
| Data types | all BSON types you can store, with `$type` checks |
| ObjectId | its 12 bytes, methods, querying by `_id`, ObjectId vs custom `_id` |
| MongoDB query | `find()`, `findOne()`, comparison and logical operators, `limit()` |
| JSON | what it is, structure, data flow, parsing in many languages |
| BSON | why it exists, byte layout, types, tools, BSON vs JSON |

**How to read the examples.** Every ```javascript block is a mongosh script: it drops its own collections, inserts its own data and prints results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed; I write documents on one line, while `printjson()` spreads them over several lines (same values). (my addition)

## Topics

- [x] Database, Collection and Document → [`01-database-collection-and-document.md`](01-database-collection-and-document.md)
- [x] MongoDB Cursor → [`02-mongodb-cursor.md`](02-mongodb-cursor.md)
- [x] Data Types in MongoDB → [`03-data-types-in-mongodb.md`](03-data-types-in-mongodb.md)
- [x] ObjectId in MongoDB → [`04-objectid-in-mongodb.md`](04-objectid-in-mongodb.md)
- [x] MongoDB Query → [`05-mongodb-query.md`](05-mongodb-query.md)
- [x] JSON → [`06-json.md`](06-json.md)
- [x] BSON → [`07-bson.md`](07-bson.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
