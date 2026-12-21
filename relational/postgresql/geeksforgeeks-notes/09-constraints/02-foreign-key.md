# FOREIGN KEY
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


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

## Syntax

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

## Example setup used below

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

## Example 1: Insert a child row whose parent does not exist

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

## Example 2: Delete a parent row that children still use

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

## Example 3: Add a foreign key to an existing table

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

## Referential actions: CASCADE, SET NULL, RESTRICT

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

---
← [PRIMARY KEY](01-primary-key.md) | [Section overview](README.md) · [Quick view](notes.md) | [CHECK Constraint](03-check-constraint.md) →
