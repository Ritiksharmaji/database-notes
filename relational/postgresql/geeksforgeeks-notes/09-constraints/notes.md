# Constraints
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 9. Notes are in my own words.

A **constraint** is a rule attached to a table. PostgreSQL checks the rule on every `INSERT` and `UPDATE` (and, for foreign keys, also on `DELETE`). If a row breaks the rule, the **whole statement fails** and nothing is changed.

| Constraint | What it promises | Many per table? |
|---|---|---|
| **PRIMARY KEY** | Each row has a unique, non-NULL identifier | Only **one** |
| **FOREIGN KEY** | A value must exist in another (parent) table | Many |
| **CHECK** | A condition must be true (or NULL) | Many |
| **UNIQUE** | No two rows have the same value | Many |
| **NOT NULL** | The column must always have a value | Many |
| **EXCLUDE** (my addition) | No two rows "conflict" by a chosen operator (for example, overlapping time ranges) | Many |

How to see constraints in psql (my addition):

| Command | Shows |
|---|---|
| `\d table_name` | Columns, `not null`, indexes (PK/UNIQUE), check and foreign-key constraints |
| `\d+ table_name` | Same, plus storage and comments |
| `SELECT ... FROM pg_constraint` | Every constraint as rows (see the last topic) |

In all the error demos below I catch the error inside a `DO ... EXCEPTION` block and print it with `RAISE NOTICE`. That way the block still **runs to the end** and you can see the real error text.

---

## ===== PRIMARY KEY =====

A **primary key** is the column (or set of columns) that **uniquely identifies each row**. A table can have **only one** primary key, but that key may be made of one column or several columns.

What a primary key gives you:
- **No duplicates** in the key column(s).
- **No NULLs** in the key column(s). (Primary key = `UNIQUE` + `NOT NULL`.)
- **Faster lookups**: PostgreSQL automatically builds a **unique B-tree index** for it, named `<table>_pkey` by default.

### Syntax

1. Primary key while creating the table:

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column_1 data_type,
    column_2 data_type,
    PRIMARY KEY (column_1)
);

-- or inline on the column:
CREATE TABLE table_name (
    column_1 data_type PRIMARY KEY,
    column_2 data_type
);
```

2. Primary key added later with `ALTER TABLE`:

```sql
-- no-run
-- syntax template
ALTER TABLE table_name
ADD CONSTRAINT constraint_name PRIMARY KEY (column_name);
```

### Types of primary key

| Type | Columns | Example |
|---|---|---|
| **Simple** | One column | `student_id` |
| **Composite** | Two or more columns; the **combination** must be unique | `(student_id, course_id)` |

### Example 1: Primary key at CREATE TABLE time

```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(50),
    city         VARCHAR(50)
);

INSERT INTO students VALUES
    (1, 'Asha', 'Pune'),
    (2, 'Ravi', 'Indore');

SELECT * FROM students ORDER BY student_id;
-- result:
--  student_id | student_name |  city
-- ------------+--------------+--------
--           1 | Asha         | Pune
--           2 | Ravi         | Indore
```

### Example 2: The primary key rejects duplicates and NULLs

```sql
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(50),
    city         VARCHAR(50)
);
INSERT INTO students VALUES (1, 'Asha', 'Pune'), (2, 'Ravi', 'Indore');

-- 1) same id again
DO $$
BEGIN
    INSERT INTO students VALUES (1, 'Neha', 'Bhopal');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE 'duplicate: %', SQLERRM;
END $$;
-- NOTICE:  duplicate: duplicate key value violates unique constraint "students_pkey"

-- 2) NULL id
DO $$
BEGIN
    INSERT INTO students VALUES (NULL, 'Karan', 'Delhi');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'null: %', SQLERRM;
END $$;
-- NOTICE:  null: null value in column "student_id" of relation "students" violates not-null constraint

SELECT count(*) FROM students;
-- result: 2   (neither bad row got in)
```

In plain psql (without the `DO` wrapper) you would see the full message with a `DETAIL` line:

```
ERROR:  duplicate key value violates unique constraint "students_pkey"
DETAIL:  Key (student_id)=(1) already exists.
```

Note: the error **codes** are useful in PL/pgSQL. `unique_violation` = `23505`, `not_null_violation` = `23502`, `foreign_key_violation` = `23503`, `check_violation` = `23514`, `exclusion_violation` = `23P01` (my addition).

### Example 3: Add a primary key to an existing table

Here `fee_payments` was created without a key. We add one with `ALTER TABLE`.

```sql
DROP TABLE IF EXISTS fee_payments CASCADE;

CREATE TABLE fee_payments (
    payment_id   INT,
    student_name VARCHAR(50),
    paid_on      DATE
);

ALTER TABLE fee_payments
ADD CONSTRAINT pk_fee_payments PRIMARY KEY (payment_id);

INSERT INTO fee_payments VALUES (1, 'Asha', '2026-07-01');   -- works

DO $$
BEGIN
    INSERT INTO fee_payments VALUES (1, 'Ravi', '2026-07-02');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "pk_fee_payments"

DO $$
BEGIN
    INSERT INTO fee_payments VALUES (NULL, 'Neha', '2026-07-03');
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  null value in column "payment_id" of relation "fee_payments" violates not-null constraint

SELECT * FROM fee_payments;
-- result:
--  payment_id | student_name |  paid_on
-- ------------+--------------+------------
--           1 | Asha         | 2026-07-01
```

Notice the index got **our** name `pk_fee_payments`, not `fee_payments_pkey`.

(my addition) `ADD PRIMARY KEY` **fails** if the table already has duplicate or NULL values in that column. Clean the data first.

```sql
DROP TABLE IF EXISTS old_marks CASCADE;
CREATE TABLE old_marks (roll_no INT, marks INT);
INSERT INTO old_marks VALUES (1, 80), (1, 75), (2, 90);

DO $$
BEGIN
    ALTER TABLE old_marks ADD PRIMARY KEY (roll_no);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  could not create unique index "old_marks_pkey"
```

### Example 4: Composite primary key

A student can join many courses, and a course has many students. The **pair** `(student_id, course_id)` must be unique.

```sql
DROP TABLE IF EXISTS enrollments CASCADE;

CREATE TABLE enrollments (
    student_id  INT,
    course_id   INT,
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id)
);

INSERT INTO enrollments VALUES
    (101, 1, '2026-01-10'),
    (101, 2, '2026-01-12'),   -- same student, different course: OK
    (102, 1, '2026-01-15'),   -- same course, different student: OK
    (103, 3, '2026-01-20');

