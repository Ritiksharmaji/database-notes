# Mini project: Student Management System
> Part of **SQL Tables** (GeeksforGeeks SQL tutorial, section 3). Notes are in my own words.

My own small project that uses the ideas of this section: `CREATE TABLE` with constraints, **identity** auto-numbers, a **sequence** used as a column default, `ALTER TABLE` (add / rename column), **cloning** a table for backup, and a **temporary table**. Then some analysis queries.

## Schema
```
 department                     course
 ┌──────────────┐               ┌──────────────────┐
 │ dept_id  PK  │◄──────┬───────│ dept_id  FK      │
 │ dept_name UQ │       │       │ course_code  PK  │
 └──────────────┘       │       │ title, credits   │
                        │       └────────┬─────────┘
 student                │                │
 ┌──────────────────┐   │       enrollment│
 │ student_id PK    │   │       ┌─────────▼────────┐
 │  (identity 1001+)│   │       │ student_id  PK,FK│
 │ roll_no UQ       │   │       │ course_code PK,FK│
 │  (STU + sequence)│   │       │ marks 0..100     │
 │ full_name        │   │       └─────────▲────────┘
 │ dept_id FK ──────┼───┘                 │
 │ join_year, city  │─────────────────────┘
 └──────────────────┘
```

The whole project is **one runnable block** (so it works on its own): setup first, then queries Q1–Q10 with their real results.

