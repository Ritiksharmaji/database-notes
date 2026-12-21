# Minimization of ER Diagrams
> Part of **Entity Relationship (ER) Model** (GeeksforGeeks DBMS tutorial, section 2). Notes are in my own words.

**Minimization** means turning an ER diagram into the **smallest set of tables** with **no redundancy**.

Why: too many tables make the design hard to read and manage. A minimized design gives:
- better readability and understanding,
- cheaper storage and easier maintenance,
- faster queries (fewer joins).

## Cardinality (recap)
Four kinds: **1:1**, **1:N**, **N:1** (reverse of 1:N), **M:N**.

## One-to-one (1:1)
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

## One-to-many / many-to-one (1:N)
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

## Many-to-many (M:N)
Example: a student can join many clubs, a club has many students.
- `Member`'s key is now **(SID, CID)** – both columns repeat on their own.
- Merging `Member` into Student or Club would repeat data, so it stays separate.
- **Tables needed: 3**

## Summary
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

---
← [Enhanced ER (EER) Model](02-enhanced-er-model.md) | [Section overview](README.md) · [Quick view](notes.md) | [Generalization, Specialization and Aggregation](04-generalization-specialization-and-aggregation.md) →
