# Data Constraints
> Source topics: GeeksforGeeks SQL tutorial, section 4. Notes are in my own words.

A **constraint** is a rule that the database checks every time you `INSERT` or `UPDATE` a row. If the new row breaks the rule, the database **rejects the statement** and the bad data never gets in.

Quick map of this section:

| Constraint | What it stops | Where you write it |
|---|---|---|
| `NOT NULL` | empty (NULL) values | column level |
| `PRIMARY KEY` | duplicates **and** NULLs in the row id | column or table level |
| `FOREIGN KEY` | values that do not exist in the parent table | column or table level |
| Composite key | duplicate **combinations** of 2+ columns | table level |
| `UNIQUE` | duplicate values (NULLs are allowed) | column or table level |
| Alternate key | (a design idea) other unique columns, made with `UNIQUE` | column or table level |
| `CHECK` | values that fail a condition | column or table level |
| `DEFAULT` | (not a stop rule) fills a value when you leave it out | column level |

How I show errors in these notes: a **runnable** `DO` block that catches the error with `EXCEPTION` and prints it with `RAISE NOTICE`, or a `-- no-run` block with the real PostgreSQL 17 error message copied from my terminal.

## ===== NOT NULL Constraint =====
A **NOT NULL** constraint says: *this column must always have a value*. A row with `NULL` in that column is rejected.

NOT NULL vs PRIMARY KEY:
- `NOT NULL` only checks that **a value is present**. Two rows can still have the same value.
- `PRIMARY KEY` checks that a value is present **and** that it is **unique**.

Key points:
- Use it for **mandatory fields** (name, email, account number...).
- It is checked on **INSERT and on UPDATE** (you cannot later set the column to NULL).
- It is a **column-level** rule (it belongs to one column only).

### Syntax
```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column1 data_type(size) NOT NULL,
    column2 data_type(size) NOT NULL,
    column3 data_type(size)            -- this one may be NULL
);
```
Parts:
1. `CREATE TABLE table_name` – makes the table.
2. `column data_type(size)` – the column and its type.
3. `NOT NULL` – the keyword that forbids empty values.

There are **two ways** to add it:
1. While **creating** the table (inside the column definition).
2. On an **existing** table with `ALTER TABLE`.

### Example 1: NOT NULL while creating a table
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT NOT NULL,
    full_name  VARCHAR(50),        -- may be NULL
    city       VARCHAR(30)         -- may be NULL
);

INSERT INTO student VALUES (1, 'Asha', 'Pune');
INSERT INTO student VALUES (2, NULL, 'Delhi');     -- fine: full_name may be NULL

DO $$
BEGIN
    INSERT INTO student VALUES (NULL, 'Ravi', 'Agra');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "student_id" of relation "student" violates not-null constraint

SELECT * FROM student ORDER BY student_id;
--  student_id | full_name | city
-- ------------+-----------+-------
--           1 | Asha      | Pune
--           2 |           | Delhi
```

The same error without catching it (tested by hand):
```sql
-- no-run
INSERT INTO student VALUES (NULL, 'Ravi', 'Agra');
-- ERROR:  null value in column "student_id" of relation "student" violates not-null constraint
-- DETAIL:  Failing row contains (null, Ravi, Agra).
```

### Example 2: NOT NULL together with PRIMARY KEY
A column can carry many rules. Here `emp_id` is `NOT NULL` **and** the primary key (the PK already implies NOT NULL, writing both is just extra clear).
```sql
DROP TABLE IF EXISTS emp CASCADE;
CREATE TABLE emp (
    emp_id  INT NOT NULL PRIMARY KEY,
    name    VARCHAR(40) NOT NULL,
    country VARCHAR(30),
    age     INT,
    salary  NUMERIC(10,2)
);

INSERT INTO emp VALUES
    (1, 'Neha',  'India', 28, 52000),
    (2, 'Karan', 'India', 31, 61000),
    (3, 'Meera', 'Nepal', 25, 43000);

DO $$
BEGIN
    INSERT INTO emp VALUES (NULL, 'Vikram', 'India', 40, 70000);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "emp_id" of relation "emp" violates not-null constraint

SELECT count(*) FROM emp;
-- result: 3
```

### Example 3: Adding NOT NULL to an existing table
The command is **different in each database**:

```sql
-- no-run
-- MySQL: repeat the full column definition with MODIFY
ALTER TABLE student MODIFY student_id INT NOT NULL;

-- Oracle
ALTER TABLE student MODIFY (student_id NOT NULL);

-- SQL Server: repeat the type with ALTER COLUMN
ALTER TABLE student ALTER COLUMN student_id INT NOT NULL;
```

| Database | Add NOT NULL | Remove NOT NULL |
|---|---|---|
| PostgreSQL | `ALTER COLUMN c SET NOT NULL` | `ALTER COLUMN c DROP NOT NULL` |
| MySQL | `MODIFY c INT NOT NULL` | `MODIFY c INT NULL` |
| SQL Server | `ALTER COLUMN c INT NOT NULL` | `ALTER COLUMN c INT NULL` |
| Oracle | `MODIFY (c NOT NULL)` | `MODIFY (c NULL)` |

PostgreSQL version (runnable). **(my addition)** If the column already has NULLs, adding NOT NULL fails, so fix the old rows first.
```sql
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (
    student_id INT,
    full_name  VARCHAR(50)
);
INSERT INTO student VALUES (1, 'Asha'), (NULL, 'Ravi');

-- Try to add the rule while a NULL is still there
DO $$
BEGIN
    ALTER TABLE student ALTER COLUMN student_id SET NOT NULL;
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Cannot add yet: %', SQLERRM;
END $$;
-- NOTICE:  Cannot add yet: column "student_id" of relation "student" contains null values

