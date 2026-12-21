# Introduction to PostgreSQL
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

**PostgreSQL** (often just "Postgres") is a free, **open-source relational database management system (RDBMS)**. It keeps data in **tables** (rows and columns) and you talk to it with **SQL**.

Main points:
- It is built for **structured data** and cares a lot about **reliability** and **consistency** (data stays correct even after crashes).
- It supports advanced SQL: **transactions**, **indexes**, **views**, **stored procedures/functions**, **triggers**.
- Besides normal relational data it can hold **JSON**, **arrays** and **custom (user-made) data types**.
- It is used where data is large and must be safe: **banking, e-commerce, healthcare, big company (enterprise) systems**.

```
 Before a DBMS                          With PostgreSQL
 -------------                          ---------------
 app A -> file1.csv                     app A --\
 app B -> file2.xlsx   (copies, no      app B ----> PostgreSQL server --> tables, indexes,
 app C -> notes.txt     rules, no       app C --/    (one source of truth,  JSON, logs
                        safe sharing)                rules, many users)
```

## Common data types (quick view)
| Category | Example types | Used for |
|---|---|---|
| Numeric | `integer`, `bigint`, `decimal` | numbers |
| Character | `varchar`, `text` | strings |
| Date and time | `date`, `timestamp` | dates and moments in time |
| Boolean | `boolean` | `TRUE`, `FALSE` or `NULL` |
| JSON | `json`, `jsonb` | JSON documents |

(The full list is in the "Data Types" topic below.)

## Basic SQL operations
After installing, you work either in the **psql shell** or in a GUI SQL editor (pgAdmin, DBeaver, etc.). The three first steps are: **create a table, insert a row, query it**.

```sql
DROP TABLE IF EXISTS courses CASCADE;
-- 1. create a table
CREATE TABLE courses (
  course_id   int PRIMARY KEY,
  course_name varchar(100) NOT NULL,
  fee         numeric(8,2)
);

-- 2. insert data
INSERT INTO courses (course_id, course_name, fee) VALUES (1, 'Intro to SQL', 1499.00);

-- 3. query data
SELECT * FROM courses;
-- result:
--  course_id | course_name  |   fee
-- -----------+--------------+---------
--          1 | Intro to SQL | 1499.00
```

## How PostgreSQL works inside
- Data is stored in **row-based tables** (each row is stored together, a "heap" file per table).
- Data is organised with the **relational model** (tables, keys, relationships).
- **WAL (Write-Ahead Log):** every change is first written to a log file, and only later to the table files. After a crash, Postgres **replays the log**, so committed work is never lost (this gives **durability** and **recovery**).
- **MVCC (Multi-Version Concurrency Control):** when a row is updated, Postgres keeps the **old version** for readers who started earlier and writes a **new version** for the writer. So **readers don't block writers and writers don't block readers**.
- The aim of all this: **consistency, reliability and good performance**.

```
 Client  --UPDATE-->  1) write change to WAL (on disk, sequential, fast)
                      2) change the page in memory (shared buffers)
                      3) COMMIT returns "OK"
                      4) later a checkpoint writes the page to the table file
 Crash after 3? --> on restart, replay WAL --> the change is back.

 MVCC:  row v1 (Asha, 500)  <-- old transaction still reads this
        row v2 (Asha, 200)  <-- new transaction sees this after commit
        (VACUUM later removes v1 when nobody needs it)   (my addition)
```

A transaction either fully happens or not at all:
```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance numeric(10,2) CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha', 500), ('Ravi', 200);

BEGIN;                                    -- move 300 from Asha to Ravi
UPDATE wallet SET balance = balance - 300 WHERE owner = 'Asha';
UPDATE wallet SET balance = balance + 300 WHERE owner = 'Ravi';
COMMIT;                                   -- both changes are saved together

BEGIN;
UPDATE wallet SET balance = 0 WHERE owner = 'Ravi';
ROLLBACK;                                 -- this change is thrown away

SELECT * FROM wallet ORDER BY owner;
-- result:
--  owner | balance
-- -------+---------
--  Asha  |  200.00
--  Ravi  |  500.00
```

## Why choose PostgreSQL over other SQL databases
1. **Open source and free**, with a large, active community.
2. **Advanced SQL**: complex queries, joins, subqueries, views, stored procedures, triggers.
3. **ACID compliant**: transactions are Atomic, Consistent, Isolated, Durable, so data stays correct.
4. **JSON support**: store and query JSON efficiently (`jsonb` can even be indexed).
5. **Extensible**: you can add your own functions, data types and **extensions** (e.g. PostGIS, pg_trgm).
6. **High performance** on big data sets and heavy, complex workloads.
7. **Many programming languages** can use it: Python, Java, C/C++, C#, Node.js, Go, Ruby, Perl, Tcl.

## Applications
1. **Enterprise applications** – large business systems that must not lose data.
2. **Data analytics and warehousing** – storing and crunching large volumes of data.
3. **Financial systems** – banking, where strong transaction handling is needed.
4. **GIS (Geographic Information Systems)** – maps and locations, through the **PostGIS** extension.
5. **Web applications** – back-end database for dynamic websites and web services.

## One line to remember
**PostgreSQL = free, ACID, relational + JSON/arrays/custom types; WAL keeps data safe, MVCC lets many users work at once.**

---
← [My first query (walkthrough)](01-my-first-query.md) | [Section overview](README.md) · [Quick view](notes.md) | [Installing PostgreSQL (Windows, Mac, Linux)](03-installing-postgresql.md) →
