# Generalization, Specialization and Aggregation
> Part of **Entity Relationship (ER) Model** (GeeksforGeeks DBMS tutorial, section 2). Notes are in my own words.

When the data grows, ER diagrams become complex. Three **data abstraction** tools were added to the ER model. **Abstraction** = hiding details of a group of objects and showing only what matters.

## Generalization (bottom-up)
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

## Specialization (top-down)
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

## Inheritance
Inheritance is the key feature of both generalization and specialization. Sub-entities **reuse** the parent's properties.

| Kind | Meaning |
|---|---|
| **Attribute inheritance** | Lower-level entities get the higher-level attributes (never the other way). Example: `Bike` is a subclass of `Vehicle` and gets `reg_no`, `colour`. |
| **Relationship inheritance** | Sub-entities also take part in the parent's relationships. If `Vehicle` is *insured by* `InsuranceCo`, then `Bike` is too. |
| **Overriding inheritance** | A sub-entity can override or add its own attributes/behaviour. |
| **Participation inheritance** | Subclasses inherit the **participation constraints** (total/partial) of the parent in a relationship – only the constraint, not the relationship itself. |

Note: attributes and relationships are inherited in different ways – attributes are copied down as columns; relationships are shared links.

## Aggregation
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

## Representing aggregation in tables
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

---
← [Minimization of ER Diagrams](03-minimization-of-er-diagrams.md) | [Section overview](README.md) · [Quick view](notes.md) | [Recursive Relationships in ER Diagrams](05-recursive-relationships-in-er-diagrams.md) →