-- Fix the old data, then add the rule
UPDATE student SET student_id = 2 WHERE student_id IS NULL;
ALTER TABLE student ALTER COLUMN student_id SET NOT NULL;

DO $$
BEGIN
    INSERT INTO student VALUES (NULL, 'Neha');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected: %', SQLERRM;
END $$;
-- NOTICE:  Rejected: null value in column "student_id" of relation "student" violates not-null constraint

-- UPDATE to NULL is also blocked
DO $$
BEGIN
    UPDATE student SET student_id = NULL WHERE full_name = 'Asha';
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'Rejected update: %', SQLERRM;
END $$;
-- NOTICE:  Rejected update: null value in column "student_id" of relation "student" violates not-null constraint
```

### In short
NOT NULL = "this field is required". It does not stop duplicates.

## ===== PRIMARY KEY Constraint =====
A **primary key (PK)** is the column (or group of columns) that **uniquely identifies every row**.

Rules:
- **No duplicates** – two rows can never have the same PK value.
- **No NULLs** – every row must have a PK value.
- **Only one PK per table** – but that one PK may contain **several columns**.
- The database **automatically builds a unique index** on the PK, so searching by PK is fast.

### Types of primary key
| Type | Columns | Example |
|---|---|---|
| **Simple** | one column | `account_no` |
| **Composite** | two or more columns | `(order_id, product_id)` |

### Syntax
```sql
-- no-run
-- 1) column level (simple key only)
CREATE TABLE table_name (
    col1 data_type PRIMARY KEY,
    col2 data_type
);

-- 2) table level (works for simple and composite keys)
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    PRIMARY KEY (col1, col2)
);

-- 3) on an existing table, with a name for the constraint
ALTER TABLE table_name
    ADD CONSTRAINT constraint_name PRIMARY KEY (col1);
```

### Example 1: PK while creating the table, plus the two errors
```sql
DROP TABLE IF EXISTS persons CASCADE;
CREATE TABLE persons (
    person_id  INT PRIMARY KEY,
    last_name  VARCHAR(30) NOT NULL,
    first_name VARCHAR(30),
    age        INT
);

INSERT INTO persons VALUES (1, 'Sharma', 'Asha', 24);
INSERT INTO persons VALUES (2, 'Verma',  'Ravi', 29);

-- duplicate id
DO $$
BEGIN
    INSERT INTO persons VALUES (1, 'Gupta', 'Neha', 22);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE 'Duplicate rejected: %', SQLERRM;
END $$;
-- NOTICE:  Duplicate rejected: duplicate key value violates unique constraint "persons_pkey"

-- NULL id
DO $$
BEGIN
    INSERT INTO persons VALUES (NULL, 'Mehta', 'Karan', 30);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'NULL rejected: %', SQLERRM;
END $$;
-- NOTICE:  NULL rejected: null value in column "person_id" of relation "persons" violates not-null constraint

SELECT * FROM persons ORDER BY person_id;
--  person_id | last_name | first_name | age
-- -----------+-----------+------------+-----
--          1 | Sharma    | Asha       |  24
--          2 | Verma     | Ravi       |  29
```

Real error text when not caught (tested by hand):
```sql
-- no-run
INSERT INTO persons VALUES (1, 'Gupta', 'Neha', 22);
-- ERROR:  duplicate key value violates unique constraint "persons_pkey"
-- DETAIL:  Key (person_id)=(1) already exists.
```
Notice the automatic name: PostgreSQL calls the PK constraint `<table>_pkey`.

### Example 2: Adding a named PK to an existing table
A table can have only one PK, so this works only on a table that does **not** already have one.
```sql
DROP TABLE IF EXISTS persons CASCADE;
CREATE TABLE persons (
    person_id  INT,
    last_name  VARCHAR(30),
    first_name VARCHAR(30)
);
INSERT INTO persons VALUES (1, 'Sharma', 'Asha'), (2, 'Verma', 'Ravi');

ALTER TABLE persons ADD CONSTRAINT pk_person PRIMARY KEY (person_id);

DO $$
BEGIN
    INSERT INTO persons VALUES (2, 'Gupta', 'Neha');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "pk_person"

-- (my addition) a second PK is not allowed
DO $$
BEGIN
    ALTER TABLE persons ADD CONSTRAINT pk_second PRIMARY KEY (last_name);
EXCEPTION WHEN invalid_table_definition THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  multiple primary keys for table "persons" are not allowed

-- (my addition) see the index the PK created
SELECT indexname FROM pg_indexes WHERE tablename = 'persons';
-- result: pk_person
```

### Benefits of a primary key
- **Fast lookup** – the automatic index makes `WHERE person_id = ...` quick.
- **Relationships** – a foreign key in another table points to it.
- **Clean data** – no duplicate or missing ids.

### In short
PK = NOT NULL + UNIQUE + only one per table + automatic index.

## ===== FOREIGN KEY Constraint =====
A **foreign key (FK)** is a column in one table (the **child**) whose values must **match an existing value** in another table (the **parent**), usually the parent's primary key.

This rule is called **referential integrity**: a child row can never point to a parent that does not exist.

```
  PARENT: student                         CHILD: enrolment
  +------------+-------+                  +--------+------------+------------+
  | student_id | name  |                  | enr_id | course     | student_id |
  +------------+-------+                  +--------+------------+------------+
  | 1          | Asha  | <--------------- | 10     | DBMS       | 1          |
  | 2          | Ravi  | <--------------- | 11     | Java       | 2          |
  +------------+-------+                  | 12     | Python     | 5   (X)    |  <- no student 5: rejected
                                          +--------+------------+------------+