DO $$
BEGIN
    INSERT INTO enrollments VALUES (101, 1, '2026-02-01');   -- same pair again
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "enrollments_pkey"

SELECT * FROM enrollments ORDER BY student_id, course_id;
-- result:
--  student_id | course_id | enrolled_on
-- ------------+-----------+-------------
--         101 |         1 | 2026-01-10
--         101 |         2 | 2026-01-12
--         102 |         1 | 2026-01-15
--         103 |         3 | 2026-01-20
```

### Postgres extras for primary keys (my addition)

- **Auto-numbered key**: use `GENERATED ALWAYS AS IDENTITY` (the modern way) or `SERIAL` (the old way).
- **Drop a primary key**: `ALTER TABLE t DROP CONSTRAINT <name>;` You need the name, which is `<table>_pkey` unless you chose one.
- `\d table` shows the key under **Indexes:** as `"students_pkey" PRIMARY KEY, btree (student_id)`.

```sql
DROP TABLE IF EXISTS clubs CASCADE;

CREATE TABLE clubs (
    club_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    club_name TEXT NOT NULL
);

INSERT INTO clubs (club_name) VALUES ('Chess'), ('Drama'), ('Robotics')
RETURNING club_id, club_name;
-- result:
--  club_id | club_name
-- ---------+-----------
--        1 | Chess
--        2 | Drama
--        3 | Robotics

-- drop the key by its default name
ALTER TABLE clubs DROP CONSTRAINT clubs_pkey;

SELECT count(*) AS pk_count
FROM pg_constraint
WHERE conrelid = 'clubs'::regclass AND contype = 'p';
-- result: 0
```

**In short:** one primary key per table, it is `UNIQUE + NOT NULL`, it can span several columns, and Postgres backs it with a unique index called `<table>_pkey`.

---

## ===== FOREIGN KEY =====

A **foreign key** links a column in a **child** table to the primary key (or a unique column) of a **parent** table. Every non-NULL value in the child column **must already exist** in the parent. This is called **referential integrity**.

What it gives you:
- **No orphan rows**: you cannot point to a parent that does not exist.
- **Rules for parent changes**: you choose what happens to children when a parent row is deleted or its key is updated, for example `CASCADE`, `SET NULL` or `RESTRICT`.

```
   students (parent)                 course_picks (child)
 +------------+-------+          +---------+------------+-------------+
 | student_id | name  |          | pick_id | student_id | course_name |
 +------------+-------+          +---------+------------+-------------+
 |    101     | Asha  | <------- |    1    |    101     | DBMS        |
 |    102     | Ravi  | <------- |    2    |    102     | Networks    |
 |    103     | Neha  |          |    3    |    999 ??  |  (rejected) |
 +------------+-------+          +---------+------------+-------------+
       PK                               FK -> students(student_id)
```

### Syntax

```sql
-- no-run
-- syntax template: at CREATE TABLE time
CREATE TABLE child_table (
    column1 data_type,
    column2 data_type,
    CONSTRAINT constraint_name
        FOREIGN KEY (column_name)
        REFERENCES parent_table (parent_column)
        [ON DELETE action] [ON UPDATE action]
);

-- syntax template: add it later
ALTER TABLE child_table
ADD CONSTRAINT constraint_name
FOREIGN KEY (column_name) REFERENCES parent_table (parent_column);
```

Short inline form: `student_id INT REFERENCES students(student_id)`. If you leave out the column, Postgres uses the parent's **primary key**.

### Example setup used below

```sql
DROP TABLE IF EXISTS course_picks CASCADE;
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (
    student_id   INT PRIMARY KEY,
    student_name VARCHAR(50)
);

CREATE TABLE course_picks (
    pick_id     INT PRIMARY KEY,
    course_name VARCHAR(50),
    teacher     VARCHAR(50),
    student_id  INT,
    CONSTRAINT fk_pick_student
        FOREIGN KEY (student_id) REFERENCES students (student_id)
);

INSERT INTO students VALUES (101, 'Asha'), (102, 'Ravi'), (103, 'Neha');
INSERT INTO course_picks VALUES
    (1, 'DBMS',     'Mr. Iyer',  101),
    (2, 'Networks', 'Ms. Rao',   102),
    (3, 'DBMS',     'Mr. Iyer',  102);

SELECT * FROM course_picks ORDER BY pick_id;
-- result:
--  pick_id | course_name | teacher  | student_id
-- ---------+-------------+----------+------------
--        1 | DBMS        | Mr. Iyer |        101
--        2 | Networks    | Ms. Rao  |        102
--        3 | DBMS        | Mr. Iyer |        102
```

### Example 1: Insert a child row whose parent does not exist

```sql
DROP TABLE IF EXISTS course_picks CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name VARCHAR(50));
CREATE TABLE course_picks (
    pick_id INT PRIMARY KEY, course_name VARCHAR(50), teacher VARCHAR(50),
    student_id INT,
    CONSTRAINT fk_pick_student FOREIGN KEY (student_id) REFERENCES students (student_id)
);
INSERT INTO students VALUES (101, 'Asha'), (102, 'Ravi'), (103, 'Neha');

DO $$
BEGIN
    INSERT INTO course_picks VALUES (4, 'Compilers', 'Dr. Sen', 105);  -- no student 105
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  insert or update on table "course_picks" violates foreign key constraint "fk_pick_student"
```

The full psql error also says `DETAIL:  Key (student_id)=(105) is not present in table "students".`

(my addition) A **NULL** foreign key value is allowed. It means "no parent yet". Add `NOT NULL` if every child must have a parent.

### Example 2: Delete a parent row that children still use

By default (`NO ACTION`), Postgres refuses to delete a parent that still has children.

```sql
DROP TABLE IF EXISTS course_picks CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name VARCHAR(50));
CREATE TABLE course_picks (
    pick_id INT PRIMARY KEY, course_name VARCHAR(50),
    student_id INT,
    CONSTRAINT fk_pick_student FOREIGN KEY (student_id) REFERENCES students (student_id)
);
INSERT INTO students VALUES (101, 'Asha'), (102, 'Ravi'), (103, 'Neha');
INSERT INTO course_picks VALUES (1, 'DBMS', 101), (2, 'Networks', 102);

DO $$
BEGIN
    DELETE FROM students WHERE student_id = 101;
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  update or delete on table "students" violates foreign key constraint "fk_pick_student" on table "course_picks"

