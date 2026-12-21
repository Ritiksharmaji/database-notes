# Recursive Relationships in ER Diagrams
> Part of **Entity Relationship (ER) Model** (GeeksforGeeks DBMS tutorial, section 2). Notes are in my own words.

A **recursive (unary) relationship** happens when **one entity set takes part in a relationship more than once**, each time in a **different role**.
- In tables it is built with a **self-referencing foreign key** (a column that points to the PK of the **same** table).
- Querying it is like a **self-join**: the same table plays two roles.
- Used for **hierarchies and networks**:
  - **Org chart** – an employee is linked to another employee who is their manager.
  - **Social network** – a user is linked to other users who are friends.

## Cardinality in recursive relationships
Cardinality says how many instances can take part. In an org chart, one manager can have **many** juniors, but each junior has **at most one** manager → **1:N with itself**.

### Business rules (employee example)
- A manager supervises juniors.
- Every employee has a manager **except the top boss (CEO)**.
- Each employee has **at most one** manager.
- One employee can manage **many** employees.

### Diagram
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

### Cardinality details
| Role | Min | Max | Why |
|---|---|---|---|
| Supervisor | 0 | N | a junior-most employee manages nobody; a manager can manage many |
| Subordinate | 0 | 1 | the CEO reports to nobody; others report to one person |

### Participation
Both roles have minimum 0, so **neither side is total**. Draw it with **single lines**.

## Implementing it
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

---
← [Generalization, Specialization and Aggregation](04-generalization-specialization-and-aggregation.md) | [Section overview](README.md) · [Quick view](notes.md)
