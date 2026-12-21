# DBMS Practice Questions
> Source topics: GeeksforGeeks DBMS tutorial, section 11. Notes are in my own words.

All 40 questions below are **my own** (written to cover the topics that exams and interviews usually test). Try each one first, then open the answer.

## ===== Last-minute revision =====

| Topic | Remember this |
|---|---|
| ER → tables | Strong entity = 1 table. M:N relationship = its own table. 1:N = put FK on the "N" side. 1:1 with total participation on both sides = merge into 1 table. Multivalued attribute = separate table. |
| Weak entity | Has no key of its own. Key = owner's PK + partial key (discriminator). Always total participation in its identifying relationship. |
| Keys | Super key ⊇ candidate key (minimal) → one is chosen as primary key, the rest are alternate keys. Foreign key points to a key of another table. |
| Closure X+ | Start with X, keep adding RHS of every FD whose LHS is inside the set. If X+ = all attributes → X is a super key. |
| Finding candidate keys | Attributes **never on any RHS** must be in every key. Start from them and add others until closure = all. |
| Armstrong's axioms | Reflexivity, augmentation, transitivity. Derived: union, decomposition, pseudo-transitivity. |
| Canonical cover | 1) single attribute on RHS, 2) drop extraneous LHS attributes, 3) drop redundant FDs. |
| 1NF | Atomic values only, no repeating groups. |
| 2NF | 1NF + no non-prime attribute depends on **part** of a candidate key. |
| 3NF | For every X → A: X is a super key **or** A is prime. |
| BCNF | For every non-trivial X → A: X is a super key. (BCNF ⇒ 3NF ⇒ 2NF ⇒ 1NF) |
| Lossless join (2 parts) | R1 ∩ R2 must be a key of R1 or of R2. |
| Dependency preserving | (F1 ∪ F2 ∪ ...)+ = F+. 3NF can always be lossless + preserving; BCNF not always preserving. |
| Relational algebra | σ = rows, π = columns (removes duplicates), × = all pairs (\|R\|·\|S\|), ⋈ = join, ÷ = "for all". |
| SQL order of execution | FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. |
| NULL traps | `COUNT(col)` skips NULLs. `x = NULL` is never true. `NOT IN (list with NULL)` returns no rows. |
| ACID | Atomicity (undo log), Consistency (constraints + correct code), Isolation (locks / MVCC), Durability (redo log / WAL). |
| Conflict | Two ops on the **same item**, from **different transactions**, at least one is a **write**. |
| Conflict serializable | Precedence graph has **no cycle**. Serial order = topological order. |
| View serializable | Same initial reads, same reads-from, same final writes as some serial schedule. Every conflict-serializable schedule is view-serializable, not the reverse (blind writes). |
| Recoverable → cascadeless → strict | Recoverable: reader commits after writer. Cascadeless: read only committed data. Strict: no read **or write** of uncommitted data. |
| 2PL | Growing phase then shrinking phase → conflict serializable, but deadlocks are still possible. Strict 2PL holds X-locks till commit → no cascading rollback. Rigorous 2PL holds all locks till commit. |
| Timestamp ordering | Older transaction must go first. Thomas write rule: an outdated write is **ignored** instead of rolling back. |
| B+ tree | All data pointers in leaves; leaves linked. Internal order p: p·(block ptr) + (p−1)·(key) ≤ block size. |
| Index types | Primary (on sorted key, sparse), clustering (on sorted non-key), secondary (dense). Only **one** clustered index per table. |
| DELETE / TRUNCATE / DROP | DELETE = DML, row by row, WHERE allowed. TRUNCATE = DDL, all rows, fast. DROP = removes the table itself. |

## ===== ER Model =====

**Q1.** Entities `Student(roll, name)` and `Course(code, title)` are linked by a many-to-many relationship `Enrolls` that has an attribute `grade`. What is the minimum number of tables?
<details><summary>Answer</summary>

**3 tables.** An M:N relationship cannot be absorbed into either side, so it becomes its own table:
```
student(roll PK, name)
course(code PK, title)
enrolls(roll FK, code FK, grade)   PK = (roll, code)
```
</details>

