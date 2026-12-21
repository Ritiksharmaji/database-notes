# UNION ALL
> Part of **Set Operators** (GeeksforGeeks PostgreSQL tutorial, section 5). Notes are in my own words.

**UNION ALL** stacks the results **without** removing duplicates. It is also **faster**, because Postgres does not need to sort or hash the rows to find duplicates (my addition).

```sql
DROP TABLE IF EXISTS section_a CASCADE;
DROP TABLE IF EXISTS section_b CASCADE;
CREATE TABLE section_a (student_id int PRIMARY KEY, student_name text);
CREATE TABLE section_b (student_id int PRIMARY KEY, student_name text);
INSERT INTO section_a VALUES (101, 'Asha'), (102, 'Ravi'), (103, 'Neha');
INSERT INTO section_b VALUES (103, 'Neha'), (104, 'Karan'), (105, 'Diya');

SELECT student_id, student_name FROM section_a
UNION ALL
SELECT student_id, student_name FROM section_b;
--  student_id | student_name
-- ------------+--------------
--         101 | Asha
--         102 | Ravi
--         103 | Neha
--         103 | Neha
--         104 | Karan
--         105 | Diya

-- counting heads across both sections: UNION ALL is the right choice
SELECT student_name, COUNT(*) AS sections
FROM (
  SELECT student_name FROM section_a
  UNION ALL
  SELECT student_name FROM section_b
) AS everyone
GROUP BY student_name
HAVING COUNT(*) > 1;
--  student_name | sections
-- --------------+----------
--  Neha         |        2
```

| | UNION | UNION ALL |
|---|---|---|
| Duplicates | removed | kept |
| Speed | slower (extra sort/hash step) | faster |
| Use when | you need a distinct list | you know there are no duplicates, or you want to count them |

One line to remember: use UNION ALL by default and UNION only when you really need duplicates removed.

---
← [UNION Operator](02-union-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [INTERSECT Operator](04-intersect-operator.md) →