DELETE FROM students WHERE student_id = 103;   -- Neha has no picks, so this works
SELECT student_id FROM students ORDER BY 1;
-- result: 101, 102
```

### Example 3: Add a foreign key to an existing table

```sql
DROP TABLE IF EXISTS exam_results CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name VARCHAR(50));
INSERT INTO students VALUES (101, 'Asha'), (102, 'Ravi');

CREATE TABLE exam_results (
    exam_id    INT PRIMARY KEY,
    student_id INT,
    marks      INT
);
INSERT INTO exam_results VALUES (201, 101, 88);

ALTER TABLE exam_results
ADD CONSTRAINT fk_result_student
FOREIGN KEY (student_id) REFERENCES students (student_id);

-- Example 4: now a wrong student id is rejected
DO $$
BEGIN
    INSERT INTO exam_results VALUES (202, 110, 90);
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  insert or update on table "exam_results" violates foreign key constraint "fk_result_student"
```

Example 4 from the topic is the last statement above: after `ALTER TABLE`, an insert with student 110 (not in `students`) fails.

(my addition) `ADD CONSTRAINT ... FOREIGN KEY` checks **all existing rows** first. If any old row has a bad value, the `ALTER` fails. See `NOT VALID` later in this file for a way around that on big tables.

### Referential actions: CASCADE, SET NULL, RESTRICT

You write them after `REFERENCES`: `ON DELETE <action>` and/or `ON UPDATE <action>`.

| Action | When the parent row is deleted (or its key updated) |
|---|---|
| `NO ACTION` (default) | Error if children exist. Checked at the **end of the statement** (can be deferred). |
| `RESTRICT` | Error if children exist. Checked **immediately**, never deferred. |
| `CASCADE` | Children are deleted too (or their key is updated to the new value). |
| `SET NULL` | Children's FK column becomes NULL. |
| `SET DEFAULT` | Children's FK column becomes its DEFAULT value (that value must exist in the parent). |

```sql
DROP TABLE IF EXISTS hostel_rooms CASCADE;
DROP TABLE IF EXISTS library_cards CASCADE;
DROP TABLE IF EXISTS mentors CASCADE;
DROP TABLE IF EXISTS students CASCADE;

CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT);
INSERT INTO students VALUES (1, 'Asha'), (2, 'Ravi'), (3, 'Neha');

-- delete the student -> delete the card too
CREATE TABLE library_cards (
    card_no    INT PRIMARY KEY,
    student_id INT REFERENCES students ON DELETE CASCADE ON UPDATE CASCADE
);
-- delete the student -> room becomes empty (NULL)
CREATE TABLE hostel_rooms (
    room_no    INT PRIMARY KEY,
    student_id INT REFERENCES students ON DELETE SET NULL ON UPDATE CASCADE
);
-- delete the student -> refuse
CREATE TABLE mentors (
    mentor     TEXT PRIMARY KEY,
    student_id INT REFERENCES students ON DELETE RESTRICT
);

INSERT INTO library_cards VALUES (500, 1), (501, 2);
INSERT INTO hostel_rooms  VALUES (10, 1), (11, 2);
INSERT INTO mentors       VALUES ('Dr. Sen', 3);

DELETE FROM students WHERE student_id = 1;          -- Asha leaves

SELECT * FROM library_cards ORDER BY card_no;
-- result:  card 500 is gone; only (501, 2) is left
SELECT * FROM hostel_rooms ORDER BY room_no;
-- result:
--  room_no | student_id
-- ---------+------------
--       10 |
--       11 |          2

UPDATE students SET student_id = 20 WHERE student_id = 2;   -- Ravi's id changes
SELECT * FROM library_cards;
-- result:  (501, 20)   ON UPDATE CASCADE followed the change
SELECT * FROM hostel_rooms WHERE room_no = 11;
-- result:  (11, 20)

DO $$
BEGIN
    DELETE FROM students WHERE student_id = 3;      -- Neha has a mentor row
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE 'RESTRICT: %', SQLERRM;
END $$;
-- NOTICE:  RESTRICT: update or delete on table "students" violates foreign key constraint "mentors_student_id_fkey" on table "mentors"
```

Notice the default name: `<table>_<column>_fkey`.

(my addition) Postgres does **not** automatically index the child's FK column. If you often delete parents or join on that column, add `CREATE INDEX ON child(fk_column);` yourself.

**In short:** a foreign key says "this value must exist over there". Pick the `ON DELETE` action that matches real life: cascade for owned data, set null for optional links, restrict for important history.

---

## ===== CHECK Constraint =====

A **CHECK** constraint holds a **boolean condition**. A row is accepted only if the condition is **true** (or **NULL**, see below). It can be on **one column** or on the **whole table** (using several columns).

Why use it:
- Stops bad values (negative price, age 300) at the database level.
- Keeps data correct even if an app has a bug.
- Works for a single column or across columns of the same row.

### Syntax

```sql
-- no-run
-- syntax template: column-level, inside CREATE TABLE
CREATE TABLE table_name (
    column_name data_type CHECK (condition)
);

-- table-level, can use several columns
CREATE TABLE table_name (
    col_a data_type,
    col_b data_type,
    CONSTRAINT constraint_name CHECK (condition on col_a and col_b)
);

-- add later
ALTER TABLE table_name
ADD CONSTRAINT constraint_name CHECK (condition);
```

### Example setup: a canteen items table

```sql
DROP TABLE IF EXISTS canteen_items CASCADE;

CREATE TABLE canteen_items (
    item_id   INT,
    item_name VARCHAR(50),
    price     NUMERIC CHECK (price > 0),
    stock     INT     CHECK (stock >= 0)
);

INSERT INTO canteen_items VALUES
    (1, 'Samosa',      15, 40),
    (2, 'Tea',         10, 100),
    (3, 'Sandwich',    35, 20),
    (4, 'Cold coffee', 45, 12),
    (5, 'Poha',        25, 30);

SELECT * FROM canteen_items ORDER BY item_id;
-- result:
--  item_id |  item_name  | price | stock
-- ---------+-------------+-------+-------
--        1 | Samosa      |    15 |    40
--        2 | Tea         |    10 |   100
--        3 | Sandwich    |    35 |    20
--        4 | Cold coffee |    45 |    12
--        5 | Poha        |    25 |    30
```

### Example 1 and 2: valid and invalid inserts

```sql
DROP TABLE IF EXISTS canteen_items CASCADE;
CREATE TABLE canteen_items (
    item_id INT, item_name VARCHAR(50),
    price NUMERIC CHECK (price > 0),
    stock INT     CHECK (stock >= 0)
);

