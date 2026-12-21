# Entity Relationship (ER) Model
> Source topics: GeeksforGeeks DBMS tutorial, section 2. Notes are in my own words.

## ===== Introduction of ER Model =====
The **Entity-Relationship (ER) model** is a **conceptual design model**. It describes the **logical structure** of a database before we build any tables.

It talks about three things:

| Term | Meaning | Example (college database) |
|---|---|---|
| **Entity** | A thing we want to store data about | Student, Course, Hostel |
| **Attribute** | A property that describes an entity | RollNo, CourseTitle, StudentEmail |
| **Relationship** | A link between entities | Student **joins** Course |

The picture form of the ER model is called an **ER Diagram (ERD)**.

### ER model in the database design process
1. **Collect requirements** – talk to the future users, find out what data they need and what they will do with it.
2. **Conceptual (logical) design** – draw the ER diagram. This is where the ER model is used. It is the most popular way to show a conceptual design.
3. **Physical and external design** – decide indexes, storage (physical), and views for different users (external).

### Why use ER diagrams
- They **convert easily into tables** (relations).
- They model **real-world objects**, so they feel natural.
- You do **not need to know any particular DBMS** to read or draw one.
- A picture makes complex data and links **easier to understand**.

### Symbols used in ER diagrams
```
 +---------+        +=========+        (  attr  )      ( _key_ )
 | Entity  |        || Weak  ||         oval             underlined oval
 +---------+        +=========+         = attribute      = key attribute
 rectangle          double rectangle
 = strong entity    = weak entity

 ((  phone  ))      ( - age - )         < rel >          << rel >>
 double oval        dashed oval         diamond          double diamond
 = multivalued      = derived           = relationship   = identifying relationship

 ======  double line = total participation      ------ single line = partial participation
```

### Entity
An **entity** is a real-world object, idea or thing whose data we keep.
- Real objects: Person, Bike, Employee
- Ideas / concepts: Course, Exam, Booking
- Things: Product, Invoice, Laptop

Entities are the **building blocks**. In a relational database, an entity type becomes a **table**.
- **Entity type** = the definition / structure (for example `Student` with RollNo, Name ...).
- **Entity instance** = one actual student, for example "Asha, roll 101".

#### Types of entity
**1. Strong entity**
- Has its own **key attribute**, so each instance can be found without help from another entity.
- Has a primary key. Drawn as a **single rectangle**.

**2. Weak entity**
- Can **not** be uniquely identified by its own attributes. It depends on a strong entity called the **identifying (owner) entity**.
- Drawn as a **double rectangle**.
- Its participation is **always total** (every weak instance must belong to some owner).
- The link to the owner is an **identifying relationship**, drawn as a **double diamond**.
- Example: an employee's **Dependents** (child, spouse, parent). A dependent record has no meaning without the employee, so `Dependent` is weak and `Employee` is strong.

```
+-----------+          /\\          +=============+
| Employee  |=========<<Has>>=======||  Dependent ||
+-----------+          \\/          +=============+
   (_EmpId_)                           (_DepName_)   <- partial key (dashed underline in books)
```

#### Entity set
- An **entity set** is the collection of all entities of one type at a given time (for example, all students in the college right now).
- An ER diagram shows **entity types and structure**, not the actual rows. One entity is like **one row** of a table, and rows are not drawn.
- Terminology note: some books use "entity set" for both the type and the collection. Here: **entity type = definition**, **entity set = collection**.

### Attributes
**Attributes** are the properties of an entity type. Drawn as **ovals**.
Example: `Student` has RollNo, Name, DOB, Age, Address, PhoneNo.

#### Types of attributes
| Type | Meaning | Example | Symbol |
|---|---|---|---|
| **Key attribute** | Uniquely identifies each entity | RollNo | underlined oval |
| **Composite attribute** | Made of smaller attributes | Address = Street + City + State + Country | oval with child ovals |
| **Multivalued attribute** | Can have many values for one entity | PhoneNo (Ravi has 2 phones) | double oval |
| **Derived attribute** | Calculated from other attributes | Age (from DOB) | dashed oval |

Full Student example with all attribute types:
```
                 (_RollNo_)      ( Name )
                        \          /
   (( PhoneNo ))------ +-----------+ ------( DOB )
                       |  Student  |
    ( - Age - )------- +-----------+
                             |
                        ( Address )
                       /   |    |    \
               (Street) (City) (State) (Country)
```

