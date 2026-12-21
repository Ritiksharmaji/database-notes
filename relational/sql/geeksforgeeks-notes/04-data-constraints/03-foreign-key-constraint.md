# FOREIGN KEY Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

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

## Syntax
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

## Setup + Example 1: insert into child with a missing parent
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

## Example 2: delete a parent that is still used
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

## ON DELETE / ON UPDATE actions (my addition)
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

## In short
FK = "this value must already exist in the parent table". It protects the link in both directions: bad inserts into the child and unsafe deletes from the parent.

---
← [PRIMARY KEY Constraint](02-primary-key-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [Composite Key](04-composite-key.md) →