```sql
-- ============ SETUP ============
DROP TABLE IF EXISTS enrollment, course, student, department, student_backup CASCADE;
DROP TABLE IF EXISTS needs_help;
DROP SEQUENCE IF EXISTS roll_no_seq;

CREATE TABLE department (
    dept_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

-- a sequence that builds roll numbers STU001, STU002, ...
CREATE SEQUENCE roll_no_seq START WITH 1 INCREMENT BY 1;

CREATE TABLE student (
    student_id  INT GENERATED ALWAYS AS IDENTITY (START WITH 1001) PRIMARY KEY,
    roll_no     VARCHAR(10) NOT NULL UNIQUE
                DEFAULT 'STU' || lpad(nextval('roll_no_seq')::text, 3, '0'),
    full_name   VARCHAR(60) NOT NULL,
    dept_id     INT REFERENCES department(dept_id),
    join_year   SMALLINT CHECK (join_year BETWEEN 2000 AND 2100),
    city        VARCHAR(40)
);

CREATE TABLE course (
    course_code VARCHAR(10) PRIMARY KEY,
    title       VARCHAR(80) NOT NULL,
    credits     SMALLINT NOT NULL CHECK (credits > 0),
    dept_id     INT REFERENCES department(dept_id)
);

CREATE TABLE enrollment (
    student_id  INT REFERENCES student(student_id) ON DELETE CASCADE,
    course_code VARCHAR(10) REFERENCES course(course_code),
    marks       NUMERIC(5,2) CHECK (marks BETWEEN 0 AND 100),
    PRIMARY KEY (student_id, course_code)
);

INSERT INTO department (dept_name) VALUES ('Computer Science'), ('Electronics'), ('Mechanical');

INSERT INTO student (full_name, dept_id, join_year, city) VALUES
 ('Asha Rao',     1, 2024, 'Pune'),
 ('Ravi Kumar',   1, 2023, 'Delhi'),
 ('Neha Shah',    2, 2024, 'Mumbai'),
 ('Karan Das',    3, 2022, 'Pune'),
 ('Jaya Iyer',    2, 2023, 'Chennai'),
 ('Imran Khan',   1, 2024, 'Delhi'),
 ('Meera Joshi',  3, 2024, 'Nagpur');

INSERT INTO course VALUES
 ('CS101', 'Intro to Databases', 4, 1),
 ('CS102', 'Data Structures',    4, 1),
 ('EC101', 'Digital Circuits',   3, 2),
 ('ME101', 'Thermodynamics',     3, 3);

INSERT INTO enrollment VALUES
 (1001,'CS101',88), (1001,'CS102',92),
 (1002,'CS101',67), (1002,'CS102',34),
 (1003,'EC101',75), (1003,'CS101',58),
 (1004,'ME101',81),
 (1005,'EC101',29),
 (1006,'CS101',95), (1006,'CS102',71);
-- Meera (1007) has not enrolled in anything yet

-- the ids and roll numbers were generated for us:
SELECT student_id, roll_no, full_name FROM student ORDER BY student_id;
--  student_id | roll_no |  full_name
-- ------------+---------+-------------
--        1001 | STU001  | Asha Rao
--        1002 | STU002  | Ravi Kumar
--        1003 | STU003  | Neha Shah
--        1004 | STU004  | Karan Das
--        1005 | STU005  | Jaya Iyer
--        1006 | STU006  | Imran Khan
--        1007 | STU007  | Meera Joshi

-- ============ Q1. Students with their department ============
SELECT s.roll_no, s.full_name, d.dept_name
FROM student s JOIN department d ON d.dept_id = s.dept_id
ORDER BY d.dept_name, s.full_name;
--  roll_no |  full_name  |    dept_name
-- ---------+-------------+------------------
--  STU001  | Asha Rao    | Computer Science
--  STU006  | Imran Khan  | Computer Science
--  STU002  | Ravi Kumar  | Computer Science
--  STU005  | Jaya Iyer   | Electronics
--  STU003  | Neha Shah   | Electronics
--  STU004  | Karan Das   | Mechanical
--  STU007  | Meera Joshi | Mechanical

-- ============ Q2. How many students in each department ============
SELECT d.dept_name, COUNT(s.student_id) AS students
FROM department d LEFT JOIN student s ON s.dept_id = d.dept_id
GROUP BY d.dept_name
ORDER BY students DESC, d.dept_name;
--     dept_name     | students
-- ------------------+----------
--  Computer Science |        3
--  Electronics      |        2
--  Mechanical       |        2

-- ============ Q3. Course report: enrolled, average, best ============
SELECT c.course_code, c.title, COUNT(e.student_id) AS enrolled,
       ROUND(AVG(e.marks), 2) AS avg_marks, MAX(e.marks) AS best
FROM course c LEFT JOIN enrollment e ON e.course_code = c.course_code
GROUP BY c.course_code, c.title
ORDER BY c.course_code;
--  course_code |       title        | enrolled | avg_marks | best
-- -------------+--------------------+----------+-----------+-------
--  CS101       | Intro to Databases |        4 |     77.00 | 95.00
--  CS102       | Data Structures    |        3 |     65.67 | 92.00
--  EC101       | Digital Circuits   |        2 |     52.00 | 75.00
--  ME101       | Thermodynamics     |        1 |     81.00 | 81.00

-- ============ Q4. Topper of each course (Postgres DISTINCT ON) ============
SELECT DISTINCT ON (e.course_code) e.course_code, s.full_name AS topper, e.marks
FROM enrollment e JOIN student s ON s.student_id = e.student_id
ORDER BY e.course_code, e.marks DESC;
--  course_code |   topper   | marks
-- -------------+------------+-------
--  CS101       | Imran Khan | 95.00
--  CS102       | Asha Rao   | 92.00
--  EC101       | Neha Shah  | 75.00
--  ME101       | Karan Das  | 81.00

-- ============ Q5. Students not enrolled in any course ============
SELECT s.roll_no, s.full_name
FROM student s
WHERE NOT EXISTS (SELECT 1 FROM enrollment e WHERE e.student_id = s.student_id);
--  roll_no |  full_name
-- ---------+-------------
--  STU007  | Meera Joshi

-- ============ Q6. Grade for every enrollment ============
SELECT s.full_name, e.course_code, e.marks,
       CASE WHEN e.marks >= 85 THEN 'A'
            WHEN e.marks >= 70 THEN 'B'
            WHEN e.marks >= 50 THEN 'C'
            WHEN e.marks >= 35 THEN 'D'
            ELSE 'F' END AS grade
FROM enrollment e JOIN student s ON s.student_id = e.student_id
ORDER BY e.course_code, e.marks DESC;
--  full_name  | course_code | marks | grade
-- ------------+-------------+-------+-------
--  Imran Khan | CS101       | 95.00 | A
--  Asha Rao   | CS101       | 88.00 | A
--  Ravi Kumar | CS101       | 67.00 | C
--  Neha Shah  | CS101       | 58.00 | C
--  Asha Rao   | CS102       | 92.00 | A
--  Imran Khan | CS102       | 71.00 | B
--  Ravi Kumar | CS102       | 34.00 | F
--  Neha Shah  | EC101       | 75.00 | B
--  Jaya Iyer  | EC101       | 29.00 | F
--  Karan Das  | ME101       | 81.00 | B

-- ============ Q7. Credit-weighted average per student ============
SELECT s.full_name,
       SUM(c.credits) AS credits_taken,
       ROUND(SUM(e.marks * c.credits) / SUM(c.credits), 2) AS weighted_avg
FROM enrollment e
JOIN student s ON s.student_id = e.student_id
JOIN course  c ON c.course_code = e.course_code
GROUP BY s.full_name
ORDER BY weighted_avg DESC;
--  full_name  | credits_taken | weighted_avg
-- ------------+---------------+--------------
--  Asha Rao   |             8 |        90.00
--  Imran Khan |             8 |        83.00
--  Karan Das  |             3 |        81.00
--  Neha Shah  |             7 |        65.29
--  Ravi Kumar |             8 |        50.50
--  Jaya Iyer  |             3 |        29.00

-- ============ Q8. Temporary table: who needs extra classes (marks < 35) ============
CREATE TEMP TABLE needs_help AS
SELECT s.full_name, e.course_code, e.marks
FROM enrollment e JOIN student s ON s.student_id = e.student_id
WHERE e.marks < 35;

SELECT * FROM needs_help ORDER BY marks;
--  full_name  | course_code | marks
-- ------------+-------------+-------
--  Jaya Iyer  | EC101       | 29.00
--  Ravi Kumar | CS102       | 34.00

-- ============ Q9. Backup clone, then ALTER the live table ============
CREATE TABLE student_backup AS SELECT * FROM student;        -- simple clone (data only)

ALTER TABLE student ADD COLUMN email VARCHAR(100);
UPDATE student SET email = lower(split_part(full_name, ' ', 1)) || '@college.edu';
ALTER TABLE student RENAME COLUMN city TO home_city;

SELECT roll_no, email, home_city FROM student WHERE dept_id = 1 ORDER BY roll_no;
--  roll_no |       email       | home_city
-- ---------+-------------------+-----------
--  STU001  | asha@college.edu  | Pune
--  STU002  | ravi@college.edu  | Delhi
--  STU006  | imran@college.edu | Delhi

-- the backup still has the old shape: 7 rows, no email column
SELECT (SELECT COUNT(*) FROM student_backup) AS backup_rows,
       (SELECT COUNT(*) FROM information_schema.columns
        WHERE table_name = 'student_backup' AND column_name = 'email') AS backup_has_email;
--  backup_rows | backup_has_email
-- -------------+------------------
--            7 |                0

-- ============ Q10. A new admission: id and roll number are automatic ============
INSERT INTO student (full_name, dept_id, join_year, home_city) VALUES ('Sara Ali', 2, 2025, 'Indore');
SELECT student_id, roll_no, full_name FROM student WHERE full_name = 'Sara Ali';
--  student_id | roll_no | full_name
-- ------------+---------+-----------
--        1008 | STU008  | Sara Ali
```

Ideas to extend it yourself: add an `attendance` table **partitioned by month**, a `TRUNCATE ... RESTART IDENTITY` script to reset test data, and a view for the course report.

---
← [SQL Sequences](09-sql-sequences.md) | [Section overview](README.md) · [Quick view](notes.md)
