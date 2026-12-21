# Mini project: Multi-schema College Database
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


My own small project. One database, four schemas, each owned by a "department":

```
 college database
 ├── academics : students, courses, enrollments
 ├── finance   : fee_payments          (FK -> academics.students)
 ├── hostel    : rooms, allotments     (FK -> academics.students)
 └── reports   : views that join across all three
```

```sql
DROP SCHEMA IF EXISTS reports, hostel, finance, academics CASCADE;

CREATE SCHEMA academics;
CREATE SCHEMA finance;
CREATE SCHEMA hostel;
CREATE SCHEMA reports;

CREATE TABLE academics.students (
    student_id INT PRIMARY KEY,
    name       TEXT NOT NULL,
    branch     TEXT NOT NULL
);
CREATE TABLE academics.courses (
    course_id TEXT PRIMARY KEY,
    title     TEXT NOT NULL,
    fee       NUMERIC(8,2) NOT NULL
);
CREATE TABLE academics.enrollments (
    student_id INT  REFERENCES academics.students,
    course_id  TEXT REFERENCES academics.courses,
    PRIMARY KEY (student_id, course_id)
);
CREATE TABLE finance.fee_payments (
    payment_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id INT REFERENCES academics.students,     -- FK across schemas
    amount     NUMERIC(8,2) NOT NULL CHECK (amount > 0),
    paid_on    DATE NOT NULL
);
CREATE TABLE hostel.rooms (
    room_no  TEXT PRIMARY KEY,
    capacity INT NOT NULL
);
CREATE TABLE hostel.allotments (
    student_id INT PRIMARY KEY REFERENCES academics.students,
    room_no    TEXT NOT NULL REFERENCES hostel.rooms
);

INSERT INTO academics.students VALUES
    (1, 'Asha', 'CSE'), (2, 'Ravi', 'ECE'), (3, 'Neha', 'CSE'),
    (4, 'Karan', 'ME'), (5, 'Dev', 'CSE');
INSERT INTO academics.courses VALUES
    ('DB101', 'Databases', 15000), ('OS201', 'Operating Systems', 12000), ('CN301', 'Networks', 10000);
INSERT INTO academics.enrollments VALUES
    (1,'DB101'), (1,'OS201'), (2,'CN301'), (3,'DB101'), (4,'OS201'), (5,'DB101'), (5,'CN301');
INSERT INTO finance.fee_payments (student_id, amount, paid_on) VALUES
    (1, 27000, '2026-07-01'), (2, 5000, '2026-07-03'), (3, 15000, '2026-07-05'),
    (5, 20000, '2026-07-09');
INSERT INTO hostel.rooms VALUES ('A-101', 2), ('A-102', 2), ('B-201', 1);
INSERT INTO hostel.allotments VALUES (1, 'A-101'), (3, 'A-101'), (4, 'B-201');

-- Q1. Fee due per student = course fees - paid (cross-schema join, LEFT JOIN for no payments)
WITH due AS (
    SELECT e.student_id, sum(c.fee) AS total_fee
    FROM academics.enrollments e JOIN academics.courses c USING (course_id)
    GROUP BY e.student_id
), paid AS (
    SELECT student_id, sum(amount) AS paid FROM finance.fee_payments GROUP BY student_id
)
SELECT s.name, d.total_fee, coalesce(p.paid, 0) AS paid,
       d.total_fee - coalesce(p.paid, 0) AS balance
FROM academics.students s
JOIN due d USING (student_id)
LEFT JOIN paid p USING (student_id)
ORDER BY balance DESC, s.name;
-- result:
--  name  | total_fee |   paid   | balance
-- -------+-----------+----------+----------
--  Karan |  12000.00 |        0 | 12000.00
--  Dev   |  25000.00 | 20000.00 |  5000.00
--  Ravi  |  10000.00 |  5000.00 |  5000.00
--  Asha  |  27000.00 | 27000.00 |     0.00
--  Neha  |  15000.00 | 15000.00 |     0.00

-- Q2. Who lives where (LEFT JOIN keeps day scholars)
SELECT s.name, coalesce(a.room_no, 'day scholar') AS room
FROM academics.students s
LEFT JOIN hostel.allotments a USING (student_id)
ORDER BY s.student_id;
-- result:
--  name  |    room
-- -------+-------------
--  Asha  | A-101
--  Ravi  | day scholar
--  Neha  | A-101
--  Karan | B-201
--  Dev   | day scholar

-- Q3. Room occupancy, including empty rooms
SELECT r.room_no, r.capacity, count(a.student_id) AS occupied,
       r.capacity - count(a.student_id) AS free_beds
FROM hostel.rooms r
LEFT JOIN hostel.allotments a USING (room_no)
GROUP BY r.room_no, r.capacity
ORDER BY r.room_no;
-- result:
--  room_no | capacity | occupied | free_beds
-- ---------+----------+----------+-----------
--  A-101   |        2 |        2 |         0
--  A-102   |        2 |        0 |         2
--  B-201   |        1 |        1 |         0

-- Q4. Roommates (self join on allotments)
SELECT a1.room_no, s1.name AS student_1, s2.name AS student_2
FROM hostel.allotments a1
JOIN hostel.allotments a2 ON a1.room_no = a2.room_no AND a1.student_id < a2.student_id
JOIN academics.students s1 ON s1.student_id = a1.student_id
JOIN academics.students s2 ON s2.student_id = a2.student_id;
-- result:
--  room_no | student_1 | student_2
-- ---------+-----------+-----------
--  A-101   | Asha      | Neha

-- Q5. A report view in its own schema, read through search_path
CREATE VIEW reports.branch_summary AS
SELECT s.branch,
       count(DISTINCT s.student_id)            AS students,
       count(DISTINCT a.student_id)            AS in_hostel,
       coalesce(sum(DISTINCT p.amount), 0)     AS fees_collected
FROM academics.students s
LEFT JOIN hostel.allotments a  USING (student_id)
LEFT JOIN finance.fee_payments p USING (student_id)
GROUP BY s.branch;

SET search_path TO reports, public;
SELECT * FROM branch_summary ORDER BY branch;   -- no schema prefix needed
-- result:
--  branch | students | in_hostel | fees_collected
-- --------+----------+-----------+----------------
--  CSE    |        3 |         2 |       62000.00
--  ECE    |        1 |         0 |        5000.00
--  ME     |        1 |         1 |              0
RESET search_path;

-- Q6. How many students in each course have paid something (chain of LEFT JOINs)
SELECT c.course_id, count(DISTINCT p.student_id) AS paying_students
FROM academics.courses c
LEFT JOIN academics.enrollments e USING (course_id)
LEFT JOIN finance.fee_payments p USING (student_id)
GROUP BY c.course_id
ORDER BY c.course_id;
-- result:
--  course_id | paying_students
-- -----------+-----------------
--  CN301     |               2
--  DB101     |               3
--  OS201     |               1

-- Q7. Inventory of the project: tables per schema from the catalog
SELECT table_schema, count(*) AS tables
FROM information_schema.tables
WHERE table_schema IN ('academics', 'finance', 'hostel', 'reports')
GROUP BY table_schema
ORDER BY table_schema;
-- result:
--  table_schema | tables
-- --------------+--------
--  academics    |      3
--  finance      |      1
--  hostel       |      2
--  reports      |      1      (views count as tables here)

-- Q8. Move the old fee table to an archive schema without copying data
CREATE SCHEMA IF NOT EXISTS archive;
ALTER TABLE finance.fee_payments SET SCHEMA archive;
SELECT count(*) AS archived_rows FROM archive.fee_payments;
-- result: 4

-- clean up
DROP SCHEMA reports, hostel, finance, archive, academics CASCADE;
```

Note on Q5: `sum(DISTINCT p.amount)` works here only because no two payments in the same branch have the same amount. In real reports, aggregate each table first (as in Q1) to avoid double counting after joins.

---

---
← [ALTER SCHEMA](09-alter-schema.md) | [Section overview](README.md) · [Quick view](notes.md)