### Relationship type and relationship set
- A **relationship type** is an association between entity types. Example: `Student` **Joins** `Course`.
- Drawn as a **diamond** joined to the entities with lines.
- A **relationship set** is the collection of all relationships of one type. Example: {Asha–DBMS, Ravi–DBMS, Neha–Java}.

```
   Student set        Joins set         Course set
   Asha  ----------- r1 ------------- DBMS
   Ravi  ----------- r2 ------------/
   Neha  ----------- r3 ------------- Java
```

### Degree of a relationship set
Degree = **number of entity sets** taking part.

| Degree | Name | Example |
|---|---|---|
| 1 | **Unary (recursive)** | Employee *mentors* Employee |
| 2 | **Binary** | Student *joins* Course |
| 3 | **Ternary** | Teacher *teaches* Subject *in* Classroom |
| n | **N-ary** | n entity sets in one relationship |

(Recursive relationships have their own topic below.)

### Cardinality
**Cardinality** = the **maximum** number of times an entity can take part in a relationship.

| Cardinality | Meaning | Example |
|---|---|---|
| **1 : 1** | each entity on both sides appears at most once | one citizen – one Aadhaar card |
| **1 : M** | one entity on the left links to many on the right | one department – many teachers |
| **M : 1** | many on the left link to one on the right | many orders – placed by one customer (each order has only one customer) |
| **M : N** | both sides can appear many times | employees work on many projects, a project has many employees |

```
 1:1                1:M                 M:1                 M:N
 a1 --- b1          a1 --- b1           a1 ---\             a1 --- b1
 a2 --- b2             \-- b2           a2 ----- b1         a1 --- b2
 a3 --- b3          a2 --- b3           a3 --- b2           a2 --- b1
```

### Participation constraints
Tells whether **every** entity of a set must take part.
1. **Total participation** – every entity must take part. Drawn with a **double line**. Example: every student must join at least one course.
2. **Partial participation** – some entities may not take part. Single line. Example: a new course may have no students yet.

```
 +---------+          /\         +--------+
 | Student |=========<Joins>-----| Course |
 +---------+          \/         +--------+
  total (double line)        partial (single line)

 Asha -- DBMS
 Ravi -- Java
 Neha -- DBMS
          Python   <- no student joined yet, allowed because Course is partial
```

### How to draw an ER diagram
1. **Find the entities** – draw rectangles, name them.
2. **Find the relationships** – draw diamonds between entities. Do **not** connect one relationship directly to another relationship.
3. **Add attributes** – ovals attached to their entity.
4. **Mark primary keys** – underline them.
5. **Remove redundancy** – delete repeated or unneeded entities/relationships.
6. **Review** – check that the diagram clearly shows what you mean.

**In short:** ER model = entities (rectangles) + attributes (ovals) + relationships (diamonds), plus cardinality and participation rules.

## ===== Enhanced ER (EER) Model =====
As data becomes more complex, the basic ER model is not enough. The **Enhanced ER (EER) model** adds extra ideas on top of it:
- **Supertypes and subtypes** – general entity and its special versions.
- **Generalization and specialization** – grouping entities by common or special attributes.
- **Inheritance** – subtypes get the attributes and relationships of their supertype.
- **Aggregation** – treating a relationship plus its entities as one higher-level entity.

### Quick recap: the basic ER model
The ER model is an abstract picture of the database. It defines:
- which **entities** exist,
- which **attributes** each entity has,
- which **relationships** connect them.

### Superclass and subclass
- **Superclass** – a higher-level entity set that holds the **common** attributes.
- **Subclass** – a lower-level entity set that **inherits** from the superclass and adds its **own** attributes/relationships.
- Example: `Vehicle` is a superclass; `Car`, `Bus`, `Bike` are subclasses.

### Generalization and specialization (in EER)
- These are object-oriented-style additions to the classic ER model.
- They are shown as **IS-A** relationships: *Driver IS-A Employee*, *Tablet IS-A Device*.
- Example: `Staff` (superclass) with subclasses `Clerk`, `Driver`, `Engineer`. Each subclass is a subset of Staff.
  - Staff 501 (Karan) is a Clerk with typing speed 55.
  - Staff 507 (Neha) is an Engineer with branch "Civil".
  - Karan as a Clerk has **all** Staff attributes (staff_no, name, salary) **plus** typing_speed.

