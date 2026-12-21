# Mini project: exam result processor
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

A coaching centre stores marks. We use **SQL conditionals** to build a report, and a **PL/pgSQL function with loops** to award scholarships — practising everything in this section.

```
 students                       marks
 +------------+------+          +------------+---------+-------+
 | student_id | name |--1---N---| student_id | subject | score |   score NULL = absent
 +------------+------+          +------------+---------+-------+   score stored as TEXT
                                                                   in an old import table
```

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS old_import CASCADE;
DROP FUNCTION IF EXISTS award_scholarships(INT);

CREATE TABLE students (student_id INT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE marks (
    student_id INT REFERENCES students,
    subject    TEXT,
    score      INT,                 -- NULL = absent
    PRIMARY KEY (student_id, subject)
);
CREATE TABLE old_import (student_id INT, subject TEXT, score_text TEXT);

INSERT INTO students VALUES
 (1, 'Asha', 'Pune'), (2, 'Ravi', NULL), (3, 'Neha', 'Indore'),
 (4, 'Karan', 'Delhi'), (5, 'Meera', NULL);
INSERT INTO marks VALUES
 (1, 'Maths', 92), (1, 'Science', 85),
 (2, 'Maths', 38), (2, 'Science', NULL),
 (3, 'Maths', 74), (3, 'Science', 81),
 (4, 'Maths', 55), (4, 'Science', 47),
 (5, 'Maths', 0),  (5, 'Science', 66);
INSERT INTO old_import VALUES (4, 'English', '68'), (5, 'English', ''), (1, 'English', '90');

-- Q1. Grade every mark with CASE; COALESCE shows absentees clearly.
SELECT s.name, m.subject,
       COALESCE(m.score::text, 'absent') AS score,
       CASE
           WHEN m.score IS NULL THEN '-'
           WHEN m.score >= 75   THEN 'A'
           WHEN m.score >= 50   THEN 'B'
           WHEN m.score >= 40   THEN 'C'
           ELSE 'F'
       END AS grade
FROM marks m JOIN students s USING (student_id)
ORDER BY s.student_id, m.subject;
--  name  | subject | score  | grade
-- -------+---------+--------+-------
--  Asha  | Maths   | 92     | A
--  Asha  | Science | 85     | A
--  Ravi  | Maths   | 38     | F
--  Ravi  | Science | absent | -
--  Neha  | Maths   | 74     | B
--  Neha  | Science | 81     | A
--  Karan | Maths   | 55     | B
--  Karan | Science | 47     | C
--  Meera | Maths   | 0      | F
--  Meera | Science | 66     | B
-- (10 rows)

-- Q2. Load the old text import: '' -> NULL with NULLIF, then CAST to int.
INSERT INTO marks (student_id, subject, score)
SELECT student_id, subject, CAST(NULLIF(score_text, '') AS INT)
FROM old_import;
SELECT * FROM marks WHERE subject = 'English' ORDER BY student_id;
--  student_id | subject | score
-- ------------+---------+-------
--           1 | English |    90
--           4 | English |    68
--           5 | English |
-- (3 rows)

-- Q3. One row per student: subjects sat, absences, average (absent not counted),
--     and the city with a default.
SELECT s.name,
       COALESCE(s.city, 'not given') AS city,
       count(m.score)                              AS sat,
       count(*) FILTER (WHERE m.score IS NULL)     AS absent,
       round(avg(m.score), 1)                      AS avg_score
FROM students s JOIN marks m USING (student_id)
GROUP BY s.student_id, s.name, s.city
ORDER BY s.student_id;
--  name  |   city    | sat | absent | avg_score
-- -------+-----------+-----+--------+-----------
--  Asha  | Pune      |   3 |      0 |      89.0
--  Ravi  | not given |   1 |      1 |      38.0
--  Neha  | Indore    |   2 |      0 |      77.5
--  Karan | Delhi     |   3 |      0 |      56.7
--  Meera | not given |   2 |      1 |      33.0
-- (5 rows)

-- Q4. Pass rate per subject; NULLIF guards against a subject where nobody sat.
SELECT subject,
       count(*) FILTER (WHERE score >= 40)  AS passed,
       count(score)                         AS sat,
       round(100.0 * count(*) FILTER (WHERE score >= 40) / NULLIF(count(score), 0), 1) AS pass_pct
FROM marks
GROUP BY subject
ORDER BY subject;
--  subject | passed | sat | pass_pct
-- ---------+--------+-----+----------
--  English |      2 |   2 |    100.0
--  Maths   |      3 |   5 |     60.0
--  Science |      4 |   4 |    100.0
-- (3 rows)

-- Q5. A zero is suspicious (probably not entered). Average with and without zeros.
SELECT round(avg(score), 2) AS avg_with_zero,
       round(avg(NULLIF(score, 0)), 2) AS avg_ignoring_zero
FROM marks;
--  avg_with_zero | avg_ignoring_zero
-- ---------------+-------------------
--          63.27 |             69.60
-- (1 row)

-- Q6. A PL/pgSQL function: walk students by average (FOR over a query),
--     skip anyone with an absence (CONTINUE), stop when the budget runs out (EXIT),
--     and choose the amount with IF/ELSIF.
CREATE FUNCTION award_scholarships(budget INT) RETURNS INT
LANGUAGE plpgsql AS $$
DECLARE
    st     RECORD;
    amount INT;
    given  INT := 0;
BEGIN
    FOR st IN
        SELECT s.name, avg(m.score) AS avg_score,
               count(*) FILTER (WHERE m.score IS NULL) AS absences
        FROM students s JOIN marks m USING (student_id)
        GROUP BY s.student_id, s.name
        ORDER BY avg(m.score) DESC
    LOOP
        CONTINUE WHEN st.absences > 0;          -- rule: no absences allowed

        IF st.avg_score >= 85 THEN
            amount := 5000;
        ELSIF st.avg_score >= 70 THEN
            amount := 3000;
        ELSE
            amount := 0;
        END IF;

        EXIT WHEN amount = 0;                   -- sorted by avg, so nobody below qualifies
        IF given + amount > budget THEN
            RAISE NOTICE 'Budget over before %', st.name;
            EXIT;
        END IF;

        given := given + amount;
        RAISE NOTICE '% (avg %) gets %', st.name, round(st.avg_score, 1), amount;
    END LOOP;
    RETURN given;
END
$$;

SELECT award_scholarships(10000) AS total_given;
-- NOTICE: Asha (avg 89.0) gets 5000
-- NOTICE: Neha (avg 77.5) gets 3000
--  total_given
-- -------------
--         8000
-- (1 row)
SELECT award_scholarships(6000) AS total_given;
-- NOTICE: Asha (avg 89.0) gets 5000
-- NOTICE: Budget over before Neha
--  total_given
-- -------------
--         5000
-- (1 row)

-- Q7. WHILE loop: how many years of 10% fee rise until the fee crosses 1,00,000?
DO $$
DECLARE
    fee  NUMERIC := 60000;
    yrs  INT := 0;
BEGIN
    WHILE fee <= 100000 LOOP
        fee := round(fee * 1.10);
        yrs := yrs + 1;
    END LOOP;
    RAISE NOTICE 'After % years the fee is %', yrs, fee;
END
$$;
-- NOTICE: After 6 years the fee is 106294
```

What each query practised:

| Query | Feature |
|---|---|
| Q1 | searched `CASE`, `COALESCE`, `::text` cast |
| Q2 | `NULLIF('', ...)` + `CAST` while loading text data |
| Q3 | `COALESCE` default, `count(col)` vs `FILTER` |
| Q4 | `NULLIF(x, 0)` against division by zero |
| Q5 | `NULLIF(score, 0)` to ignore suspicious zeros |
| Q6 | `FOR` over a query, `CONTINUE WHEN`, `IF/ELSIF`, `EXIT WHEN`, `EXIT` |
| Q7 | `WHILE` loop |

---
← [CONTINUE statement](11-continue-statement.md) | [Section overview](README.md) · [Quick view](notes.md)
