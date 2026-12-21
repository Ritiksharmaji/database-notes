# The Problem of Redundancy
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


**Redundancy** means the **same fact is stored more than once** in a database. It mostly happens when tables are **not normalized** (one table holds facts about many different things).

## Example table (not normalized)

A single table keeps student facts **and** college facts together:

| roll_no | name  | phone      | college       | college_rank | course |
|---------|-------|------------|---------------|--------------|--------|
| 201     | Asha  | 9810000001 | Lakeview Inst | 4            | BCA    |
| 202     | Ravi  | 9810000002 | Lakeview Inst | 4            | BCA    |
| 203     | Neha  | 9810000003 | Lakeview Inst | 4            | BCA    |
| 204     | Karan | 9810000004 | Lakeview Inst | 4            | BCA    |

`Lakeview Inst`, its rank `4` and the course `BCA` are repeated in every row. That repeated data is the redundancy.

## Anomalies (problems caused by redundancy)

An **anomaly** is a bad side effect when we insert, delete or update data in a badly designed table.

```
            Redundancy
                |
   +------------+-------------+
   |            |             |
Insertion    Deletion      Update
anomaly      anomaly       anomaly
```

### 1. Insertion anomaly
We **cannot add one fact** without also adding some **other, unrelated fact**.
- A new student Meera has joined, but her course is not decided yet. If `course` must be filled (part of the key, or NOT NULL), we cannot store Meera at all.
- A new college cannot be stored until at least one student joins it.
- Cause: poor design, many entities in one table.

### 2. Deletion anomaly
Deleting one fact **also deletes another fact we wanted to keep**.
- If all four students leave and we delete their rows, the fact "Lakeview Inst has rank 4" is gone too.
- Cause: students and colleges live in the same table.

### 3. Update (updation) anomaly
One fact is stored in many rows, so a change must be made **in every one of those rows**.
- If Lakeview's rank becomes 3, all four rows must change.
- It is slow and costly for big tables.
- If we miss even one row, the data becomes **inconsistent** (two different ranks for the same college).

```sql
DROP TABLE IF EXISTS student_college CASCADE;
CREATE TABLE student_college (
  roll_no      INT PRIMARY KEY,
  name         TEXT,
  college      TEXT,
  college_rank INT,
  course       TEXT
);
INSERT INTO student_college VALUES
 (201,'Asha','Lakeview Inst',4,'BCA'),
 (202,'Ravi','Lakeview Inst',4,'BCA'),
 (203,'Neha','Lakeview Inst',4,'BCA'),
 (204,'Karan','Lakeview Inst',4,'BCA');

-- Update anomaly: someone updates only one row
UPDATE student_college SET college_rank = 3 WHERE roll_no = 201;

SELECT college, college_rank, COUNT(*) AS students
FROM student_college
GROUP BY college, college_rank
ORDER BY college_rank;
-- result:
--    college     | college_rank | students
-- ---------------+--------------+----------
--  Lakeview Inst |            3 |        1
--  Lakeview Inst |            4 |        3
-- The same college now has two ranks -> inconsistent data.
```

## Problems caused by redundancy

| Problem | What it means |
|---|---|
| **Inconsistency / integrity issues** | Copies are not updated together, so the data cannot be trusted |
| **More storage** | Duplicate values waste disk space and money |
| **Update anomalies and slow operations** | One change has to be repeated in many places; more chance of error |
| **Maintenance complexity** | Keeping many copies in sync takes time and is error-prone |
| **Security and privacy risk** | More copies = more places where data can leak |
| **Usability issues** | Users don't know which copy is correct or latest |
| **Slower retrieval** | Bigger tables with repeated data make queries less efficient |

## Solution
The fix is **normalization**: split the table so each fact is stored in one place (students in one table, colleges in another).

**In short:** Redundancy = same fact stored many times. It causes insertion, deletion and update anomalies. Normalization removes it.

---

---
[Section overview](README.md) · [Quick view](notes.md) | [Introduction to Database Normalization](02-introduction-to-database-normalization.md) →