-- Example 1: price > 0 and stock >= 0, so both checks pass
INSERT INTO canteen_items VALUES (6, 'Idli', 30, 25);

-- Example 2: negative price
DO $$
BEGIN
    INSERT INTO canteen_items VALUES (7, 'Dosa', -40, 5);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_items" violates check constraint "canteen_items_price_check"

-- stock below zero, through UPDATE this time
DO $$
BEGIN
    UPDATE canteen_items SET stock = stock - 30 WHERE item_id = 6;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_items" violates check constraint "canteen_items_stock_check"

SELECT * FROM canteen_items;
-- result:
--  item_id | item_name | price | stock
-- ---------+-----------+-------+-------
--        6 | Idli      |    30 |    25
```

Default CHECK names are `<table>_<column>_check`.

Side note: the setup table has **no primary key**, so nothing stops two rows with the same `item_id`. A CHECK only tests the row's own values, it never compares with other rows. Use PRIMARY KEY / UNIQUE for that.

### Example 3: Add a CHECK to an existing table

```sql
DROP TABLE IF EXISTS canteen_orders CASCADE;

CREATE TABLE canteen_orders (
    order_id     INT PRIMARY KEY,
    student_name VARCHAR(50),
    quantity     INT
);
INSERT INTO canteen_orders VALUES (1, 'Karan', 2);

ALTER TABLE canteen_orders
ADD CONSTRAINT chk_quantity CHECK (quantity > 0);

DO $$
BEGIN
    INSERT INTO canteen_orders VALUES (2, 'Asha', 0);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "canteen_orders" violates check constraint "chk_quantity"
```

(my addition) When you `ADD CONSTRAINT ... CHECK`, Postgres **checks every existing row**. If an old row breaks the rule, the `ALTER` fails with `check constraint "chk_quantity" of relation "canteen_orders" is violated by some row`. Fix the data first, or use `NOT VALID` (later in this file).

### Table-level CHECK (several columns)

```sql
DROP TABLE IF EXISTS exam_slots CASCADE;

CREATE TABLE exam_slots (
    slot_id   INT PRIMARY KEY,
    starts_at TIME NOT NULL,
    ends_at   TIME NOT NULL,
    max_marks INT,
    pass_mark INT,
    CONSTRAINT chk_time_order CHECK (ends_at > starts_at),
    CONSTRAINT chk_pass_le_max CHECK (pass_mark <= max_marks)
);

INSERT INTO exam_slots VALUES (1, '09:00', '12:00', 100, 35);

DO $$
BEGIN
    INSERT INTO exam_slots VALUES (2, '14:00', '13:00', 100, 35);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "exam_slots" violates check constraint "chk_time_order"
```

### CHECK and NULL (my addition)

A CHECK fails only when the condition is **false**. `NULL > 0` is **unknown**, not false, so a NULL **passes**. Add `NOT NULL` if the value is required.

```sql
DROP TABLE IF EXISTS fees CASCADE;
CREATE TABLE fees (student TEXT, amount NUMERIC CHECK (amount > 0));
INSERT INTO fees VALUES ('Neha', NULL);      -- accepted!
SELECT student, amount IS NULL AS amount_is_null FROM fees;
-- result:
--  student | amount_is_null
-- ---------+----------------
--  Neha    | t
```

**In short:** CHECK = "this row must make the condition true". Name your checks so error messages make sense, and remember NULL slips through.

---

## ===== UNIQUE Constraint =====

A **UNIQUE** constraint says no two rows may have the same value in a column (or the same **combination** in a group of columns).

Differences from PRIMARY KEY:

| | PRIMARY KEY | UNIQUE |
|---|---|---|
| How many per table | One | Many |
| NULL allowed? | No | **Yes** (and by default several NULLs are allowed) |
| Index created | Yes, `<table>_pkey` | Yes, `<table>_<col>_key` |
| Can be target of a FOREIGN KEY | Yes | Yes |

What it does:
- Stops duplicate values in one or more columns.
- Keeps "natural" identifiers (email, username, roll number) clean.
- Can be declared in `CREATE TABLE` or added later with `ALTER TABLE`.

### Syntax

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column1 data_type UNIQUE,                         -- inline
    column2 data_type,
    column3 data_type,
    CONSTRAINT constraint_name UNIQUE (column2, column3)   -- table-level, combination
);

ALTER TABLE table_name
ADD CONSTRAINT constraint_name UNIQUE (column_name);
```

### Example 1 and 2: UNIQUE at CREATE time, then a duplicate

```sql
DROP TABLE IF EXISTS app_users CASCADE;

CREATE TABLE app_users (
    user_id  INT PRIMARY KEY,
    username VARCHAR(30),
    CONSTRAINT uq_username UNIQUE (username)
);

-- Example 1: two different usernames, both go in
INSERT INTO app_users VALUES (1, 'asha_k'), (2, 'ravi99');

-- Example 2: 'asha_k' is taken
DO $$
BEGIN
    INSERT INTO app_users VALUES (3, 'asha_k');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "uq_username"

SELECT * FROM app_users ORDER BY user_id;
-- result:
--  user_id | username
-- ---------+----------
--        1 | asha_k
--        2 | ravi99
```

### Example 3 and 4: add UNIQUE later, then a duplicate

```sql
DROP TABLE IF EXISTS vendors CASCADE;

CREATE TABLE vendors (
    vendor_id   INT PRIMARY KEY,
    vendor_name VARCHAR(50),
    email       VARCHAR(80)
);
INSERT INTO vendors VALUES (1, 'Fresh Farms', 'orders@freshfarms.test');

-- Example 3
ALTER TABLE vendors ADD CONSTRAINT uq_vendor_email UNIQUE (email);

-- Example 4
DO $$
BEGIN
    INSERT INTO vendors VALUES (2, 'Green Basket', 'orders@freshfarms.test');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "uq_vendor_email"
```

### NULLs in a UNIQUE column (my addition)

By default NULLs are **not equal to each other**, so many NULLs are allowed. Since PostgreSQL 15 you can say **`UNIQUE NULLS NOT DISTINCT`** to allow at most one NULL.

