# Combining several set operators (my addition)
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

- **INTERSECT binds tighter** than UNION and EXCEPT (like `*` before `+`).
- UNION and EXCEPT have the **same** priority and run **left to right**.
- Use **parentheses** to make the order clear.

```sql
DROP TABLE IF EXISTS a CASCADE;
DROP TABLE IF EXISTS b CASCADE;
DROP TABLE IF EXISTS c CASCADE;
CREATE TABLE a (x int); CREATE TABLE b (x int); CREATE TABLE c (x int);
INSERT INTO a VALUES (1), (2);
INSERT INTO b VALUES (2), (3);
INSERT INTO c VALUES (3), (4);

-- read as: a UNION (b INTERSECT c)  ->  {1,2} UNION {3}
SELECT x FROM a UNION SELECT x FROM b INTERSECT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  1
--  2
--  3

-- forced: (a UNION b) INTERSECT c  ->  {1,2,3} INTERSECT {3,4}
(SELECT x FROM a UNION SELECT x FROM b) INTERSECT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  3

-- left to right: (a UNION b) EXCEPT c  ->  {1,2,3} minus {3,4}
SELECT x FROM a UNION SELECT x FROM b EXCEPT SELECT x FROM c ORDER BY x;
--  x
-- ---
--  1
--  2
```

## Same thing in other databases (my addition)
| Operation | PostgreSQL | MySQL 8.0.31+ | SQL Server | Oracle |
|---|---|---|---|---|
| Union | `UNION` / `UNION ALL` | same | same | same |
| Intersect | `INTERSECT [ALL]` | `INTERSECT [ALL]` | `INTERSECT` (no ALL) | `INTERSECT` (`ALL` from 21c) |
| Difference | `EXCEPT [ALL]` | `EXCEPT [ALL]` | `EXCEPT` (no ALL) | `MINUS` (`EXCEPT` from 21c) |

See also: [SQL operators (UNION, INTERSECT, EXCEPT)](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md).

---
← [EXCEPT Operator](05-except-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Gym branch membership](07-mini-project-gym-branch-membership.md) →