```

Key points:
- The FK keeps the two tables **consistent**.
- You choose what happens when the parent row is deleted or its key is changed: **RESTRICT / NO ACTION** (block it, the default), **CASCADE** (do the same to the child rows), and more.

### Syntax
```sql
-- no-run
-- inside CREATE TABLE (works for one or many columns)
CREATE TABLE child_table (
    col1 data_type,
    col2 data_type,
    CONSTRAINT fk_name FOREIGN KEY (col1, col2)
        REFERENCES parent_table (pcol1, pcol2)
);

-- on an existing table
ALTER TABLE child_table
    ADD CONSTRAINT fk_name FOREIGN KEY (col1)
    REFERENCES parent_table (pcol1);
```

### Setup + Example 1: insert into child with a missing parent
```sql
DROP TABLE IF EXISTS enrolment, student CASCADE;
CREATE TABLE student (
    student_id INT PRIMARY KEY,
    name       VARCHAR(40) NOT NULL,
    city       VARCHAR(30),
    dob        DATE
);
CREATE TABLE enrolment (
    enr_id     INT PRIMARY KEY,
    course     VARCHAR(30),
    teacher    VARCHAR(30),
    student_id INT,
    CONSTRAINT fk_student FOREIGN KEY (student_id) REFERENCES student (student_id)
);

INSERT INTO student VALUES (1, 'Asha', 'Pune',  '2003-04-12'),
                           (2, 'Ravi', 'Delhi', '2002-11-30');
INSERT INTO enrolment VALUES (10, 'DBMS', 'Mr Rao', 1),
                             (11, 'Java', 'Ms Iyer', 2);

DO $$
BEGIN
    INSERT INTO enrolment VALUES (12, 'Python', 'Mr Rao', 5);
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  insert or update on table "enrolment" violates foreign key constraint "fk_student"

SELECT e.enr_id, e.course, s.name
FROM enrolment e JOIN student s ON s.student_id = e.student_id
ORDER BY e.enr_id;
--  enr_id | course | name
-- --------+--------+------
--      10 | DBMS   | Asha
--      11 | Java   | Ravi
```

### Example 2: delete a parent that is still used
```sql
DROP TABLE IF EXISTS enrolment, student CASCADE;
CREATE TABLE student (student_id INT PRIMARY KEY, name VARCHAR(40));
CREATE TABLE enrolment (
    enr_id     INT PRIMARY KEY,
    course     VARCHAR(30),
    student_id INT REFERENCES student (student_id)
);
INSERT INTO student VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO enrolment VALUES (10, 'DBMS', 1);

DO $$
BEGIN
    DELETE FROM student WHERE student_id = 1;
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  update or delete on table "student" violates foreign key constraint "enrolment_student_id_fkey" on table "enrolment"

-- Ravi has no enrolment, so deleting him is fine
DELETE FROM student WHERE student_id = 2;
SELECT * FROM student;
--  student_id | name
-- ------------+------
--           1 | Asha
```

Real messages (tested by hand), including the DETAIL line:
```sql
-- no-run
INSERT INTO enrolment VALUES (12, 'Python', 5);
-- ERROR:  insert or update on table "enrolment" violates foreign key constraint "enrolment_student_id_fkey"
-- DETAIL:  Key (student_id)=(5) is not present in table "student".

DELETE FROM student WHERE student_id = 1;
-- ERROR:  update or delete on table "student" violates foreign key constraint "enrolment_student_id_fkey" on table "enrolment"
-- DETAIL:  Key (student_id)=(1) is still referenced from table "enrolment".
```

### ON DELETE / ON UPDATE actions (my addition)
The page only names CASCADE and RESTRICT. All options:

| Action | When the parent row is deleted / its key changes |
|---|---|
| `NO ACTION` (default) | error (checked at end of statement) |
| `RESTRICT` | error (checked immediately) |
| `CASCADE` | delete / update the child rows too |
| `SET NULL` | child FK column becomes NULL |
| `SET DEFAULT` | child FK column gets its default |

```sql
DROP TABLE IF EXISTS enrolment, student CASCADE;
CREATE TABLE student (student_id INT PRIMARY KEY, name VARCHAR(40));
CREATE TABLE enrolment (
    enr_id     INT PRIMARY KEY,
    course     VARCHAR(30),
    student_id INT REFERENCES student (student_id)
                   ON DELETE CASCADE
                   ON UPDATE CASCADE
);
INSERT INTO student VALUES (1, 'Asha'), (2, 'Ravi');
INSERT INTO enrolment VALUES (10, 'DBMS', 1), (11, 'Java', 1), (12, 'C', 2);

UPDATE student SET student_id = 20 WHERE student_id = 2;   -- child follows
DELETE FROM student WHERE student_id = 1;                  -- Asha's 2 rows go too

SELECT * FROM enrolment;
--  enr_id | course | student_id
-- --------+--------+------------
--      12 | C      |         20
```

### In short
FK = "this value must already exist in the parent table". It protects the link in both directions: bad inserts into the child and unsafe deletes from the parent.

## ===== Composite Key =====
A **composite key** is a primary key made of **two or more columns**. Each column alone may repeat, but the **combination** must be unique (and none of the columns may be NULL).

```
order_id | product_id      combination      ok?
---------+-----------
  501    |   1             (501, 1)          yes
  501    |   2             (501, 2)          yes  -> 501 repeats, product differs
  502    |   1             (502, 1)          yes  -> product 1 repeats, order differs
  501    |   1             (501, 1)          NO   -> same pair again
