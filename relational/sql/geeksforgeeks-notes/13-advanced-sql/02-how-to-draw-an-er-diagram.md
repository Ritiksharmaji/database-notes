# How to Draw an ER Diagram
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

An **ER diagram (ERD)** is a **picture of a database design**. It shows the **entities**, their **attributes**, and the **relationships** between them.

Why draw one first:
- It is the **blueprint** of the database. Tables are built from it.
- It is easy to read, so **designers, developers and business users** can all discuss the same picture and agree before any code is written.

## Steps to draw an ERD
1. **Find the entities** – the main "things" the system must remember (students, courses, products ...). Nouns in the requirements are a good hint.
2. **Draw the entities** – one **rectangle** per entity, with its name inside.
3. **Find the attributes** – the facts we store about each entity.
4. **Add the attributes** – as **ovals** joined to the rectangle by lines (or listed inside the box, in the "table-style" notation).
5. **Find the relationships** – how entities interact. Relationship names are usually **verbs** (teaches, enrolls in, places).
6. **Connect the entities** – draw a line (through a diamond, in Chen notation) between related entities.
7. **Add cardinality** – the **minimum and maximum** number of instances on each side, e.g. with **crow's foot** symbols.
8. **Tidy the diagram** – arrange boxes so lines do not cross much; it must be easy to read.

## Worked example – a college ERD (my own example)
Requirements: "A college has departments. Each department employs many teachers. Students belong to one department. Teachers teach courses, and students enroll in many courses. A course has many students."

**Step 1–2: Entities** – College, Department, Teacher, Student, Course.

**Step 3–4: Attributes**

| Entity | Attributes (key underlined = marked with *) |
|---|---|
| College | college_code*, name, city |
| Department | dept_id*, dept_name, building |
| Teacher | teacher_id*, name, designation, salary |
| Student | student_id*, name, dob, email |
| Course | course_id*, title, credits |

**Step 5–6: Relationships**
- College **has** Department
- Department **employs** Teacher
- Department **owns** Student (a student belongs to a department)
- Teacher **teaches** Course
- Student **enrolls in** Course

**Step 7: Cardinality**

| Relationship | Cardinality | Read as |
|---|---|---|
| College – Department | 1 : N | one college has many departments |
| Department – Teacher | 1 : N | one department, many teachers |
| Department – Student | 1 : N | many students belong to one department (N : 1 seen from Student) |
| Teacher – Course | 1 : N | one teacher teaches many courses, each course has one teacher |
| Student – Course | M : N | many students, many courses |

## The four cardinality types
| Type | Meaning | Example (my own) |
|---|---|---|
| **One-to-One (1:1)** | one row on each side matches exactly one on the other | one employee ↔ one ID card; one country ↔ one capital |
| **One-to-Many (1:N)** | one on the left, many on the right | one department → many teachers |
| **Many-to-One (N:1)** | the same as 1:N, read from the other side | many students → one department; many orders → one customer |
| **Many-to-Many (M:N)** | many on both sides | students ↔ courses; doctors ↔ patients; authors ↔ books |

## Step 8: The final diagram (Chen style, plain text)
```
                     (name) (city)
                        \    /
 (college_code*) ---- [ COLLEGE ]
                          |1
                        < has >
                          |N
 (dept_id*) ---------- [ DEPARTMENT ] ---- (dept_name) (building)
                      1 /         \ 1
                < employs >     < owns >
                    N /             \ N
 (teacher_id*) -- [ TEACHER ]     [ STUDENT ] -- (student_id*) (name) (dob)
                      |1               |M
                  < teaches >     < enrolls_in > -- (grade)
                      |N               |N
                      +-----> [ COURSE ] <-----+
                               (course_id*) (title) (credits)
```

Same thing in **crow's foot** notation (my addition):
```
 COLLEGE ||----o< DEPARTMENT ||----o< TEACHER ||----o< COURSE
                 DEPARTMENT ||----o< STUDENT  >o----o< COURSE  (via ENROLLMENT)

 ||  = exactly one        o<  = zero or many        |<  = one or many
```

## From the diagram to tables (preview of ER → relational mapping)
Each strong entity → a table. Each 1:N → a foreign key on the "N" side. The M:N **enrolls_in** → its own table with a composite key.

```sql
DROP TABLE IF EXISTS enrollment, course, student, teacher, department, college CASCADE;

CREATE TABLE college    (college_code TEXT PRIMARY KEY, name TEXT NOT NULL, city TEXT);
CREATE TABLE department (dept_id INT PRIMARY KEY, dept_name TEXT NOT NULL, building TEXT,
                         college_code TEXT NOT NULL REFERENCES college);          -- 1:N
CREATE TABLE teacher    (teacher_id INT PRIMARY KEY, name TEXT NOT NULL, designation TEXT,
                         salary NUMERIC(10,2), dept_id INT NOT NULL REFERENCES department);
CREATE TABLE student    (student_id INT PRIMARY KEY, name TEXT NOT NULL, dob DATE, email TEXT UNIQUE,
                         dept_id INT NOT NULL REFERENCES department);
CREATE TABLE course     (course_id TEXT PRIMARY KEY, title TEXT NOT NULL, credits INT,
                         teacher_id INT REFERENCES teacher);                        -- 1:N
CREATE TABLE enrollment (student_id INT REFERENCES student, course_id TEXT REFERENCES course,
                         grade CHAR(1), PRIMARY KEY (student_id, course_id));       -- M:N

INSERT INTO college    VALUES ('CC1','City College','Pune');
INSERT INTO department VALUES (10,'Computer Science','B1','CC1'), (20,'Physics','B2','CC1');
INSERT INTO teacher    VALUES (1,'Mehta','Professor',90000,10), (2,'Iyer','Lecturer',60000,20);
INSERT INTO student    VALUES (101,'Asha','2005-03-02','asha@x.in',10), (102,'Ravi','2004-11-20','ravi@x.in',10),
                              (103,'Neha','2005-07-15','neha@x.in',20);
INSERT INTO course     VALUES ('CS101','Databases',4,1), ('CS102','Networks',3,1), ('PH101','Optics',3,2);
INSERT INTO enrollment VALUES (101,'CS101','A'), (101,'PH101','B'), (102,'CS101','B'),
                              (102,'CS102','A'), (103,'PH101','A');

-- M:N in action: how many courses per student and students per course
SELECT s.name, COUNT(*) AS courses
FROM student s JOIN enrollment e USING (student_id)
GROUP BY s.name ORDER BY s.name;
--  name | courses
-- ------+---------
--  Asha |       2
--  Neha |       1
--  Ravi |       2

SELECT c.title, t.name AS teacher, COUNT(e.student_id) AS students
FROM course c JOIN teacher t USING (teacher_id)
LEFT JOIN enrollment e USING (course_id)
GROUP BY c.title, t.name ORDER BY c.title;
--    title   | teacher | students
-- -----------+---------+----------
--  Databases | Mehta   |        2
--  Networks  | Mehta   |        1
--  Optics    | Iyer    |        2
```

**In short:** entities → rectangles, attributes → ovals, relationships → diamonds with verbs, then add cardinality and keys, then tidy up.

---
← [ER Model (recap)](01-er-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mapping ER Model to Relational Model (recap)](03-mapping-er-model-to-relational-model.md) →
