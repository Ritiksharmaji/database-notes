# What is SQL
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

**SQL (Structured Query Language)** is the standard language we use to talk to a **relational database**. With SQL we can:
- **store** data (create tables, insert rows),
- **read** data (select rows),
- **change** data (update rows),
- **remove** data (delete rows),
- **manage** the database (users, permissions, transactions).

The syntax reads almost like English (`SELECT name FROM students WHERE marks > 80`), so it is easy to start with, and almost every company that keeps data in tables uses it.

## Writing your first SQL query

### Setting up the environment
There are two kinds of database software:

| Kind | Example | Needs a separate server process? |
|---|---|---|
| **Server-based** | MySQL, PostgreSQL, SQL Server | Yes – you install and start a server, then connect to it |
| **Embedded / file-based** | SQLite | No – the database is just a file used by your program |

Steps for a server-based database:
1. **Install** the database software (for these notes: PostgreSQL 17).
2. **Start** the server (on Mac with Homebrew: `brew services start postgresql@17` – my addition).
3. **Connect** with a client such as `psql` (my addition).

### "Hello World" in SQL
The idea: make a database, pick it, make a table, put one row in, read it back.

The database part (MySQL style, as usually taught):
```sql
-- no-run
-- MySQL: create a database and switch into it
CREATE DATABASE hello_db;
USE hello_db;
```

In PostgreSQL there is no `USE`. You create the database and then **connect** to it (my addition):
```sql
-- no-run
-- PostgreSQL (in psql)
CREATE DATABASE hello_db;
\c hello_db
```

The table part works the same everywhere:
```sql
DROP TABLE IF EXISTS welcome_note CASCADE;

CREATE TABLE welcome_note (
    note_id INT PRIMARY KEY,         -- each row gets a unique number
    message VARCHAR(255)             -- text up to 255 characters
);

INSERT INTO welcome_note (note_id, message)
VALUES (1, 'Hello from Asha!');      -- text values go in single quotes

SELECT message FROM welcome_note;
-- result:
--      message
-- ------------------
--  Hello from Asha!
```
Try it: change `'Hello from Asha!'` to your own name and run the `SELECT` again.

## How SQL works (what happens to a query)
When you send a query, the database does these steps:

```
 You type a query
        │
        ▼
 1. Input        – the query text reaches the database server
        │
        ▼
 2. Parsing      – check the grammar (is this valid SQL? do the tables exist?)
        │
        ▼
 3. Optimization – choose the cheapest way to run it (use an index? which join order?)
        │
        ▼
 4. Execution    – actually read / write the data
        │
        ▼
 5. Output       – send back rows, or a message like "INSERT 0 1"
```

You can see step 3 (the chosen plan) in Postgres with `EXPLAIN` (my addition):
```sql
DROP TABLE IF EXISTS plan_demo CASCADE;
CREATE TABLE plan_demo (id INT PRIMARY KEY, name TEXT);
EXPLAIN (COSTS OFF) SELECT name FROM plan_demo WHERE id = 7;
-- result:
--                    QUERY PLAN
-- ------------------------------------------------
--  Index Scan using plan_demo_pkey on plan_demo
--    Index Cond: (id = 7)
```

## Components of a SQL system
| Component | What it is | Small example |
|---|---|---|
| **Database** | An organised collection of data, kept in tables | `college_db` |
| **Table** | Rows and columns; also holds **rules** (constraints) that keep data correct | `students(student_id, name, marks)` |
| **Index** | A lookup structure so the database can find rows **without reading the whole table** | index on `students(name)` |
| **View** | A **virtual table**: a saved `SELECT` that you query like a table | `top_students` view |
| **Stored procedure** | Saved SQL code you can call again; good for speed and security | `CALL add_student(...)` |
| **Transaction** | A group of statements that **all succeed or all fail** together | money transfer |
| **Security & permissions** | Who may read, change or manage which data | `GRANT SELECT ON students TO ravi` |

## Rules for writing SQL
1. **End each statement with a semicolon `;`.** It tells the database where one statement stops.
2. **Keywords are not case-sensitive.** `SELECT`, `select` and `Select` are the same. (Writing keywords in CAPITALS is a common habit for readability.)
3. **Whitespace is free.** You can split a query over many lines and indent it.
4. **Do not use reserved words as names.** A table called `order` or `select` causes trouble. If you really must, quote it (`"order"` in Postgres, `` `order` `` in MySQL) – but better to choose another name.
5. **Comments:** `-- one line` and `/* many lines */`.
6. **Constraints** like `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `CHECK` keep the data correct.
7. **Text values use single quotes:** `'Neha'`. (In Postgres, double quotes mean an identifier – a table/column name – not text. My addition.)
8. **Naming rules (general guideline):**
   - start with a letter,
   - use only letters, digits and underscore `_`,
   - keep it short (older systems allowed only 30 characters; **Postgres allows 63** – my addition).

These rules can differ a little between database systems.

```sql
DROP TABLE IF EXISTS course CASCADE;
-- same statement, written in two styles
CREATE TABLE course (course_id INT PRIMARY KEY, title TEXT NOT NULL);
insert into COURSE values (1, 'Databases');      -- keywords and names in any case
SELECT
    course_id,
    title                                        -- spread over lines
FROM course;
-- result:
--  course_id |   title
-- -----------+-----------
--          1 | Databases
```

## Benefits of SQL
- **Efficient:** with indexes, lookups in huge tables are fast.
- **Standardized:** there is an ANSI/ISO standard, so the core language is the same in most databases.
- **Scalable:** works for a 10-row table and for a table with millions of rows.
- **Flexible:** vendors add extensions – **PL/SQL** (Oracle), **T-SQL** (SQL Server), **PL/pgSQL** (Postgres, my addition) – and stored procedures.

## Limitations of SQL
- **Complexity:** tuning queries on very large databases can be hard.
- **Scaling out:** classic SQL databases are not ideal for data spread over many machines (highly distributed systems).
- **Dialect differences:** every vendor has its own extra features and small syntax changes (you will see many in these notes).
- **Real-time work:** SQL databases are built mainly for transactional data, not continuous real-time streams.

**In short:** SQL is the common language for relational databases; a query goes input → parse → optimize → execute → output.

---
[Section overview](README.md) · [Quick view](notes.md) | [SQL Data Types](02-sql-data-types.md) →
