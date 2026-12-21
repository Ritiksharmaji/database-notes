# Advanced SQL and Databases
> Source topics: GeeksforGeeks SQL tutorial, section 13. Notes are in my own words.

This section has three parts:

| Part | Topics |
|---|---|
| **A. Database Design & Modeling** | ER diagrams, ER → tables, normalization, functional dependencies, inference rules (Armstrong's axioms), database design process, denormalization, mini project |
| **B. Database Security** | SQL injection and its types, data encryption, recovery techniques, backup, restore |
| **C. Database Connectivity** | ORM, ORM vs ODM, ODBC |

Several Part A topics are already covered in full in my DBMS theory notes. For those I only write a short recap here and link to the full notes.

---

## ===== Part A: Database Design & Modeling =====

## ===== ER Model (recap) =====
- An **ER (Entity-Relationship) model** describes data as **entities** (things), **attributes** (their properties) and **relationships** (how things are connected).
- **Entity** = rectangle, **attribute** = oval, **relationship** = diamond, **key attribute** = underlined.
- **Weak entity** (double rectangle) has no full key of its own and depends on a strong entity.
- **Cardinality** says how many: 1:1, 1:N, N:1, M:N. **Participation** can be total (double line) or partial.
- EER adds **generalization, specialization and aggregation**.

Full notes: [ER model](../../../../dbms-concepts/geeksforgeeks-notes/02-er-model/notes.md)

## ===== How to Draw an ER Diagram =====
An **ER diagram (ERD)** is a **picture of a database design**. It shows the **entities**, their **attributes**, and the **relationships** between them.

Why draw one first:
- It is the **blueprint** of the database. Tables are built from it.
- It is easy to read, so **designers, developers and business users** can all discuss the same picture and agree before any code is written.

### Steps to draw an ERD
1. **Find the entities** – the main "things" the system must remember (students, courses, products ...). Nouns in the requirements are a good hint.
2. **Draw the entities** – one **rectangle** per entity, with its name inside.
3. **Find the attributes** – the facts we store about each entity.
4. **Add the attributes** – as **ovals** joined to the rectangle by lines (or listed inside the box, in the "table-style" notation).
5. **Find the relationships** – how entities interact. Relationship names are usually **verbs** (teaches, enrolls in, places).
6. **Connect the entities** – draw a line (through a diamond, in Chen notation) between related entities.
7. **Add cardinality** – the **minimum and maximum** number of instances on each side, e.g. with **crow's foot** symbols.
8. **Tidy the diagram** – arrange boxes so lines do not cross much; it must be easy to read.

### Worked example – a college ERD (my own example)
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

### The four cardinality types
| Type | Meaning | Example (my own) |
|---|---|---|
| **One-to-One (1:1)** | one row on each side matches exactly one on the other | one employee ↔ one ID card; one country ↔ one capital |
| **One-to-Many (1:N)** | one on the left, many on the right | one department → many teachers |
| **Many-to-One (N:1)** | the same as 1:N, read from the other side | many students → one department; many orders → one customer |
| **Many-to-Many (M:N)** | many on both sides | students ↔ courses; doctors ↔ patients; authors ↔ books |

### Step 8: The final diagram (Chen style, plain text)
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

### From the diagram to tables (preview of ER → relational mapping)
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

## ===== Mapping ER Model to Relational Model (recap) =====
- **Strong entity** → table; key attribute → primary key.
- **Weak entity** → table whose PK = owner's PK + partial key; FK to owner (usually `ON DELETE CASCADE`).
- **1:1** → FK (with `UNIQUE`) on either side, preferably the total-participation side.
- **1:N** → FK on the "many" side.
- **M:N** → a new junction table with both FKs as a composite PK; relationship attributes go there.
- **Multivalued attribute** → its own table; **composite attribute** → separate columns; **derived attribute** → computed, not stored.

Full notes: [Mapping from ER Model to Relational Model](../../../../dbms-concepts/geeksforgeeks-notes/03-relational-model-and-fd/notes.md) (section "Mapping from ER Model to Relational Model").

## ===== Normalization (recap) =====
- **Normalization** = splitting tables so each fact is stored **once**. It removes **redundancy** and the **insert, update and delete anomalies** it causes.
- It is guided by **functional dependencies** and done in steps called **normal forms**.
- Good decompositions are **lossless** (joining back gives the original rows) and ideally **dependency preserving**.
- Too much normalization means many joins, so read-heavy systems sometimes **denormalize** on purpose.

Full notes: [Normalization](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md)

## ===== Functional Dependency and Attribute Closure (recap) =====
- **FD `X → Y`**: rows that agree on X must agree on Y. X = **determinant**, Y = **dependent**.
- Data can only **disprove** an FD; the real rule comes from the meaning of the columns.
- **Attribute closure X⁺** = every attribute that X determines. Start with X, keep adding the RHS of any FD whose LHS is already inside, until nothing changes.
- If X⁺ contains **all** attributes, X is a **superkey**; a minimal superkey is a **candidate key**.
- Closure is also used to test FD equivalence and to find a **canonical cover**.

Full notes: [Functional Dependency, Attribute Closure, Canonical Cover](../../../../dbms-concepts/geeksforgeeks-notes/03-relational-model-and-fd/notes.md)

## ===== Normal Forms (recap) =====
| Normal form | Rule in one line |
|---|---|
| **1NF** | every cell holds one atomic value; no repeating groups |
| **2NF** | 1NF + no **partial dependency** (non-key column depending on part of a composite key) |
| **3NF** | 2NF + no **transitive dependency** (non-key → non-key); for every X → A, X is a superkey or A is prime |
| **BCNF** | for every non-trivial X → A, X is a **superkey** |
| **4NF** | BCNF + no non-trivial **multivalued dependency** |
| **5NF** | no **join dependency** that is not implied by candidate keys |

Full notes: [Normal Forms in DBMS](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md) (section "Normal Forms in DBMS" and "How to Find the Highest Normal Form of a Relation").

## ===== Types of Functional Dependencies =====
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

### 1. Trivial FD
`X → Y` is **trivial** when **Y is a subset of X** (Y ⊆ X). It is always true, for every table, so it tells us nothing new.
- `A → A`, `B → B` (anything determines itself)
- `ABC → AB`, `ABC → A`, `ABC → ABC`
- `{roll_no, name} → name` – name is already on the left
- `roll_no → roll_no`

### 2. Non-trivial FD
`X → Y` is **non-trivial** when **Y is not a subset of X** (Y ⊄ X). It is a real rule about the data.
- `roll_no → name`
- `{roll_no, name} → age` – age is not on the left
- `emp_id → emp_name`, `emp_name → dob` (if names are unique in that company)

(my addition) **Completely non-trivial**: X and Y share **no** attribute at all (X ∩ Y = ∅). `roll_no → name` is completely non-trivial.

### 3. Semi non-trivial FD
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

### 4. Multivalued dependency (MVD)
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

### 5. Transitive FD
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

### 6. Fully functional dependency
`X → Y` is **fully functional** when Y depends on the **whole** of X, and on **no proper subset** of X. If you remove any attribute from X, the FD stops holding.
- In `ENROLLMENT(student_id, course_id, grade)`: `{student_id, course_id} → grade` is **full**. Neither `student_id` alone nor `course_id` alone fixes the grade.
- When X is a single attribute (like `roll_no → name`), the FD is automatically full.

### 7. Partial dependency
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

## ===== Rules of Inference for Functional Dependencies (Armstrong's Axioms) =====
A **rule of inference** is a pattern that lets us **derive a new true statement** from statements we already know (the **premises**). Each step of a proof must follow one rule, so the conclusion is guaranteed to be valid.

For databases the important rules are **Armstrong's axioms**: rules to derive **new FDs** from a given set F. The set of all FDs we can derive is the **closure of F**, written **F⁺**.

### Logic background (short)
In general logic there are two families of rules.

**Propositional logic** – works on whole statements p, q, r joined with ∧ (and), ∨ (or), ¬ (not), → (implies).

| Rule | Form (premises ⊢ conclusion) | Tiny example (my own) |
|---|---|---|
| **Modus Ponens** | p → q, p ⊢ q | If the server is down, the site fails. The server is down. So the site fails. |
| **Modus Tollens** | p → q, ¬q ⊢ ¬p | If the server is down, the site fails. The site works. So the server is not down. |
| **Hypothetical Syllogism** | p → q, q → r ⊢ p → r | Down → site fails; site fails → alert. So down → alert. |
| **Disjunctive Syllogism** | p ∨ q, ¬p ⊢ q | Bug is in API or DB. Not in API. So in DB. |
| **Conjunction** | p, q ⊢ p ∧ q | Disk is full. CPU is high. So disk is full and CPU is high. |
| **Simplification** | p ∧ q ⊢ p | Disk full and CPU high. So disk full. |
| **Addition** | p ⊢ p ∨ q | Disk is full. So disk is full or CPU is high. |
| **Absorption** | p → q ⊢ p → (p ∧ q) | If login fails, alert. So if login fails, login fails and alert. |
| **Resolution** | p ∨ q, ¬p ∨ r ⊢ q ∨ r | API or DB is slow; API is fine or cache is cold. So DB is slow or cache is cold. |

Each rule matches a **tautology** (a formula that is always true), for example Modus Ponens = `(p ∧ (p → q)) → q`, Hypothetical Syllogism = `((p → q) ∧ (q → r)) → (p → r)`, Resolution = `((p ∨ q) ∧ (¬p ∨ r)) → (q ∨ r)`.

**Predicate logic** – adds variables and quantifiers (∀ "for all", ∃ "there exists"):

| Rule | Form | Meaning |
|---|---|---|
| Universal instantiation | ∀x P(x) ⊢ P(c) | true for all → true for this one |
| Universal generalization | P(c) for an **arbitrary** c ⊢ ∀x P(x) | proved for any one → true for all |
| Existential instantiation | ∃x P(x) ⊢ P(c) for a **new** name c | something exists → give it a name |
| Existential generalization | P(c) ⊢ ∃x P(x) | this one has it → something has it |

(my addition) How this connects to FDs: an FD `X → Y` behaves like an implication "if two rows agree on X, they agree on Y". So:
- **Transitivity** of FDs is the database version of **hypothetical syllogism**.
- **Union** is like **conjunction**, **decomposition** is like **simplification**.
- Using an FD to fill in a value (we know X, so we know Y) is like **modus ponens**.

### Armstrong's axioms (the 3 basic rules)
Let X, Y, Z, W be sets of attributes of a relation R. `XZ` means X ∪ Z.

| # | Axiom | Rule | Why it is true |
|---|---|---|---|
| 1 | **Reflexivity** | if Y ⊆ X then X → Y | a set always determines its own parts (these are the trivial FDs) |
| 2 | **Augmentation** | if X → Y then XZ → YZ | adding the same columns to both sides keeps it true |
| 3 | **Transitivity** | if X → Y and Y → Z then X → Z | chain of two FDs |

These three are:
- **Sound** – they never produce a false FD.
- **Complete** – every FD that really follows from F can be produced by them.

### Derived (secondary) rules
These can be proved from the three axioms, so they are also safe to use.

| Rule | Statement |
|---|---|
| **Union** | X → Y and X → Z ⊢ X → YZ |
| **Decomposition** | X → YZ ⊢ X → Y and X → Z |
| **Pseudo-transitivity** | X → Y and WY → Z ⊢ WX → Z |
| **Composition** | X → Y and Z → W ⊢ XZ → YW |
| **Self-determination** | X → X |

### Proving the derived rules from the axioms
**Union** (given X → Y, X → Z; prove X → YZ):
```
1. X  → Y          given
2. X  → XY         augment (1) with X:   XX → XY,  and XX = X
3. X  → Z          given
4. XY → YZ         augment (3) with Y:   XY → ZY
5. X  → YZ         transitivity (2),(4)
```

**Decomposition** (given X → YZ; prove X → Y):
```
1. X  → YZ         given
2. YZ → Y          reflexivity (Y ⊆ YZ)
3. X  → Y          transitivity (1),(2)      (same for Z)
```

**Pseudo-transitivity** (given X → Y, WY → Z; prove WX → Z):
```
1. X  → Y          given
2. WX → WY         augment (1) with W
3. WY → Z          given
4. WX → Z          transitivity (2),(3)
```

**Composition** (given X → Y, Z → W; prove XZ → YW):
```
1. XZ → YZ         augment X → Y with Z
2. YZ → YW         augment Z → W with Y
3. XZ → YW         transitivity (1),(2)
```

### Worked derivation 1 – a student schema (my own)
R(S, N, D, B, C, T) where S = student_id, N = name, D = dept, B = building, C = course_id, T = teacher.

F = { S → N, S → D, D → B, DC → T }

**(a) Prove S → B**
```
1. S → D            given
2. D → B            given
3. S → B            transitivity (1),(2)
```

**(b) Prove S → NDB**
```
1. S → N            given
2. S → D            given
3. S → B            from (a)
4. S → ND           union (1),(2)
5. S → NDB          union (4),(3)
```

**(c) Prove SC → T**
```
1. S  → D           given
2. SC → DC          augmentation of (1) with C
3. DC → T           given
4. SC → T           transitivity (2),(3)
   (or in one step: pseudo-transitivity with X=S, Y=D, W=C)
```

**(d) Prove SC is a superkey of R**
```
1. SC → S, SC → C   reflexivity
2. SC → NDB         augment S → NDB with C gives SC → NDBC, then decomposition
3. SC → T           from (c)
4. SC → SNDBCT      union of all of the above  →  SC determines every attribute
```
Check with closure: `{S,C}⁺ = {S,C} → +N, +D (S→N, S→D) → +B (D→B) → +T (DC→T) = {S,C,N,D,B,T}` = all attributes. Neither S⁺ = {S,N,D,B} nor C⁺ = {C} is complete, so **SC is a candidate key**.

### Worked derivation 2 – letters only
F = { A → B, B → C, CD → E }. Prove AD → E.
```
1. A  → B           given
2. B  → C           given
3. A  → C           transitivity (1),(2)
4. AD → CD          augmentation of (3) with D
5. CD → E           given
6. AD → E           transitivity (4),(5)
```

**One line to remember:** Reflexivity, Augmentation, Transitivity ("RAT") are sound and complete; Union, Decomposition and Pseudo-transitivity are shortcuts built from them.

## ===== Database Design in DBMS =====
**Database design** is the planned set of steps that turns "what the business needs to remember" into a working, well-organised database. The aim is data that is **correct, consistent, fast to search and easy to use**.

Goals of good design:
- Keep data **consistent** and **correct (integrity)**.
- Keep **redundancy** (duplicate data) **low**.
- Make searching fast with **indexes**.
- Protect data with **constraints** and access rules (security).

### Key terms
| Term | Meaning |
|---|---|
| **Redundancy** | the same fact stored more than once – wastes space and causes mismatches |
| **Schema** | the logical structure: tables, columns, data types, relationships |
| **Record / tuple** | one row of a table |
| **Indexing** | an extra structure that finds rows quickly |
| **Data integrity** | data is accurate, valid and reliable |
| **Consistency** | data obeys all rules and agrees with itself everywhere |
| **Data model** | the way data and relationships are represented: hierarchical, network, relational, object-oriented |
| **Normalization** | splitting tables to cut redundancy and dependency problems |
| **Functional dependency** | one attribute fixes another (A → B) |
| **Transaction** | one logical unit of work (ACID in relational systems, BASE in many NoSQL systems) |
| **Schedule** | the order in which operations of several transactions run |
| **Concurrency** | many transactions running at the same time without conflict |
| **Constraints** | rules such as NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK |

### Database design lifecycle
```
 1. Requirement analysis  →  2. Logical design  →  3. Physical design  →  4. Load data & test
    (what to store,           (ER model,            (tables, types,         (insert data, check
     which rules)              keys, normalize)      constraints, indexes)   constraints, connect app)
```
1. **Requirement analysis** – talk to users, list what data is needed, and find the **integrity rules** (e.g. "every order has a customer", "price > 0").
2. **Logical data model design** – a high-level design that does **not** care about storage: entities, attributes, keys, relationships, constraints. Tools: **ER modeling** and **normalization**.
3. **Physical data model design** – build the logical model in a real DBMS: create tables and columns with data types, keys, foreign keys, indexes and storage settings.
4. **Data insertion and testing** – load data, test that constraints work, fix any gaps, and connect the application.

### Logical data model design
**Data models** – visual ways to show the structure: **hierarchical** (tree), **network** (graph), **relational** (tables), **object-oriented** (objects/classes).

**Entities** – real-world things with attributes.
- **Strong entity** – has its own primary key. Example: `Customer(customer_id, ...)`.
- **Weak entity** – has no full key of its own, **depends on a strong entity**, and has **total participation** in the identifying relationship. Example (my own): `OrderLine` is identified by `(order_id, line_no)`; it cannot exist without its `Order`.

**Relationships** – by number of entities taking part (degree):

| Degree | Entities | Example (my own) |
|---|---|---|
| **Unary** (recursive) | 1 | an employee **manages** other employees |
| **Binary** | 2 | a student **enrolls in** a course |
| **Ternary** | 3 | a consultant **works on** a project **for** a client |

**Attributes** – properties of an entity. Example: Employee has emp_id, name, age, salary, dept.

**Normalization** – applied to the logical model to remove redundancy and the insert/update/delete anomalies.

Example (my own) – a non-normalized employee sheet:
```
EMP_SHEET(emp_id, name, dept_id, dept_name, dept_head)
  1  Asha   10  Sales  Mehta
  2  Ravi   10  Sales  Mehta      <- dept data repeated
  3  Neha   20  HR     Iyer
emp_id → dept_id → dept_name, dept_head   (transitive)

After 3NF:
EMPLOYEE(emp_id, name, dept_id)      DEPARTMENT(dept_id, dept_name, dept_head)
```

### Physical design
Turn the logical design into real tables:
1. Convert each **entity into a table**, its attributes into columns.
2. Apply **integrity constraints**: primary keys, **foreign keys**, **unique keys**, **composite keys**, NOT NULL, CHECK.
3. Translate entity names into **table names** and attribute names into **column names** (follow a naming convention).
4. Apply **normalization** and adjust to real requirements (sometimes denormalize for speed).
5. Finalize the **schema**: data types, defaults, indexes.

Worked example (my own) – a project-tracking design showing all three relationship degrees and a weak entity:
```sql
DROP TABLE IF EXISTS assignment, task, project, client, employee CASCADE;

-- strong entity + unary relationship (manager_id points to the same table)
CREATE TABLE employee (
  emp_id     INT PRIMARY KEY,
  name       TEXT NOT NULL,
  salary     NUMERIC(10,2) CHECK (salary > 0),
  manager_id INT REFERENCES employee(emp_id)
);
CREATE TABLE client  (client_id INT PRIMARY KEY, name TEXT NOT NULL UNIQUE);
CREATE TABLE project (project_id INT PRIMARY KEY, title TEXT NOT NULL);

-- weak entity: a task is identified by (project_id, task_no)
CREATE TABLE task (
  project_id INT REFERENCES project ON DELETE CASCADE,
  task_no    INT,
  title      TEXT NOT NULL,
  PRIMARY KEY (project_id, task_no)
);

-- ternary relationship: employee works on project for client
CREATE TABLE assignment (
  emp_id     INT REFERENCES employee,
  project_id INT REFERENCES project,
  client_id  INT REFERENCES client,
  hours      INT DEFAULT 0,
  PRIMARY KEY (emp_id, project_id, client_id)
);

INSERT INTO employee VALUES (1,'Mehta',120000,NULL), (2,'Asha',70000,1), (3,'Ravi',65000,1), (4,'Neha',60000,2);
INSERT INTO client   VALUES (100,'Acme Foods'), (200,'BlueBank');
INSERT INTO project  VALUES (7,'Billing revamp'), (8,'Mobile app');
INSERT INTO task     VALUES (7,1,'Design schema'), (7,2,'Write APIs'), (8,1,'Wireframes');
INSERT INTO assignment VALUES (2,7,100,30), (3,7,200,12), (4,8,100,20), (2,8,100,5);

-- unary: who reports to whom
SELECT e.name AS employee, m.name AS manager
FROM employee e LEFT JOIN employee m ON e.manager_id = m.emp_id ORDER BY e.emp_id;
--  employee | manager
-- ----------+---------
--  Mehta    |
--  Asha     | Mehta
--  Ravi     | Mehta
--  Neha     | Asha

-- ternary: hours per client per project
SELECT c.name AS client, p.title AS project, SUM(a.hours) AS hours
FROM assignment a JOIN client c USING (client_id) JOIN project p USING (project_id)
GROUP BY c.name, p.title ORDER BY c.name, p.title;
--    client   |    project     | hours
-- ------------+----------------+-------
--  Acme Foods | Billing revamp |    30
--  Acme Foods | Mobile app     |    25
--  BlueBank   | Billing revamp |    12

-- weak entity: deleting the owner deletes its tasks
DELETE FROM assignment WHERE project_id = 8;
DELETE FROM project WHERE project_id = 8;
SELECT project_id, task_no, title FROM task ORDER BY project_id, task_no;
--  project_id | task_no |     title
-- ------------+---------+---------------
--           7 |       1 | Design schema
--           7 |       2 | Write APIs
```

(my addition) Testing the constraints is part of step 4 – try bad data and expect an error:
```sql
-- no-run
INSERT INTO employee VALUES (5,'Karan',-10,NULL);
-- ERROR:  new row for relation "employee" violates check constraint "employee_salary_check"
-- DETAIL:  Failing row contains (5, Karan, -10.00, null).
```

**In short:** requirements → logical model (ER + normalization) → physical model (tables + constraints) → load and test.

## ===== Denormalization (recap) =====
- **Denormalization** = adding redundancy **on purpose** (extra copied columns, pre-joined or summary tables) to make reads faster.
- Used for **read-heavy** systems: reports, dashboards, data warehouses.
- Cost: more storage, slower and more complex writes, and a risk of **inconsistent copies** that must be kept in sync (triggers, batch jobs, materialized views).
- Normalize first, then denormalize only where measured performance needs it.

Full notes: [Denormalization](../../../../dbms-concepts/geeksforgeeks-notes/04-normalization/notes.md) (section "Denormalization"). The mini project below uses a trigger-maintained summary table and a materialized view – both are denormalization.

## ===== Mini project: Real-Time Reporting Database =====
My own small design for a **live sales dashboard**: cashiers record transactions, and managers see figures that are always up to date. Users have **roles**, roles get **permissions** on **reports**, and a summary table is kept up to date by a trigger so the dashboard does not need to scan all transactions.

### Entities and relationships
| Entity | Purpose | Key columns |
|---|---|---|
| `role` | a job role in the system | role_id, role_name |
| `app_user` | people who record data or read reports | user_id, name, role_id → role |
| `report` | a dashboard/report definition | report_id, title, owner_id → app_user, refresh_seconds |
| `permission` | which role may view/edit which report (M:N role–report) | (role_id, report_id), can_view, can_edit |
| `txn` | a sales transaction (the live data) | txn_id, user_id → app_user, city, amount, status, created_at |
| `minute_summary` | per-minute totals, kept by a trigger (denormalized) | (minute, city), txn_count, ok_amount, failed_count |
| `report_snapshot` | cached figures for a report at a moment | (report_id, captured_at, metric), value |

```
 ROLE 1──N APP_USER 1──N TXN ──(trigger)──> MINUTE_SUMMARY
   │           │1
   │N          N
 PERMISSION N──1 REPORT 1──N REPORT_SNAPSHOT
```

To keep outputs repeatable, "now" is fixed at **2026-12-01 10:00** in every query instead of using `now()`.

### Schema, trigger and data
```sql
DROP TABLE IF EXISTS report_snapshot, minute_summary, txn, permission, report, app_user, role CASCADE;
DROP MATERIALIZED VIEW IF EXISTS city_sales_mv CASCADE;

CREATE TABLE role     (role_id INT PRIMARY KEY, role_name TEXT UNIQUE NOT NULL);
CREATE TABLE app_user (user_id INT PRIMARY KEY, name TEXT NOT NULL, role_id INT NOT NULL REFERENCES role);
CREATE TABLE report   (report_id INT PRIMARY KEY, title TEXT NOT NULL,
                       owner_id INT REFERENCES app_user, refresh_seconds INT NOT NULL DEFAULT 60);
CREATE TABLE permission (role_id INT REFERENCES role, report_id INT REFERENCES report,
                         can_view BOOLEAN NOT NULL DEFAULT true, can_edit BOOLEAN NOT NULL DEFAULT false,
                         PRIMARY KEY (role_id, report_id));
CREATE TABLE txn (
  txn_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    INT NOT NULL REFERENCES app_user,
  city       TEXT NOT NULL,
  amount     NUMERIC(10,2) NOT NULL CHECK (amount > 0),
  status     TEXT NOT NULL CHECK (status IN ('ok','failed')),
  created_at TIMESTAMP NOT NULL
);
CREATE INDEX txn_created_idx ON txn (created_at);      -- time-range queries
CREATE TABLE minute_summary (
  minute       TIMESTAMP,
  city         TEXT,
  txn_count    INT NOT NULL,
  ok_amount    NUMERIC(12,2) NOT NULL,
  failed_count INT NOT NULL,
  PRIMARY KEY (minute, city)
);
CREATE TABLE report_snapshot (report_id INT REFERENCES report, captured_at TIMESTAMP,
                              metric TEXT, value NUMERIC, PRIMARY KEY (report_id, captured_at, metric));

-- trigger: every new txn updates its minute bucket (upsert)
CREATE OR REPLACE FUNCTION add_to_summary() RETURNS trigger AS $$
BEGIN
  INSERT INTO minute_summary AS m (minute, city, txn_count, ok_amount, failed_count)
  VALUES (date_trunc('minute', NEW.created_at), NEW.city, 1,
          CASE WHEN NEW.status = 'ok' THEN NEW.amount ELSE 0 END,
          CASE WHEN NEW.status = 'failed' THEN 1 ELSE 0 END)
  ON CONFLICT (minute, city) DO UPDATE
     SET txn_count    = m.txn_count + 1,
         ok_amount    = m.ok_amount + EXCLUDED.ok_amount,
         failed_count = m.failed_count + EXCLUDED.failed_count;
  RETURN NEW;
END $$ LANGUAGE plpgsql;
CREATE TRIGGER txn_summary AFTER INSERT ON txn FOR EACH ROW EXECUTE FUNCTION add_to_summary();

INSERT INTO role VALUES (1,'admin'), (2,'cashier'), (3,'viewer');
INSERT INTO app_user VALUES (1,'Asha',1), (2,'Ravi',2), (3,'Karan',2), (4,'Neha',3);
INSERT INTO report VALUES (1,'Live sales',1,10), (2,'Failed payments',1,30), (3,'Cashier performance',1,300);
INSERT INTO permission VALUES (1,1,true,true), (1,2,true,true), (1,3,true,true),
                              (2,1,true,false), (3,1,true,false), (3,2,true,false);
INSERT INTO txn (user_id, city, amount, status, created_at) VALUES
 (2,'Pune',   250,'ok',    '2026-12-01 09:50:10'),
 (3,'Delhi',  120,'ok',    '2026-12-01 09:51:30'),
 (2,'Pune',   900,'ok',    '2026-12-01 09:52:05'),
 (3,'Delhi',   80,'failed','2026-12-01 09:53:40'),
 (2,'Mumbai', 300,'ok',    '2026-12-01 09:55:00'),
 (3,'Delhi',  150,'failed','2026-12-01 09:56:20'),
 (2,'Pune',    60,'failed','2026-12-01 09:57:45'),
 (3,'Mumbai', 400,'ok',    '2026-12-01 09:58:10'),
 (2,'Pune',   220,'ok',    '2026-12-01 09:59:00'),
 (3,'Delhi', 2000,'ok',    '2026-12-01 09:59:30');

-- Q1. Live tile: last 5 minutes
SELECT COUNT(*) FILTER (WHERE status = 'ok')     AS ok_txns,
       COUNT(*) FILTER (WHERE status = 'failed') AS failed_txns,
       SUM(amount) FILTER (WHERE status = 'ok')  AS revenue
FROM txn
WHERE created_at >= TIMESTAMP '2026-12-01 10:00' - INTERVAL '5 minutes';
--  ok_txns | failed_txns | revenue
-- ---------+-------------+---------
--        4 |           2 | 2920.00

-- Q2. 5-minute buckets for a chart
SELECT date_bin(INTERVAL '5 minutes', created_at, TIMESTAMP '2026-12-01') AS bucket,
       COUNT(*) AS txns,
       COUNT(*) FILTER (WHERE status = 'failed') AS failed,
       COALESCE(SUM(amount) FILTER (WHERE status = 'ok'), 0) AS revenue
FROM txn GROUP BY bucket ORDER BY bucket;
--        bucket        | txns | failed | revenue
-- ---------------------+------+--------+---------
--  2026-12-01 09:50:00 |    4 |      1 | 1270.00
--  2026-12-01 09:55:00 |    6 |      2 | 2920.00

-- Q3. The trigger-maintained summary gives the same city totals without scanning txn
SELECT city, SUM(txn_count) AS txns, SUM(ok_amount) AS revenue, SUM(failed_count) AS failed
FROM minute_summary GROUP BY city ORDER BY revenue DESC;
--   city  | txns | revenue | failed
-- --------+------+---------+--------
--  Delhi  |    4 | 2120.00 |      2
--  Pune   |    4 | 1370.00 |      1
--  Mumbai |    2 |  700.00 |      0

-- Q4. Running revenue minute by minute (window function on the summary)
SELECT minute::time AS minute,
       SUM(ok_amount) AS this_minute,
       SUM(SUM(ok_amount)) OVER (ORDER BY minute) AS running_total
FROM minute_summary GROUP BY minute ORDER BY minute;
--   minute  | this_minute | running_total
-- ----------+-------------+---------------
--  09:50:00 |      250.00 |        250.00
--  09:51:00 |      120.00 |        370.00
--  09:52:00 |      900.00 |       1270.00
--  09:53:00 |        0.00 |       1270.00
--  09:55:00 |      300.00 |       1570.00
--  09:56:00 |        0.00 |       1570.00
--  09:57:00 |        0.00 |       1570.00
--  09:58:00 |      400.00 |       1970.00
--  09:59:00 |     2220.00 |       4190.00

-- Q5. Cashier performance: failure rate
SELECT u.name AS cashier, COUNT(*) AS txns,
       ROUND(100.0 * COUNT(*) FILTER (WHERE t.status = 'failed') / COUNT(*), 1) AS failure_pct
FROM txn t JOIN app_user u USING (user_id)
GROUP BY u.name ORDER BY failure_pct DESC;
--  cashier | txns | failure_pct
-- ---------+------+-------------
--  Karan   |    5 |        40.0
--  Ravi    |    5 |        20.0

-- Q6. Alert: unusually large transactions (> 3 × average ok amount)
SELECT txn_id, city, amount
FROM txn
WHERE status = 'ok'
  AND amount > 3 * (SELECT AVG(amount) FROM txn WHERE status = 'ok');
--  txn_id | city  | amount
-- --------+-------+---------
--      10 | Delhi | 2000.00

-- Q7. Latest transaction per city (DISTINCT ON is Postgres-only)
SELECT DISTINCT ON (city) city, txn_id, amount, status, created_at::time AS at
FROM txn ORDER BY city, created_at DESC;
--   city  | txn_id | amount  | status |    at
-- --------+--------+---------+--------+----------
--  Delhi  |     10 | 2000.00 | ok     | 09:59:30
--  Mumbai |      8 |  400.00 | ok     | 09:58:10
--  Pune   |      9 |  220.00 | ok     | 09:59:00

-- Q8. Access control: which reports may each user see / edit?
SELECT u.name, r.title, p.can_edit
FROM app_user u
JOIN permission p ON p.role_id = u.role_id AND p.can_view
JOIN report r USING (report_id)
WHERE u.name IN ('Karan','Neha')
ORDER BY u.name, r.report_id;
--  name  |      title      | can_edit
-- -------+-----------------+----------
--  Karan | Live sales      | f
--  Neha  | Live sales      | f
--  Neha  | Failed payments | f
-- (Karan is a cashier: one report; Neha is a viewer: two reports; nobody but admin can edit)

-- Q9. Materialized view = a stored, refreshable report (denormalized cache)
CREATE MATERIALIZED VIEW city_sales_mv AS
  SELECT city, SUM(amount) FILTER (WHERE status = 'ok') AS revenue FROM txn GROUP BY city;
INSERT INTO txn (user_id, city, amount, status, created_at)
VALUES (2,'Mumbai',500,'ok','2026-12-01 09:59:50');
SELECT revenue FROM city_sales_mv WHERE city = 'Mumbai';   -- old value until refresh
--  revenue
-- ---------
--   700.00
REFRESH MATERIALIZED VIEW city_sales_mv;
SELECT revenue FROM city_sales_mv WHERE city = 'Mumbai';
--  revenue
-- ---------
--  1200.00

-- Q10. Save a snapshot of report 1 (Live sales) for history
INSERT INTO report_snapshot (report_id, captured_at, metric, value)
SELECT 1, TIMESTAMP '2026-12-01 10:00', 'revenue_today', SUM(amount) FROM txn WHERE status = 'ok'
UNION ALL
SELECT 1, TIMESTAMP '2026-12-01 10:00', 'failed_today', COUNT(*) FROM txn WHERE status = 'failed';
SELECT metric, value FROM report_snapshot ORDER BY metric;
--     metric     |  value
-- ---------------+---------
--  failed_today  |       3
--  revenue_today | 4690.00
```

Design notes (my addition):
- **Index on `created_at`** – almost every live query filters "last N minutes".
- **Summary table + trigger** – the dashboard reads a few small rows instead of millions of transactions. The cost is slightly slower inserts.
- **Materialized view** – good for heavier reports that may be a little stale; refresh on a schedule (`REFRESH MATERIALIZED VIEW CONCURRENTLY` needs a unique index).
- **Role-based permissions** – the M:N `permission` table keeps access rules in data, not in code.
- For true "push" updates, Postgres `LISTEN/NOTIFY` or change data capture can tell the dashboard that new data arrived.

---

## ===== Part B: Database Security =====

## ===== SQL Injection =====
**SQL injection (SQLi)** is a security hole in an application. It happens when the app **builds an SQL statement by gluing user input into the SQL text**. A user can then type input that **changes the meaning of the query** instead of being treated as plain data.

Why it matters:
- Caused by **missing or weak input handling** when queries are built.
- Can **leak private data** – passwords, emails, card or bank records.
- Can **bypass login** (authentication bypass).
- Can lead to **full control** of the database and sometimes the server.
- It is fully **preventable** with safe coding.

### The vulnerable pattern
Application code (illustration, not run):
```python
# no-run: illustration only – DO NOT write code like this
user = request.form["username"]
pwd  = request.form["password"]
sql  = "SELECT * FROM users WHERE username = '" + user + "' AND password = '" + pwd + "'"
cursor.execute(sql)
```
If someone types `' OR '1'='1` as the password, the text becomes:
```sql
-- no-run
SELECT * FROM users WHERE username = 'x' AND password = '' OR '1'='1';
-- AND binds tighter than OR, so this is:  (username = 'x' AND password = '') OR TRUE
-- => every row matches, the login "succeeds"
```
The quote in the input **closed the string early**, and the rest became **SQL code**. That is the whole idea of injection: **data escaping into code**.

### Seeing it safely inside Postgres
The same mistake can happen inside the database, in dynamic SQL (`EXECUTE` with string concatenation). The safe version passes values with `USING` so they are only ever data.
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);   -- plain text only for the demo
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

