# Mini project: Exam Portal Access Control
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


My own small project. One schema, three group roles, a few people, and checks that each person can do exactly what they should.

```
 Groups (NOLOGIN)          Privileges on schema "exam"
 ------------------        -------------------------------------------------
 pgnotes_role_g_admin      ALL on all tables, CREATE on schema
 pgnotes_role_g_teacher    SELECT on all, INSERT/UPDATE on marks
 pgnotes_role_g_student    SELECT on papers; SELECT on own marks via RLS

 People (LOGIN)            Member of
 ------------------        -------------------------------------------------
 pgnotes_role_p_neha       g_admin
 pgnotes_role_p_meera      g_teacher
 pgnotes_role_p_asha       g_student
 pgnotes_role_p_ravi       g_student
```

```sql
DROP SCHEMA IF EXISTS exam CASCADE;
DROP ROLE IF EXISTS pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi;
DROP ROLE IF EXISTS pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;

-- 1. groups and people
CREATE ROLE pgnotes_role_g_admin;
CREATE ROLE pgnotes_role_g_teacher;
CREATE ROLE pgnotes_role_g_student;
CREATE ROLE pgnotes_role_p_neha  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_admin;
CREATE ROLE pgnotes_role_p_meera LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_teacher;
CREATE ROLE pgnotes_role_p_asha  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_student;
CREATE ROLE pgnotes_role_p_ravi  LOGIN PASSWORD 'change_me' IN ROLE pgnotes_role_g_student;

-- 2. schema and tables
CREATE SCHEMA exam;
CREATE TABLE exam.papers (paper_id INT PRIMARY KEY, title TEXT, exam_date DATE);
CREATE TABLE exam.marks  (paper_id INT REFERENCES exam.papers, student_role TEXT, marks INT,
                          PRIMARY KEY (paper_id, student_role));
INSERT INTO exam.papers VALUES (1, 'DBMS', '2026-12-10'), (2, 'OS', '2026-12-12');
INSERT INTO exam.marks VALUES (1, 'pgnotes_role_p_asha', 88), (1, 'pgnotes_role_p_ravi', 71),
                              (2, 'pgnotes_role_p_asha', 79);

-- 3. privileges
GRANT USAGE ON SCHEMA exam TO pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
GRANT CREATE ON SCHEMA exam TO pgnotes_role_g_admin;
GRANT ALL ON ALL TABLES IN SCHEMA exam TO pgnotes_role_g_admin;
GRANT SELECT ON ALL TABLES IN SCHEMA exam TO pgnotes_role_g_teacher;
GRANT INSERT, UPDATE ON exam.marks TO pgnotes_role_g_teacher;
GRANT SELECT ON exam.papers, exam.marks TO pgnotes_role_g_student;

-- 4. row-level security on marks
ALTER TABLE exam.marks ENABLE ROW LEVEL SECURITY;
CREATE POLICY student_own ON exam.marks FOR SELECT TO pgnotes_role_g_student
    USING (student_role = current_user);
CREATE POLICY staff_all ON exam.marks FOR ALL TO pgnotes_role_g_admin, pgnotes_role_g_teacher
    USING (true) WITH CHECK (marks BETWEEN 0 AND 100);

-- Q1. Who is in which group
SELECT pg_get_userbyid(member) AS person, pg_get_userbyid(roleid) AS grp
FROM pg_auth_members
WHERE pg_get_userbyid(member) LIKE 'pgnotes_role_p_%'
ORDER BY grp, person;
-- result:
--         person        |          grp
-- ----------------------+------------------------
--  pgnotes_role_p_neha  | pgnotes_role_g_admin
--  pgnotes_role_p_asha  | pgnotes_role_g_student
--  pgnotes_role_p_ravi  | pgnotes_role_g_student
--  pgnotes_role_p_meera | pgnotes_role_g_teacher

-- Q2. Permission matrix for exam.marks (inherited through groups)
SELECT p AS person,
       has_table_privilege(p, 'exam.marks', 'SELECT') AS sel,
       has_table_privilege(p, 'exam.marks', 'INSERT') AS ins,
       has_table_privilege(p, 'exam.marks', 'UPDATE') AS upd,
       has_table_privilege(p, 'exam.marks', 'DELETE') AS del
FROM unnest(ARRAY['pgnotes_role_p_neha', 'pgnotes_role_p_meera', 'pgnotes_role_p_asha']) AS p;
-- result:
--         person        | sel | ins | upd | del
-- ----------------------+-----+-----+-----+-----
--  pgnotes_role_p_neha  | t   | t   | t   | t
--  pgnotes_role_p_meera | t   | t   | t   | f
--  pgnotes_role_p_asha  | t   | f   | f   | f

-- Q3. Asha sees only her own marks
SET ROLE pgnotes_role_p_asha;
SELECT p.title, m.marks FROM exam.marks m JOIN exam.papers p USING (paper_id) ORDER BY p.title;
-- result:
--  title | marks
-- -------+-------
--  DBMS  |    88
--  OS    |    79
RESET ROLE;

-- Q4. Ravi sees one row, and cannot change it
SET ROLE pgnotes_role_p_ravi;
SELECT count(*) AS ravi_rows FROM exam.marks;
-- result: 1
DO $$
BEGIN
    UPDATE exam.marks SET marks = 100;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Ravi: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Ravi: permission denied for table marks

-- Q5. Meera (teacher) enters a new mark, but cannot delete or go above 100
SET ROLE pgnotes_role_p_meera;
INSERT INTO exam.marks VALUES (2, 'pgnotes_role_p_ravi', 83);
DO $$
BEGIN
    DELETE FROM exam.marks WHERE paper_id = 1;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Meera delete: %', SQLERRM;
END $$;
DO $$
BEGIN
    UPDATE exam.marks SET marks = 105 WHERE student_role = 'pgnotes_role_p_asha' AND paper_id = 2;
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Meera 105: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Meera delete: permission denied for table marks
-- NOTICE:  Meera 105: new row violates row-level security policy for table "marks"

-- Q6. Neha (admin) can create a new table in the schema; students cannot
SET ROLE pgnotes_role_p_neha;
CREATE TABLE exam.rechecks (paper_id INT, student_role TEXT);
RESET ROLE;
SET ROLE pgnotes_role_p_asha;
DO $$
BEGIN
    CREATE TABLE exam.cheat_sheet (x TEXT);
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE 'Asha create: %', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  Asha create: permission denied for schema exam

-- Q7. Ravi moves out of the student group: access gone
REVOKE pgnotes_role_g_student FROM pgnotes_role_p_ravi;
SELECT has_table_privilege('pgnotes_role_p_ravi', 'exam.marks', 'SELECT') AS ravi_can_read;
-- result: f

-- Q8. Final marks list (as the owner, RLS does not filter)
SELECT replace(student_role, 'pgnotes_role_p_', '') AS student, paper_id, marks
FROM exam.marks ORDER BY student, paper_id;
-- result:
--  student | paper_id | marks
-- ---------+----------+-------
--  asha    |        1 |    88
--  asha    |        2 |    79
--  ravi    |        1 |    71
--  ravi    |        2 |    83

-- clean up: schema first (Neha owns exam.rechecks, CASCADE drops it), then every role
DROP SCHEMA exam CASCADE;
DROP OWNED BY pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi,
              pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
DROP ROLE pgnotes_role_p_neha, pgnotes_role_p_meera, pgnotes_role_p_asha, pgnotes_role_p_ravi;
DROP ROLE pgnotes_role_g_admin, pgnotes_role_g_teacher, pgnotes_role_g_student;
```

## Final check: nothing left behind

Because roles are cluster-wide, always make sure your practice roles are gone:

```sql
SELECT count(*) AS practice_roles_left
FROM pg_roles
WHERE rolname LIKE 'pgnotes\_role\_%';
-- result: 0
```

(`\_` makes `_` a literal underscore in LIKE; a bare `_` would match any one character.)

See also: [SQL notes, DCL commands](../../../sql/geeksforgeeks-notes/01-sql-basics/notes.md)

---

---
← [Row-Level Security (my addition)](08-row-level-security.md) | [Section overview](README.md) · [Quick view](notes.md)
