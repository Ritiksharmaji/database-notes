# My first query (walkthrough)
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

(my addition) Before the theory, here is the whole loop once: **make a database → connect → make a table → add rows → read them back**.

## Step 1: Create a database (from the shell)
```bash
createdb pgnotes_tmp_first          # makes an empty database
psql -d pgnotes_tmp_first           # opens the psql shell inside it
```
`createdb` is a small program that ships with PostgreSQL. It just sends `CREATE DATABASE ...` to the server for you.

## Step 2: Look around with psql meta-commands
Inside `psql`, commands that start with a **backslash** are **meta-commands**. They are handled by psql itself, not by the server, and they do **not** need a `;`.

| Command | What it shows |
|---|---|
| `\l` | list all databases |
| `\c dbname` | connect (switch) to another database |
| `\conninfo` | which database / user / port you are on now |
| `\dt` | list tables in the current database |
| `\d table` | describe one table (columns, types, indexes) |
| `\du` | list roles (users) |
| `\dn` | list schemas |
| `\di` | list indexes |
| `\df` | list functions |
| `\?` / `\h` | help for meta-commands / help for SQL commands (`\h CREATE TABLE`) |
| `\q` | quit psql |

## Step 3: Create a table, insert, select
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
  id    serial PRIMARY KEY,      -- 1, 2, 3 ... filled in automatically
  name  text NOT NULL,
  city  text
);

INSERT INTO students (name, city)
VALUES ('Asha', 'Pune'), ('Ravi', 'Delhi')
RETURNING id, name;              -- Postgres can hand back the new rows at once
-- result:
--  id | name
-- ----+------
--   1 | Asha
--   2 | Ravi

SELECT * FROM students;
-- result:
--  id | name | city
-- ----+------+-------
--   1 | Asha | Pune
--   2 | Ravi | Delhi
```

## Step 4: Check the table from psql
```bash
psql -d pgnotes_tmp_first -c '\dt'
#          List of relations
#  Schema |   Name   | Type  | Owner
# --------+----------+-------+-------
#  public | students | table | apple
# (1 row)

psql -d pgnotes_tmp_first -c '\d students'
#  Column |  Type   | Collation | Nullable |               Default
# --------+---------+-----------+----------+--------------------------------------
#  id     | integer |           | not null | nextval('students_id_seq'::regclass)
#  name   | text    |           | not null |
#  city   | text    |           |          |
# Indexes:
#     "students_pkey" PRIMARY KEY, btree (id)

dropdb pgnotes_tmp_first            # clean up
```
Notice what `\d` tells us: `serial` is really an `integer` with a **default** that calls `nextval()` on a **sequence**, and `PRIMARY KEY` created a **btree index** called `students_pkey`.

## In short
`createdb` → `psql -d db` → `CREATE TABLE` → `INSERT ... RETURNING` → `SELECT` → check with `\dt` and `\d`.

---
[Section overview](README.md) · [Quick view](notes.md) | [Introduction to PostgreSQL](02-introduction-to-postgresql.md) →