**Q2.** `Employee(eid, name)` works in exactly one `Department(did, dname)`; a department has many employees. Some departments have no employees. Minimum tables?
<details><summary>Answer</summary>

**2 tables.** It is many-to-one (Employee → Department). Put the FK on the "many" side:
```
department(did PK, dname)
employee(eid PK, name, did FK)
```
No separate relationship table is needed.
</details>

**Q3.** `Person(pid, name)` and `Passport(pno, expiry)` have a 1:1 relationship `Holds`, and participation is **total on both sides** (every person has a passport and every passport has a person). Minimum tables?
<details><summary>Answer</summary>

**1 table.** With 1:1 and total participation on both sides, the two entities can be merged:
```
person_passport(pid PK, name, pno UNIQUE NOT NULL, expiry)
```
</details>

**Q4.** `Room(room_no)` exists only inside a `Hostel(hostel_id)`; room 101 exists in many hostels. What kind of entity is `Room`, and what is its key?
<details><summary>Answer</summary>

`Room` is a **weak entity**; `room_no` alone is only a **partial key (discriminator)**. Its key is **(hostel_id, room_no)** = owner's primary key + partial key. `Room` has **total participation** in the identifying relationship with `Hostel`.
</details>

**Q5.** Entity `Teacher(tid, name{first, last}, phones)` where `name` is composite and `phones` is multivalued. Convert to tables.
<details><summary>Answer</summary>

- Composite → keep only the **simple parts** as columns.
- Multivalued → **separate table** with the owner's key.
```
teacher(tid PK, first_name, last_name)
teacher_phone(tid FK, phone)    PK = (tid, phone)
```
So **2 tables**.
</details>

## ===== Keys and Functional Dependencies =====

**Q6.** R(A, B, C, D) with F = { A → B, B → C, C → A }. Find all candidate keys.
<details><summary>Answer</summary>

1. D is **never on any right side**, so D must be in every key. D+ = {D} → not enough.
2. Try AD: AD → B (A→B) → C (B→C). AD+ = {A,B,C,D} ✓
3. Try BD: B → C → A. BD+ = {A,B,C,D} ✓
4. Try CD: C → A → B. CD+ = {A,B,C,D} ✓
5. None of these has a smaller subset that works (D alone fails).

**Candidate keys: AD, BD, CD.** (Every attribute is prime here.)
</details>

**Q7.** R(P, Q, R, S, T, U), F = { P → Q, QR → S, S → T, T → U }. Find (PR)+. Is PR a candidate key?
<details><summary>Answer</summary>

| Step | Set | FD used |
|---|---|---|
| start | {P, R} | |
| 1 | {P, Q, R} | P → Q |
| 2 | {P, Q, R, S} | QR → S |
| 3 | {P, Q, R, S, T} | S → T |
| 4 | {P, Q, R, S, T, U} | T → U |

(PR)+ = all attributes → **PR is a super key**. Check minimality: P+ = {P, Q}, R+ = {R}, neither is all → **PR is a candidate key**.
</details>

**Q8.** R(A, B, C, D) has exactly two candidate keys: A and B. How many super keys does R have?
<details><summary>Answer</summary>

- Super keys containing A: A + any subset of {B, C, D} = 2³ = 8
- Super keys containing B: 2³ = 8
- Containing both A and B (counted twice): AB + any subset of {C, D} = 2² = 4

Total = 8 + 8 − 4 = **12**.
</details>

**Q9.** Find the canonical (minimal) cover of F = { A → BC, B → C, A → B, AB → C }.
<details><summary>Answer</summary>

1. **Split right sides:** A → B, A → C, B → C, A → B, AB → C. Remove the duplicate → { A → B, A → C, B → C, AB → C }.
2. **Extraneous LHS attributes** in AB → C: compute A+ using F = {A, B, C}, which contains C → B is extraneous, so AB → C becomes A → C (already present, drop it). Now { A → B, A → C, B → C }.
3. **Redundant FDs:** is A → C implied by the others? Using { A → B, B → C }: A+ = {A, B, C} ✓ → drop A → C.

