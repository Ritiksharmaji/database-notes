# Normalization
> Part of **DBMS Practice Questions** (GeeksforGeeks DBMS tutorial, section 11). Notes are in my own words.


**Q12.** R(A, B, C, D), F = { AB → C, B → D }. What is the highest normal form? Decompose to fix it.
<details><summary>Answer</summary>

1. Candidate key: A and B never appear on a right side → (AB)+ = {A, B, C, D} → key = **AB**.
2. B → D: B is **part** of the key, D is non-prime → **partial dependency** → fails 2NF.
3. Highest NF = **1NF**.

Decompose: R1(**B**, D) and R2(**A, B**, C). Both are now in BCNF.
</details>

**Q13.** R(A, B, C), F = { A → B, B → C }. Highest normal form?
<details><summary>Answer</summary>

- Key = A (A+ = {A, B, C}).
- Key is a single attribute → no partial dependency → **2NF** ✓.
- B → C: B is not a super key and C is not prime → **transitive dependency** → fails 3NF.

Highest NF = **2NF**. Fix: R1(A, B), R2(B, C).
</details>

**Q14.** R(A, B, C), F = { AB → C, C → B }. Is it in 3NF? In BCNF?
<details><summary>Answer</summary>

1. Candidate keys: A is never on a RHS. (AB)+ = {A, B, C} ✓, (AC)+ = {A, C, B} ✓. Keys: **AB, AC**. Prime attributes: A, B, C (all).
2. AB → C: AB is a key ✓.
3. C → B: C is **not** a super key, but B is **prime** → allowed in 3NF, **not** in BCNF.

**3NF: yes. BCNF: no.** A BCNF split R1(C, B), R2(A, C) is lossless but **loses** AB → C (not dependency preserving). This is the classic case where 3NF is the better stop.
</details>

**Q15.** R(A, B, C, D), F = { A → B, C → D }. Is each decomposition lossless? (a) R1(A, B), R2(C, D) (b) R1(A, B), R2(A, C, D)
<details><summary>Answer</summary>

Rule for two parts: R1 ∩ R2 must be a key of R1 or R2.

(a) R1 ∩ R2 = ∅ → nothing to join on → **lossy** (join gives a cross product).

(b) R1 ∩ R2 = {A}. A → B, so A is a key of R1(A, B) → **lossless**.
</details>

**Q16.** R(A, B, C), F = { A → B, B → C, C → A }, decomposed into R1(A, B) and R2(B, C). Is it dependency preserving?
<details><summary>Answer</summary>

Project F+ onto each part:
- On R1(A, B): A → B, and B → A (since B → C → A).
- On R2(B, C): B → C, and C → B (since C → A → B).

A → B ✓ (in R1), B → C ✓ (in R2). Is C → A preserved? Using only the projected FDs: C → B (R2), then B → A (R1) → C → A ✓.

**Yes, dependency preserving** (even though C → A is not in any single part directly). Also lossless: R1 ∩ R2 = {B}, and B is a key of both parts.
</details>

**Q17.** The table below keeps the teacher's phone on every enrollment row. Show the update anomaly and the normalized fix.
<details><summary>Answer</summary>

The FD `teacher → teacher_phone` makes the phone repeat. Updating one row only leaves two different phones for the same teacher.
```sql
DROP TABLE IF EXISTS enroll_flat CASCADE;
DROP TABLE IF EXISTS enroll CASCADE;
DROP TABLE IF EXISTS teacher CASCADE;

CREATE TABLE enroll_flat (student VARCHAR(20), course VARCHAR(20), teacher VARCHAR(20), teacher_phone VARCHAR(15));
INSERT INTO enroll_flat VALUES
  ('Asha',  'DBMS', 'Mr. Rao', '90000-00001'),
  ('Ravi',  'DBMS', 'Mr. Rao', '90000-00001'),
  ('Karan', 'DBMS', 'Mr. Rao', '90000-00001');

-- update anomaly: someone updates only Asha's row
UPDATE enroll_flat SET teacher_phone = '90000-99999' WHERE student = 'Asha';
SELECT teacher, COUNT(DISTINCT teacher_phone) AS phones_for_same_teacher
FROM enroll_flat GROUP BY teacher;
-- result:
--  teacher | phones_for_same_teacher
--  Mr. Rao | 2                       <- inconsistent

-- fix: store the phone once
CREATE TABLE teacher (teacher VARCHAR(20) PRIMARY KEY, teacher_phone VARCHAR(15));
CREATE TABLE enroll (student VARCHAR(20), course VARCHAR(20), teacher VARCHAR(20) REFERENCES teacher);
INSERT INTO teacher VALUES ('Mr. Rao', '90000-00001');
INSERT INTO enroll VALUES ('Asha','DBMS','Mr. Rao'), ('Ravi','DBMS','Mr. Rao'), ('Karan','DBMS','Mr. Rao');
UPDATE teacher SET teacher_phone = '90000-99999' WHERE teacher = 'Mr. Rao';   -- one row, done

SELECT e.student, t.teacher_phone FROM enroll e JOIN teacher t USING (teacher) ORDER BY e.student;
-- result:
--  student | teacher_phone
--  Asha    | 90000-99999
--  Karan   | 90000-99999
--  Ravi    | 90000-99999
```
The same design also has an **insertion anomaly** (cannot store a new teacher's phone until a student enrolls) and a **deletion anomaly** (deleting the last student loses the phone).
</details>

---
← [Keys and Functional Dependencies](03-keys-and-functional-dependencies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Relational Algebra](05-relational-algebra.md) →
