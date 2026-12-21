# Types of Functional Dependencies
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

A **functional dependency** `X → Y` means one set of attributes (X) **fixes** the value of another set (Y). There are several kinds, depending on how X and Y relate and how Y depends on X.

Running example table (my own):
```
STUDENT
+---------+-------+-----+------+-------------+
| roll_no | name  | age | dept | building_no |
+---------+-------+-----+------+-------------+
| 1       | Asha  | 20  | CSE  | B1          |
| 2       | Ravi  | 21  | CSE  | B1          |
| 3       | Neha  | 20  | ECE  | B2          |
| 4       | Karan | 22  | MECH | B3          |
+---------+-------+-----+------+-------------+
```

## 1. Trivial FD
`X → Y` is **trivial** when **Y is a subset of X** (Y ⊆ X). It is always true, for every table, so it tells us nothing new.
- `A → A`, `B → B` (anything determines itself)
- `ABC → AB`, `ABC → A`, `ABC → ABC`
- `{roll_no, name} → name` – name is already on the left
- `roll_no → roll_no`

## 2. Non-trivial FD
`X → Y` is **non-trivial** when **Y is not a subset of X** (Y ⊄ X). It is a real rule about the data.
- `roll_no → name`
- `{roll_no, name} → age` – age is not on the left
- `emp_id → emp_name`, `emp_name → dob` (if names are unique in that company)

(my addition) **Completely non-trivial**: X and Y share **no** attribute at all (X ∩ Y = ∅). `roll_no → name` is completely non-trivial.

## 3. Semi non-trivial FD
`X → Y` is **semi non-trivial** when **some, but not all, of Y is already in X** (X ∩ Y ≠ ∅ and Y ⊄ X). It is "half trivial, half new".
- `{roll_no, name} → {name, age}` – `name` is trivial (already on the left), `age` is new information.
- By the **decomposition** rule it splits into `{roll_no, name} → name` (trivial) and `{roll_no, name} → age` (non-trivial).

(my addition) Careful: some texts give `{student_id, course_id} → course_id` as a "semi non-trivial" example. Under the usual definition this is **trivial**, because the whole right side (`course_id`) is inside the left side. For an FD to be semi non-trivial, the right side must have **at least one new** attribute and **at least one** repeated one.

| Type | Condition | Example |
|---|---|---|
| Trivial | Y ⊆ X | `{roll_no, name} → name` |
| Non-trivial | Y ⊄ X | `roll_no → name` |
| Completely non-trivial (my addition) | X ∩ Y = ∅ | `roll_no → age` |
| Semi non-trivial | X ∩ Y ≠ ∅ and Y ⊄ X | `{roll_no, name} → {name, age}` |

## 4. Multivalued dependency (MVD)
`X →→ Y` (double arrow) means: for one value of X there is a **set** of Y values, and that set is **independent** of the other columns (Z). When a table has two independent multivalued facts about the same X, every Y value must appear with every Z value.

Example (my own): a phone model comes in several **colours** and with several **cases**. Colour and case have nothing to do with each other.
```
PHONE_OPTIONS
+-------+--------+---------+
| model | colour | case    |
+-------+--------+---------+
| P10   | Black  | Leather |
| P10   | Black  | Silicon |
| P10   | Blue   | Leather |
| P10   | Blue   | Silicon |
+-------+--------+---------+
   model →→ colour        model →→ case
```
- X = model, Y = colour, Z = case.
- There is **no** FD between colour and case.
- Adding one new colour forces **two** new rows (one per case) – this redundancy is what **4NF** removes by splitting into `(model, colour)` and `(model, case)`.

```sql
DROP TABLE IF EXISTS phone_options CASCADE;
CREATE TABLE phone_options (model TEXT, colour TEXT, phone_case TEXT);
INSERT INTO phone_options VALUES
 ('P10','Black','Leather'), ('P10','Black','Silicon'),
 ('P10','Blue','Leather'),  ('P10','Blue','Silicon');

-- MVD test: for each model, rows must equal (#colours × #cases)
SELECT model,
       COUNT(*)                   AS row_count,
       COUNT(DISTINCT colour)     AS colours,
       COUNT(DISTINCT phone_case) AS cases,
       COUNT(*) = COUNT(DISTINCT colour) * COUNT(DISTINCT phone_case) AS mvd_holds
FROM phone_options GROUP BY model;
--  model | row_count | colours | cases | mvd_holds
-- -------+-----------+---------+-------+-----------
--  P10   |         4 |       2 |     2 | t
```

## 5. Transitive FD
`X → Z` is **transitive** when it holds only **through** a middle attribute: `X → Y` and `Y → Z`, so `X → Z`. (Y must not determine X back.)
- `roll_no → dept` and `dept → building_no`, so `roll_no → building_no` is **transitive**.
- Transitive dependencies of non-key columns on the key break **3NF**.

```sql
DROP TABLE IF EXISTS student_fd CASCADE;
CREATE TABLE student_fd (roll_no INT PRIMARY KEY, name TEXT, age INT, dept TEXT, building_no TEXT);
INSERT INTO student_fd VALUES
 (1,'Asha',20,'CSE','B1'), (2,'Ravi',21,'CSE','B1'),
 (3,'Neha',20,'ECE','B2'), (4,'Karan',22,'MECH','B3');

-- dept -> building_no holds if no dept has two buildings (0 rows = holds)
SELECT dept FROM student_fd GROUP BY dept HAVING COUNT(DISTINCT building_no) > 1;
-- (0 rows)

-- the redundancy it causes: 'B1' is stored once per CSE student
SELECT dept, building_no, COUNT(*) AS times_stored
FROM student_fd GROUP BY dept, building_no ORDER BY dept;
--  dept | building_no | times_stored
-- ------+-------------+--------------
--  CSE  | B1          |            2
--  ECE  | B2          |            1
--  MECH | B3          |            1
```

## 6. Fully functional dependency
`X → Y` is **fully functional** when Y depends on the **whole** of X, and on **no proper subset** of X. If you remove any attribute from X, the FD stops holding.
- In `ENROLLMENT(student_id, course_id, grade)`: `{student_id, course_id} → grade` is **full**. Neither `student_id` alone nor `course_id` alone fixes the grade.
- When X is a single attribute (like `roll_no → name`), the FD is automatically full.

## 7. Partial dependency
`X → Y` is **partial** when a **non-key** attribute depends on **only part** of a composite key.
- Key of `ENROLLMENT2(student_id, course_id, student_name, grade)` is `{student_id, course_id}`.
- `student_id → student_name` is **partial**: the name needs only half of the key.
- Partial dependencies break **2NF**.

```
 key = {X, Y},  non-key = Z
 X  → Z        partial   (part of key is enough)
 XY → Z only   full      (whole key needed)
```

**One line to remember:** trivial = nothing new; non-trivial = something new; semi = a mix; MVD = independent lists; transitive = via a middle column (3NF); partial = part of the key (2NF); full = the whole key.

---
← [Normal Forms (recap)](06-normal-forms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Rules of Inference for Functional Dependencies (Armstrong's Axioms)](08-rules-of-inference-for-functional-dependencies.md) →