**Canonical cover = { A → B, B → C }.**
</details>

**Q10.** Are F = { A → B, AB → C, D → AC } and G = { A → BC, D → A } equivalent?
<details><summary>Answer</summary>

**F covers G?**
- A → BC: A+ under F = {A, B, C} ✓
- D → A: D+ under F = {D, A, C, B} ✓

**G covers F?**
- A → B: A+ under G = {A, B, C} ✓
- AB → C: (AB)+ under G = {A, B, C} ✓
- D → AC: D+ under G = {D, A, B, C} ✓

Both directions hold → **yes, equivalent**.
</details>

**Q11.** Using only Armstrong's three axioms, prove: if A → B and BC → D, then AC → D.
<details><summary>Answer</summary>

1. A → B (given)
2. AC → BC (augmentation of 1 with C)
3. BC → D (given)
4. AC → D (transitivity of 2 and 3)

This derived rule is called **pseudo-transitivity**.
</details>

## ===== Normalization =====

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

## ===== Relational Algebra =====

**Q18.** R has 4 tuples and 3 attributes; S has 3 tuples and 2 attributes. How many tuples and attributes are in R × S?
<details><summary>Answer</summary>

Tuples = 4 × 3 = **12**. Attributes = 3 + 2 = **5**.
</details>

**Q19.** Using the tables below, how many rows do these return: (a) Emp ⋈ Dept (natural join on did), (b) Emp ⟕ Dept (left outer), (c) Emp ⟗ Dept (full outer)?
```
Emp(eid, name, did): (1,Asha,10) (2,Ravi,20) (3,Neha,10) (4,Karan,40)
Dept(did, dname):    (10,CSE) (20,ECE) (30,ME)
```
<details><summary>Answer</summary>

(a) Matches on did: Asha-CSE, Ravi-ECE, Neha-CSE → **3**.
(b) 3 matches + Karan with NULL dname → **4**.
(c) 4 + ME with NULL employee → **5**.

```sql
DROP TABLE IF EXISTS emp CASCADE;
DROP TABLE IF EXISTS dept CASCADE;
CREATE TABLE emp (eid INT, name VARCHAR(10), did INT);
CREATE TABLE dept (did INT, dname VARCHAR(10));
INSERT INTO emp VALUES (1,'Asha',10), (2,'Ravi',20), (3,'Neha',10), (4,'Karan',40);
INSERT INTO dept VALUES (10,'CSE'), (20,'ECE'), (30,'ME');

SELECT (SELECT COUNT(*) FROM emp NATURAL JOIN dept)            AS natural_join,
       (SELECT COUNT(*) FROM emp NATURAL LEFT JOIN dept)       AS left_outer,
       (SELECT COUNT(*) FROM emp NATURAL FULL JOIN dept)       AS full_outer;
-- result:
--  natural_join | left_outer | full_outer
--  3            | 4          | 5
```
</details>

**Q20.** Write a relational algebra expression and an SQL query for: "students who have taken **every** course in `Course`".
<details><summary>Answer</summary>

Relational algebra uses **division**:
```
π student, code (Takes)  ÷  π code (Course)
```
SQL has no division operator, so use "there is no course that this student has not taken" (double NOT EXISTS):
```sql
DROP TABLE IF EXISTS takes CASCADE;
DROP TABLE IF EXISTS course CASCADE;
CREATE TABLE course (code VARCHAR(10) PRIMARY KEY);
CREATE TABLE takes (student VARCHAR(10), code VARCHAR(10));
INSERT INTO course VALUES ('DBMS'), ('OS'), ('CN');
INSERT INTO takes VALUES
  ('Asha','DBMS'), ('Asha','OS'), ('Asha','CN'),
  ('Ravi','DBMS'), ('Ravi','OS'),
  ('Neha','DBMS'), ('Neha','OS'), ('Neha','CN');

SELECT DISTINCT t.student
FROM takes t
WHERE NOT EXISTS (
  SELECT 1 FROM course c
  WHERE NOT EXISTS (
    SELECT 1 FROM takes t2 WHERE t2.student = t.student AND t2.code = c.code))
ORDER BY t.student;
-- result:
--  student
--  Asha
--  Neha
```
</details>

