# Mini project: Gym branch membership
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

A gym has two branches (east and west) and a list of people who took a free trial. Some members are registered at both branches. We use only set operators to answer the manager's questions.

```
members_east          members_west          trial_users
+-------+--------+    +-------+--------+    +-------+
| name  | plan   |    | name  | plan   |    | name  |
+-------+--------+    +-------+--------+    +-------+
| Asha  | Gold   |    | Neha  | Gold   |    | Ravi  |
| Ravi  | Silver |    | Karan | Silver |    | Om    |
| Neha  | Gold   |    | Diya  | Basic  |    | Meera |
| Karan | Basic  |    | Om    | Gold   |    +-------+
+-------+--------+    +-------+--------+
```

```sql
DROP TABLE IF EXISTS members_east CASCADE;
DROP TABLE IF EXISTS members_west CASCADE;
DROP TABLE IF EXISTS trial_users CASCADE;
CREATE TABLE members_east (name text, plan text);
CREATE TABLE members_west (name text, plan text);
CREATE TABLE trial_users  (name text);
INSERT INTO members_east VALUES ('Asha', 'Gold'), ('Ravi', 'Silver'), ('Neha', 'Gold'), ('Karan', 'Basic');
INSERT INTO members_west VALUES ('Neha', 'Gold'), ('Karan', 'Silver'), ('Diya', 'Basic'), ('Om', 'Gold');
INSERT INTO trial_users  VALUES ('Ravi'), ('Om'), ('Meera');

-- Q1. Every distinct member name across both branches
SELECT name FROM members_east
UNION
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Asha
--  Diya
--  Karan
--  Neha
--  Om
--  Ravi

-- Q2. People registered at both branches
SELECT name FROM members_east
INTERSECT
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Karan
--  Neha

-- Q3. Same person AND same plan at both branches (compares two columns)
SELECT name, plan FROM members_east
INTERSECT
SELECT name, plan FROM members_west;
--  name | plan
-- ------+------
--  Neha | Gold

-- Q4. Members of the east branch only
SELECT name FROM members_east
EXCEPT
SELECT name FROM members_west
ORDER BY name;
--  name
-- ------
--  Asha
--  Ravi

-- Q5. Members of exactly one branch (symmetric difference)
(SELECT name FROM members_east EXCEPT SELECT name FROM members_west)
UNION
(SELECT name FROM members_west EXCEPT SELECT name FROM members_east)
ORDER BY name;
--  name
-- ------
--  Asha
--  Diya
--  Om
--  Ravi

-- Q6. Memberships per plan across both branches (UNION ALL keeps Neha's two Gold rows)
SELECT plan, COUNT(*) AS memberships
FROM (
  SELECT plan FROM members_east
  UNION ALL
  SELECT plan FROM members_west
) AS all_memberships
GROUP BY plan
ORDER BY memberships DESC, plan;
--   plan  | memberships
-- --------+-------------
--  Gold   |           4
--  Basic  |           2
--  Silver |           2

-- Q7. Trial users who never became members anywhere (parentheses matter!)
SELECT name FROM trial_users
EXCEPT
(SELECT name FROM members_east UNION SELECT name FROM members_west);
--  name
-- -------
--  Meera

-- Q8. Without parentheses it reads left to right: (trial EXCEPT east) UNION west - a different question
SELECT name FROM trial_users
EXCEPT
SELECT name FROM members_east
UNION
SELECT name FROM members_west
ORDER BY name;
--  name
-- -------
--  Diya
--  Karan
--  Meera
--  Neha
--  Om
```

What the manager learns:
- 6 different people are members; 2 of them (Karan, Neha) use both branches, but only Neha has the same plan at both.
- Gold is the most popular plan.
- Only Meera took a trial and did not join, so she is the one to call back.

## One line to remember
UNION (ALL) stacks results, INTERSECT keeps the overlap, EXCEPT keeps what only the first query has; all need the same column count and compatible types, and ORDER BY goes once at the end.

---
← [Combining several set operators (my addition)](06-combining-several-set-operators.md) | [Section overview](README.md) · [Quick view](notes.md)
