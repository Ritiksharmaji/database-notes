# UNION ALL
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**UNION ALL** also stacks results, but it **keeps every row, duplicates included**.
- Same rules: same number of columns, compatible types.
- It is **faster** than `UNION` because it does not need to search for and remove duplicates.

## Syntax
```sql
-- no-run
SELECT columns FROM table1
UNION ALL
SELECT columns FROM table2;
```

## Examples
```sql
DROP TABLE IF EXISTS students, trip_details CASCADE;
CREATE TABLE students (roll_no int, name text, age int);
CREATE TABLE trip_details (roll_no int, name text, age int);
INSERT INTO students VALUES (1,'Asha',17),(2,'Ravi',16),(3,'Neha',18);
INSERT INTO trip_details VALUES (1,'Asha',17),(4,'Karan',19),(3,'Neha',18);

-- intro: two columns, no filter
SELECT roll_no, name FROM students
UNION ALL
SELECT roll_no, name FROM trip_details;
--  1 | Asha
--  2 | Ravi
--  3 | Neha
--  1 | Asha      <- duplicate kept
--  4 | Karan
--  3 | Neha      <- duplicate kept

-- 1) a single column with the same name in both tables
SELECT name FROM students UNION ALL SELECT name FROM trip_details;
--  Asha, Ravi, Neha, Asha, Karan, Neha   (6 rows)

-- 2) alias to give the output column one clear name
SELECT roll_no AS identifier FROM students
UNION ALL
SELECT roll_no FROM trip_details;
--  identifier: 1, 2, 3, 1, 4, 3

-- UNION ALL with WHERE: each SELECT has its own filter, applied before combining
SELECT name, age FROM students WHERE age > 16
UNION ALL
SELECT name, age FROM trip_details WHERE age >= 18;
--  Asha  | 17
--  Neha  | 18
--  Karan | 19
--  Neha  | 18
```

## UNION vs UNION ALL
| | UNION | UNION ALL |
|---|---|---|
| Duplicates | removed | kept |
| Speed | slower (extra sort/hash step) | faster |
| Use when | you need unique rows | you know there are no duplicates, or you want them |

**In short:** if duplicates do not matter, prefer `UNION ALL`.

---
← [UNION Operator](07-union-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [EXCEPT Operator](09-except-operator.md) →