```

### Syntax
```sql
-- no-run
CREATE TABLE table_name (
    column_1 data_type,
    column_2 data_type,
    ...
    PRIMARY KEY (column_1, column_2)
);
```

### Example 1: order lines
```sql
DROP TABLE IF EXISTS order_items CASCADE;
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT,
    price      NUMERIC(10,2),
    PRIMARY KEY (order_id, product_id)
);

INSERT INTO order_items VALUES
    (501, 1, 2, 250.00),
    (501, 2, 1, 999.00),
    (502, 1, 5, 250.00);

DO $$
BEGIN
    INSERT INTO order_items VALUES (501, 1, 3, 250.00);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "order_items_pkey"

SELECT * FROM order_items ORDER BY order_id, product_id;
--  order_id | product_id | quantity | price
-- ----------+------------+----------+--------
--       501 |          1 |        2 | 250.00
--       501 |          2 |        1 | 999.00
--       502 |          1 |        5 | 250.00
```

### Example 2: students identified by roll number + mobile
```sql
DROP TABLE IF EXISTS class_student CASCADE;
CREATE TABLE class_student (
    roll_no INT,
    name    VARCHAR(30),
    class   VARCHAR(10),
    section CHAR(1),
    mobile  VARCHAR(10),
    PRIMARY KEY (roll_no, mobile)
);

INSERT INTO class_student VALUES
    (1, 'Asha',  '10', 'A', '9876500001'),
    (1, 'Ravi',  '10', 'B', '9876500002'),   -- roll 1 again, other mobile: ok
    (2, 'Neha',  '10', 'A', '9876500003'),
    (3, 'Karan', '10', 'B', '9876500004');

SELECT count(*) FROM class_student;
-- result: 4
```

Dialect note: in MySQL (default mode) you may see strings in double quotes like `"ASHA"`. In standard SQL and PostgreSQL, double quotes mean a **column/table name**, so always use **single quotes** for text.
```sql
-- no-run
-- MySQL only (default sql_mode): double-quoted string
INSERT INTO class_student VALUES (4, "Meera", "10", "A", "9876500005");
-- PostgreSQL: ERROR:  column "Meera" does not exist
```

### In short
Composite key = one PK, many columns; uniqueness is checked on the **whole tuple**.

## ===== UNIQUE Constraint =====
A **UNIQUE** constraint stops **duplicate values** in a column (or in a group of columns). Unlike a primary key, it **allows NULL**.

Key points:
- Works on **one column** or a **combination** of columns.
- A table can have **many** UNIQUE constraints (but only one PK).
- Can be added or removed later with `ALTER TABLE`.
- Most databases build an index behind it; how exactly depends on the database (PostgreSQL always creates a unique index).

### NULL handling
- Only **non-NULL** values must be different.
- **Many NULLs are allowed**, because one NULL is never "equal" to another NULL.
- **(my addition)** SQL Server is the exception: a plain UNIQUE column allows only **one** NULL. PostgreSQL 15+ lets you choose with `UNIQUE NULLS NOT DISTINCT`.

### Syntax
```sql
-- no-run
-- column level
CREATE TABLE table_name (
    col1 data_type UNIQUE,
    col2 data_type
);

-- table level, several columns together
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    UNIQUE (col1, col2)
);
```

### Example A: many NULLs ok, duplicate value not ok
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id INT,
    email    VARCHAR(100) UNIQUE
);

INSERT INTO staff VALUES (1, NULL), (2, NULL), (3, NULL);   -- all accepted
INSERT INTO staff VALUES (4, 'asha@mail.com');

DO $$
BEGIN
    INSERT INTO staff VALUES (5, 'asha@mail.com');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "staff_email_key"

SELECT count(*) AS total, count(email) AS with_email FROM staff;
--  total | with_email
-- -------+------------
--      4 |          1
```

### Example 1: single-column UNIQUE next to a PK
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40),
    email       VARCHAR(100) UNIQUE,
    country     VARCHAR(30)
);
INSERT INTO customers VALUES (1, 'Ravi', 'ravi@mail.com', 'India'),
                             (2, 'Neha', 'neha@mail.com', 'India');

DO $$
BEGIN
    INSERT INTO customers VALUES (3, 'Ravi K', 'ravi@mail.com', 'UAE');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "customers_email_key"
```

### Example 2: multi-column UNIQUE
Rule: *a customer may not order the same product twice*. The same product for a different customer is fine.
```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT,
    product_id  INT,
    order_date  DATE,
    UNIQUE (customer_id, product_id)
);
INSERT INTO orders VALUES (1, 100, 7, '2026-01-05'),
                          (2, 101, 7, '2026-01-06'),   -- same product, other customer: ok
                          (3, 100, 8, '2026-01-07');   -- same customer, other product: ok

DO $$
BEGIN
    INSERT INTO orders VALUES (4, 100, 7, '2026-02-01');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "orders_customer_id_product_id_key"
```

### Add, check and drop a UNIQUE constraint (my addition)
The page says it can be added/removed with ALTER TABLE but does not show it.
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id INT PRIMARY KEY, phone VARCHAR(15));

ALTER TABLE customers ADD CONSTRAINT uq_phone UNIQUE (phone);

-- check which constraints exist
SELECT conname, contype
FROM pg_constraint
WHERE conrelid = 'customers'::regclass
ORDER BY conname;
--      conname     | contype
-- -----------------+---------
--  customers_pkey  | p
--  uq_phone        | u

ALTER TABLE customers DROP CONSTRAINT uq_phone;
INSERT INTO customers VALUES (1, '999'), (2, '999');   -- now allowed
SELECT count(*) FROM customers;
-- result: 2
```

