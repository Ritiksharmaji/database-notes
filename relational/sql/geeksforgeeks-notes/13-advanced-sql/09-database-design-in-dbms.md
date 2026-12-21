# Database Design in DBMS
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

**Database design** is the planned set of steps that turns "what the business needs to remember" into a working, well-organised database. The aim is data that is **correct, consistent, fast to search and easy to use**.

Goals of good design:
- Keep data **consistent** and **correct (integrity)**.
- Keep **redundancy** (duplicate data) **low**.
- Make searching fast with **indexes**.
- Protect data with **constraints** and access rules (security).

## Key terms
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

## Database design lifecycle
```
 1. Requirement analysis  →  2. Logical design  →  3. Physical design  →  4. Load data & test
    (what to store,           (ER model,            (tables, types,         (insert data, check
     which rules)              keys, normalize)      constraints, indexes)   constraints, connect app)
```
1. **Requirement analysis** – talk to users, list what data is needed, and find the **integrity rules** (e.g. "every order has a customer", "price > 0").
2. **Logical data model design** – a high-level design that does **not** care about storage: entities, attributes, keys, relationships, constraints. Tools: **ER modeling** and **normalization**.
3. **Physical data model design** – build the logical model in a real DBMS: create tables and columns with data types, keys, foreign keys, indexes and storage settings.
4. **Data insertion and testing** – load data, test that constraints work, fix any gaps, and connect the application.

## Logical data model design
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

## Physical design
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

---
← [Rules of Inference for Functional Dependencies (Armstrong's Axioms)](08-rules-of-inference-for-functional-dependencies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Denormalization (recap)](10-denormalization.md) →