```
                 +---------+
                 |  Staff  |  staff_no, name, salary
                 +---------+
                      |
                     (d)        d = disjoint, o = overlapping
               /      |      \
        +-------+ +--------+ +----------+
        | Clerk | | Driver | | Engineer |
        +-------+ +--------+ +----------+
      typing_speed licence_no   branch
```

#### Constraints on subclasses
**A. Total vs partial**
| Constraint | Meaning | Example |
|---|---|---|
| **Total** | every superclass entity is in **at least one** subclass | every staff member is either *Permanent* or *Contract* |
| **Partial** | some superclass entities are in **no** subclass | a Staff member may be neither Clerk, Driver nor Engineer (e.g., a peon) |

**B. Disjoint vs overlapping**
| Constraint | Meaning | Example |
|---|---|---|
| **Disjoint** | an entity can be in **only one** subclass | a staff member is Permanent **or** Contract, not both |
| **Overlapping** | an entity can be in **several** subclasses | a Person can be both Student and Employee |

Both the job-type split (Clerk/Driver/Engineer) and pay-type split (Permanent/Contract) above are **disjoint**.

### Category or union type
- A **category (union type)** is a subclass made from **two or more superclasses** that may not be related to each other.
- A member belongs to **one** of those superclasses at a time.
- Examples:
  - `LibraryMember` = union of `Teacher`, `Student`, `NonTeachingStaff`. Each member is exactly one of these.
  - `AccountHolder` (of a bank) = union of `Person` and `Company`.
  - `RegisteredVehicle` (at the transport office) = union of `Car` and `Truck`.
- Point of confusion: normally `Vehicle` is the superclass of `Car` and `Truck` (inheritance, downward). In a **union**, `Car` and `Truck` are the superclasses and `RegisteredVehicle` is the category built from them; Car and Truck keep their own separate attributes.

```
 +--------+   +-------+
 | Person |   |Company|
 +--------+   +-------+
       \         /
          ( U )          U = union
            |
     +---------------+
     | AccountHolder |
     +---------------+
```

### Attribute and relationship inheritance
- A subclass inherits **all attributes and relationships** of its superclass.
- Benefit: **reuse** and **consistency** – common attributes are defined only once.
- **Multiple inheritance**: a subclass can have several superclasses; its attributes are the **union** of all their attributes.
- Example: `Staff` has name and staff_no; `Manager` and `Engineer` get both automatically, plus their own (Manager: department, Engineer: project).

**In short:** EER = ER + superclass/subclass, IS-A, constraints (total/partial, disjoint/overlap), union types and inheritance.

## ===== Minimization of ER Diagrams =====
**Minimization** means turning an ER diagram into the **smallest set of tables** with **no redundancy**.

Why: too many tables make the design hard to read and manage. A minimized design gives:
- better readability and understanding,
- cheaper storage and easier maintenance,
- faster queries (fewer joins).

### Cardinality (recap)
Four kinds: **1:1**, **1:N**, **N:1** (reverse of 1:N), **M:N**.

### One-to-one (1:1)
**Case A – total participation on both sides**
- Each entity on each side is linked to exactly one on the other side. Example: each `Student` gets exactly one `LockerAllot`, each locker allotment belongs to exactly one student.
- Merge E1 + R + E2 into **one table**. No NULLs, no repetition.
- **Tables needed: 1**

**Case B – total participation on one side**
- Every E1 entity is linked to an E2 entity, but some E2 entities are not linked.
- Merge into one table using **E2's primary key** (it is never NULL); E1's columns may be NULL for some E2 rows.
- **Tables needed: 1**

**Case C – partial on both sides**
- Merging all three would create NULLs on both sides.
- Instead, put R (the foreign key) into **either** E1 or E2.
- **Tables needed: 2**

### One-to-many / many-to-one (1:N)
Example (my own data): each student is in **one** club, a club has many students.
```
Student(SID, Name)        Club(CID, ClubName)        Member(SID, CID)
```
- In `Member`, CID repeats (many students per club) but SID does not. So `Member`'s key is **SID**. (SID, CID) is unique too, but not minimal.
- Since `Member` and `Student` have the same key (SID), merge them:
```
Student_Member(SID, Name, CID)      Club(CID, ClubName)
```
- **Tables needed: 2** – fold the relationship into the **"many" side**.