```sql
DROP TABLE IF EXISTS phones_a CASCADE;
DROP TABLE IF EXISTS phones_b CASCADE;

CREATE TABLE phones_a (name TEXT, phone TEXT UNIQUE);
CREATE TABLE phones_b (name TEXT, phone TEXT UNIQUE NULLS NOT DISTINCT);

INSERT INTO phones_a VALUES ('Asha', NULL), ('Ravi', NULL);   -- both accepted
SELECT count(*) AS rows_a FROM phones_a;
-- result: 2

INSERT INTO phones_b VALUES ('Asha', NULL);
DO $$
BEGIN
    INSERT INTO phones_b VALUES ('Ravi', NULL);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "phones_b_phone_key"
```

### Multi-column UNIQUE (my addition)

```sql
DROP TABLE IF EXISTS timetable CASCADE;
CREATE TABLE timetable (
    room    TEXT,
    day     TEXT,
    period  INT,
    subject TEXT,
    UNIQUE (room, day, period)          -- one class per room per period
);
INSERT INTO timetable VALUES
    ('R1', 'Mon', 1, 'DBMS'),
    ('R1', 'Mon', 2, 'OS'),             -- same room/day, different period: OK
    ('R2', 'Mon', 1, 'Maths');          -- same day/period, different room: OK
SELECT count(*) FROM timetable;
-- result: 3
```

**In short:** UNIQUE = "no repeats", many per table, NULLs allowed unless you add `NOT NULL` or `NULLS NOT DISTINCT`.

---

## ===== NOT NULL Constraint =====

A **NOT NULL** constraint means the column must **always have a value**. An `INSERT` that leaves it out (with no default) or sets it to `NULL` fails, and so does an `UPDATE ... SET col = NULL`.

Why:
- Makes a field **mandatory** (name, email, date of birth).
- Keeps data complete and consistent, so queries don't need `IS NULL` checks everywhere.

Remember: `NULL` means "unknown / missing". It is **not** zero and **not** an empty string `''`. An empty string passes NOT NULL.

### Syntax

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column_name data_type NOT NULL
);

ALTER TABLE table_name ALTER COLUMN column_name SET NOT NULL;   -- add
ALTER TABLE table_name ALTER COLUMN column_name DROP NOT NULL;  -- remove
```

### Examples 1 to 4

```sql
DROP TABLE IF EXISTS staff CASCADE;

-- Example 1: staff_name is mandatory
CREATE TABLE staff (
    staff_id   INT PRIMARY KEY,
    staff_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary     NUMERIC
);
INSERT INTO staff VALUES
    (101, 'Asha',  'Admissions', 42000),
    (102, 'Karan', 'Accounts',   51000);

-- Example 2: NULL name is rejected
DO $$
BEGIN
    INSERT INTO staff VALUES (103, NULL, 'Library', 38000);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  null value in column "staff_name" of relation "staff" violates not-null constraint

-- Example 3: remove the rule
ALTER TABLE staff ALTER COLUMN staff_name DROP NOT NULL;

-- Example 4: the same insert now works
INSERT INTO staff VALUES (103, NULL, 'Library', 38000);

SELECT staff_id, coalesce(staff_name, '(missing)') AS staff_name, department
FROM staff ORDER BY staff_id;
-- result:
--  staff_id | staff_name | department
-- ----------+------------+------------
--       101 | Asha       | Admissions
--       102 | Karan      | Accounts
--       103 | (missing)  | Library
```

### SET NOT NULL on a column that already has NULLs (my addition)

`SET NOT NULL` scans the table. If any NULL is there, it fails. Fill the gaps first.

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (staff_id INT PRIMARY KEY, staff_name TEXT);
INSERT INTO staff VALUES (1, 'Asha'), (2, NULL);

DO $$
BEGIN
    ALTER TABLE staff ALTER COLUMN staff_name SET NOT NULL;
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  column "staff_name" of relation "staff" contains null values

UPDATE staff SET staff_name = 'Unknown' WHERE staff_name IS NULL;
ALTER TABLE staff ALTER COLUMN staff_name SET NOT NULL;     -- works now

SELECT attname, attnotnull
FROM pg_attribute
WHERE attrelid = 'staff'::regclass AND attname = 'staff_name';
-- result:
--   attname   | attnotnull
-- ------------+------------
--  staff_name | t
```

(my addition) In PostgreSQL 17, NOT NULL is stored as a flag on the column (`pg_attribute.attnotnull`), not as a row in `pg_constraint`. So it does not show up in the `pg_constraint` query at the end of this file.

**In short:** NOT NULL makes a column mandatory; `SET NOT NULL` / `DROP NOT NULL` turn it on and off.

---

## ===== EXCLUDE Constraints (my addition) =====

UNIQUE says "no two rows are **equal**". An **exclusion constraint** is more general: "no two rows may make **all** these operators true". The classic use is **no overlapping bookings**.

```
Room R1   09:00 ---- 10:00
          09:30 -------- 11:00     <- overlaps, must be rejected
                10:00 --- 11:00    <- touches at 10:00 only, OK with [) ranges
```

- `&&` is the **overlap** operator for ranges.
- To also compare a plain column with `=` inside the same GiST index, you need the **`btree_gist`** extension.
- `tsrange(start, end)` builds a range; the default bounds are `[)` = start included, end excluded. That is why 10:00-11:00 does not clash with 09:00-10:00.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
DROP TABLE IF EXISTS lab_bookings CASCADE;

CREATE TABLE lab_bookings (
    booking_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    lab        TEXT NOT NULL,
    booked_by  TEXT NOT NULL,
    slot       TSRANGE NOT NULL,
    CONSTRAINT no_double_booking
        EXCLUDE USING gist (lab WITH =, slot WITH &&)
);

INSERT INTO lab_bookings (lab, booked_by, slot) VALUES
    ('Chem lab', 'Asha',  tsrange('2026-12-01 09:00', '2026-12-01 10:00')),
    ('Chem lab', 'Ravi',  tsrange('2026-12-01 10:00', '2026-12-01 11:00')),  -- touches, OK
    ('Phy lab',  'Neha',  tsrange('2026-12-01 09:00', '2026-12-01 10:00'));  -- other lab, OK

DO $$
BEGIN
    INSERT INTO lab_bookings (lab, booked_by, slot)
    VALUES ('Chem lab', 'Karan', tsrange('2026-12-01 09:30', '2026-12-01 10:30'));
EXCEPTION WHEN exclusion_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  conflicting key value violates exclusion constraint "no_double_booking"