### In short
UNIQUE = no duplicates, NULLs allowed, many per table.

## ===== Alternate Key =====
First, a **candidate key** is any column (or minimal set of columns) that **could** uniquely identify a row. A table may have several.

- One candidate key is **chosen** as the **primary key**.
- Every other candidate key is an **alternate key**.
- In SQL there is no `ALTERNATE KEY` keyword. You **make** an alternate key with `UNIQUE` (usually plus `NOT NULL`).

```
            Candidate keys of bank_customer
     +---------------+---------------+---------------+
     | customer_id   | email         | pan_no        |
     +---------------+---------------+---------------+
            |                |               |
       chosen as PK          +------ not chosen ------+
            |                          |
       PRIMARY KEY              ALTERNATE KEYS (UNIQUE)
```

Choosing which candidate becomes the PK is a **design decision** (usually the short, stable, never-changing one).

### Syntax
```sql
-- no-run
CREATE TABLE table_name (
    col1 data_type PRIMARY KEY,   -- primary key
    col2 data_type UNIQUE,        -- alternate key
    col3 data_type UNIQUE,        -- alternate key
    col4 data_type
);
```

### Example 1: one PK and two alternate keys
```sql
DROP TABLE IF EXISTS bank_customer CASCADE;
CREATE TABLE bank_customer (
    customer_id INT PRIMARY KEY,
    full_name   VARCHAR(50) NOT NULL,
    email       VARCHAR(100) UNIQUE,      -- alternate key
    pan_no      CHAR(10)     UNIQUE,      -- alternate key
    city        VARCHAR(30)
);
INSERT INTO bank_customer VALUES
    (1, 'Asha Rao',   'asha@mail.com', 'ABCDE1234F', 'Pune'),
    (2, 'Karan Shah', 'karan@mail.com','PQRSX5678K', 'Surat');

-- any of the three keys finds exactly one row
SELECT customer_id, full_name FROM bank_customer WHERE pan_no = 'PQRSX5678K';
--  customer_id | full_name
-- -------------+------------
--            2 | Karan Shah
```

### Example 2: alternate keys in related tables
```sql
DROP TABLE IF EXISTS orders, product CASCADE;
CREATE TABLE product (
    product_id   INT PRIMARY KEY,
    product_code VARCHAR(10) UNIQUE NOT NULL,   -- alternate key
    name         VARCHAR(40)
);
CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    order_number VARCHAR(12) UNIQUE NOT NULL,   -- alternate key
    product_id   INT REFERENCES product (product_id)
);
INSERT INTO product VALUES (1, 'KB-01', 'Keyboard'), (2, 'MS-02', 'Mouse');
INSERT INTO orders  VALUES (900, 'ORD-2026-01', 1), (901, 'ORD-2026-02', 2);

SELECT o.order_number, p.product_code, p.name
FROM orders o JOIN product p USING (product_id)
ORDER BY o.order_number;
--  order_number | product_code |   name
-- --------------+--------------+----------
--  ORD-2026-01  | KB-01        | Keyboard
--  ORD-2026-02  | MS-02        | Mouse
```

### Primary key vs alternate key
| Point | Primary key | Alternate key |
|---|---|---|
| Unique? | yes | yes |
| NULL allowed? | no | yes (unless you add NOT NULL) |
| Role | the main id of the row | a second way to find the row |
| Comes from | the chosen candidate key | the candidate keys not chosen |
| How many per table | exactly one | zero, one or many |
| SQL keyword | `PRIMARY KEY` | `UNIQUE` |

### In short
Candidate keys = all possible ids. Primary = the one you picked. Alternate = the rest, enforced with UNIQUE.

## ===== CHECK Constraint =====
A **CHECK** constraint holds a **condition** (a true/false test). A row is accepted only if the condition is **not false**.

Key points:
- Define it in `CREATE TABLE` or add it later with `ALTER TABLE`.
- Works **together with** PRIMARY KEY, FOREIGN KEY, NOT NULL, etc.
- Can look at **one column** or at **several columns of the same row**.
- **(my addition)** If the condition gives `NULL` (because a value is NULL), the row is **accepted**. Add NOT NULL if you need a value.

### Syntax
```sql
-- no-run
-- column level
CREATE TABLE table_name (
    col data_type CHECK (condition)
);

-- table level (can use several columns)
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    CHECK (condition using col1 and col2)
);

-- existing table, with a name
ALTER TABLE table_name ADD CONSTRAINT constraint_name CHECK (condition);
```

### Intro example: salary range, and a multi-row insert fails as a whole
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id  INT PRIMARY KEY,
    full_name VARCHAR(40),
    salary    NUMERIC(10,2) CHECK (salary > 0 AND salary <= 50000)
);
INSERT INTO staff VALUES (1, 'Asha', 32000), (2, 'Ravi', 48000);

-- one bad row inside a 3-row insert: the WHOLE statement is cancelled
DO $$
BEGIN
    INSERT INTO staff VALUES (3, 'Neha', 30000),
                             (4, 'Karan', -100),
                             (5, 'Meera', 75000);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "staff" violates check constraint "staff_salary_check"

SELECT count(*) FROM staff;     -- Neha was NOT added either
-- result: 2
```

### Example 1: single-column check (age 18 to 120)
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40),
    age         INT CHECK (age >= 18 AND age <= 120)
);
INSERT INTO customers VALUES (1, 'Ravi', 25);
INSERT INTO customers VALUES (2, 'Neha', NULL);   -- (my addition) NULL passes the check

DO $$
BEGIN
    INSERT INTO customers VALUES (3, 'Kid', 15);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "customers" violates check constraint "customers_age_check"
```