### Many-to-many (M:N)
Example: a student can join many clubs, a club has many students.
- `Member`'s key is now **(SID, CID)** – both columns repeat on their own.
- Merging `Member` into Student or Club would repeat data, so it stays separate.
- **Tables needed: 3**

### Summary
| Case | Min tables | Why |
|---|---|---|
| 1:1, total both sides | 1 | full match, merge is safe |
| 1:1, total one side | 1 | merge, key = PK of the total-side partner (E2) |
| 1:1, partial both sides | 2 | merging all creates NULLs; put FK in one entity |
| 1:N or N:1 | 2 | merge relationship into the "many" side |
| M:N | 3 | relationship table can't be merged |

```sql
-- 1:N minimized: relationship folded into the "many" side (2 tables)
DROP TABLE IF EXISTS student_member CASCADE;
DROP TABLE IF EXISTS club CASCADE;
CREATE TABLE club (
  cid       INT PRIMARY KEY,
  club_name VARCHAR(30) NOT NULL
);
CREATE TABLE student_member (
  sid  INT PRIMARY KEY,
  name VARCHAR(30) NOT NULL,
  cid  INT REFERENCES club(cid)       -- the old "Member" relationship
);
INSERT INTO club VALUES (1, 'Coding'), (2, 'Music');
INSERT INTO student_member VALUES (101, 'Asha', 1), (102, 'Ravi', 1), (103, 'Neha', 2);

SELECT c.club_name, COUNT(*) AS members
FROM student_member s JOIN club c ON c.cid = s.cid
GROUP BY c.club_name ORDER BY c.club_name;
-- club_name | members
-- Coding    |       2
-- Music     |       1
```

```sql
-- M:N needs 3 tables: the junction table keeps (sid, cid) as its key
DROP TABLE IF EXISTS member CASCADE;
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS club CASCADE;
CREATE TABLE student (sid INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE club    (cid INT PRIMARY KEY, club_name VARCHAR(30));
CREATE TABLE member (
  sid INT REFERENCES student(sid),
  cid INT REFERENCES club(cid),
  PRIMARY KEY (sid, cid)
);
INSERT INTO student VALUES (101, 'Asha'), (102, 'Ravi');
INSERT INTO club VALUES (1, 'Coding'), (2, 'Music');
INSERT INTO member VALUES (101, 1), (101, 2), (102, 1);

SELECT s.name, STRING_AGG(c.club_name, ', ' ORDER BY c.club_name) AS clubs
FROM member m
JOIN student s ON s.sid = m.sid
JOIN club c ON c.cid = m.cid
GROUP BY s.name ORDER BY s.name;
-- name | clubs
-- Asha | Coding, Music
-- Ravi | Coding
```

**One line to remember:** 1:1 → 1 table (or 2 if partial both sides), 1:N → 2 tables, M:N → 3 tables.

## ===== Generalization, Specialization and Aggregation =====
When the data grows, ER diagrams become complex. Three **data abstraction** tools were added to the ER model. **Abstraction** = hiding details of a group of objects and showing only what matters.

### Generalization (bottom-up)
- Take **common** properties from several entities and create a **higher-level** entity.
- Approach: **bottom-up** (small → general).
- Condition: the entities must share some attributes.
- Example: `Teacher` and `Student` both have name and address → generalize into `Person(name, address)`. `Student` keeps its special attribute `fee`, `Teacher` keeps `salary`.

```
        +--------+
        | Person |  name, address
        +--------+
            ^          (arrow up = generalization, built from below)
        /       \
 +---------+  +---------+
 | Student |  | Teacher |
 +---------+  +---------+
    fee          salary
```

### Specialization (top-down)
- Split **one** entity into **sub-entities** based on their special features.
- Approach: **top-down** (general → small).
- Example: in an HR system, `Employee(emp_name, emp_salary)` is split into `Designer` and `Tester`. `Tester` gets an extra attribute `test_type` (manual / automation).

```
        +----------+
        | Employee |  emp_name, emp_salary
        +----------+
            |          (split downwards = specialization)
        /       \
 +----------+ +--------+
 | Designer | | Tester |  test_type
 +----------+ +--------+
```

| | Generalization | Specialization |
|---|---|---|
| Direction | bottom-up | top-down |
| Starts from | many specific entities | one general entity |
| Result | one higher-level entity | several lower-level entities |

### Inheritance
Inheritance is the key feature of both generalization and specialization. Sub-entities **reuse** the parent's properties.