SELECT lab, booked_by, lower(slot)::time AS from_t, upper(slot)::time AS to_t
FROM lab_bookings ORDER BY lab, from_t;
-- result:
--    lab    | booked_by |  from_t  |   to_t
-- ----------+-----------+----------+----------
--  Chem lab | Asha      | 09:00:00 | 10:00:00
--  Chem lab | Ravi      | 10:00:00 | 11:00:00
--  Phy lab  | Neha      | 09:00:00 | 10:00:00
```

`btree_gist` is a "trusted" extension in Postgres 13+, so a database owner can install it without being superuser.

**In short:** EXCLUDE = "no two rows may clash", where you define what a clash is (usually `=` on the resource plus `&&` on the time range).

---

## ===== DEFERRABLE INITIALLY DEFERRED (my addition) =====

Normally a constraint is checked **right after each statement**. Sometimes you need a short "broken" moment **inside a transaction**, for example two rows that point to each other, or swapping two unique values.

| Setting | When it is checked |
|---|---|
| `NOT DEFERRABLE` (default) | After each statement. Cannot be changed. |
| `DEFERRABLE INITIALLY IMMEDIATE` | After each statement, but a transaction may run `SET CONSTRAINTS ... DEFERRED`. |
| `DEFERRABLE INITIALLY DEFERRED` | At **COMMIT**. |

Works for UNIQUE, PRIMARY KEY, FOREIGN KEY and EXCLUDE. **Not** for CHECK or NOT NULL (they are always immediate).

### Example: a class and its monitor point at each other

```sql
DROP TABLE IF EXISTS pupils CASCADE;
DROP TABLE IF EXISTS classes CASCADE;

CREATE TABLE classes (
    class_id   INT PRIMARY KEY,
    monitor_id INT NOT NULL
);
CREATE TABLE pupils (
    pupil_id INT PRIMARY KEY,
    name     TEXT,
    class_id INT NOT NULL REFERENCES classes
                 DEFERRABLE INITIALLY DEFERRED
);
ALTER TABLE classes
    ADD CONSTRAINT fk_monitor FOREIGN KEY (monitor_id) REFERENCES pupils
    DEFERRABLE INITIALLY DEFERRED;

-- Neither row can go first without breaking an FK... unless checks wait for COMMIT.
BEGIN;
INSERT INTO classes VALUES (10, 1);           -- pupil 1 does not exist yet: fine for now
INSERT INTO pupils  VALUES (1, 'Asha', 10);
COMMIT;                                        -- both FKs are checked here: OK

SELECT c.class_id, p.name AS monitor
FROM classes c JOIN pupils p ON p.pupil_id = c.monitor_id;
-- result:
--  class_id | monitor
-- ----------+---------
--        10 | Asha
```

### Example: the check happens at COMMIT and fails there

```sql
DROP TABLE IF EXISTS houses CASCADE;
DROP TABLE IF EXISTS members CASCADE;
CREATE TABLE houses (house TEXT PRIMARY KEY);
CREATE TABLE members (
    name  TEXT,
    house TEXT REFERENCES houses DEFERRABLE INITIALLY DEFERRED
);
INSERT INTO houses VALUES ('Red');

DO $$
BEGIN
    INSERT INTO members VALUES ('Ravi', 'Blue');   -- no error yet
    RAISE NOTICE 'insert accepted for now';
    SET CONSTRAINTS ALL IMMEDIATE;                 -- force the check now (like COMMIT would)
EXCEPTION WHEN foreign_key_violation THEN
    RAISE NOTICE 'at check time: %', SQLERRM;
END $$;
-- NOTICE:  insert accepted for now
-- NOTICE:  at check time: insert or update on table "members" violates foreign key constraint "members_house_fkey"
```

In a normal script you would see that error on `COMMIT`, and the whole transaction would be rolled back.

### Example: swap two unique roll numbers

```sql
DROP TABLE IF EXISTS roll_list CASCADE;
CREATE TABLE roll_list (
    name    TEXT PRIMARY KEY,
    roll_no INT,
    CONSTRAINT uq_roll UNIQUE (roll_no) DEFERRABLE INITIALLY IMMEDIATE
);
INSERT INTO roll_list VALUES ('Asha', 1), ('Ravi', 2);

BEGIN;
SET CONSTRAINTS uq_roll DEFERRED;          -- only for this transaction
UPDATE roll_list SET roll_no = 2 WHERE name = 'Asha';   -- duplicate 2 for a moment
UPDATE roll_list SET roll_no = 1 WHERE name = 'Ravi';
COMMIT;

SELECT * FROM roll_list ORDER BY roll_no;
-- result:
--  name | roll_no
-- ------+---------
--  Ravi |       1
--  Asha |       2
```

**In short:** `DEFERRABLE INITIALLY DEFERRED` moves the check to COMMIT, which lets a transaction pass through a temporarily invalid state.

---

## ===== NOT VALID + VALIDATE CONSTRAINT (my addition) =====

Adding a FOREIGN KEY or CHECK to a huge table scans every row while holding a strong lock. Postgres lets you split this in two:

1. `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID;`
   - Added **instantly**, **no scan** of old rows.
   - **New** inserts/updates are checked from now on.
2. Fix old bad rows.
3. `ALTER TABLE ... VALIDATE CONSTRAINT name;`
   - Scans old rows with a lighter lock (normal reads and writes keep working).
   - Fails if a bad row is still there.

Only **CHECK** and **FOREIGN KEY** support `NOT VALID`.

```sql
DROP TABLE IF EXISTS attendance CASCADE;
CREATE TABLE attendance (student TEXT, percent INT);
INSERT INTO attendance VALUES ('Asha', 92), ('Ravi', 105), ('Neha', 78);   -- 105 is bad old data

-- 1) add without checking old rows
ALTER TABLE attendance
    ADD CONSTRAINT chk_percent CHECK (percent BETWEEN 0 AND 100) NOT VALID;

SELECT conname, convalidated FROM pg_constraint WHERE conname = 'chk_percent';
-- result:
--    conname   | convalidated
-- -------------+--------------
--  chk_percent | f

-- new rows ARE checked
DO $$
BEGIN
    INSERT INTO attendance VALUES ('Karan', 120);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE 'new row: %', SQLERRM;
END $$;
-- NOTICE:  new row: new row for relation "attendance" violates check constraint "chk_percent"

-- validating now fails because of Ravi's old row
DO $$
BEGIN
    ALTER TABLE attendance VALIDATE CONSTRAINT chk_percent;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE 'validate: %', SQLERRM;
END $$;
-- NOTICE:  validate: check constraint "chk_percent" of relation "attendance" is violated by some row