Real error (tested by hand):
```sql
-- no-run
INSERT INTO customers VALUES (3, 'Kid', 15);
-- ERROR:  new row for relation "customers" violates check constraint "customers_age_check"
-- DETAIL:  Failing row contains (3, Kid, 15).
```

### Example 2: multi-column (row-level) check
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    name        VARCHAR(40),
    age         INT,
    salary      NUMERIC(10,2),
    CHECK (age >= 18 AND salary > 0)
);
INSERT INTO employee VALUES (1, 'Asha', 26, 40000), (2, 'Karan', 35, 65000);

DO $$
BEGIN
    INSERT INTO employee VALUES (3, 'Intern', 16, 8000);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "employee" violates check constraint "employee_check"
```

### Example 3: add a named check later, then drop it
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (employee_id INT PRIMARY KEY, name VARCHAR(40), salary NUMERIC(10,2));
INSERT INTO employee VALUES (1, 'Asha', 40000), (2, 'Ravi', 35000);

ALTER TABLE employee ADD CONSTRAINT chk_salary CHECK (salary >= 30000);

DO $$
BEGIN
    UPDATE employee SET salary = 20000 WHERE employee_id = 2;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "employee" violates check constraint "chk_salary"

-- (my addition) remove it again
ALTER TABLE employee DROP CONSTRAINT chk_salary;
UPDATE employee SET salary = 20000 WHERE employee_id = 2;
SELECT salary FROM employee WHERE employee_id = 2;
-- result: 20000.00
```

**(my addition)** In PostgreSQL, `ADD CONSTRAINT ... CHECK` first tests all **existing rows**; if one fails, the ALTER fails. Add `NOT VALID` to skip old rows and check only new ones.

### In short
CHECK = "the value must pass this test". Name it when you add it, so errors and DROP are easy.

## ===== DEFAULT Constraint =====
A **DEFAULT** gives a column a **preset value** that is used when an INSERT **does not provide** a value for it.

Key points:
- Fills the column automatically when you leave it out.
- Keeps data **consistent** (everyone gets the same starting value).
- Makes INSERTs **shorter** (fewer values to type).

### Syntax
```sql
-- no-run
CREATE TABLE table_name (
    col1 data_type DEFAULT default_value,
    col2 data_type DEFAULT default_value
);
```

### Example: DEFAULT keyword vs explicit value
You can **omit** the column, or write the keyword `DEFAULT` in the VALUES list.
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id       INT NOT NULL,
    name     VARCHAR(30),
    age      INT,
    location VARCHAR(30) DEFAULT 'Mumbai'
);
INSERT INTO member VALUES (1, 'Asha',  24, 'Chennai');   -- explicit value wins
INSERT INTO member VALUES (2, 'Ravi',  31, DEFAULT);     -- keyword DEFAULT
INSERT INTO member VALUES (3, 'Neha',  27, 'Kolkata');
INSERT INTO member (id, name, age) VALUES (4, 'Karan', 29);  -- column left out

SELECT * FROM member ORDER BY id;
--  id | name  | age | location
-- ----+-------+-----+----------
--   1 | Asha  |  24 | Chennai
--   2 | Ravi  |  31 | Mumbai
--   3 | Neha  |  27 | Kolkata
--   4 | Karan |  29 | Mumbai
```

Note **(my addition)**: an explicit `NULL` is a value, so it does **not** trigger the default. `INSERT ... VALUES (5, 'X', 20, NULL)` stores NULL even while the default exists.

### Dropping a DEFAULT
After `DROP DEFAULT`, a missing value becomes `NULL`. Rows already stored **do not change**.
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id       INT NOT NULL,
    name     VARCHAR(30),
    location VARCHAR(30) DEFAULT 'Mumbai'
);
INSERT INTO member (id, name) VALUES (1, 'Asha');          -- gets Mumbai

ALTER TABLE member ALTER COLUMN location DROP DEFAULT;

INSERT INTO member VALUES (2, 'Ravi', 'Chennai');          -- explicit value
INSERT INTO member VALUES (3, 'Neha', NULL);               -- stored as NULL
INSERT INTO member (id, name) VALUES (4, 'Karan');         -- no default now: NULL

SELECT * FROM member ORDER BY id;
--  id | name  | location
-- ----+-------+----------
--   1 | Asha  | Mumbai
--   2 | Ravi  | Chennai
--   3 | Neha  |
--   4 | Karan |
```

### Adding a default later, and function defaults (my addition)
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id        INT PRIMARY KEY,
    name      VARCHAR(30),
    status    VARCHAR(10),
    joined_on DATE DEFAULT CURRENT_DATE           -- a function as default
);
ALTER TABLE member ALTER COLUMN status SET DEFAULT 'active';