| Kind | Meaning |
|---|---|
| **Attribute inheritance** | Lower-level entities get the higher-level attributes (never the other way). Example: `Bike` is a subclass of `Vehicle` and gets `reg_no`, `colour`. |
| **Relationship inheritance** | Sub-entities also take part in the parent's relationships. If `Vehicle` is *insured by* `InsuranceCo`, then `Bike` is too. |
| **Overriding inheritance** | A sub-entity can override or add its own attributes/behaviour. |
| **Participation inheritance** | Subclasses inherit the **participation constraints** (total/partial) of the parent in a relationship – only the constraint, not the relationship itself. |

Note: attributes and relationships are inherited in different ways – attributes are copied down as columns; relationships are shared links.

### Aggregation
- Problem: an ER diagram **cannot connect a relationship to another relationship** (or a relationship to an entity) directly.
- Fix: **group a relationship and its entities into one higher-level entity**, then use that box in a new relationship.
- Aggregation treats a **relationship as an entity set**.
- Example: a `Teacher` **guides** a `Project`. For that guiding work, the pair needs a `Lab`. We aggregate `Guides(Teacher, Project)` into one box and connect it to `Lab` with a relationship `Uses`.

```
 +===========================================+
 |  +---------+      /\       +---------+    |
 |  | Teacher |-----<Guides>---| Project |   |
 |  +---------+      \/       +---------+    |
 +===========================================+
                      |
                     /\
                    <Uses>
                     \/
                      |
                  +-------+
                  |  Lab  |
                  +-------+
```

### Representing aggregation in tables
1. **Aggregated relationship table** – treat the relationship as an entity set: include the PKs of its entities + its own descriptive attributes.
2. **Higher-level relationship table** – include the PK of the aggregated table + the PK of the other entity + any extra attributes.

```sql
-- Aggregation: Guides(teacher, project) is used as an entity in Uses(..., lab)
DROP TABLE IF EXISTS uses CASCADE;
DROP TABLE IF EXISTS guides CASCADE;
DROP TABLE IF EXISTS teacher CASCADE;
DROP TABLE IF EXISTS project CASCADE;
DROP TABLE IF EXISTS lab CASCADE;
CREATE TABLE teacher (tid INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE project (pid INT PRIMARY KEY, title VARCHAR(40));
CREATE TABLE lab     (lab_id INT PRIMARY KEY, lab_name VARCHAR(30));

-- step 1: aggregated relationship = PKs of its entities + own attributes
CREATE TABLE guides (
  tid        INT REFERENCES teacher(tid),
  pid        INT REFERENCES project(pid),
  start_date DATE,
  PRIMARY KEY (tid, pid)
);
-- step 2: higher-level relationship = PK of aggregate + PK of Lab + own attributes
CREATE TABLE uses (
  tid    INT,
  pid    INT,
  lab_id INT REFERENCES lab(lab_id),
  hours_per_week INT,
  PRIMARY KEY (tid, pid, lab_id),
  FOREIGN KEY (tid, pid) REFERENCES guides(tid, pid)
);
INSERT INTO teacher VALUES (1, 'Karan');
INSERT INTO project VALUES (10, 'Library App');
INSERT INTO lab VALUES (7, 'AI Lab');
INSERT INTO guides VALUES (1, 10, '2026-07-01');
INSERT INTO uses VALUES (1, 10, 7, 6);

SELECT t.name, p.title, l.lab_name, u.hours_per_week
FROM uses u
JOIN guides g  ON g.tid = u.tid AND g.pid = u.pid
JOIN teacher t ON t.tid = g.tid
JOIN project p ON p.pid = g.pid
JOIN lab l     ON l.lab_id = u.lab_id;
-- name  | title       | lab_name | hours_per_week
-- Karan | Library App | AI Lab   |              6
```

**One line to remember:** Generalization = bottom-up merge, Specialization = top-down split, Aggregation = a relationship treated as an entity.

## ===== Recursive Relationships in ER Diagrams =====
A **recursive (unary) relationship** happens when **one entity set takes part in a relationship more than once**, each time in a **different role**.
- In tables it is built with a **self-referencing foreign key** (a column that points to the PK of the **same** table).
- Querying it is like a **self-join**: the same table plays two roles.
- Used for **hierarchies and networks**:
  - **Org chart** – an employee is linked to another employee who is their manager.
  - **Social network** – a user is linked to other users who are friends.

