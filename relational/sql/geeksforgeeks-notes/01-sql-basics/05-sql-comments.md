# SQL Comments
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

A **comment** is a note in SQL code that the database **ignores**. Use comments to:
- explain what a query does,
- add extra information for other readers,
- switch off part of a query while testing or debugging.

They make long or tricky queries much easier to read.

## 1. Single-line comments
Start with `--`. Everything after it **to the end of that line** is ignored.
```sql
DROP TABLE IF EXISTS learner CASCADE;
CREATE TABLE learner (learner_id INT, name TEXT);
INSERT INTO learner VALUES (1, 'Asha'), (2, 'Ravi');

SELECT * FROM learner;   -- list every learner
-- result: 2 rows (Asha, Ravi)
```

## 2. Multi-line comments
Start with `/*` and end with `*/`. Can cover many lines.

The usual example uses `YEAR(date)`, which is MySQL / SQL Server:
```sql
-- no-run
-- MySQL / SQL Server
SELECT * FROM shop_order WHERE YEAR(placed_on) = 2025;
```
In Postgres use `EXTRACT`:
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30'), (2,'Karan','2025-01-04'), (3,'Asha','2025-07-19');

SELECT order_id, customer
FROM shop_order
WHERE EXTRACT(YEAR FROM placed_on) = 2025;
/* This query lists only the orders
   that were placed during the year 2025.
   Orders from 2024 are skipped. */
-- result:
--  order_id | customer
-- ----------+----------
--         2 | Karan
--         3 | Asha
```

## 3. In-line comments
A short note **inside** a statement, between parts of it. You can use `/* ... */` in the middle of a line, or `--` at the end of a line inside a multi-line statement.
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30');

SELECT customer,          -- who ordered
       placed_on          -- when they ordered
FROM shop_order /* only one table here */ ;
-- result:
--  customer | placed_on
-- ----------+------------
--  Neha     | 2024-12-30
```

Switching code off while debugging (my addition):
```sql
DROP TABLE IF EXISTS shop_order CASCADE;
CREATE TABLE shop_order (order_id INT, customer TEXT, placed_on DATE);
INSERT INTO shop_order VALUES (1,'Neha','2024-12-30'), (2,'Karan','2025-01-04');

SELECT customer
FROM shop_order
-- WHERE customer = 'Neha'      <- filter turned off for now
ORDER BY customer;
-- result: Karan, Neha
```

**In short:** `--` for one line, `/* */` for many lines or in the middle of a line.

---
← [SQL Commands: DDL, DQL, DML, DCL, TCL](04-sql-commands-ddl-dql-dml-dcl-tcl.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Wildcard Characters](06-sql-wildcard-characters.md) →