**Q21.** `Employee` has 6 rows; the `dept` column holds CSE, CSE, ECE, ECE, ECE, ME. How many tuples are in π dept (Employee)? How many rows does `SELECT dept FROM employee` return?
<details><summary>Answer</summary>

Relational algebra works on **sets**, so π removes duplicates → **3** tuples. SQL works on **bags (multisets)**, so it returns **6** rows unless you write `DISTINCT`.
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (name VARCHAR(10), dept VARCHAR(5));
INSERT INTO employee VALUES ('Asha','CSE'), ('Ravi','CSE'), ('Neha','ECE'),
                            ('Karan','ECE'), ('Meera','ECE'), ('Arjun','ME');

SELECT (SELECT COUNT(*) FROM (SELECT dept FROM employee) x)          AS sql_rows,
       (SELECT COUNT(*) FROM (SELECT DISTINCT dept FROM employee) y) AS ra_projection;
-- result:
--  sql_rows | ra_projection
--  6        | 3
```
</details>

**Q22.** R(A, B) has 50 tuples, S(B, C) has 20 tuples. B is the primary key of S, and R.B is a NOT NULL foreign key referencing S.B. How many tuples are in R ⋈ S?
<details><summary>Answer</summary>

Every R tuple matches **exactly one** S tuple (FK guarantees at least one, PK guarantees at most one). So the result has **exactly 50** tuples, i.e., |R|.
</details>

## ===== SQL =====

**Q23.** Find the second-highest **distinct** salary. Salaries: 90000, 80000, 80000, 70000.
<details><summary>Answer</summary>

Answer: **80000**. Two common ways:
```sql
DROP TABLE IF EXISTS pay CASCADE;
CREATE TABLE pay (name VARCHAR(10), salary INT);
INSERT INTO pay VALUES ('Asha',90000), ('Ravi',80000), ('Neha',80000), ('Karan',70000);

-- way 1: max below the max
SELECT MAX(salary) AS second_highest FROM pay
WHERE salary < (SELECT MAX(salary) FROM pay);
-- result: second_highest = 80000

-- way 2: DENSE_RANK (also gives the people)
SELECT name, salary FROM (
  SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM pay) t
WHERE rnk = 2 ORDER BY name;
-- result:
--  name | salary
--  Neha | 80000
--  Ravi | 80000
```
`RANK()` would also work here, but `ROW_NUMBER()` would wrongly pick only one of the tied people.
</details>

**Q24.** List departments whose **average** salary is above 60000, only counting employees who joined after 2020. Which clause filters rows and which filters groups?
<details><summary>Answer</summary>

`WHERE` filters **rows** before grouping; `HAVING` filters **groups** after aggregation.
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name VARCHAR(10), dept VARCHAR(5), salary INT, joined INT);
INSERT INTO staff VALUES
  ('Asha','CSE',70000,2022), ('Ravi','CSE',65000,2021), ('Neha','CSE',90000,2019),
  ('Karan','ECE',50000,2023), ('Meera','ECE',55000,2022);

SELECT dept, AVG(salary)::INT AS avg_salary
FROM staff
WHERE joined > 2020            -- rows: Neha (2019) is removed first
GROUP BY dept
HAVING AVG(salary) > 60000     -- groups: ECE (52500) is removed
ORDER BY dept;
-- result:
--  dept | avg_salary
--  CSE  | 67500
```
</details>

**Q25.** Table `bonus` has 5 rows; 2 of them have `amount` = NULL. What do `COUNT(*)`, `COUNT(amount)`, `SUM(amount)` and `AVG(amount)` return?
<details><summary>Answer</summary>

Aggregates (except `COUNT(*)`) **skip NULLs**. `AVG` = SUM / non-null count, not / 5.
```sql
DROP TABLE IF EXISTS bonus CASCADE;
CREATE TABLE bonus (name VARCHAR(10), amount INT);
INSERT INTO bonus VALUES ('Asha',100), ('Ravi',200), ('Neha',300), ('Karan',NULL), ('Meera',NULL);

SELECT COUNT(*) AS all_rows, COUNT(amount) AS non_null,
       SUM(amount) AS total, AVG(amount)::INT AS average
FROM bonus;
-- result:
--  all_rows | non_null | total | average
--  5        | 3        | 600   | 200
```
</details>

