# MongoDB Tools and Interfaces

GeeksforGeeks MongoDB tutorial — section 04. Notes are in my own words.

You can talk to MongoDB in three main ways: a **cloud service** that runs it for you (**Atlas**), a **graphical tool** (**Compass**), and a **command-line shell** (**mongosh**). This section covers all three.

| Topic | What you learn |
|---|---|
| MongoDB Atlas | what it is, features, account + cluster, database user, IP access list, connecting, MongoDB vs Atlas |
| MongoDB Compass | features, system requirements, install, getting started (10 steps), advantages |
| MongoDB Shell (mongosh) | features, getting started, connecting, basic and advanced commands |

```
                         +----------------------+
   Your app (driver) --> |                      |
   mongosh (CLI)  -----> |  MongoDB server      |   running on your laptop (Community)
   Compass (GUI)  -----> |  (mongod / cluster)  |   or in the cloud (Atlas)
                         +----------------------+
       all three use the same connection string: mongodb://...  or  mongodb+srv://...
```

**How to read the examples.** Every ```javascript block is a mongosh script: it drops its own collections, inserts its own data and prints results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed; I write documents on one line, while `printjson()` spreads them over several lines (same values). Atlas steps are descriptive; I did not create an Atlas account for these notes. (my addition)

## Topics

- [x] MongoDB Atlas → [`01-mongodb-atlas.md`](01-mongodb-atlas.md)
- [x] MongoDB Compass → [`02-mongodb-compass.md`](02-mongodb-compass.md)
- [x] MongoDB Shell (mongosh) → [`03-mongodb-shell.md`](03-mongodb-shell.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
