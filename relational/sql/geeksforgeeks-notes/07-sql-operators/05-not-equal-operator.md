# NOT EQUAL Operator (<> and !=)
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

`<>` checks that two values are **different**:
- different values → **TRUE**
- equal values → **FALSE**
- either side is NULL → **NULL** (unknown), so the row is **not** returned

`!=` means the same thing. `<>` is the **ISO SQL standard** spelling, so it is the safer choice; `!=` is supported by most databases, including PostgreSQL.

## Syntax
```sql
-- no-run
SELECT * FROM table_name WHERE column_name <> value;
```

## Examples
```sql
DROP TABLE IF EXISTS coders CASCADE;
CREATE TABLE coders (name text, country text, contest_score int, rank_no int, coding_streak int);
INSERT INTO coders VALUES
 ('Asha','India',100,1,30),('Ravi','Japan',85,2,12),('Neha','India',100,1,45),
 ('Karan','Japan',70,3,5),('Meera','Nepal',85,2,20);

-- intro: everyone not from Japan
SELECT name FROM coders WHERE country <> 'Japan' ORDER BY name;
--  Asha
--  Meera
--  Neha

-- 1) != on text
SELECT name FROM coders WHERE name != 'Neha' ORDER BY name;
--  Asha, Karan, Meera, Ravi   (4 rows)

-- 2) several conditions: score not 100, rank not 3, streak at least 10
SELECT name, contest_score, rank_no, coding_streak
FROM coders
WHERE contest_score != 100 AND rank_no != 3 AND coding_streak >= 10
ORDER BY name;
--  Meera | 85 | 2 | 20
--  Ravi  | 85 | 2 | 12

-- 3) filter first, then group and count
SELECT rank_no, COUNT(*) AS coders
FROM coders
WHERE contest_score != 100
GROUP BY rank_no
ORDER BY rank_no;
--  2 | 2
--  3 | 1

-- comparing with NULL gives NULL, not TRUE
SELECT (5 <> NULL) IS NULL AS is_unknown;
--  t
```

**In short:** use `<>`; remember that `<>` never matches NULL.

---
← [NOT Operator](04-not-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [IS NULL Operator](06-is-null-operator.md) →
