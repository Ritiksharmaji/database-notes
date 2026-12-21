# SQL Sequences
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

A **sequence** is a separate database object that **hands out unique numbers** one after another – perfect for ids and primary keys.
- You decide **start, step, minimum, maximum**.
- **A number is never given out twice, even after a ROLLBACK** – the used number is simply lost, so gaps can appear.

## How it works
A sequence remembers its **last value**. Each call of "next value" adds the **increment** and returns the result. When it hits its limit it either **stops with an error** or, with `CYCLE`, **starts again**.

## Syntax
```sql
-- no-run
-- Oracle style (as usually taught)
CREATE SEQUENCE sequence_name
    START WITH  initial_value
    INCREMENT BY increment_value     -- may be negative
    MINVALUE    min_value
    MAXVALUE    max_value
    CYCLE | NOCYCLE;
```
| Part | Meaning |
|---|---|
| `START WITH` | first number given out |
| `INCREMENT BY` | step; negative = counts down |
| `MINVALUE` / `MAXVALUE` | lowest / highest allowed number |
| `CYCLE` / `NOCYCLE` | restart after the limit, or stop with an error |

Postgres uses the same words, except it writes **`NO CYCLE`** (with a space). I tried `NOCYCLE` in Postgres and got `ERROR: syntax error at or near "NOCYCLE"`.

| Use next value | Oracle | SQL Server | PostgreSQL |
|---|---|---|---|
| next number | `seq.NEXTVAL` | `NEXT VALUE FOR seq` | `nextval('seq')` |
| last number in my session | `seq.CURRVAL` | – | `currval('seq')` |

## Example 1: ascending sequence with CYCLE
The classic version is 1 to 100 with `MINVALUE 0`. To **see** the cycle, I use a small maximum of 4:
```sql
DROP SEQUENCE IF EXISTS sequence_1;

CREATE SEQUENCE sequence_1
    START WITH 1
    INCREMENT BY 1
    MINVALUE 0
    MAXVALUE 4
    CYCLE;

SELECT string_agg(nextval('sequence_1')::text, ', ') AS numbers
FROM generate_series(1, 7);
-- result:
--        numbers
-- ---------------------
--  1, 2, 3, 4, 0, 1, 2
```
Notice: after the max (4) an ascending sequence restarts at **MINVALUE** (here 0), **not** at the START value (1). With `MINVALUE 0`, a "1 to 100" sequence actually cycles back to 0. Set `MINVALUE 1` if you want it to restart at 1. (my addition)

## Example 2: descending sequence
Start high and step by −1. Here 4 down to 1 so the cycle is visible:
```sql
DROP SEQUENCE IF EXISTS sequence_2;

CREATE SEQUENCE sequence_2
    START WITH 4
    INCREMENT BY -1
    MINVALUE 1
    MAXVALUE 4
    CYCLE;

SELECT string_agg(nextval('sequence_2')::text, ', ') AS numbers
FROM generate_series(1, 6);
-- result:
--       numbers
-- ------------------
--  4, 3, 2, 1, 4, 3
```
A descending sequence restarts at **MAXVALUE** after reaching the minimum.

`NO CYCLE` stops instead (my addition):
```sql
-- no-run
CREATE SEQUENCE token_seq START WITH 1 MAXVALUE 2 NO CYCLE;
SELECT nextval('token_seq');   -- 1
SELECT nextval('token_seq');   -- 2
SELECT nextval('token_seq');
-- real output:
-- ERROR:  nextval: reached maximum value of sequence "token_seq" (2)
```

## Using a sequence when inserting
One sequence can feed ids to **several tables**, so numbers stay unique across all of them.
```sql
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS teachers CASCADE;
DROP SEQUENCE IF EXISTS person_id_seq;

CREATE SEQUENCE person_id_seq START WITH 1 INCREMENT BY 1;

CREATE TABLE students (id INT PRIMARY KEY, name CHAR(20));
CREATE TABLE teachers (id INT PRIMARY KEY, name CHAR(20));

INSERT INTO students VALUES (nextval('person_id_seq'), 'Asha');
INSERT INTO students VALUES (nextval('person_id_seq'), 'Ravi');
INSERT INTO teachers VALUES (nextval('person_id_seq'), 'Mrs. Kapoor');   -- same sequence
INSERT INTO students VALUES (nextval('person_id_seq'), 'Neha');

SELECT 'student' AS kind, id, trim(name) AS name FROM students
UNION ALL
SELECT 'teacher', id, trim(name) FROM teachers
ORDER BY id;
-- result:
--   kind   | id |    name
-- ---------+----+-------------
--  student |  1 | Asha
--  student |  2 | Ravi
--  teacher |  3 | Mrs. Kapoor
--  student |  4 | Neha

-- currval = the last number THIS session got (my addition)
SELECT currval('person_id_seq') AS last_given;
-- result: 4
```
A neater way is to make the sequence the column **default**, so inserts do not mention it:
`id INT DEFAULT nextval('person_id_seq') PRIMARY KEY` (my addition; used in the mini project below).

## Numbers are not reused after ROLLBACK
```sql
DROP TABLE IF EXISTS ticket CASCADE;
DROP SEQUENCE IF EXISTS ticket_seq;
CREATE SEQUENCE ticket_seq;
CREATE TABLE ticket (ticket_no INT DEFAULT nextval('ticket_seq') PRIMARY KEY, holder TEXT);

INSERT INTO ticket (holder) VALUES ('Asha');          -- gets 1
BEGIN;
  INSERT INTO ticket (holder) VALUES ('Ravi');        -- gets 2 ...
ROLLBACK;                                             -- ... row undone, number 2 is NOT given back
INSERT INTO ticket (holder) VALUES ('Neha');          -- gets 3

SELECT * FROM ticket ORDER BY ticket_no;
-- result:
--  ticket_no | holder
-- -----------+--------
--          1 | Asha
--          3 | Neha
```
So **never** expect ids with no gaps (e.g. for invoice numbers that must be continuous, use a different design).

## Cache in sequences
- `CACHE n` keeps the next **n numbers ready in memory**, so the database does not write to disk for every `nextval` → **faster**.
- Example: with `CACHE 15`, 15 numbers are reserved at once. If the server restarts (or, in Postgres, the session ends) before they are used, those numbers are **skipped → gaps**.
- `NOCACHE` (Oracle) / `CACHE 1` (Postgres default) means fewer gaps but slower.
```sql
DROP SEQUENCE IF EXISTS sequence_3;
CREATE SEQUENCE sequence_3 START WITH 1 INCREMENT BY 1 CACHE 15;

SELECT sequencename, start_value, increment_by, cache_size
FROM pg_sequences WHERE sequencename = 'sequence_3';
-- result:
--  sequencename | start_value | increment_by | cache_size
-- --------------+-------------+--------------+------------
--  sequence_3   |           1 |            1 |         15
```
In Postgres the cache is **per session**: two sessions using a `CACHE 15` sequence might get 1, 2, 3... and 16, 17, 18... – unique, but not in order of time (my addition).

## Features of sequences
- **Order:** can count up or down.
- **Reusable:** one sequence can serve many tables.
- **Independent:** not tied to any single table.
- **Efficient:** no need to work out the next id by hand (no `SELECT max(id)+1`, which breaks when two users insert at once).

**In short:** a sequence is a stand-alone number generator: `START`, `INCREMENT`, `MIN/MAX`, `CYCLE`, `CACHE`; numbers are never reused, so gaps are normal.

---
← [SQL Auto Increment](08-sql-auto-increment.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Student Management System](10-mini-project-student-management-system.md) →