-- 2) fix, 3) validate
UPDATE attendance SET percent = 100 WHERE percent > 100;
ALTER TABLE attendance VALIDATE CONSTRAINT chk_percent;

SELECT conname, convalidated FROM pg_constraint WHERE conname = 'chk_percent';
-- result:
--    conname   | convalidated
-- -------------+--------------
--  chk_percent | t
```

**In short:** `NOT VALID` = "check new rows only, for now"; `VALIDATE CONSTRAINT` = "now check the old rows too".

---

## ===== Listing Constraints from pg_constraint (my addition) =====

Every constraint except NOT NULL (see above) is a row in the system catalog **`pg_constraint`**.

| Column | Meaning |
|---|---|
| `conname` | Constraint name |
| `conrelid` | The table (cast with `::regclass` to print the name) |
| `contype` | `p` primary key, `f` foreign key, `u` unique, `c` check, `x` exclusion, `t` constraint trigger |
| `confrelid` | For FKs: the parent table |
| `convalidated` | `f` if added `NOT VALID` and not yet validated |
| `condeferrable`, `condeferred` | Deferrable? Initially deferred? |
| `confdeltype` | FK delete action: `a` no action, `r` restrict, `c` cascade, `n` set null, `d` set default |

`pg_get_constraintdef(oid)` prints the constraint as SQL text.

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS learners CASCADE;

CREATE TABLE learners (
    learner_id INT PRIMARY KEY,
    email      TEXT UNIQUE,
    age        INT CHECK (age >= 5)
);
CREATE TABLE marks (
    learner_id INT REFERENCES learners ON DELETE CASCADE,
    subject    TEXT,
    score      INT CHECK (score BETWEEN 0 AND 100),
    PRIMARY KEY (learner_id, subject)
);

SELECT conrelid::regclass AS table_name,
       conname,
       contype,
       pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid IN ('learners'::regclass, 'marks'::regclass)
ORDER BY table_name, contype, conname;
-- result:
--  table_name |        conname         | contype |                          definition
-- ------------+------------------------+---------+---------------------------------------------------------------
--  learners   | learners_age_check     | c       | CHECK ((age >= 5))
--  learners   | learners_pkey          | p       | PRIMARY KEY (learner_id)
--  learners   | learners_email_key     | u       | UNIQUE (email)
--  marks      | marks_score_check      | c       | CHECK (((score >= 0) AND (score <= 100)))
--  marks      | marks_learner_id_fkey  | f       | FOREIGN KEY (learner_id) REFERENCES learners(learner_id) ON DELETE CASCADE
--  marks      | marks_pkey             | p       | PRIMARY KEY (learner_id, subject)
```

Notice Postgres rewrote `BETWEEN 0 AND 100` as `(score >= 0) AND (score <= 100)`.

The SQL-standard way is `information_schema.table_constraints` (it also lists NOT NULL checks, with odd generated names):

```sql
DROP TABLE IF EXISTS learners CASCADE;
CREATE TABLE learners (learner_id INT PRIMARY KEY, email TEXT UNIQUE);

SELECT constraint_name, constraint_type
FROM information_schema.table_constraints
WHERE table_name = 'learners' AND constraint_type <> 'CHECK'
ORDER BY constraint_name;
-- result:
--   constraint_name   | constraint_type
-- --------------------+-----------------
--  learners_email_key | UNIQUE
--  learners_pkey      | PRIMARY KEY
```

And in psql, simply:

```bash
psql -d mydb -c '\d marks'
# Indexes:
#     "marks_pkey" PRIMARY KEY, btree (learner_id, subject)
# Check constraints:
#     "marks_score_check" CHECK (score >= 0 AND score <= 100)
# Foreign-key constraints:
#     "marks_learner_id_fkey" FOREIGN KEY (learner_id) REFERENCES learners(learner_id) ON DELETE CASCADE
```

**In short:** `\d table` for a quick look, `pg_constraint` + `pg_get_constraintdef()` when you need it as data.

See also: [SQL notes on constraints](../../../sql/geeksforgeeks-notes/04-data-constraints/notes.md)

---

## ===== Mini project: Hostel Mess Booking =====

My own small project that uses every constraint from this section. A hostel mess (dining hall) takes meal bookings from residents.

```
 residents (PK resident_id, UNIQUE email, CHECK year 1..4)
     |
     | 1 ---- * (FK, ON DELETE CASCADE)
     v
 meal_bookings (PK booking_id, FK resident_id, FK meal_code,
                CHECK plates 1..3, EXCLUDE same resident + overlapping time)
     ^
     | * ---- 1 (FK, ON DELETE RESTRICT)
 meals (PK meal_code, NOT NULL price, CHECK price > 0)
```

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
DROP TABLE IF EXISTS meal_bookings CASCADE;
DROP TABLE IF EXISTS meals CASCADE;
DROP TABLE IF EXISTS residents CASCADE;

CREATE TABLE residents (
    resident_id INT PRIMARY KEY,
    name        TEXT NOT NULL,
    email       TEXT NOT NULL UNIQUE,
    year        INT  NOT NULL CHECK (year BETWEEN 1 AND 4)
);

CREATE TABLE meals (
    meal_code TEXT PRIMARY KEY,
    meal_name TEXT NOT NULL,
    price     NUMERIC(6,2) NOT NULL CHECK (price > 0)
);

CREATE TABLE meal_bookings (
    booking_id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    resident_id INT  NOT NULL REFERENCES residents ON DELETE CASCADE,
    meal_code   TEXT NOT NULL REFERENCES meals ON DELETE RESTRICT,
    plates      INT  NOT NULL DEFAULT 1 CHECK (plates BETWEEN 1 AND 3),
    slot        TSRANGE NOT NULL,
    CONSTRAINT one_seat_at_a_time EXCLUDE USING gist (resident_id WITH =, slot WITH &&)
);

INSERT INTO residents VALUES
    (1, 'Asha',  'asha@hostel.test',  2),
    (2, 'Ravi',  'ravi@hostel.test',  3),
    (3, 'Neha',  'neha@hostel.test',  1),
    (4, 'Karan', 'karan@hostel.test', 4);

INSERT INTO meals VALUES
    ('BF', 'Breakfast', 40), ('LU', 'Lunch', 70), ('DI', 'Dinner', 80);