**Q26.** Why does this query return **no rows**, and how do you fix it?
`SELECT name FROM student WHERE id NOT IN (SELECT student_id FROM fine);` where `fine.student_id` contains a NULL.
<details><summary>Answer</summary>

`id NOT IN (1, NULL)` means `id <> 1 AND id <> NULL`. `id <> NULL` is **UNKNOWN**, so the whole condition is never TRUE → no rows. Use `NOT EXISTS` (NULL-safe).
```sql
DROP TABLE IF EXISTS fine CASCADE;
DROP TABLE IF EXISTS student CASCADE;
CREATE TABLE student (id INT, name VARCHAR(10));
CREATE TABLE fine (student_id INT, amount INT);
INSERT INTO student VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO fine VALUES (1, 50), (NULL, 20);

SELECT COUNT(*) AS not_in_rows FROM student
WHERE id NOT IN (SELECT student_id FROM fine);
-- result: not_in_rows = 0     <- the trap

SELECT name FROM student s
WHERE NOT EXISTS (SELECT 1 FROM fine f WHERE f.student_id = s.id)
ORDER BY name;
-- result:
--  name
--  Neha
--  Ravi
```
</details>

**Q27.** Find customers who have **never** placed an order, using a join.
<details><summary>Answer</summary>

LEFT JOIN keeps every customer; customers with no match get NULLs on the order side. Keep only those (an **anti-join**).
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(10));
CREATE TABLE orders (order_id INT, customer_id INT REFERENCES customers(id));
INSERT INTO customers VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha'), (4,'Karan');
INSERT INTO orders VALUES (101,1), (102,1), (103,3);

SELECT c.name
FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.order_id IS NULL
ORDER BY c.name;
-- result:
--  name
--  Karan
--  Ravi
```
</details>

**Q28.** List employees who earn **more than the average of their own department** (correlated subquery).
<details><summary>Answer</summary>

The inner query runs once per outer row and uses the outer row's dept.
```sql
DROP TABLE IF EXISTS worker CASCADE;
CREATE TABLE worker (name VARCHAR(10), dept VARCHAR(5), salary INT);
INSERT INTO worker VALUES
  ('Asha','CSE',80000), ('Ravi','CSE',60000), ('Neha','ECE',55000),
  ('Karan','ECE',45000), ('Meera','ECE',50000);

SELECT w.name, w.dept, w.salary
FROM worker w
WHERE w.salary > (SELECT AVG(salary) FROM worker x WHERE x.dept = w.dept)
ORDER BY w.name;
-- result:
--  name | dept | salary
--  Asha | CSE  | 80000      (CSE avg 70000)
--  Neha | ECE  | 55000      (ECE avg 50000)
```
</details>

**Q29.** Find email addresses used by **more than one** account (ignoring upper/lower case).
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (id INT, email VARCHAR(40));
INSERT INTO accounts VALUES
  (1,'asha@mail.com'), (2,'Asha@Mail.com'), (3,'ravi@mail.com'),
  (4,'neha@mail.com'), (5,'neha@mail.com'), (6,'neha@mail.com');

SELECT LOWER(email) AS email, COUNT(*) AS accounts
FROM accounts
GROUP BY LOWER(email)
HAVING COUNT(*) > 1
ORDER BY email;
-- result:
--  email         | accounts
--  asha@mail.com | 2
--  neha@mail.com | 3
```
</details>

## ===== Transactions and Concurrency =====

**Q30.** Match each ACID property to the mechanism that mainly provides it: (i) undo log / rollback, (ii) write-ahead log flushed at commit, (iii) locking or MVCC, (iv) constraints + correct transaction logic.
<details><summary>Answer</summary>