### Cardinality in recursive relationships
Cardinality says how many instances can take part. In an org chart, one manager can have **many** juniors, but each junior has **at most one** manager → **1:N with itself**.

#### Business rules (employee example)
- A manager supervises juniors.
- Every employee has a manager **except the top boss (CEO)**.
- Each employee has **at most one** manager.
- One employee can manage **many** employees.

#### Diagram
```
             +----------+
      +------| Employee |------+
      |      +----------+      |
  Supervisor (0..N)      Subordinate (0..1)
      |                        |
      +-------< ReportsTo >----+
```
- **ReportsTo** is the recursive relationship.
- **Role names**: Supervisor and Subordinate – the same entity plays both.
- **Degree = 1** (unary), because only one entity set is involved even though it appears twice.

#### Cardinality details
| Role | Min | Max | Why |
|---|---|---|---|
| Supervisor | 0 | N | a junior-most employee manages nobody; a manager can manage many |
| Subordinate | 0 | 1 | the CEO reports to nobody; others report to one person |

#### Participation
Both roles have minimum 0, so **neither side is total**. Draw it with **single lines**.

### Implementing it
Store each employee's manager id **in the employee's own row**:
```
Employee(emp_no, first_name, last_name, dob, manager_no)   -- manager_no → Employee.emp_no
```

```sql
-- Recursive 1:N relationship with a self-referencing foreign key
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
  id         INT PRIMARY KEY,
  name       VARCHAR(30) NOT NULL,
  manager_id INT REFERENCES employee(id)   -- points to the same table
);
INSERT INTO employee VALUES
  (1, 'Asha',  NULL),   -- CEO: no manager
  (2, 'Ravi',  1),
  (3, 'Neha',  1),
  (4, 'Karan', 2);

-- self-join: show each employee with their manager
SELECT e.name AS employee, m.name AS manager
FROM employee e LEFT JOIN employee m ON m.id = e.manager_id
ORDER BY e.id;
-- employee | manager
-- Asha     |
-- Ravi     | Asha
-- Neha     | Asha
-- Karan    | Ravi
```

```sql
-- (my addition) walk the whole chain under the CEO with a recursive CTE
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
  id INT PRIMARY KEY, name VARCHAR(30), manager_id INT REFERENCES employee(id)
);
INSERT INTO employee VALUES (1,'Asha',NULL),(2,'Ravi',1),(3,'Neha',1),(4,'Karan',2);

WITH RECURSIVE chain AS (
  SELECT id, name, 0 AS level FROM employee WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, c.level + 1
  FROM employee e JOIN chain c ON e.manager_id = c.id
)
SELECT name, level FROM chain ORDER BY level, id;
-- name  | level
-- Asha  |     0
-- Ravi  |     1
-- Neha  |     1
-- Karan |     2
```

**In short:** recursive relationship = one entity, two roles, one self-referencing FK; the top of the hierarchy has NULL.

### One line to remember
**ER = entities + attributes + relationships (with cardinality and participation); EER adds subclass/superclass, union types and inheritance; generalization goes up, specialization goes down, aggregation wraps a relationship; minimize to 1/2/3 tables by cardinality; recursive = self-referencing FK.**

## Practice questions

**Q1.** A `Room` entity can only be identified together with the `Hostel` it belongs to (room 12 exists in many hostels). What kind of entity is `Room`, and how is it drawn?
<details><summary>Answer</summary>

`Room` is a **weak entity** (double rectangle). `Hostel` is its identifying (strong) entity, the link is an **identifying relationship** (double diamond), and Room's participation is **total**. Its key = Hostel's PK + Room's partial key (room_no).
</details>

**Q2.** How many tables are needed minimum for: (a) 1:1 with partial participation on both sides, (b) 1:N, (c) M:N?
<details><summary>Answer</summary>

(a) **2**, (b) **2**, (c) **3**.
</details>

**Q3.** Every `Account` is either a `Savings` or a `Current` account, never both. Name the two constraints.
<details><summary>Answer</summary>

**Total** (every account is in some subclass) and **disjoint** (only one subclass).
</details>

**Q4.** In the ReportsTo relationship on Employee, what is the degree, and why is the subordinate's maximum 1?
<details><summary>Answer</summary>

Degree is **1** (unary) – only one entity set. The subordinate maximum is 1 because each employee has **at most one** manager (the CEO has zero).
</details>
