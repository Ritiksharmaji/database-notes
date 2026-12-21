# Mini project: Course registration tables
> Part of **Table Management** (GeeksforGeeks PostgreSQL tutorial, section 3). Notes are in my own words.

(my addition) Build, change, back up, empty and drop a small course-registration schema using only the commands of this section.
```sql
DROP TABLE IF EXISTS registrations, registrations_2026, students, courses CASCADE;

-- 1. CREATE TABLE with constraints
CREATE TABLE students (
  student_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       text NOT NULL,
  email      text UNIQUE
);
CREATE TABLE courses (
  code     varchar(10) PRIMARY KEY,
  title    text NOT NULL,
  credits  int CHECK (credits BETWEEN 1 AND 6)
);
CREATE TABLE registrations (
  student_id int REFERENCES students,
  code       varchar(10) REFERENCES courses,
  term       text DEFAULT '2026-odd',
  PRIMARY KEY (student_id, code)
);
INSERT INTO students (name, email) VALUES ('Asha', 'asha@uni.in'), ('Ravi', 'ravi@uni.in'), ('Neha', 'neha@uni.in');
INSERT INTO courses VALUES ('DB101', 'Databases', 4), ('JV201', 'Java', 3), ('PG301', 'PostgreSQL Admin', 2);
INSERT INTO registrations (student_id, code) VALUES (1, 'DB101'), (1, 'PG301'), (2, 'DB101'), (3, 'JV201');

-- 2. credits per student
SELECT s.name, sum(c.credits) AS credits
FROM registrations r JOIN students s USING (student_id) JOIN courses c USING (code)
GROUP BY s.name ORDER BY s.name;
-- result:
--  name | credits
-- ------+---------
--  Asha |       6
--  Neha |       3
--  Ravi |       4

-- 3. ALTER TABLE: add a grade column with a CHECK, rename a column
ALTER TABLE registrations ADD COLUMN grade char(1) CHECK (grade IN ('A','B','C','D','F'));
ALTER TABLE courses RENAME COLUMN title TO course_title;
UPDATE registrations SET grade = 'A' WHERE student_id = 1 AND code = 'DB101';
SELECT student_id, code, grade FROM registrations WHERE grade IS NOT NULL;
-- result:  1 | DB101 | A

-- 4. CREATE TABLE AS: archive this term
CREATE TABLE registrations_2026 AS SELECT * FROM registrations WHERE term = '2026-odd';
SELECT count(*) AS archived FROM registrations_2026;
-- result: 4

-- 5. TRUNCATE: start a new term (child table only, parents untouched)
TRUNCATE registrations;
SELECT (SELECT count(*) FROM registrations) AS current_rows,
       (SELECT count(*) FROM registrations_2026) AS archived_rows,
       (SELECT count(*) FROM students) AS students;
-- result:
--  current_rows | archived_rows | students
-- --------------+---------------+----------
--             0 |             4 |        3

-- 6. course with the most archived registrations
SELECT c.course_title, count(*) AS regs
FROM registrations_2026 a JOIN courses c USING (code)
GROUP BY c.course_title ORDER BY regs DESC, c.course_title LIMIT 1;
-- result:  Databases | 2

-- 7. DROP TABLE: try to remove courses (still referenced by registrations)
DROP TABLE courses CASCADE;            -- drops only the FK on registrations
SELECT count(*) AS fk_left FROM pg_constraint
WHERE conrelid = 'registrations'::regclass AND contype = 'f';
-- result: 1   (the FK to students is still there)

-- 8. clean up
DROP TABLE IF EXISTS registrations, registrations_2026, students;
```

---
← [TRUNCATE TABLE](04-truncate-table.md) | [Section overview](README.md) · [Quick view](notes.md)