| Mechanism | Property |
|---|---|
| (i) undo log / rollback | **Atomicity** |
| (ii) WAL / redo log | **Durability** |
| (iii) locking / MVCC | **Isolation** |
| (iv) constraints + correct logic | **Consistency** |
</details>

**Q31.** Is this schedule conflict serializable?
```
S:  R1(X)  R2(Y)  W2(X)  R3(X)  W1(Y)  W3(Z)
```
<details><summary>Answer</summary>

Find conflicting pairs (same item, different transactions, at least one write), in time order:

| Pair | Edge |
|---|---|
| R1(X) … W2(X) | T1 → T2 |
| W2(X) … R3(X) | T2 → T3 |
| R1(X) … R3(X) | read-read, no conflict |
| R2(Y) … W1(Y) | T2 → T1 |

```
   T1 ----> T2
   ^         |
   +---------+      T2 ----> T3
```
T1 → T2 → T1 is a **cycle** → **not conflict serializable**.
</details>

**Q32.** Is this schedule view serializable? Is it conflict serializable?
```
S:  R1(A)  W2(A)  W1(A)  W3(A)
```
<details><summary>Answer</summary>

**Conflict check:** R1(A)→W2(A) gives T1 → T2; W2(A)→W1(A) gives T2 → T1 → cycle → **not conflict serializable**.

**View check** against serial order T1, T2, T3:
1. Initial read: T1 reads the original A in both S and serial ✓
2. Reads-from: no other reads ✓
3. Final write: T3 writes A last in both ✓

So **S is view serializable** (equivalent to T1 → T2 → T3). The writes of T2 and T1 are **blind writes** (written without reading), which is the only way a schedule can be view- but not conflict-serializable.
</details>

**Q33.** Classify each schedule as non-recoverable, recoverable (but cascading), or cascadeless:
```
S1:  W1(A)  R2(A)  W2(B)  C2  C1
S2:  W1(A)  R2(A)  C1  C2
S3:  W1(A)  C1  R2(A)  C2
```
<details><summary>Answer</summary>

- **S1: non-recoverable.** T2 read A written by T1 (dirty read) and **committed before T1**. If T1 now aborts, T2's committed work is based on garbage and cannot be undone.
- **S2: recoverable, not cascadeless.** T2 still does a dirty read, but commits **after** T1. If T1 aborted before C1, T2 would have to be rolled back too (cascading rollback).
- **S3: cascadeless** (and strict here). T2 reads A only **after T1 committed**.
</details>

**Q34.** TS(T1) = 10, TS(T2) = 20. Schedule: `R1(Q)  W2(Q)  W1(Q)`. What happens at W1(Q) under (a) basic timestamp ordering, (b) Thomas write rule?
<details><summary>Answer</summary>

After R1(Q): R-TS(Q) = 10. After W2(Q): W-TS(Q) = 20.

At W1(Q), TS(T1) = 10:
- Check reads: TS(T1) < R-TS(Q)? 10 < 10 → no, fine.
- Check writes: TS(T1) < W-TS(Q)? 10 < 20 → **yes**, a younger transaction already wrote Q.

(a) **Basic TO:** T1 is **rolled back** (and restarted with a new timestamp).
(b) **Thomas write rule:** T1's write is **obsolete** (T2's newer value would overwrite it anyway in serial order), so the write is **ignored** and T1 **continues**. The resulting schedule is view serializable, not necessarily conflict serializable.
</details>

## ===== Indexing and B+ Trees =====

**Q35.** Block size = 1024 bytes, search key = 12 bytes, block pointer = 8 bytes, record pointer = 8 bytes. Find (a) the order p of an internal node (max child pointers), (b) the max keys in a leaf node (each leaf also has one pointer to the next leaf).
<details><summary>Answer</summary>

(a) Internal node: p pointers + (p − 1) keys
```
8p + 12(p − 1) ≤ 1024
20p − 12       ≤ 1024
20p            ≤ 1036
p              ≤ 51.8   →  p = 51
```
(b) Leaf node: n (key + record pointer) pairs + 1 next-leaf pointer
```
n(12 + 8) + 8 ≤ 1024
20n           ≤ 1016
n             ≤ 50.8   →  n = 50
```
</details>

