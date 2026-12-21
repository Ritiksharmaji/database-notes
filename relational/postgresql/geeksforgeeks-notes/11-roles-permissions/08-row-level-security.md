# Row-Level Security (my addition)
> Part of **Roles and Permissions** (GeeksforGeeks PostgreSQL tutorial, section 11). Notes are in my own words.


Normal privileges work on **whole tables** (or columns). **Row-level security (RLS)** decides **which rows** each role can see or change.

Steps:
1. `ALTER TABLE t ENABLE ROW LEVEL SECURITY;` Now, for non-owners, **no rows** are visible until a policy allows them ("default deny").
2. `CREATE POLICY name ON t [FOR SELECT|INSERT|UPDATE|DELETE|ALL] TO role USING (condition) [WITH CHECK (condition)];`
   - `USING`: which **existing** rows are visible / can be updated or deleted.
   - `WITH CHECK`: which **new** rows (INSERT, or the result of UPDATE) are allowed.
3. Still GRANT the normal table privileges. RLS only **filters** on top of them.

Who skips RLS: superusers, roles with `BYPASSRLS`, and the **table owner** (unless `ALTER TABLE ... FORCE ROW LEVEL SECURITY`).

```sql
DROP TABLE IF EXISTS report_cards CASCADE;
DROP ROLE IF EXISTS pgnotes_role_asha;
DROP ROLE IF EXISTS pgnotes_role_ravi;
DROP ROLE IF EXISTS pgnotes_role_class_teacher;

CREATE ROLE pgnotes_role_asha;
CREATE ROLE pgnotes_role_ravi;
CREATE ROLE pgnotes_role_class_teacher;

CREATE TABLE report_cards (
    student_role TEXT,          -- which role this row belongs to
    subject      TEXT,
    marks        INT
);
INSERT INTO report_cards VALUES
    ('pgnotes_role_asha', 'DBMS', 88), ('pgnotes_role_asha', 'OS', 79),
    ('pgnotes_role_ravi', 'DBMS', 74), ('pgnotes_role_ravi', 'OS', 81);

GRANT SELECT ON report_cards TO pgnotes_role_asha, pgnotes_role_ravi;
GRANT SELECT, UPDATE ON report_cards TO pgnotes_role_class_teacher;

ALTER TABLE report_cards ENABLE ROW LEVEL SECURITY;

-- students: only their own rows
CREATE POLICY own_rows ON report_cards
    FOR SELECT
    TO pgnotes_role_asha, pgnotes_role_ravi
    USING (student_role = current_user);

-- class teacher: see all rows, update marks but only within 0..100
CREATE POLICY teacher_all ON report_cards
    FOR ALL
    TO pgnotes_role_class_teacher
    USING (true)
    WITH CHECK (marks BETWEEN 0 AND 100);

SET ROLE pgnotes_role_asha;
SELECT subject, marks FROM report_cards ORDER BY subject;
-- result:
--  subject | marks
-- ---------+-------
--  DBMS    |    88
--  OS      |    79
RESET ROLE;

SET ROLE pgnotes_role_ravi;
SELECT count(*) AS rows_ravi_sees FROM report_cards;
-- result: 2
RESET ROLE;

SET ROLE pgnotes_role_class_teacher;
SELECT count(*) AS rows_teacher_sees FROM report_cards;
-- result: 4
UPDATE report_cards SET marks = 76 WHERE student_role = 'pgnotes_role_ravi' AND subject = 'DBMS';
DO $$
BEGIN
    UPDATE report_cards SET marks = 120 WHERE subject = 'OS';
EXCEPTION WHEN insufficient_privilege THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
RESET ROLE;
-- NOTICE:  new row violates row-level security policy for table "report_cards"

-- list the policies (also visible in \d report_cards)
SELECT policyname, cmd, roles, qual, with_check
FROM pg_policies WHERE tablename = 'report_cards' ORDER BY policyname;
-- result:
--  policyname  |  cmd   |                 roles                 |             qual              |            with_check
-- -------------+--------+---------------------------------------+-------------------------------+-----------------------------------
--  own_rows    | SELECT | {pgnotes_role_asha,pgnotes_role_ravi} | (student_role = CURRENT_USER) |
--  teacher_all | ALL    | {pgnotes_role_class_teacher}          | true                          | ((marks >= 0) AND (marks <= 100))

-- clean up
DROP TABLE report_cards;
DROP OWNED BY pgnotes_role_asha, pgnotes_role_ravi, pgnotes_role_class_teacher;
DROP ROLE pgnotes_role_asha;
DROP ROLE pgnotes_role_ravi;
DROP ROLE pgnotes_role_class_teacher;
```

Notes:
- A role with **no matching policy** sees **zero rows** (no error), once RLS is enabled.
- Several permissive policies for the same command are combined with **OR**. `AS RESTRICTIVE` policies are combined with **AND**.
- Real apps often use `current_setting('app.user_id')` instead of `current_user`, because the app connects with one login role.

**In short:** GRANT decides "may you touch this table"; RLS decides "which rows of it".

---

---
← [ALTER DEFAULT PRIVILEGES (my addition)](07-alter-default-privileges.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Exam Portal Access Control](09-mini-project-exam-portal-access-control.md) →