INSERT INTO member (id, name) VALUES (1, 'Asha');
SELECT name, status, joined_on = CURRENT_DATE AS joined_today FROM member;
--  name | status | joined_today
-- ------+--------+--------------
--  Asha | active | t
```

| Database | Add default to existing column | Drop default |
|---|---|---|
| PostgreSQL | `ALTER COLUMN c SET DEFAULT v` | `ALTER COLUMN c DROP DEFAULT` |
| MySQL | `ALTER COLUMN c SET DEFAULT v` | `ALTER COLUMN c DROP DEFAULT` |
| SQL Server | `ADD CONSTRAINT df_c DEFAULT v FOR c` | `DROP CONSTRAINT df_c` |

```sql
-- no-run
-- SQL Server: defaults are named constraints
ALTER TABLE member ADD CONSTRAINT df_location DEFAULT 'Mumbai' FOR location;
ALTER TABLE member DROP CONSTRAINT df_location;
```

### In short
DEFAULT does not block anything; it fills a value only when the column is **left out** (or written as `DEFAULT`).

## ===== Mini project: Banking Database =====
My own small bank schema that uses **every constraint** from this section, then tries bad data and runs some analysis.

```
 customer (1) ----< account (1) ----< txn
 customer_id PK     account_no PK        txn_id PK
 email  UNIQUE      customer_id FK       account_no FK
 pan_no UNIQUE      acc_type CHECK       txn_type CHECK
                    balance CHECK >= 0   amount CHECK > 0
                    opened_on DEFAULT    txn_time DEFAULT
```

All queries below run in **one block** so the data is shared.
```sql
DROP TABLE IF EXISTS txn, account, customer CASCADE;

CREATE TABLE customer (
    customer_id INT PRIMARY KEY,                          -- primary key
    full_name   VARCHAR(50) NOT NULL,                     -- not null
    email       VARCHAR(100) NOT NULL UNIQUE,             -- alternate key
    pan_no      CHAR(10) UNIQUE,                          -- alternate key
    phone       VARCHAR(15),
    city        VARCHAR(30) DEFAULT 'Pune'                -- default
);

CREATE TABLE account (
    account_no  INT PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customer (customer_id),  -- foreign key
    acc_type    VARCHAR(10) NOT NULL CHECK (acc_type IN ('SAVINGS', 'CURRENT')),
    balance     NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (balance >= 0),
    opened_on   DATE NOT NULL DEFAULT DATE '2026-01-01',
    UNIQUE (customer_id, acc_type)          -- one account of each type per customer
);

CREATE TABLE txn (
    txn_id     INT PRIMARY KEY,
    account_no INT NOT NULL REFERENCES account (account_no),
    txn_type   VARCHAR(10) NOT NULL CHECK (txn_type IN ('DEPOSIT', 'WITHDRAW')),
    amount     NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    txn_date   DATE NOT NULL
);

INSERT INTO customer VALUES
    (1, 'Asha Rao',    'asha@mail.com',  'AAAPR1111A', '9000000001', 'Pune'),
    (2, 'Ravi Kumar',  'ravi@mail.com',  'BBBPK2222B', '9000000002', 'Delhi'),
    (3, 'Neha Gupta',  'neha@mail.com',  NULL,         '9000000003', 'Delhi');
INSERT INTO customer (customer_id, full_name, email) VALUES
    (4, 'Karan Mehta', 'karan@mail.com');                 -- city takes DEFAULT

INSERT INTO account VALUES
    (1001, 1, 'SAVINGS', 52000, '2026-01-10'),
    (1002, 1, 'CURRENT', 150000, '2026-02-01'),
    (1003, 2, 'SAVINGS', 8000,  '2026-03-15'),
    (1004, 3, 'SAVINGS', 23000, '2026-03-20');
INSERT INTO account (account_no, customer_id, acc_type) VALUES (1005, 4, 'SAVINGS');

INSERT INTO txn VALUES
    (1, 1001, 'DEPOSIT',  10000, '2026-04-01'),
    (2, 1001, 'WITHDRAW',  2000, '2026-04-03'),
    (3, 1002, 'DEPOSIT',  50000, '2026-04-05'),
    (4, 1003, 'WITHDRAW',  1500, '2026-04-06'),
    (5, 1003, 'DEPOSIT',   3000, '2026-04-10'),
    (6, 1004, 'DEPOSIT',   7000, '2026-04-12'),
    (7, 1002, 'WITHDRAW', 20000, '2026-04-15');

-- Q1. Try every kind of bad data; each one is caught and reported
DO $$
BEGIN
    BEGIN INSERT INTO customer VALUES (5, 'Copy', 'asha@mail.com', NULL, NULL, 'Goa');
    EXCEPTION WHEN unique_violation THEN RAISE NOTICE 'Q1a %', SQLERRM; END;

    BEGIN INSERT INTO account VALUES (1006, 99, 'SAVINGS', 100, '2026-05-01');
    EXCEPTION WHEN foreign_key_violation THEN RAISE NOTICE 'Q1b %', SQLERRM; END;

    BEGIN INSERT INTO account VALUES (1007, 2, 'SAVINGS', 100, '2026-05-01');
    EXCEPTION WHEN unique_violation THEN RAISE NOTICE 'Q1c %', SQLERRM; END;

    BEGIN UPDATE account SET balance = balance - 9000 WHERE account_no = 1003;
    EXCEPTION WHEN check_violation THEN RAISE NOTICE 'Q1d %', SQLERRM; END;

    BEGIN INSERT INTO txn VALUES (8, 1001, 'LOAN', 500, '2026-05-02');
    EXCEPTION WHEN check_violation THEN RAISE NOTICE 'Q1e %', SQLERRM; END;

    BEGIN DELETE FROM customer WHERE customer_id = 1;
    EXCEPTION WHEN foreign_key_violation THEN RAISE NOTICE 'Q1f %', SQLERRM; END;
END $$;
-- NOTICE:  Q1a duplicate key value violates unique constraint "customer_email_key"
-- NOTICE:  Q1b insert or update on table "account" violates foreign key constraint "account_customer_id_fkey"
-- NOTICE:  Q1c duplicate key value violates unique constraint "account_customer_id_acc_type_key"
-- NOTICE:  Q1d new row for relation "account" violates check constraint "account_balance_check"
-- NOTICE:  Q1e new row for relation "txn" violates check constraint "txn_txn_type_check"
-- NOTICE:  Q1f update or delete on table "customer" violates foreign key constraint "account_customer_id_fkey" on table "account"

