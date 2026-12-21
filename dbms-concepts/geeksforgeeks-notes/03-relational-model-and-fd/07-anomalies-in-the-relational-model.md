# Anomalies in the Relational Model
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

**Anomalies** are problems that appear when we insert, update or delete data in a **badly designed** database.

Causes:
- keeping **everything in one flat table**,
- **no normalization**,
- **data redundancy** (same fact stored many times),
- wrong use of **primary / foreign keys**.

Effect: data becomes **inconsistent**, integrity is lost.

## Types of anomalies
| Anomaly | What goes wrong | Example (my data) |
|---|---|---|
| **Insertion** | can't add a record because some required data is missing | a new course "Python" can't be added in a flat `student_course` table until some student joins it (the student id is part of the key and can't be NULL) |
| **Deletion** | deleting one fact also deletes other useful facts | deleting the only student in "Java" also deletes the fact that Java's teacher is Karan |
| **Update** | the same fact is stored in many rows; updating some rows but not all leaves contradictions | Karan's phone is stored in every row of his course; changing only one row gives two different phones |

```sql
-- Update anomaly in a flat (unnormalized) table
DROP TABLE IF EXISTS flat_enrolment CASCADE;
CREATE TABLE flat_enrolment (
  stud_no      INT,
  stud_name    VARCHAR(20),
  course_no    VARCHAR(10),
  teacher      VARCHAR(20),
  teacher_phone VARCHAR(15),
  PRIMARY KEY (stud_no, course_no)
);
INSERT INTO flat_enrolment VALUES
  (101, 'Asha', 'JV101', 'Karan', '9000000001'),
  (102, 'Ravi', 'JV101', 'Karan', '9000000001'),
  (103, 'Neha', 'DB101', 'Ravi S', '9000000002');

-- Karan changes his phone, but only one row is updated
UPDATE flat_enrolment SET teacher_phone = '9111111111'
WHERE stud_no = 101 AND course_no = 'JV101';

SELECT DISTINCT teacher, teacher_phone FROM flat_enrolment
WHERE teacher = 'Karan' ORDER BY teacher_phone;
-- teacher | teacher_phone
-- Karan   | 9000000001
-- Karan   | 9111111111      <- two phones for one teacher = inconsistent
```

## Example tables and FK protection
With `STUDENT(stud_no, name, phone, state, country, age)` and `STUDENT_COURSE(stud_no, course_no, course_name)` linked by stud_no, deleting a student who still has course rows would break the **foreign key**. The DBMS blocks it, which keeps the two tables consistent (see the referential-integrity error demo in the Relational Model topic).

```sql
-- (my addition) foreign-key actions decide what happens to child rows
DROP TABLE IF EXISTS student_course CASCADE;
DROP TABLE IF EXISTS mentor_note CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (stud_no INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE student_course (
  stud_no   INT REFERENCES student(stud_no) ON DELETE CASCADE,   -- child rows deleted too
  course_no VARCHAR(10),
  PRIMARY KEY (stud_no, course_no)
);
CREATE TABLE mentor_note (
  note_id INT PRIMARY KEY,
  stud_no INT REFERENCES student(stud_no) ON DELETE SET NULL,    -- child keeps row, FK becomes NULL
  note    TEXT
);
INSERT INTO student VALUES (101, 'Asha'), (102, 'Ravi');
INSERT INTO student_course VALUES (101, 'DB101'), (101, 'JV101'), (102, 'DB101');
INSERT INTO mentor_note VALUES (1, 101, 'good in SQL');

DELETE FROM student WHERE stud_no = 101;

SELECT COUNT(*) AS courses_left FROM student_course;
-- courses_left
--            1
SELECT note_id, stud_no, note FROM mentor_note;
-- note_id | stud_no | note
--       1 |         | good in SQL
```
Default (`NO ACTION` / `RESTRICT`) = block the delete, as shown earlier.

## Removing anomalies
- **Normalization**: split data into well-structured tables to **reduce redundancy** and **keep integrity**.
- As Codd described, normalization:
  - removes repeated data,
  - removes insertion, deletion and update anomalies,
  - sets up proper relationships between tables.

**In short:** one big table with repeated facts ⇒ anomalies; normalize into linked tables ⇒ anomalies go away.

---
← [Canonical Cover of Functional Dependencies](06-canonical-cover-of-functional-dependencies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mapping from ER Model to Relational Model](08-mapping-from-er-model-to-relational-model.md) →
