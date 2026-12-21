# Introduction to NoSQL and MongoDB

GeeksforGeeks MongoDB tutorial — section 01. Notes are in my own words.

This section answers three questions: **what NoSQL is**, **what MongoDB is and how it works inside**, and **how MongoDB compares with a relational database** (RDBMS in general, and MySQL in particular).

| Topic | What you learn |
|---|---|
| Hello World + why MongoDB | your first document, and reasons to learn it (my addition) |
| Introduction to NoSQL | the idea, features, popular databases, applications, challenges |
| Types of NoSQL databases | document, key-value, column, graph |
| MongoDB introduction | document structure, sharded cluster, CRUD, features, uses, drivers |
| How MongoDB works | drivers, shell, storage engine, application layer, data layer, data flow |
| RDBMS vs MongoDB | features of each, trade-off, 16-point comparison |
| MongoDB vs MySQL | features, use cases, 11-point comparison |

**How to read the examples.** Every ```javascript block is a mongosh script. It drops its own collections, inserts its own data and prints the results with `printjson()` / `print()`. The `// result:` lines show what mongosh printed. I write documents on one line to save space; `printjson()` spreads them over several lines, but the values are the same. (my addition)

## Topics

- [x] Hello World in MongoDB (my addition) → [`01-hello-world-in-mongodb.md`](01-hello-world-in-mongodb.md)
- [x] Introduction to NoSQL → [`02-introduction-to-nosql.md`](02-introduction-to-nosql.md)
- [x] Types of NoSQL Databases → [`03-types-of-nosql-databases.md`](03-types-of-nosql-databases.md)
- [x] MongoDB: An Introduction → [`04-mongodb-an-introduction.md`](04-mongodb-an-introduction.md)
- [x] How MongoDB Works → [`05-how-mongodb-works.md`](05-how-mongodb-works.md)
- [x] Difference between RDBMS and MongoDB → [`06-difference-between-rdbms-and-mongodb.md`](06-difference-between-rdbms-and-mongodb.md)
- [x] MongoDB vs MySQL → [`07-mongodb-vs-mysql.md`](07-mongodb-vs-mysql.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