-- Q2. Rows filled by DEFAULT values
SELECT c.full_name, c.city, a.balance, a.opened_on
FROM customer c JOIN account a USING (customer_id)
WHERE c.customer_id = 4;
--   full_name  | city | balance | opened_on
-- -------------+------+---------+------------
--  Karan Mehta | Pune |    0.00 | 2026-01-01

-- Q3. Total money held by each customer
SELECT c.full_name, SUM(a.balance) AS total_balance
FROM customer c JOIN account a USING (customer_id)
GROUP BY c.full_name
ORDER BY total_balance DESC;
--   full_name  | total_balance
-- -------------+---------------
--  Asha Rao    |     202000.00
--  Neha Gupta  |      23000.00
--  Ravi Kumar  |       8000.00
--  Karan Mehta |          0.00

-- Q4. Number of accounts and total balance per account type
SELECT acc_type, COUNT(*) AS accounts, SUM(balance) AS total
FROM account GROUP BY acc_type ORDER BY acc_type;
--  acc_type | accounts |   total
-- ----------+----------+-----------
--  CURRENT  |        1 | 150000.00
--  SAVINGS  |        4 |  83000.00

-- Q5. Deposits vs withdrawals per account
SELECT account_no,
       SUM(amount) FILTER (WHERE txn_type = 'DEPOSIT')  AS deposits,
       SUM(amount) FILTER (WHERE txn_type = 'WITHDRAW') AS withdrawals
FROM txn GROUP BY account_no ORDER BY account_no;
--  account_no | deposits | withdrawals
-- ------------+----------+-------------
--        1001 | 10000.00 |     2000.00
--        1002 | 50000.00 |    20000.00
--        1003 |  3000.00 |     1500.00
--        1004 |  7000.00 |

-- Q6. Accounts with no transactions at all
SELECT a.account_no, c.full_name
FROM account a JOIN customer c USING (customer_id)
WHERE NOT EXISTS (SELECT 1 FROM txn t WHERE t.account_no = a.account_no);
--  account_no |  full_name
-- ------------+-------------
--        1005 | Karan Mehta

-- Q7. Customers per city
SELECT city, COUNT(*) AS customers FROM customer GROUP BY city ORDER BY customers DESC, city;
--  city  | customers
-- -------+-----------
--  Delhi |         2
--  Pune  |         2

-- Q8. Biggest single transaction with owner name
SELECT t.txn_id, t.txn_type, t.amount, c.full_name
FROM txn t
JOIN account a  USING (account_no)
JOIN customer c USING (customer_id)
ORDER BY t.amount DESC LIMIT 1;
--  txn_id | txn_type |  amount  | full_name
-- --------+----------+----------+-----------
--       3 | DEPOSIT  | 50000.00 | Asha Rao

-- Q9. List all constraints of the account table
SELECT conname,
       CASE contype WHEN 'p' THEN 'PRIMARY KEY' WHEN 'f' THEN 'FOREIGN KEY'
                    WHEN 'u' THEN 'UNIQUE'      WHEN 'c' THEN 'CHECK' END AS kind
FROM pg_constraint
WHERE conrelid = 'account'::regclass AND contype IN ('p','f','u','c')
ORDER BY kind, conname;
--               conname              |    kind
-- -----------------------------------+-------------
--  account_acc_type_check            | CHECK
--  account_balance_check             | CHECK
--  account_customer_id_fkey          | FOREIGN KEY
--  account_pkey                      | PRIMARY KEY
--  account_customer_id_acc_type_key  | UNIQUE
```

### One line to remember
NOT NULL = required, PRIMARY KEY = the one unique non-null id, FOREIGN KEY = must exist in the parent, composite key = unique combination, UNIQUE/alternate key = other unique columns (NULLs ok), CHECK = must pass a test, DEFAULT = value used when you leave it out.

## Practice questions

**1.** A table has `email VARCHAR(100) UNIQUE`. In PostgreSQL, can you insert three rows with `email = NULL`? Can you insert two rows with `'a@x.com'`?
<details><summary>Answer</summary>

Three NULLs: **yes** – NULLs are never equal to each other, so UNIQUE does not block them. Two `'a@x.com'`: **no** – the second fails with `duplicate key value violates unique constraint`. (To allow only one NULL in PostgreSQL 15+, write `UNIQUE NULLS NOT DISTINCT`.)
</details>

**2.** `account.balance` has `CHECK (balance >= 0)`. A 3-row INSERT has one row with `balance = -50`. How many rows are stored?
<details><summary>Answer</summary>

**Zero.** A statement is all-or-nothing: one failing row cancels the whole INSERT.
</details>

**3.** Table `enrolment(student_id INT REFERENCES student ON DELETE CASCADE)`. What happens to enrolments when a student is deleted? What if the FK had no ON DELETE clause?
<details><summary>Answer</summary>

With `ON DELETE CASCADE`, the student's enrolment rows are **deleted automatically**. Without it, the default is `NO ACTION`, so deleting a student who still has enrolments **fails** with a foreign key error.
</details>

**4.** `bank_customer` has `customer_id`, `email`, `pan_no` – all unique. Which are candidate, primary and alternate keys if `customer_id` is the PK? How do you declare them?
<details><summary>Answer</summary>

Candidate keys: all three. Primary key: `customer_id` (`PRIMARY KEY`). Alternate keys: `email` and `pan_no`, declared with `UNIQUE` (add `NOT NULL` if every customer must have them).
</details>