INSERT INTO meal_bookings (resident_id, meal_code, plates, slot) VALUES
    (1, 'BF', 1, '[2026-12-01 08:00, 2026-12-01 08:30)'),
    (1, 'LU', 2, '[2026-12-01 13:00, 2026-12-01 13:30)'),
    (2, 'LU', 1, '[2026-12-01 13:00, 2026-12-01 13:30)'),
    (2, 'DI', 3, '[2026-12-01 20:00, 2026-12-01 20:30)'),
    (3, 'BF', 1, '[2026-12-01 08:30, 2026-12-01 09:00)'),
    (4, 'DI', 2, '[2026-12-01 20:00, 2026-12-01 20:30)');

-- Q1. Bill per resident
SELECT r.name, sum(b.plates * m.price) AS bill
FROM residents r
JOIN meal_bookings b USING (resident_id)
JOIN meals m USING (meal_code)
GROUP BY r.name
ORDER BY bill DESC, r.name;
-- result:
--  name  |  bill
-- -------+--------
--  Ravi  | 310.00
--  Asha  | 180.00
--  Karan | 160.00
--  Neha  |  40.00

-- Q2. Plates per meal
SELECT meal_code, sum(plates) AS plates FROM meal_bookings GROUP BY meal_code ORDER BY meal_code;
-- result:
--  meal_code | plates
-- -----------+--------
--  BF        |      2
--  DI        |      5
--  LU        |      3

-- Q3. Every rule the data must follow, straight from the catalog
SELECT conrelid::regclass AS tbl, contype, count(*) AS how_many
FROM pg_constraint
WHERE conrelid IN ('residents'::regclass, 'meals'::regclass, 'meal_bookings'::regclass)
GROUP BY 1, 2 ORDER BY 1, 2;
-- result:
--       tbl      | contype | how_many
-- ---------------+---------+----------
--  residents     | c       |        1
--  residents     | p       |        1
--  residents     | u       |        1
--  meals         | c       |        1
--  meals         | p       |        1
--  meal_bookings | c       |        1
--  meal_bookings | f       |        2
--  meal_bookings | p       |        1
--  meal_bookings | x       |        1

-- Q4. Try to break each rule and collect the error names
DO $$
DECLARE
    tries TEXT[] := ARRAY[
      $q$INSERT INTO residents VALUES (5, 'Dev', 'asha@hostel.test', 2)$q$,                -- UNIQUE
      $q$INSERT INTO residents VALUES (5, 'Dev', 'dev@hostel.test', 7)$q$,                 -- CHECK
      $q$INSERT INTO meals VALUES ('SN', 'Snacks', NULL)$q$,                               -- NOT NULL
      $q$INSERT INTO meal_bookings (resident_id, meal_code, slot)
         VALUES (9, 'BF', '[2026-12-02 08:00, 2026-12-02 08:30)')$q$,                      -- FK
      $q$INSERT INTO meal_bookings (resident_id, meal_code, plates, slot)
         VALUES (1, 'BF', 5, '[2026-12-02 08:00, 2026-12-02 08:30)')$q$,                   -- CHECK plates
      $q$INSERT INTO meal_bookings (resident_id, meal_code, slot)
         VALUES (1, 'BF', '[2026-12-01 08:15, 2026-12-01 08:45)')$q$,                      -- EXCLUDE
      $q$DELETE FROM meals WHERE meal_code = 'LU'$q$                                       -- RESTRICT
    ];
    t TEXT;
    err_state TEXT;
BEGIN
    FOREACH t IN ARRAY tries LOOP
        BEGIN
            EXECUTE t;
            RAISE NOTICE 'accepted?!';
        EXCEPTION WHEN integrity_constraint_violation THEN
            GET STACKED DIAGNOSTICS err_state = RETURNED_SQLSTATE;
            RAISE NOTICE '% rejected', err_state;
        END;
    END LOOP;
END $$;
-- NOTICE:  23505 rejected
-- NOTICE:  23514 rejected
-- NOTICE:  23502 rejected
-- NOTICE:  23503 rejected
-- NOTICE:  23514 rejected
-- NOTICE:  23P01 rejected
-- NOTICE:  23503 rejected

-- Q5. A resident leaves: bookings cascade away
DELETE FROM residents WHERE resident_id = 2;
SELECT count(*) AS bookings_left FROM meal_bookings;
-- result: 4

-- Q6. Residents with no dinner booking
SELECT r.name
FROM residents r
WHERE NOT EXISTS (SELECT 1 FROM meal_bookings b
                  WHERE b.resident_id = r.resident_id AND b.meal_code = 'DI')
ORDER BY r.name;
-- result: Asha, Neha
```

---

### Practice questions

1. A table has `PRIMARY KEY (student_id, course_id)`. Is the row `(5, NULL)` allowed? Is `(5, 7)` allowed twice?
<details><summary>Answer</summary>

No to both. Every column of a primary key is automatically NOT NULL, so `(5, NULL)` fails with a not-null error. The pair `(5, 7)` twice breaks uniqueness of the combination, so the second insert fails with `duplicate key value violates unique constraint "<table>_pkey"`.
</details>

2. What is the difference between `ON DELETE RESTRICT` and the default `NO ACTION`?
<details><summary>Answer</summary>

Both refuse to delete a parent that still has children. `NO ACTION` checks at the end of the statement and can be made `DEFERRABLE` (checked at COMMIT). `RESTRICT` checks immediately and can never be deferred.
</details>

3. You run `ALTER TABLE orders ADD CONSTRAINT chk_qty CHECK (qty > 0);` on a 50-million-row table and it is slow and fails because of 3 old bad rows. What should you do instead?
<details><summary>Answer</summary>

```sql
-- no-run
ALTER TABLE orders ADD CONSTRAINT chk_qty CHECK (qty > 0) NOT VALID;  -- instant, new rows checked
UPDATE orders SET qty = 1 WHERE qty <= 0;                             -- fix old rows
ALTER TABLE orders VALIDATE CONSTRAINT chk_qty;                       -- scan with a light lock
```
</details>

4. Why does `CHECK (amount > 0)` accept a NULL amount, and how do you stop it?
<details><summary>Answer</summary>

A CHECK rejects a row only when the condition is FALSE. `NULL > 0` gives NULL (unknown), which is not false, so the row passes. Add `NOT NULL` to the column (`amount NUMERIC NOT NULL CHECK (amount > 0)`).
</details>

### One line to remember
**Constraints are rules the database enforces for you: PRIMARY KEY identifies, FOREIGN KEY links, UNIQUE stops repeats, CHECK tests values, NOT NULL makes them required, and EXCLUDE stops clashes; `pg_constraint` lists them all.**
