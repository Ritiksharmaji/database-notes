# MongoDB Exercises, Interview Questions and Cheat Sheet

GeeksforGeeks MongoDB tutorial — section 12. Notes are in my own words.

This section has three parts:

| Part | What is inside | How to use it |
|---|---|---|
| **Exercises** | 30 practice tasks, easy → hard | Try each task first, then open the answer |
| **Interview questions** | 40 short questions and answers, grouped by topic | Read the question, say your answer aloud, then check |
| **Cheat sheet** | mongosh commands, CRUD, operators, stages, indexes, admin, SQL ↔ MongoDB | Keep it open while you code |

The exercises, questions and cheat sheet are all my own. The source pages were only used to see **which topics** are usually tested: inserting, comparison and logical operators, nested fields and arrays, `$in` / `$nin` / `$all`, date ranges, projection, sort / limit / count, update operators (`$set`, `$push`, `$inc`, `$mul`), deletes, aggregation (`$match`, `$group`, `$sort`, `$unwind`), `$lookup`, "records with no related records", single and compound indexes, and cursor loops. On top of these I added the topics the task asked for: `explain()`, schema validation and a transaction. (my addition)

**How every answer block works**
- Each answer is a **self-contained mongosh script**. It drops its collections, inserts its own data and prints the result.
- Run one with: `mongosh --quiet "mongodb://127.0.0.1:27017/practice" answer.js`
- The `// result:` comments show what mongosh really printed (written on one line to save space).
- The transaction exercise starts with `// replset`. It needs a **replica set** (for example `mongodb://127.0.0.1:27018/practice?replicaSet=rs0`), because transactions do not work on a single standalone server.

## Topics

- [x] Part 1: Exercises → [`01-part-1-exercises.md`](01-part-1-exercises.md)
- [x] Part 2: Interview Questions → [`02-part-2-interview-questions.md`](02-part-2-interview-questions.md)
- [x] Part 3: Cheat Sheet → [`03-part-3-cheat-sheet.md`](03-part-3-cheat-sheet.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