-- UNSAFE: user input is glued into the SQL text
CREATE OR REPLACE FUNCTION login_unsafe(p_user TEXT, p_pass TEXT) RETURNS BIGINT AS $$
DECLARE n BIGINT;
BEGIN
  EXECUTE 'SELECT count(*) FROM site_user WHERE username = ''' || p_user ||
          ''' AND password = ''' || p_pass || '''' INTO n;
  RETURN n;
END $$ LANGUAGE plpgsql;

-- SAFE: placeholders $1, $2 + USING – input can never become SQL
CREATE OR REPLACE FUNCTION login_safe(p_user TEXT, p_pass TEXT) RETURNS BIGINT AS $$
DECLARE n BIGINT;
BEGIN
  EXECUTE 'SELECT count(*) FROM site_user WHERE username = $1 AND password = $2'
    INTO n USING p_user, p_pass;
  RETURN n;
END $$ LANGUAGE plpgsql;

SELECT login_unsafe('asha', 'wrong')        AS unsafe_normal,
       login_unsafe('x', ''' OR ''1''=''1') AS unsafe_injected,
       login_safe('x', ''' OR ''1''=''1')   AS safe_injected,
       login_safe('asha', 's3cret')         AS safe_correct;
--  unsafe_normal | unsafe_injected | safe_injected | safe_correct
-- ---------------+-----------------+---------------+--------------
--              0 |               3 |             0 |            1
```
With the unsafe function, the injected password matched **all 3 users**. With the safe one, the same text is just a (wrong) password.

### Security levels (how protection improves) – from a practice lab
Security trainers use deliberately weak practice apps with "low / medium / high" settings to show the difference:

| Level | What the code does | Result |
|---|---|---|
| **Low** | glues input straight into the query, no checks | a stray quote causes an SQL error; crafted input returns extra rows or other tables |
| **Medium** | **escapes** quotes (adds a backslash before them) | stops simple quote tricks, but **numeric** inputs (no quotes around them) can still be abused – **escaping alone is not enough** |
| **High** | **prepared statements** with placeholders | input is always data; the usual attacks fail |

### Types of SQL injection (concepts only)
SQLi types are grouped by **how the attacker gets information back**.

| Group | Type | How information leaks | Main defence besides parameters |
|---|---|---|---|
| **In-band** (answer comes in the same response) | **Error-based** | the app shows raw database **error messages**, which reveal the DB product, version, table and column names | never show raw DB errors to users |
| | **Union-based** | an extra `SELECT` is attached with `UNION`, so rows from **another table** are shown in the page. It only works when the column **count, order and types match** the original query | least privilege (the app account cannot read other tables) |
| **Blind / inferential** (no data shown) | **Boolean-based** | the attacker asks yes/no questions and watches whether the **page changes** (e.g. "found" vs "not found") | same response for every failure |
| | **Time-based** | the attacker asks yes/no questions and watches whether the **response is slow** (the DB is asked to wait when the answer is "yes") | statement timeouts, monitoring |

Notes:
- **Error-based** steps in principle: find an input that reaches the DB unchecked → break the syntax → read the error → learn the structure → refine. The root cause is the app **printing DB errors**.
- **Union-based** first needs the attacker to discover how many columns the original query returns.
- **Blind** attacks are slow – they extract data **one small fact (or character) at a time** – but they can be automated, so they are still dangerous.
- (my addition) **Out-of-band** SQLi (data sent to another channel such as DNS/HTTP from the DB server) also exists; it is rarer.

### Impact
- Unauthorized **reading** of sensitive data.
- Loss of **integrity** – data changed, deleted or corrupted.
- **Privilege escalation** and **login bypass**.
- **Downtime** and slow service.
- Damage to **reputation** and customer trust; legal fines (my addition).

### Prevention (best practices)
#### 1. Prepared statements / parameterized queries (main defence)
The SQL text is sent **first**, with placeholders. Values are sent **separately**. The DB never parses the values as SQL, so the **structure cannot change**.

In Postgres SQL itself, `PREPARE` / `EXECUTE` does the same:
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

PREPARE find_user(TEXT) AS SELECT username FROM site_user WHERE username = $1;
EXECUTE find_user('ravi');
--  username
-- ----------
--  ravi
EXECUTE find_user(''' OR ''1''=''1');     -- treated as a strange user name
--  username
-- ----------
-- (0 rows)
DEALLOCATE find_user;
```

The same idea in application code (illustrations, not run):
```python
# no-run: Python (psycopg) – %s is a placeholder, not string formatting
cur.execute("SELECT * FROM users WHERE username = %s AND password_hash = crypt(%s, password_hash)",
            (user, pwd))
```
```java
// no-run: Java JDBC
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ? AND status = ?");
ps.setString(1, user);
ps.setString(2, "active");
ResultSet rs = ps.executeQuery();
```
```php
// no-run: PHP mysqli
$stmt = $conn->prepare("SELECT first_name FROM users WHERE user_id = ?");
$stmt->bind_param("i", $id);
$stmt->execute();
```

#### 2. Stored procedures
Keep the SQL **inside the database** and let the app only call the procedure with parameters. This reduces dynamic SQL in the app.
- They are safe only if the procedure itself does **not** build SQL by concatenation (see `login_unsafe` above).
- Watch out: **never give a parameter the same name as a column**. In an SQL-language function the column name wins, so the condition compares the column with itself and returns every row:
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

-- BUG: parameter "username" has the same name as the column
CREATE OR REPLACE FUNCTION get_user_bad(username TEXT) RETURNS SETOF site_user AS $$
  SELECT * FROM site_user WHERE username = username;
$$ LANGUAGE sql;

-- FIX: use a different parameter name
CREATE OR REPLACE FUNCTION get_user_ok(p_username TEXT) RETURNS SETOF site_user AS $$
  SELECT * FROM site_user WHERE username = p_username;
$$ LANGUAGE sql;

SELECT (SELECT count(*) FROM get_user_bad('asha')) AS bad_rows,
       (SELECT count(*) FROM get_user_ok('asha'))  AS ok_rows;
--  bad_rows | ok_rows
-- ----------+---------
--         3 |       1
```

#### 3. Whitelist (allow-list) input validation
- Accept only the **expected format**: e.g. usernames = letters and digits only, an id = an integer, a sort column = one of a fixed list.
- Reject anything else (quotes, comment markers, semicolons appear in no valid username).
- Common for usernames, emails, ids.
- A **helper layer**, not the main defence – always combine with parameters.

```sql
DROP TABLE IF EXISTS signup CASCADE;
CREATE TABLE signup (username TEXT CHECK (username ~ '^[A-Za-z0-9_]{3,20}$'));
INSERT INTO signup VALUES ('asha_01');
SELECT username ~ '^[A-Za-z0-9_]{3,20}$' AS valid FROM (VALUES ('ravi'), ('x'' OR ''1''=''1')) v(username);
--  valid
-- -------
--  t
--  f
```

#### 4. ORM frameworks
ORMs (Hibernate, Entity Framework, Prisma, SQLAlchemy ...) build **parameterized** SQL for you, so there is less hand-written SQL. But their "raw query" features can still be misused with string concatenation.

#### 5. Least privilege
Give the application account **only the rights it needs** (e.g. `SELECT`, `INSERT` on its tables) and **not** `DROP`, `DELETE`, `ALTER`, or access to other schemas. Then even a successful injection can do little.
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP ROLE IF EXISTS sqlnotes_app_ro;
CREATE TABLE orders (id INT PRIMARY KEY, amount NUMERIC);
CREATE ROLE sqlnotes_app_ro NOLOGIN;
GRANT SELECT, INSERT ON orders TO sqlnotes_app_ro;      -- nothing else

SELECT has_table_privilege('sqlnotes_app_ro', 'orders', 'SELECT') AS can_select,
       has_table_privilege('sqlnotes_app_ro', 'orders', 'DELETE') AS can_delete,
       has_table_privilege('sqlnotes_app_ro', 'orders', 'TRUNCATE') AS can_truncate;
--  can_select | can_delete | can_truncate
-- ------------+------------+--------------
--  t          | f          | f

-- clean up (roles are cluster-wide)
DROP TABLE orders;
DROP ROLE sqlnotes_app_ro;
```

#### 6. Error handling
- Do **not** show raw database errors to users – they help error-based attacks.
- Show a **generic** message ("Something went wrong").
- **Log** the full details securely for developers.

(my addition) Also: keep the DB patched, use a web application firewall as an extra layer, and for identifiers that cannot be parameters (table/column names) use an allow-list or `format('%I', name)` / `quote_ident()` in Postgres.

**One line to remember:** never build SQL by gluing strings with user input – use placeholders, least privilege and hidden errors.

## ===== SQL Data Encryption =====
**Data encryption** turns readable data (**plaintext**) into unreadable data (**ciphertext**) using a **key**. Only someone with the right key can turn it back.

Why encrypt:
- Protects **confidential data**: passwords, financial records, personal details.
- Keeps data safe **at rest** (on disk, in backups) and **in transit** (on the network).
- Helps meet **regulations** (privacy and security laws).
- Lowers the risk of **theft and leaks** – a stolen disk or backup is useless without the key.

Databases offer several methods; each fits a different need.

### Type 1: Transparent Data Encryption (TDE)
- Encrypts the **whole database** – data files **and log files** – **at rest**.
- Works in the background at the **file level**: data is encrypted when written to disk and decrypted when read into memory. **Applications do not change** ("transparent").
- No real **schema changes**.
- Uses a **symmetric key** (the database encryption key), which is itself protected by a certificate / master key.

SQL Server steps (T-SQL, cannot run in Postgres):
```sql
-- no-run  (SQL Server)
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<strong password>';     -- 1. root of the key hierarchy
CREATE CERTIFICATE TdeCert WITH SUBJECT = 'TDE certificate';           -- 2. certificate that protects the key
USE CollegeDB;
CREATE DATABASE ENCRYPTION KEY                                          -- 3. the actual data key
  WITH ALGORITHM = AES_256 ENCRYPTION BY SERVER CERTIFICATE TdeCert;
ALTER DATABASE CollegeDB SET ENCRYPTION ON;                             -- 4. switch it on
```
```
 key hierarchy (SQL Server TDE)
 service master key ─► database master key (password) ─► certificate ─► database encryption key (AES-256) ─► data & log files
```
After step 4, `SELECT` still shows normal data to authorised users – only the files on disk are encrypted. **Back up the certificate**, or encrypted backups cannot be restored on another server.

(my addition) PostgreSQL community edition has **no built-in TDE**. The usual equivalents are disk/filesystem encryption (LUKS, cloud-managed encrypted volumes such as encrypted EBS/RDS storage) plus TLS for data in transit.

### Type 2: Column-level encryption (CLE)
- Encrypts **only chosen columns** (e.g. roll number, card number), not the whole database.
- Good when a table mixes **sensitive** and **ordinary** data.
- Data stays encrypted **in memory and in query results** until the app decrypts it with the key – so even a DBA without the key cannot read it.
- Note: CLE works **on column values**, not on files. It can use a symmetric key (fast, most common) or an asymmetric key/certificate (slower, often used only to protect the symmetric key).

SQL Server steps (T-SQL, cannot run in Postgres):
```sql
-- no-run  (SQL Server)
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<strong password>';
CREATE CERTIFICATE StudentCert WITH SUBJECT = 'Protect roll numbers';
CREATE SYMMETRIC KEY StudentKey WITH ALGORITHM = AES_256
       ENCRYPTION BY CERTIFICATE StudentCert;
ALTER TABLE Student ADD RollNumber_enc VARBINARY(MAX);

OPEN SYMMETRIC KEY StudentKey DECRYPTION BY CERTIFICATE StudentCert;
UPDATE Student SET RollNumber_enc = ENCRYPTBYKEY(KEY_GUID('StudentKey'), RollNumber);
SELECT StudentName, CONVERT(VARCHAR(10), DECRYPTBYKEY(RollNumber_enc)) AS RollNumber FROM Student;
CLOSE SYMMETRIC KEY StudentKey;
```

### Column encryption in PostgreSQL with pgcrypto
`pgcrypto` is an extension shipped with Postgres. It gives hashing and encryption functions.

**Passwords: hash, do not encrypt.** A password should never be decryptable. `crypt()` with `gen_salt()` makes a **salted, slow hash** (bcrypt here). To check a login, hash the typed password with the **stored hash as the salt** and compare.
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (username TEXT PRIMARY KEY, pw_hash TEXT NOT NULL);

INSERT INTO member VALUES
 ('asha', crypt('s3cret', gen_salt('bf', 8))),     -- bf = bcrypt, cost 8
 ('ravi', crypt('s3cret', gen_salt('bf', 8)));     -- same password ...

-- ... but different hashes, because each salt is random
SELECT username, left(pw_hash, 7) AS algo_and_cost, length(pw_hash) AS len,
       (SELECT pw_hash FROM member WHERE username='asha') <>
       (SELECT pw_hash FROM member WHERE username='ravi') AS hashes_differ
FROM member ORDER BY username;
--  username | algo_and_cost | len | hashes_differ
-- ----------+---------------+-----+---------------
--  asha     | $2a$08$       |  60 | t
--  ravi     | $2a$08$       |  60 | t

-- login check
SELECT username, pw_hash = crypt('s3cret', pw_hash) AS right_pw,
                 pw_hash = crypt('guess',  pw_hash) AS wrong_pw
FROM member WHERE username = 'asha';
--  username | right_pw | wrong_pw
-- ----------+----------+----------
--  asha     | t        | f
```

**Sensitive values you need back: symmetric encryption.** `pgp_sym_encrypt(text, key)` returns `bytea`; `pgp_sym_decrypt(bytea, key)` gives the text back. The output is different every time (random session key), but always decrypts to the same value.
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
DROP TABLE IF EXISTS student_secure CASCADE;
CREATE TABLE student_secure (student_id INT PRIMARY KEY, name TEXT, roll_enc BYTEA);

INSERT INTO student_secure VALUES
 (10, 'Asha',  pgp_sym_encrypt('CS-2024-017', 'demo-key-only')),
 (20, 'Ravi',  pgp_sym_encrypt('CS-2024-042', 'demo-key-only')),
 (30, 'Neha',  pgp_sym_encrypt('EC-2024-008', 'demo-key-only'));

-- what someone without the key sees
SELECT name, substr(encode(roll_enc, 'hex'), 1, 4) AS starts_with, octet_length(roll_enc) > 11 AS longer_than_plain
FROM student_secure ORDER BY student_id;
--  name | starts_with | longer_than_plain
-- ------+-------------+-------------------
--  Asha | c30d        | t
--  Ravi | c30d        | t
--  Neha | c30d        | t

-- authorised read with the key
SELECT name, pgp_sym_decrypt(roll_enc, 'demo-key-only') AS roll_no
FROM student_secure ORDER BY student_id;
--  name |   roll_no
-- ------+-------------
--  Asha | CS-2024-017
--  Ravi | CS-2024-042
--  Neha | EC-2024-008

-- a deterministic hash for look-ups / integrity checks (my addition)
SELECT encode(digest('CS-2024-017', 'sha256'), 'hex') = encode(digest('CS-2024-017', 'sha256'), 'hex') AS same_input_same_hash;
--  same_input_same_hash
-- ----------------------
--  t
```
(my addition) In a real app, **never hard-code the key in SQL** – it would appear in logs and `pg_stat_activity`. Pass it as a parameter from a secrets manager, or encrypt in the application before the data reaches the database.

A wrong key fails loudly:
```sql
-- no-run
SELECT pgp_sym_decrypt(pgp_sym_encrypt('x', 'right'), 'wrong');
-- ERROR:  Wrong key or corrupt data
```

### TDE vs CLE
| | TDE | Column-level |
|---|---|---|
| What is encrypted | whole DB files + logs + backups | chosen columns |
| Protects against | stolen disks / files / backups | stolen files **and** curious users/DBAs without the key |
| App changes | none | yes – encrypt/decrypt calls, key handling |
| Performance | small overhead on all I/O | cost only on encrypted columns; cannot index/search the plain values easily |

### Benefits of encryption
- **Data protection** – keeps sensitive data from unauthorised eyes.
- **Better security** – lowers the risk of breaches and leaks.
- **Data integrity** – (with hashes/authenticated encryption) tampering is detected.
- **Selective encryption** – encrypt only critical columns, keeping performance good.
- **Compliance** – helps meet rules such as GDPR and HIPAA.

**One line to remember:** hash passwords (`crypt` + `gen_salt`), encrypt data you must read back (`pgp_sym_encrypt`), and encrypt files at rest (TDE / disk encryption).

## ===== Database Recovery Techniques =====
Databases can fail: **power cuts, software bugs, hardware crashes, disk failure**. **Recovery** brings the database back to a **correct, consistent state** after a failure, without losing committed data.

Recovery protects two ACID properties:
- **Atomicity** – a transaction happens **fully or not at all**. Half-done work must be removed.
- **Durability** – once a transaction **commits**, its changes must **survive** any later failure.

Main techniques: **log-based recovery, shadow paging, checkpointing, backup & restore**.

### 1. Log-based recovery
The DBMS keeps a **log (journal)** on **stable storage**. Every change (insert, update, delete) is written to the log **before** it is written to the database (**write-ahead logging, WAL**).

Typical log records:
```
<T1, start>
<T1, balance_A, old=500, new=400>      ← old value used for UNDO, new value for REDO
<T1, balance_B, old=200, new=300>
<T1, commit>
<T2, start>
<T2, balance_C, old=900, new=850>
            ── crash ──
```
After the crash:
- **REDO T1** – it committed, so its changes must be present (durability).
- **UNDO T2** – it never committed, so its change must be removed (atomicity).

Two ways to apply updates:

| Approach | When DB is changed | After crash | Also called |
|---|---|---|---|
| **Immediate update** | may be written **before** commit | **undo** uncommitted + **redo** committed | Undo/Redo |
| **Deferred update** | written only **after** commit | only **redo** committed (nothing to undo) | No-Undo/Redo |

### 2. Shadow paging
A recovery method **without a log**. The database is split into **pages**, and there are two page tables during a transaction:
- **Shadow page table** – points to the **original** pages (before the transaction). Never changed during the transaction.
- **Current page table** – points to **new copies** of the pages the transaction changes.

```
 Shadow table        Current table
 p1 ──► page1        p1 ──► page1          (unchanged page is shared)
 p2 ──► page2        p2 ──► page2'  (new copy, modified)
 p3 ──► page3        p3 ──► page3
```
- **Commit** → the current table becomes the new shadow table (one atomic pointer switch).
- **Failure** → throw away the new pages, keep using the shadow table. **No undo and no redo.**
- Drawbacks: **data fragmentation** (pages scattered around the disk), garbage pages to collect, hard to use with many concurrent transactions.

### 3. Checkpointing
A **checkpoint** is an optimisation used **with** log-based recovery. Without it, after a crash the DBMS would have to read the **whole log** from the beginning, which can take very long.

At a checkpoint the DBMS:
1. Writes all log records in memory to stable storage.
2. Writes all modified (dirty) data pages in memory to disk.
3. Writes a special **`<checkpoint>`** record in the log.

On recovery, the DBMS finds the **last checkpoint**. Everything committed before it is already safe on disk, so it only processes the log **after** that point. A checkpoint is like a **bookmark** in the log.

```
 log:  ... T1 commit ... <checkpoint> ... T2 start ... T3 start ... T2 commit ... CRASH
                         ^ start here
 T1: committed before checkpoint → ignore
 T2: committed after checkpoint  → REDO
 T3: not committed               → UNDO
```

(my addition) In PostgreSQL the log is the **WAL** and the server checkpoints automatically; a superuser can force one with `CHECKPOINT;`.

### 4. Backup and restore
The **last line of defence**, for disasters the log cannot fix (e.g. the whole disk is destroyed).

| Backup type | What it copies | Restore needs |
|---|---|---|
| **Full** | the whole database | just this backup |
| **Differential** | changes since the **last full** backup | last full + latest differential |
| **Transaction log** | the log since the last log backup | full (+ differential) + every log backup in order; allows **point-in-time** restore |

Example timeline (my own):
```
 Sun 23:00  full backup
 Mon 12:00  log backup 1
 Mon 23:00  differential (all changes since Sunday)
 Tue 09:00  log backup 2
 Tue 09:40  DISK FAILS
 Restore:   Sunday full → Monday differential → log backup 2 (+ tail of the log if it survived)
            → database is back as it was just before the failure
```

### Atomicity in action (my addition)
```sql
DROP TABLE IF EXISTS account CASCADE;
CREATE TABLE account (name TEXT PRIMARY KEY, balance INT CHECK (balance >= 0));
INSERT INTO account VALUES ('Asha', 500), ('Ravi', 200);

BEGIN;
UPDATE account SET balance = balance - 100 WHERE name = 'Asha';
UPDATE account SET balance = balance + 100 WHERE name = 'Ravi';
ROLLBACK;                          -- like a crash before commit: both changes undone

SELECT * FROM account ORDER BY name;
--  name | balance
-- ------+---------
--  Asha |     500
--  Ravi |     200
```

**One line to remember:** the log gives undo (atomicity) and redo (durability), checkpoints make recovery fast, shadow paging avoids the log, and backups save you when the disk itself is gone.

## ===== SQL Backup =====
A **backup** is a **separate copy** of the database that can be used to **recover** after data loss, corruption or a failed change.

In **SQL Server** a backup can be taken in two ways:
- **SSMS** (SQL Server Management Studio) – the graphical tool: right-click database → Tasks → Back Up.
- **T-SQL** – the `BACKUP DATABASE` command in a query window.

### SQL Server syntax
```sql
-- no-run  (SQL Server)
BACKUP DATABASE database_name
TO backup_device [ ,...n ]          -- DISK = 'file' or TAPE = 'device'; 1 to 64 devices
[ WITH with_options [ ,...n ] ];
```

### SQL Server backup variations
```sql
-- no-run  (SQL Server)
-- 1. full backup to a file
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB_full.bak';

-- 2. differential (changes since the last full backup)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB_diff.bak' WITH DIFFERENTIAL;

-- 3. one data file (needs the file's logical name)
BACKUP DATABASE CollegeDB FILE = 'CollegeDB_data' TO DISK = 'D:\backups\CollegeDB_file.bak';

-- 4. one filegroup
BACKUP DATABASE CollegeDB FILEGROUP = 'PRIMARY' TO DISK = 'D:\backups\CollegeDB_fg.bak';

-- 5. split (striped) across several smaller files – all are needed to restore
BACKUP DATABASE CollegeDB TO DISK = 'D:\b\part1.bak', DISK = 'E:\b\part2.bak', DISK = 'F:\b\part3.bak';

-- 6. password on the backup (needed again at restore; old feature, not real encryption)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH PASSWORD = '<password>';

-- 7. progress messages: every 10% by default, or every 2%
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH STATS;
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH STATS = 2;

-- 8. a description (max 255 characters) shown when restoring
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak'
WITH DESCRIPTION = 'Full backup before the semester results import';

-- 9. mirrored backup: identical copies, ideally on different drives (Enterprise edition)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak'
MIRROR TO DISK = 'E:\backups\CollegeDB.bak' WITH FORMAT;

-- 10. several options together
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH FORMAT, STATS, PASSWORD = '<password>';

-- (my addition) transaction-log backup, for point-in-time restore
BACKUP LOG CollegeDB TO DISK = 'D:\backups\CollegeDB_log.trn';
```

Worked example (SQL Server):
```sql
-- no-run  (SQL Server)
CREATE DATABASE CollegeDB;
USE CollegeDB;
BACKUP DATABASE CollegeDB
TO DISK = 'D:\backups\CollegeDB.bak'
WITH FORMAT,                          -- start a fresh media set (overwrite headers)
     MEDIANAME = 'CollegeBackups',    -- name of the media set
     NAME = 'Full backup of CollegeDB';  -- name of this backup
```

| Option | Meaning |
|---|---|
| `FORMAT` | create a new media set, overwriting old backup headers |
| `MEDIANAME` | name for the media set |
| `NAME` | name for this backup set |
| `DIFFERENTIAL` | only changes since last full backup |
| `STATS [= n]` | progress every n percent (default 10) |
| `DESCRIPTION` | free text, up to 255 characters |

### The same in PostgreSQL
Postgres has **no `BACKUP DATABASE` SQL command**. Logical backups are made with command-line tools:

| Tool | What it does |
|---|---|
| `pg_dump` | backs up **one database** (as SQL text or an archive) |
| `pg_dumpall` | backs up **all databases** + global objects (roles, tablespaces) as SQL |
| `pg_restore` | restores **archive-format** dumps (custom `-Fc`, directory `-Fd`, tar `-Ft`) |
| `psql -f` | restores **plain SQL** dumps |
| `pg_basebackup` (my addition) | physical copy of the whole cluster; with WAL archiving gives point-in-time recovery |

```bash
# 1. plain SQL dump (readable text; restore with psql)
pg_dump -d collegedb -f collegedb.sql

# 2. custom-format archive (compressed; restore with pg_restore; can pick objects)
pg_dump -d collegedb -Fc -f collegedb.dump

# 3. directory format, 4 parallel jobs (fast for big databases)
pg_dump -d collegedb -Fd -j 4 -f collegedb_dir

# 4. one table only, or schema only, or data only
pg_dump -d collegedb -t student -f student.sql
pg_dump -d collegedb --schema-only -f schema.sql
pg_dump -d collegedb --data-only   -f data.sql

# 5. everything on the server, including roles
pg_dumpall -f all_databases.sql

# 6. see what is inside a custom-format archive
pg_restore -l collegedb.dump
```

I tested this by hand on a throwaway database:
```bash
createdb sqlnotes_tmp_backup
psql -X -q -d sqlnotes_tmp_backup -c "CREATE TABLE student(id INT PRIMARY KEY, name TEXT);
  INSERT INTO student VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');"
pg_dump -d sqlnotes_tmp_backup -Fc -f backup.dump
pg_restore -l backup.dump | grep TABLE
# 217; 1259 47026 TABLE public student postgres          <- ids and owner name differ per machine
# 3826; 0 47026 TABLE DATA public student postgres
dropdb sqlnotes_tmp_backup
```

| Same thing in | SQL Server | PostgreSQL |
|---|---|---|
| Full backup | `BACKUP DATABASE db TO DISK='x.bak'` | `pg_dump -Fc -d db -f x.dump` |
| All databases + logins | back up each DB + `master` | `pg_dumpall -f all.sql` |
| Differential / log backup | `WITH DIFFERENTIAL` / `BACKUP LOG` | `pg_basebackup` + WAL archiving (no logical differential) |
| Progress | `WITH STATS` | `pg_dump -v` (verbose) |
| Split / parallel | several `DISK =` targets | `-Fd -j N` |

**One line to remember:** SQL Server backs up with `BACKUP DATABASE`; Postgres uses `pg_dump` (one DB), `pg_dumpall` (all) and `pg_basebackup` (physical).

## ===== Restore a Database from a Backup =====
**Restoring** means rebuilding a database from a backup file, after accidental deletion, corruption or a system failure. In SQL Server it can be done in **SSMS** or with **T-SQL**. SQL Server backup files usually end in **`.bak`**.

### Walk-through: create, back up, drop, restore
**Steps 1–5: build some data** (shown in Postgres; the SQL Server version uses `CREATE DATABASE` + `USE`).
```sql
-- no-run  (SQL Server: database-level part)
CREATE DATABASE college;
USE college;
```
```sql
DROP TABLE IF EXISTS demo_student CASCADE;
CREATE TABLE demo_student (first_name VARCHAR(20), last_name VARCHAR(20), gender VARCHAR(10), age INT);
INSERT INTO demo_student VALUES
 ('Asha','Rao','Female',22), ('Ravi','Kumar','Male',23), ('Neha','Shah','Female',22),
 ('Karan','Mehta','Male',23), ('Isha','Patel','Female',23);
SELECT * FROM demo_student;
--  first_name | last_name | gender | age
-- ------------+-----------+--------+-----
--  Asha       | Rao       | Female |  22
--  Ravi       | Kumar     | Male   |  23
--  Neha       | Shah      | Female |  22
--  Karan      | Mehta     | Male   |  23
--  Isha       | Patel     | Female |  23
```

**Step 6: drop the database** – a database **cannot be dropped while someone is connected to it / using it**. Switch to another database first.
```sql
-- no-run  (SQL Server)
USE master;
DROP DATABASE college;
```

**Step 7: restore in SSMS (GUI)**
1. In Object Explorer, right-click **Databases** → **Restore Database...**
2. Choose **Device**, click **...**, **Add** the `.bak` file.
3. Click **OK**.
4. A message says the database was **restored successfully** → OK.
5. Refresh Object Explorer – the database is back.

### Restore with T-SQL (my addition, SQL Server)
```sql
-- no-run  (SQL Server)
-- what is inside the backup?
RESTORE HEADERONLY   FROM DISK = 'D:\backups\college.bak';
RESTORE FILELISTONLY FROM DISK = 'D:\backups\college.bak';   -- logical file names

-- simple full restore
RESTORE DATABASE college FROM DISK = 'D:\backups\college.bak' WITH RECOVERY;

-- restore under a new name / new file locations, overwriting if it exists
RESTORE DATABASE college_copy FROM DISK = 'D:\backups\college.bak'
WITH MOVE 'college'     TO 'D:\data\college_copy.mdf',
     MOVE 'college_log' TO 'D:\data\college_copy_log.ldf',
     REPLACE, STATS = 10;

-- full + differential + log, stop at a moment in time
RESTORE DATABASE college FROM DISK = 'D:\backups\college_full.bak' WITH NORECOVERY;
RESTORE DATABASE college FROM DISK = 'D:\backups\college_diff.bak' WITH NORECOVERY;
RESTORE LOG      college FROM DISK = 'D:\backups\college_log.trn'
WITH STOPAT = '2026-12-01 09:35:00', RECOVERY;
```
`NORECOVERY` = "more backups are coming, keep the DB closed"; `RECOVERY` = "finished, open the DB".

### The PostgreSQL equivalent
Also a database-level operation, so it runs from the shell. I tested this flow by hand with throwaway databases (all dropped afterwards):
```bash
# make a database with data and back it up
createdb sqlnotes_tmp_college
psql -X -q -d sqlnotes_tmp_college -c "CREATE TABLE demo_student(first_name TEXT, age INT);
  INSERT INTO demo_student VALUES ('Asha',22),('Ravi',23),('Neha',22);"
pg_dump -d sqlnotes_tmp_college -Fc -f college.dump     # custom format
pg_dump -d sqlnotes_tmp_college -f college.sql          # plain SQL

# "disaster": drop it (must not be connected to it)
dropdb sqlnotes_tmp_college

# restore A: custom format → pg_restore  (-C creates the DB; connect to postgres first)
pg_restore -C -d postgres college.dump
psql -X -d sqlnotes_tmp_college -c "SELECT count(*) FROM demo_student;"
#  count
# -------
#      3
# (1 row)

# restore B: into a new, empty database
createdb sqlnotes_tmp_college_copy
pg_restore -d sqlnotes_tmp_college_copy college.dump

# restore C: plain SQL dump → psql
createdb sqlnotes_tmp_college_sql
psql -X -q -d sqlnotes_tmp_college_sql -f college.sql     # prints one empty set_config row – that is normal
psql -X -d sqlnotes_tmp_college_sql -c "SELECT first_name FROM demo_student ORDER BY age, first_name;"
#  first_name
# ------------
#  Asha
#  Neha
#  Ravi
# (3 rows)

# overwrite an existing DB: drop objects first, then recreate them
pg_restore --clean --if-exists -d sqlnotes_tmp_college college.dump

# clean up
dropdb sqlnotes_tmp_college; dropdb sqlnotes_tmp_college_copy; dropdb sqlnotes_tmp_college_sql
```

| Same thing in | SQL Server | PostgreSQL |
|---|---|---|
| See backup contents | `RESTORE FILELISTONLY` / `HEADERONLY` | `pg_restore -l file.dump` |
| Restore full | `RESTORE DATABASE db FROM DISK='x.bak'` | `pg_restore -C -d postgres x.dump` or `psql -d db -f x.sql` |
| Restore under new name | `WITH MOVE ...` to new files | `createdb newname` + `pg_restore -d newname` |
| Overwrite existing | `WITH REPLACE` | `pg_restore --clean --if-exists` |
| Point-in-time | `RESTORE LOG ... WITH STOPAT` | base backup + WAL with `recovery_target_time` |

**One line to remember:** restore = take the backup file and rebuild the DB – `RESTORE DATABASE` in SQL Server, `pg_restore` / `psql -f` in Postgres – and always test your restores.

---

## ===== Part C: Database Connectivity =====

## ===== Object-Relational Mapping (ORM) =====
**ORM (Object-Relational Mapping)** is a technique (and a library) that connects **object-oriented code** (classes and objects) with a **relational database** (tables and rows). You work with objects; the ORM writes the SQL.

Why it helps: simpler data access, less repeated code, and smoother integration between the app and the database.

### ORDBMS (object-relational DBMS)
An **ORDBMS** is a relational database **extended with object features**:
- **complex / user-defined data types**,
- **encapsulation** (data with behaviour),
- **inheritance** (a table/type can extend another).

It suits apps that need both relational power and object-style modelling. PostgreSQL is a well-known ORDBMS:
```sql
DROP TABLE IF EXISTS manager_t, person_t CASCADE;
DROP TYPE IF EXISTS address_t CASCADE;

CREATE TYPE address_t AS (street TEXT, city TEXT);                  -- complex (composite) type
CREATE TABLE person_t  (id INT PRIMARY KEY, name TEXT, home address_t);
CREATE TABLE manager_t (team_size INT) INHERITS (person_t);         -- inheritance

INSERT INTO person_t  VALUES (1, 'Asha', ROW('MG Road','Pune'));
INSERT INTO manager_t VALUES (2, 'Mehta', ROW('Park St','Delhi'), 8);

SELECT name, (home).city AS city FROM person_t ORDER BY id;     -- parent query also sees child rows
--  name  | city
-- -------+-------
--  Asha  | Pune
--  Mehta | Delhi
```

### Core ORM concepts
| Concept | Meaning |
|---|---|
| **Entity** | a class in code (e.g. `Student`) that maps to a table; it represents a business object. The ORM turns it into a table and handles talking to the DB. |
| **Relationship** | how entities link (one-to-one, one-to-many, many-to-many) – mapped to foreign keys / join tables; keeps data consistent |
| **Persistence** | data **outlives** the program – objects are saved in the database, so they are still there after the app stops or restarts |

### How an ORM works
The ORM is a **translator** between app objects and database objects (tables, views, stored procedures).
- **Object-oriented side**: data + behaviour live in objects that developers use directly.
- **Mapping metadata** (annotations, decorators, XML or a schema file) says which class ↔ which table, which field ↔ which column. The ORM uses it to **generate SQL** and move data back and forth.

### The mapping processes
1. **Entity mapping** – class → table; **fields → columns**; **each object → one row**.
2. **Relationship mapping** – 1:1, 1:N, M:N → **foreign keys** and join tables.
3. **Data type mapping** – e.g. Java `String` → `VARCHAR`, `LocalDate` → `DATE`, `BigDecimal` → `NUMERIC`. Prevents type mismatch errors.
4. **CRUD operations** – Create, Read, Update, Delete: change an object in code and the ORM writes the `INSERT`/`SELECT`/`UPDATE`/`DELETE`.

Illustration – a JPA/Hibernate entity (Java, not run):
```java
// no-run: illustration
@Entity
@Table(name = "student")
public class Student {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;                                // → id BIGINT PRIMARY KEY

    @Column(nullable = false, length = 50)
    private String name;                            // → name VARCHAR(50) NOT NULL

    @ManyToOne
    @JoinColumn(name = "dept_id")
    private Department department;                  // → dept_id FK to department

    @ManyToMany
    @JoinTable(name = "enrollment",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id"))
    private Set<Course> courses;                    // → junction table
}

// CRUD without writing SQL
Student s = new Student("Asha", cse);
entityManager.persist(s);                           // INSERT
Student found = entityManager.find(Student.class, 1L);   // SELECT ... WHERE id = ?
found.setName("Asha R");                            // UPDATE at commit
entityManager.remove(found);                        // DELETE
```

### ORM query languages
Many ORMs give an **object-oriented query language**. Hibernate has **HQL** (JPA: JPQL) – you query **classes and fields**, not tables and columns:
```java
// no-run: HQL / JPQL illustration
List<Student> list = session.createQuery(
    "from Student s where s.department.name = :dept order by s.name", Student.class)
    .setParameter("dept", "CSE")          // parameter binding → no SQL injection
    .getResultList();
```

What the ORM sends to the database is ordinary parameterized SQL, roughly like this:
```sql
DROP TABLE IF EXISTS student, department CASCADE;
CREATE TABLE department (id BIGINT PRIMARY KEY, name TEXT);
CREATE TABLE student (id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
                      name VARCHAR(50) NOT NULL, dept_id BIGINT REFERENCES department);
INSERT INTO department VALUES (1,'CSE'), (2,'ECE');
INSERT INTO student (name, dept_id) VALUES ('Ravi',1), ('Asha',1), ('Neha',2);

PREPARE hql_query(TEXT) AS
  SELECT s.id, s.name, s.dept_id FROM student s JOIN department d ON d.id = s.dept_id
  WHERE d.name = $1 ORDER BY s.name;
EXECUTE hql_query('CSE');
--  id | name | dept_id
-- ----+------+---------
--   2 | Asha |       1
--   1 | Ravi |       1
DEALLOCATE hql_query;
```

### Benefits of ORM
- **Hides complexity** – less SQL and schema detail; focus on business logic.
- **Portability** – switching DB products needs few code changes (the ORM's "dialect" changes the SQL).
- **Code reuse** – the same code can work with several databases.
- **Easier maintenance and scaling** – schema changes and tuning can often be done without big app rewrites.

(my addition) Drawbacks to know for interviews:
- **N+1 query problem** – loading 100 students then touching `student.getDepartment()` in a loop can fire 101 queries; fix with join fetch / eager loading for that query.
- Generated SQL can be **inefficient** for complex reports – use native SQL there.
- Hidden behaviour (lazy loading, dirty checking) can surprise you.

### Why ORM matters today
Apps need flexible, efficient data handling. ORM lets developers keep the object-oriented style **and** use a relational database without hand-copying data between rows and objects. Result: **higher productivity, faster development, easier-to-maintain code**.

**One line to remember:** ORM maps classes ↔ tables, objects ↔ rows, fields ↔ columns, and writes the SQL for you.

## ===== ORM vs ODM =====
Both are layers between **application code** and the **database**. The difference is the kind of database:
- **ORM** – Object-**Relational** Mapping → relational (SQL) databases.
- **ODM** – Object-**Document** Mapping → document (NoSQL) databases such as MongoDB.

### ORM
Used with **relational databases** that have **structured data** and a **fixed schema**. It maps objects ↔ tables so you avoid writing long SQL.

Characteristics:
- **Structured data** – tables of rows and columns.
- **Defined schema** – structure is decided before data is stored (and changed with migrations).
- **SQL under the hood** – object operations become SQL.

Where it is used:
- **Enterprise applications** on MySQL, PostgreSQL, SQL Server – e-commerce, ERP, banking.
- Where **data consistency** and complex relationships matter.
- **Business-logic-heavy** apps needing advanced queries and **ACID** transactions.

Popular ORMs: **TypeORM, Sequelize, Prisma** (Node.js), **SQLAlchemy, Django ORM** (Python), **Entity Framework** (C#), **Hibernate** (Java).

Illustration – SQLAlchemy with PostgreSQL (Python, not run):
```python
# no-run: illustration
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.orm import declarative_base, Session

Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id    = Column(Integer, primary_key=True)
    name  = Column(String(50))
    email = Column(String(100), unique=True)

engine = create_engine("postgresql+psycopg://app:<password>@localhost:5432/shop")
Base.metadata.create_all(engine)              # CREATE TABLE IF NOT EXISTS users ...

with Session(engine) as session:
    session.add(User(name="Ravi", email="ravi@example.com"))   # INSERT
    session.commit()
    for u in session.query(User).all():                        # SELECT
        print(u.name, u.email)                                 # Ravi ravi@example.com
```

Illustration – the same model in Prisma (schema file, not run):
```prisma
// no-run: illustration (schema.prisma)
model User {
  id     Int     @id @default(autoincrement())
  name   String  @db.VarChar(50)
  email  String  @unique
  orders Order[]                 // one-to-many
}
model Order {
  id     Int     @id @default(autoincrement())
  amount Decimal
  user   User    @relation(fields: [userId], references: [id])
  userId Int                     // foreign key column
}
```

### ODM
Used with **NoSQL document databases**. Gives **flexible modelling** for semi-structured or changing data that must scale.

Characteristics:
- **Flexible data** – made for unstructured / semi-structured data.
- **Dynamic schema** – no fixed structure needed in advance; documents in one collection may differ.
- **Document-based** – data stored as **JSON-like documents** (BSON in MongoDB), good for **nested** data.

Where it is used:
- **Rapid prototyping** and fast-changing apps – change the shape without big migrations.
- **Large volumes / high read-write** loads – IoT, big data services, often on MongoDB.
- **Scalable apps** – social media, content management, real-time analytics.

Popular ODMs: **Mongoose** (Node.js), **MongoKit / MongoEngine** (Python), **Spring Data MongoDB** and **Morphia** (Java), **Doctrine ODM** (PHP).

Illustration – Mongoose (Node.js, not run):
```javascript
// no-run: illustration
const mongoose = require("mongoose");
await mongoose.connect("mongodb://localhost:27017/shop");

const userSchema = new mongoose.Schema({
  name:  { type: String, required: true },
  email: { type: String, unique: true },
  addresses: [{ city: String, pin: String }],   // nested array – no join table needed
});
const User = mongoose.model("User", userSchema); // collection "users"

await new User({ name: "Ravi", email: "ravi@example.com",
                 addresses: [{ city: "Pune", pin: "411001" }] }).save();
const users = await User.find();                 // db.users.find({})
users.forEach(u => console.log(u.name, u.email)); // Ravi ravi@example.com
```

### Comparison table
| Feature | ORM | ODM |
|---|---|---|
| **Primary use** | objects ↔ relational tables | objects ↔ NoSQL documents |
| **Database type** | relational: MySQL, PostgreSQL, SQL Server | document: MongoDB, CouchDB |
| **Data structure** | tables, rows, columns | flexible documents (JSON/BSON) |
| **Schema** | predefined, rigid | flexible; documents in a collection can differ |
| **Query language** | SQL | the database's own query API (e.g. MongoDB query documents) |
| **Best for** | complex relationships, strict consistency | changing models, horizontal scaling |
| **Relationships** | 1:1, 1:N, N:1, M:N via foreign keys and joins | **embedding** (nested docs, arrays) or references |
| **Example tools** | SQLAlchemy, Hibernate, Sequelize | Mongoose, Doctrine ODM, Morphia |

(my addition) Postgres can also store documents in a `JSONB` column, so a relational DB can cover some "document" needs too:
```sql
DROP TABLE IF EXISTS user_doc CASCADE;
CREATE TABLE user_doc (id INT PRIMARY KEY, doc JSONB);
INSERT INTO user_doc VALUES
 (1, '{"name":"Ravi","addresses":[{"city":"Pune"}]}'),
 (2, '{"name":"Asha","addresses":[{"city":"Delhi"},{"city":"Pune"}],"vip":true}');
SELECT doc->>'name' AS name, jsonb_array_length(doc->'addresses') AS addresses,
       COALESCE((doc->>'vip')::boolean, false) AS vip
FROM user_doc ORDER BY id;
--  name | addresses | vip
-- ------+-----------+-----
--  Ravi |         1 | f
--  Asha |         2 | t
```

**One line to remember:** ORM = objects ↔ tables (fixed schema, SQL); ODM = objects ↔ documents (flexible schema, nested data).

## ===== ODBC (Open Database Connectivity) =====
**ODBC** stands for **Open Database Connectivity**. It is an **open, standard API** for talking to databases. A program written against ODBC can work with **many different databases** – it just needs the right **driver**. For relational databases it sends SQL and gets back tables of results.

### Components of ODBC
```
 +-------------+     ODBC API     +----------------+      +-------------------+      +--------------+
 | Application | ───────────────► | Driver Manager | ───► | Driver (e.g.      | ───► | Data source  |
 | (your code) |  SQLConnect,     | loads the      |      | psqlODBC, MySQL   |      | (the actual  |
 |             |  SQLExecDirect.. | right driver   |      | ODBC, SQL Server) |      |  database)   |
 +-------------+                  +----------------+      +-------------------+      +--------------+
```
1. **Application** – calls ODBC functions and submits SQL statements.
2. **Driver Manager** – loads the correct **driver** for the application (on Windows: built in; on Linux/macOS: unixODBC or iODBC).
3. **Driver** – handles the function calls and sends the SQL to the data source, translating it to that database's form.
4. **Data source** – where the data actually lives (a database plus how to reach it). A saved data source is called a **DSN (Data Source Name)**.

### Features of ODBC
- **Error codes** – a standard way to report problems while running SQL.
- **Attributes** – functions that tell you which features and functions a driver supports.
- **Rich metadata** – functions that return information about data: tables, columns, data types, supported functions.
- **Interoperability** – one interface for many DBMSs; switching databases needs few app changes.
- **SQL syntax** – applications use standard SQL (based on **SQL-92**); the driver converts it to the dialect the database understands.
- Works with many development tools – PowerBuilder, Delphi, Visual Basic, Java (through bridges), Excel, Python, etc.

### Advantages
- **Cross-platform** – Windows, Linux, macOS.
- **Wide database support** – almost every SQL database has an ODBC driver.
- **Standardization** – one common way to access data.
- **Easy integration** – plugs into many IDEs and RAD (rapid application development) tools.
- **Flexibility** – change the database without large code changes.

### Disadvantages
- **Slower with large databases** – the extra translation layer adds overhead.
- **Not standardized on the server side** – most of the work happens on the **client**; every client needs its own drivers and DSN names, which is hard to manage across many machines.
- **Hard to build** – drivers are complicated to write and maintain.
- **Depends on the framework** – ODBC only defines the application-level API; reliability depends on the underlying request/response implementation of each driver.

### Example 1: connect from Python with pyodbc (illustration, not run)
```python
# no-run: illustration
import pyodbc

conn_str = (
    "DRIVER={PostgreSQL Unicode};"      # name of the installed ODBC driver
    "SERVER=localhost;PORT=5432;"
    "DATABASE=company;"
    "UID=report_user;PWD=<password>;"
)
conn = pyodbc.connect(conn_str)
cur = conn.cursor()
cur.execute("SELECT emp_id, name FROM employees WHERE dept = ?", "Sales")   # ? = parameter
for row in cur.fetchall():
    print(row.emp_id, row.name)
conn.close()
```

### Example 2: create a DSN
**On Windows:**
1. Open **ODBC Data Source Administrator** (Control Panel → Administrative Tools, or search "ODBC").
2. Go to the **System DSN** tab (available to all users).
3. Click **Add**, choose the driver (e.g. *PostgreSQL Unicode* or *ODBC Driver 18 for SQL Server*).
4. Enter the **data source name**, server, database, user id and password.
5. Click **Test** to check the connection, then save.

**On Linux/macOS with unixODBC** (my addition) – the same thing as config files:
```ini
; no-run: illustration – ~/.odbc.ini
[CompanyDB]
Driver     = PostgreSQL Unicode
Servername = localhost
Port       = 5432
Database   = company
```
Then the app can connect with just `DSN=CompanyDB;UID=report_user;PWD=...`.

### Example 3: run SQL through ODBC
Once connected, ordinary SQL is sent through the driver:
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id INT PRIMARY KEY, first_name VARCHAR(50),
                        last_name VARCHAR(50), email VARCHAR(100));
INSERT INTO customers VALUES (1, 'Ravi', 'Kumar', 'ravi.kumar@example.com');
SELECT * FROM customers;
--  customer_id | first_name | last_name |         email
-- -------------+------------+-----------+------------------------
--            1 | Ravi       | Kumar     | ravi.kumar@example.com
```

### ODBC vs JDBC (my addition)
| | ODBC | JDBC |
|---|---|---|
| Language | C API, usable from many languages | Java only |
| Driver | native library per DB | Java driver (`.jar`) per DB |
| Connection string | `DRIVER={...};SERVER=...;DATABASE=...` | `jdbc:postgresql://localhost:5432/company` |
| Typical users | Excel, BI tools, C/C++, Python (pyodbc) | Java / Spring apps, Hibernate |

```java
// no-run: illustration – JDBC
try (Connection c = DriverManager.getConnection(
        "jdbc:postgresql://localhost:5432/company", "report_user", System.getenv("DB_PASSWORD"));
     PreparedStatement ps = c.prepareStatement("SELECT name FROM employees WHERE dept = ?")) {
    ps.setString(1, "Sales");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) System.out.println(rs.getString("name"));
    }
}
```

**One line to remember:** ODBC = one standard API + a driver per database (Application → Driver Manager → Driver → Data source).

---

### One line to remember
Design with ER diagrams, FDs and normal forms; protect data with parameterized queries, least privilege, encryption, logs and tested backups; and connect apps through ORM/ODM layers or standard APIs like ODBC/JDBC.

## Practice questions
1. Given R(A, B, C, D, E) and F = { A → B, B → C, C → D }, use Armstrong's axioms to prove A → D and AE → BD. Is AE a candidate key?

<details><summary>Answer</summary>

```
A → D:   1. A → B (given)   2. B → C (given)   3. A → C (transitivity)
         4. C → D (given)   5. A → D (transitivity 3,4)
AE → BD: 6. A → BD          (union of A → B and A → D)
         7. AE → BDE        (augmentation of 6 with E)
         8. AE → BD         (decomposition of 7)
```
Closure: {A,E}⁺ = {A,E} → +B → +C → +D = {A,B,C,D,E} = all attributes. A⁺ = {A,B,C,D} (no E) and E⁺ = {E}, so no smaller set works: **AE is a candidate key**.
</details>

2. Classify each FD on STUDENT(roll_no, name, dept, building) where roll_no is the key and dept → building: (a) {roll_no, name} → name, (b) {roll_no, name} → {name, dept}, (c) roll_no → building, (d) roll_no → name.

<details><summary>Answer</summary>

(a) **Trivial** – name is on the left. (b) **Semi non-trivial** – name repeats, dept is new. (c) **Transitive** (roll_no → dept → building), also non-trivial. (d) **Non-trivial** (completely non-trivial; and full, because the determinant is a single attribute).
</details>

3. A login page builds `"... WHERE email = '" + email + "'"`. Explain why `' OR '1'='1` works, which SQLi type it is, and list three fixes.

<details><summary>Answer</summary>

The quote in the input ends the string literal early, so `OR '1'='1'` becomes part of the SQL; the condition is always true, so rows come back without a valid email. Because the result is shown directly it is an **in-band** attack (if the app showed nothing but behaved differently it would be **blind boolean-based**). Fixes: (1) **parameterized query / prepared statement** (`WHERE email = $1`), (2) **least-privilege** DB account, (3) **allow-list validation** of the email format and **generic error messages** (no raw DB errors). An ORM with bound parameters also helps.
</details>

4. Backups: full on Sunday 23:00, differentials every night at 23:00, log backups every hour. The disk fails Wednesday 10:20. Which backups do you restore, in what order? What is the Postgres way to do a logical backup and restore of one database?

<details><summary>Answer</summary>

Restore the **Sunday full** (`WITH NORECOVERY`), then **only the latest differential** (Tuesday 23:00, `NORECOVERY`), then **every log backup after Tuesday 23:00** in order (Wed 00:00 … 10:00), the last one `WITH RECOVERY` (plus a tail-log backup if the log disk survived). Postgres logical: `pg_dump -Fc -d db -f db.dump` to back up, then `pg_restore -C -d postgres db.dump` (or `createdb new && pg_restore -d new db.dump`); plain dumps are restored with `psql -f`.
</details>
