# INSERT INTO Statement
> Part of **SQL Queries** (GeeksforGeeks SQL tutorial, section 5). Notes are in my own words.

`INSERT INTO` **adds new rows** to a table. You can:
- add **one row** or **many rows**,
- fill **all columns** or **only some**,
- give the values **directly**, or **copy** them from another table with a `SELECT`.

## 1. Insert into all columns
Values must be in the **same order** as the columns were created.
```sql
-- no-run
INSERT INTO table_name VALUES (value_1, value_2, value_3, ...);
```
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    roll_no INT PRIMARY KEY,
    name    VARCHAR(30),
    city    VARCHAR(30),
    phone   VARCHAR(15),
    age     INT
);
INSERT INTO student VALUES (1, 'Asha', 'Pune', 'XXXXXXXXXX', 19);

SELECT * FROM student;
--  roll_no | name | city |   phone    | age
-- ---------+------+------+------------+-----
--        1 | Asha | Pune | XXXXXXXXXX |  19
```

## 2. Insert into specific columns
You list the columns. Columns you skip get their **default** (here `NULL`, because there is no DEFAULT).
```sql
-- no-run
INSERT INTO table_name (col_1, col_2, col_3) VALUES (value_1, value_2, value_3);
```
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    roll_no INT PRIMARY KEY,
    name    VARCHAR(30),
    city    VARCHAR(30),
    phone   VARCHAR(15),
    age     INT
);
INSERT INTO student (roll_no, name, age) VALUES (2, 'Ravi', 20);

SELECT * FROM student;
--  roll_no | name | city | phone | age
-- ---------+------+------+-------+-----
--        2 | Ravi |      |       |  20
```

Tip (my addition): **always list the columns** in real code. If someone adds a column to the table later, an INSERT without a column list breaks.

## 3. Copy rows from another table: INSERT INTO ... SELECT
Instead of `VALUES`, put a `SELECT`. Every row the SELECT returns is inserted.

| Method | Syntax |
|---|---|
| All columns | `INSERT INTO target SELECT * FROM source;` |
| Some columns | `INSERT INTO target (c1, c2) SELECT c1, c2 FROM source;` |
| Only some rows | `INSERT INTO target SELECT * FROM source WHERE condition;` |

```sql
DROP TABLE IF EXISTS student, old_student CASCADE;
CREATE TABLE old_student (roll_no INT, name VARCHAR(30), city VARCHAR(30), phone VARCHAR(15), age INT);
CREATE TABLE student     (roll_no INT, name VARCHAR(30), city VARCHAR(30), phone VARCHAR(15), age INT);
INSERT INTO old_student VALUES
    (11, 'Neha',  'Delhi',  '9000000011', 22),
    (12, 'Karan', 'Surat',  '9000000012', 19),
    (13, 'Meera', 'Mumbai', '9000000013', 24);

-- Method 1: copy everything
INSERT INTO student SELECT * FROM old_student;
SELECT count(*) FROM student;
-- result: 3

-- Method 2: copy only name and age (other columns become NULL)
TRUNCATE student;
INSERT INTO student (name, age) SELECT name, age FROM old_student;
SELECT roll_no, name, age FROM student ORDER BY name;
--  roll_no | name  | age
-- ---------+-------+-----
--          | Karan |  19
--          | Meera |  24
--          | Neha  |  22

-- Method 3: copy only students older than 20
TRUNCATE student;
INSERT INTO student SELECT * FROM old_student WHERE age > 20;
SELECT name, age FROM student ORDER BY name;
--  name  | age
-- -------+-----
--  Meera |  24
--  Neha  |  22
```

## In short
`INSERT INTO t VALUES (...)` for new data, `INSERT INTO t SELECT ...` to copy data from a query.

---
← [SELECT Query](01-select-query.md) | [Section overview](README.md) · [Quick view](notes.md) | [Insert Multiple Rows](03-insert-multiple-rows.md) →