**Q36.** A sorted data file has 10,000 blocks. Each block-level index entry is 16 bytes and the block size is 1024 bytes. How many block accesses to find a record (a) by binary search on the data file, (b) using a single-level primary index (binary search on the index + 1 data block)?
<details><summary>Answer</summary>

(a) ⌈log₂ 10000⌉ = ⌈13.29⌉ = **14** block accesses.

(b) Primary index is **sparse**: one entry per data block → 10,000 entries.
1. Entries per index block = 1024 / 16 = 64.
2. Index blocks = ⌈10000 / 64⌉ = 157.
3. Binary search on the index = ⌈log₂ 157⌉ = 8.
4. Plus 1 access for the data block → **9** block accesses.
</details>

**Q37.** Insert 10, 20, 30, 40, 50, 60, 70 into an empty B+ tree where every node holds at most 3 keys. On a leaf split, the left leaf keeps 2 keys and the first key of the right leaf is **copied** up. Draw the final tree. How many splits happened?
<details><summary>Answer</summary>

1. Insert 10, 20, 30 → one leaf `[10 20 30]`.
2. Insert 40 → `[10 20 30 40]` overflows → split into `[10 20]` and `[30 40]`, copy 30 up:
```
        [30]
       /    \
 [10 20]   [30 40]
```
3. Insert 50 → `[30 40 50]` fits.
4. Insert 60 → `[30 40 50 60]` overflows → split `[30 40]` `[50 60]`, copy 50 up:
```
          [30 50]
        /    |    \
 [10 20] [30 40] [50 60]
```
5. Insert 70 → `[50 60 70]` fits.

Final tree:
```
            [30 50]
          /    |    \
   [10 20] -> [30 40] -> [50 60 70]      (leaves linked left to right)
```
**2 splits**, height 2 (root + leaves). Note that 30 and 50 appear both in the root and in the leaves, because B+ tree leaves hold all keys.
</details>

## ===== Miscellaneous =====

**Q38.** Compare DELETE, TRUNCATE and DROP. In PostgreSQL, can a TRUNCATE be rolled back?
<details><summary>Answer</summary>

| | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Chosen rows (WHERE) | All rows | The whole table (structure too) |
| Speed | Slower (row by row, fires row triggers) | Fast | Fast |
| Table remains? | Yes | Yes | No |

In **PostgreSQL**, TRUNCATE is **transactional**, so it **can** be rolled back inside `BEGIN ... ROLLBACK`. (In Oracle and MySQL, TRUNCATE auto-commits and cannot be rolled back.)
```sql
DROP TABLE IF EXISTS logs CASCADE;
CREATE TABLE logs (id INT);
INSERT INTO logs VALUES (1), (2), (3);

BEGIN;
TRUNCATE logs;
ROLLBACK;

SELECT COUNT(*) AS rows_back FROM logs;
-- result: rows_back = 3
```
</details>

**Q39.** In the three-schema architecture, which level does each change touch, and which data independence keeps the apps safe? (a) Add a `middle_name` column to `students`. (b) Rebuild the `students` table as a hash file instead of a heap.
<details><summary>Answer</summary>

(a) **Conceptual (logical) level** change → **logical data independence** keeps existing views and apps working.
(b) **Internal (physical) level** change → **physical data independence** keeps the logical schema (and so the apps) unchanged.
</details>

**Q40.** A college's mobile app talks directly to the MySQL server using a DB username and password stored inside the app. Name the architecture, give two problems, and the fix.
<details><summary>Answer</summary>

It is **2-tier** (client → database).
Problems:
1. **Security**: the DB credentials ship inside every phone and can be extracted; clients reach the DB directly.
2. **Scalability / coupling**: thousands of phones each hold a DB connection, and any schema change forces an app update.

Fix: move to **3-tier**: phone → **API / application server** → database. Only the server holds DB credentials, validates input and pools connections.
</details>

### One line to remember
**Find keys with closure, check normal forms with "is the LHS a super key / is the RHS prime", test serializability with a precedence graph, size B+ tree nodes with the pointer-plus-key inequality, and always watch for NULLs in SQL.**
