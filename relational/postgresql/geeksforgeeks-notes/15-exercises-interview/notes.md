# PostgreSQL Exercises, Interview Questions and Cheat Sheet
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 15. Notes are in my own words.

This section is **my own practice material**. I only looked at which topics the exercise, interview and cheat-sheet pages cover, then wrote new questions, data, answers and layout. Everything below is therefore (my addition).

Everything here is **PostgreSQL-specific**: things like `ON CONFLICT`, `RETURNING`, `DISTINCT ON`, arrays, `jsonb`, `FILTER`, `generate_series`, PL/pgSQL, partial indexes and the `pg_*` catalog views.

Topics in this file:
1. 30 exercises (easy → hard), each answer a self-contained runnable block
2. 40 interview questions with short answers, grouped by topic
3. Cheat sheet: psql meta-commands, DDL/DML, Postgres-only syntax, admin queries
4. 6 project ideas

## ===== Exercises =====
How to use them:
1. Read the task and write your own answer first.
2. Open "Answer". Each answer **creates its own small tables** (it drops them first), so you can paste it into any empty database and run it.
3. Compare your output with the `-- result` comment under the query.

Level guide: **1–10 easy**, **11–20 medium**, **21–30 hard**.

### Easy

#### Exercise 1 – Case-insensitive search and casts
Table `students(id, name, fee_text)` where `fee_text` is a `text` column holding numbers. List students whose name starts with "a" (any case) and show their fee as a real number plus 10%.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, fee_text text);
INSERT INTO students VALUES (1,'Asha','42000'),(2,'arjun','39000'),(3,'Ravi','45000'),(4,'AMIT','40000');

SELECT name, fee_text::numeric * 1.10 AS fee_plus_10
FROM students
WHERE name ILIKE 'a%'
ORDER BY id;
--  name  | fee_plus_10
-- -------+-------------
--  Asha  |    46200.00
--  arjun |    42900.00
--  AMIT  |    44000.00
```
`ILIKE` = case-insensitive `LIKE` (Postgres only). `::numeric` is Postgres's short cast syntax for `CAST(x AS numeric)`.
</details>

#### Exercise 2 – Get generated ids back with RETURNING
Insert three courses into a table with an identity key and get their new ids in the same statement.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL);

INSERT INTO courses (title)
VALUES ('DBMS'), ('Operating Systems'), ('Networks')
RETURNING id, title;
--  id |       title
-- ----+-------------------
--   1 | DBMS
--   2 | Operating Systems
--   3 | Networks
```
`RETURNING` also works on `UPDATE` and `DELETE`. No second `SELECT` round-trip is needed.
</details>

#### Exercise 3 – Insert only if new (ON CONFLICT DO NOTHING)
Table `subscribers(email PRIMARY KEY)`. Insert a list of emails where some already exist; existing ones must be skipped without an error. Show how many were really inserted.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS subscribers CASCADE;
CREATE TABLE subscribers (email text PRIMARY KEY);
INSERT INTO subscribers VALUES ('asha@mail.in'), ('ravi@mail.in');

WITH ins AS (
  INSERT INTO subscribers VALUES ('ravi@mail.in'), ('neha@mail.in'), ('karan@mail.in')
  ON CONFLICT (email) DO NOTHING
  RETURNING email
)
SELECT count(*) AS newly_added, array_agg(email ORDER BY email) AS emails FROM ins;
--  newly_added |           emails
-- -------------+-----------------------------
--            2 | {karan@mail.in,neha@mail.in}
```
`RETURNING` only returns the rows that were really inserted, so it's an easy way to count them.
</details>

#### Exercise 4 – UPSERT that adds to a counter
Table `stock(item PRIMARY KEY, qty)`. A delivery arrives: add the quantity to items that exist, insert new items.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS stock CASCADE;
CREATE TABLE stock (item text PRIMARY KEY, qty int NOT NULL);
INSERT INTO stock VALUES ('pen', 40), ('notebook', 10);

INSERT INTO stock (item, qty)
VALUES ('pen', 25), ('eraser', 15), ('notebook', 5)
ON CONFLICT (item) DO UPDATE
  SET qty = stock.qty + EXCLUDED.qty
RETURNING item, qty, (xmax = 0) AS was_inserted;
--    item   | qty | was_inserted
-- ----------+-----+--------------
--  pen      |  65 | f
--  eraser   |  15 | t
--  notebook |  15 | f
```
- `EXCLUDED` = the row that **tried** to be inserted.
- `stock.qty` = the value already in the table.
- `xmax = 0` is a known trick: it is true for a freshly inserted row and false for an updated one.
</details>

#### Exercise 5 – A calendar with generate_series
Show every date of the first week of March 2026 with its day name and whether it's a weekend.

<details><summary>Answer</summary>

```sql
SELECT d::date AS day,
       to_char(d, 'Dy') AS dow,
       extract(isodow FROM d) IN (6, 7) AS weekend
FROM generate_series(DATE '2026-03-01', DATE '2026-03-07', interval '1 day') AS d;
--     day     | dow | weekend
-- ------------+-----+---------
--  2026-03-01 | Sun | t
--  2026-03-02 | Mon | f
--  2026-03-03 | Tue | f
--  2026-03-04 | Wed | f
--  2026-03-05 | Thu | f
--  2026-03-06 | Fri | f
--  2026-03-07 | Sat | t
```
`isodow` gives Monday = 1 ... Sunday = 7.
</details>

#### Exercise 6 – Array column search
Table `articles(id, title, tags text[])`. Find articles tagged `sql`, then those tagged **both** `sql` and `performance`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS articles CASCADE;
CREATE TABLE articles (id int PRIMARY KEY, title text, tags text[]);
INSERT INTO articles VALUES
 (1, 'Indexes 101',       ARRAY['sql','performance']),
 (2, 'JSONB tips',        ARRAY['postgres','json']),
 (3, 'Joins explained',   ARRAY['sql','basics']),
 (4, 'Vacuum deep dive',  ARRAY['postgres','performance']);

SELECT id, title FROM articles WHERE 'sql' = ANY (tags) ORDER BY id;
--  id |      title
-- ----+-----------------
--   1 | Indexes 101
--   3 | Joins explained

SELECT id, title FROM articles WHERE tags @> ARRAY['sql','performance'];
--  id |    title
-- ----+-------------
--   1 | Indexes 101
```
`= ANY(array)` → "is in the array". `@>` → "contains all of". `&&` would mean "shares at least one". A GIN index on `tags` speeds up `@>` and `&&`.
</details>

#### Exercise 7 – Group values into a list
For each city, show how many students and their names as a comma list and as an array, names sorted.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, city text);
INSERT INTO students VALUES (1,'Asha','Pune'),(2,'Ravi','Delhi'),(3,'Karan','Pune'),(4,'Neha','Delhi'),(5,'Meera','Jaipur');

SELECT city,
       count(*)                              AS n,
       string_agg(name, ', ' ORDER BY name)  AS name_list,
       array_agg(name ORDER BY name)         AS name_array
FROM students
GROUP BY city
ORDER BY city;
--   city  | n |  name_list  |  name_array
-- --------+---+-------------+--------------
--  Delhi  | 2 | Neha, Ravi  | {Neha,Ravi}
--  Jaipur | 1 | Meera       | {Meera}
--  Pune   | 2 | Asha, Karan | {Asha,Karan}
```
</details>

#### Exercise 8 – Conditional counts with FILTER
Table `results(student, course, marks)`. Per course, show the number who passed (≥ 40), failed, and the average of only the passing marks.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS results CASCADE;
CREATE TABLE results (student text, course text, marks int);
INSERT INTO results VALUES
 ('Asha','DBMS',78),('Ravi','DBMS',35),('Neha','DBMS',91),
 ('Asha','OS',38),('Ravi','OS',64),('Neha','OS',22);

SELECT course,
       count(*) FILTER (WHERE marks >= 40)              AS passed,
       count(*) FILTER (WHERE marks < 40)               AS failed,
       round(avg(marks) FILTER (WHERE marks >= 40), 1)  AS avg_of_passed
FROM results
GROUP BY course
ORDER BY course;
--  course | passed | failed | avg_of_passed
-- --------+--------+--------+---------------
--  DBMS   |      2 |      1 |          84.5
--  OS     |      1 |      2 |          64.0
```
`FILTER (WHERE ...)` works on any aggregate. It is cleaner than `sum(CASE WHEN ... THEN 1 ELSE 0 END)`.
</details>

#### Exercise 9 – Latest row per group with DISTINCT ON
Table `orders(id, customer, placed_at, amount)`. Show each customer's **most recent** order.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (id int PRIMARY KEY, customer text, placed_at date, amount int);
INSERT INTO orders VALUES
 (1,'Asha','2026-01-05',1200),(2,'Ravi','2026-01-07',800),(3,'Asha','2026-02-11',450),
 (4,'Neha','2026-01-20',3000),(5,'Ravi','2026-02-02',650),(6,'Asha','2026-01-30',990);

SELECT DISTINCT ON (customer) customer, id, placed_at, amount
FROM orders
ORDER BY customer, placed_at DESC;
--  customer | id | placed_at  | amount
-- ----------+----+------------+--------
--  Asha     |  3 | 2026-02-11 |    450
--  Neha     |  4 | 2026-01-20 |   3000
--  Ravi     |  5 | 2026-02-02 |    650
```
Rule: the `DISTINCT ON (...)` expressions must come **first** in `ORDER BY`; the rest of `ORDER BY` decides which row of each group is kept.
</details>

#### Exercise 10 – Monthly revenue with date_trunc
Using the same kind of `orders` table, show revenue per month as `YYYY-MM`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS orders CASCADE;
CREATE TABLE orders (id int PRIMARY KEY, placed_at timestamptz, amount int);
INSERT INTO orders VALUES
 (1,'2026-01-05 10:00+05:30',1200),(2,'2026-01-28 18:30+05:30',800),
 (3,'2026-02-11 09:15+05:30',450),(4,'2026-03-01 12:00+05:30',3000),(5,'2026-03-19 16:45+05:30',650);

SET TIME ZONE 'Asia/Kolkata';
SELECT to_char(date_trunc('month', placed_at), 'YYYY-MM') AS month,
       count(*) AS orders, sum(amount) AS revenue
FROM orders
GROUP BY 1
ORDER BY 1;
--   month  | orders | revenue
-- ---------+--------+---------
--  2026-01 |      2 |    2000
--  2026-02 |      1 |     450
--  2026-03 |      2 |    3650
RESET TIME ZONE;
```
`date_trunc` on a `timestamptz` uses the session time zone, so set it on purpose.
</details>

### Medium

#### Exercise 11 – UPDATE with a join (UPDATE ... FROM)
Give every employee the raise percentage stored for their department in another table. Return name, old salary and new salary.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees, raises CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, dept text, salary numeric(10,2));
CREATE TABLE raises (dept text PRIMARY KEY, pct numeric);
INSERT INTO employees VALUES (1,'Asha','IT',80000),(2,'Ravi','HR',50000),(3,'Neha','IT',90000),(4,'Karan','Sales',45000);
INSERT INTO raises VALUES ('IT',10),('HR',5);

UPDATE employees e
SET salary = e.salary * (1 + r.pct / 100)
FROM raises r
WHERE r.dept = e.dept
RETURNING e.name, round(e.salary / (1 + r.pct / 100)) AS old_salary, e.salary AS new_salary;
--  name | old_salary | new_salary
-- ------+------------+------------
--  Asha |      80000 |   88000.00
--  Ravi |      50000 |   52500.00
--  Neha |      90000 |   99000.00
```
Karan's department has no row in `raises`, so the join skips him. (In PostgreSQL 18 you can write `RETURNING old.salary, new.salary`; on 17 we compute the old value back.)
</details>

#### Exercise 12 – DELETE with a join and keep what you deleted
Delete all sessions of users marked `banned`, and show the deleted rows.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS users, sessions CASCADE;
CREATE TABLE users (id int PRIMARY KEY, name text, banned boolean);
CREATE TABLE sessions (token text PRIMARY KEY, user_id int REFERENCES users);
INSERT INTO users VALUES (1,'Asha',false),(2,'Ravi',true),(3,'Neha',false);
INSERT INTO sessions VALUES ('t1',1),('t2',2),('t3',2),('t4',3);

DELETE FROM sessions s
USING users u
WHERE u.id = s.user_id AND u.banned
RETURNING s.token, u.name;
--  token | name
-- -------+------
--  t2    | Ravi
--  t3    | Ravi

SELECT count(*) AS sessions_left FROM sessions;
--  sessions_left
-- ---------------
--              2
```
</details>

#### Exercise 13 – Query inside jsonb
Table `events(id, payload jsonb)`. Find all `signup` events from the `mobile` platform and show the user's name and the referral code (or `none`).

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS events CASCADE;
CREATE TABLE events (id int PRIMARY KEY, payload jsonb);
INSERT INTO events VALUES
 (1, '{"type":"signup","platform":"mobile","user":{"name":"Asha"},"ref":"FRIEND10"}'),
 (2, '{"type":"login","platform":"web","user":{"name":"Ravi"}}'),
 (3, '{"type":"signup","platform":"mobile","user":{"name":"Neha"}}'),
 (4, '{"type":"signup","platform":"web","user":{"name":"Karan"}}');

SELECT id,
       payload -> 'user' ->> 'name'          AS user_name,
       coalesce(payload ->> 'ref', 'none')   AS referral
FROM events
WHERE payload @> '{"type":"signup","platform":"mobile"}'
ORDER BY id;
--  id | user_name | referral
-- ----+-----------+----------
--   1 | Asha      | FRIEND10
--   3 | Neha      | none
```
- `->` returns `jsonb`, `->>` returns `text`.
- `@>` = "contains this JSON" – it can use a GIN index on `payload`.
- Same path in one go: `payload #>> '{user,name}'`.
</details>

#### Exercise 14 – Build JSON from tables
For each course, produce one JSON document with the course title and an array of enrolled students (name + marks), sorted by marks.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS courses, enrolments CASCADE;
CREATE TABLE courses (id int PRIMARY KEY, title text);
CREATE TABLE enrolments (course_id int REFERENCES courses, student text, marks int);
INSERT INTO courses VALUES (1,'DBMS'),(2,'OS');
INSERT INTO enrolments VALUES (1,'Asha',88),(1,'Ravi',72),(2,'Neha',95);

SELECT jsonb_build_object(
         'course',   c.title,
         'students', jsonb_agg(jsonb_build_object('name', e.student, 'marks', e.marks) ORDER BY e.marks DESC)
       ) AS doc
FROM courses c JOIN enrolments e ON e.course_id = c.id
GROUP BY c.id, c.title
ORDER BY c.id;
--                                               doc
-- ------------------------------------------------------------------------------------------------
--  {"course": "DBMS", "students": [{"name": "Asha", "marks": 88}, {"name": "Ravi", "marks": 72}]}
--  {"course": "OS", "students": [{"name": "Neha", "marks": 95}]}
```
</details>

#### Exercise 15 – Change and remove keys in jsonb
Table `profiles(id, settings jsonb)`. For user 1: set `theme` to `dark`, add `notifications.email = false`, and remove the key `beta`.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS profiles CASCADE;
CREATE TABLE profiles (id int PRIMARY KEY, settings jsonb);
INSERT INTO profiles VALUES (1, '{"theme":"light","beta":true,"notifications":{"sms":true}}');

UPDATE profiles
SET settings = jsonb_set(
                 jsonb_set(settings, '{theme}', '"dark"'),
                 '{notifications,email}', 'false'
               ) - 'beta'
WHERE id = 1
RETURNING settings;
--                              settings
-- -------------------------------------------------------------------
--  {"theme": "dark", "notifications": {"sms": true, "email": false}}
```
- `jsonb_set(doc, path, new_value)` – the new value must itself be JSON (`'"dark"'` with inner quotes).
- `doc - 'key'` removes a top-level key; `doc #- '{a,b}'` removes a nested one.
- `doc || '{"k":1}'` merges (top level).
</details>

#### Exercise 16 – Top 2 earners per department (window function)
Show the two highest-paid people in each department. Ties should share a rank.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES
 ('Asha','IT',91000),('Ravi','IT',85000),('Neha','IT',85000),('Karan','IT',70000),
 ('Meera','HR',60000),('Arjun','HR',52000),('Pooja','HR',48000);

SELECT dept, name, salary, rnk
FROM (
  SELECT *, dense_rank() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
  FROM staff
) t
WHERE rnk <= 2
ORDER BY dept, rnk, name;
--  dept | name  | salary | rnk
-- ------+-------+--------+-----
--  HR   | Meera |  60000 |   1
--  HR   | Arjun |  52000 |   2
--  IT   | Asha  |  91000 |   1
--  IT   | Neha  |  85000 |   2
--  IT   | Ravi  |  85000 |   2
```
`row_number()` would cut one of the tied people; `rank()` would leave a gap after a tie; `dense_rank()` does neither.
</details>

#### Exercise 17 – Running total and 3-day moving average
Table `daily_sales(day, amount)`. Show each day with its running total and the average of that day and the 2 days before.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS daily_sales CASCADE;
CREATE TABLE daily_sales (day date PRIMARY KEY, amount int);
INSERT INTO daily_sales VALUES
 ('2026-04-01',100),('2026-04-02',300),('2026-04-03',200),('2026-04-04',500),('2026-04-05',100);

SELECT day, amount,
       sum(amount) OVER (ORDER BY day)                                         AS running_total,
       round(avg(amount) OVER (ORDER BY day ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS moving_avg_3
FROM daily_sales
ORDER BY day;
--     day     | amount | running_total | moving_avg_3
-- ------------+--------+---------------+--------------
--  2026-04-01 |    100 |           100 |        100.0
--  2026-04-02 |    300 |           400 |        200.0
--  2026-04-03 |    200 |           600 |        200.0
--  2026-04-04 |    500 |          1100 |        333.3
--  2026-04-05 |    100 |          1200 |        266.7
```
Postgres also lets you name a window once: `WINDOW w AS (ORDER BY day)` then `sum(amount) OVER w`.
</details>

#### Exercise 18 – Change from the previous reading (LAG)
Table `readings(sensor, taken_on, temp)`. For each sensor, show the change from its previous reading.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS readings CASCADE;
CREATE TABLE readings (sensor text, taken_on date, temp numeric(4,1));
INSERT INTO readings VALUES
 ('lab','2026-05-01',24.0),('lab','2026-05-02',25.5),('lab','2026-05-03',23.0),
 ('hall','2026-05-01',30.0),('hall','2026-05-02',31.0);

SELECT sensor, taken_on, temp,
       temp - lag(temp) OVER (PARTITION BY sensor ORDER BY taken_on) AS change
FROM readings
ORDER BY sensor, taken_on;
--  sensor |  taken_on  | temp | change
-- --------+------------+------+--------
--  hall   | 2026-05-01 | 30.0 |
--  hall   | 2026-05-02 | 31.0 |    1.0
--  lab    | 2026-05-01 | 24.0 |
--  lab    | 2026-05-02 | 25.5 |    1.5
--  lab    | 2026-05-03 | 23.0 |   -2.5
```
</details>

#### Exercise 19 – Fill missing days with zero
Sales exist only for some days. Show **every** day from 1 to 6 June with sales or 0.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS sales CASCADE;
CREATE TABLE sales (sold_on date, amount int);
INSERT INTO sales VALUES ('2026-06-01',500),('2026-06-01',250),('2026-06-03',900),('2026-06-06',120);

SELECT d::date AS day, coalesce(sum(s.amount), 0) AS total
FROM generate_series(DATE '2026-06-01', DATE '2026-06-06', interval '1 day') AS d
LEFT JOIN sales s ON s.sold_on = d::date
GROUP BY d
ORDER BY d;
--     day     | total
-- ------------+-------
--  2026-06-01 |   750
--  2026-06-02 |     0
--  2026-06-03 |   900
--  2026-06-04 |     0
--  2026-06-05 |     0
--  2026-06-06 |   120
```
Start from the **complete list** (`generate_series`) and `LEFT JOIN` the real data to it.
</details>

#### Exercise 20 – Array functions and unnest
A `quiz` table stores each student's answers as an array. Count the answers, append one, remove all `B` answers, read the first one, find where `A` is, and turn the array into rows with their position.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS quiz CASCADE;
CREATE TABLE quiz (student text PRIMARY KEY, answers char(1)[]);
INSERT INTO quiz VALUES ('Asha', '{A,C,B,D}'), ('Ravi', '{B,B,A}');

SELECT student,
       cardinality(answers)          AS n,
       answers || 'E'::char(1)       AS with_e,
       array_remove(answers, 'B')    AS without_b,
       answers[1]                    AS first,
       array_position(answers, 'A')  AS pos_of_a
FROM quiz ORDER BY student;
--  student | n |   with_e    | without_b | first | pos_of_a
-- ---------+---+-------------+-----------+-------+----------
--  Asha    | 4 | {A,C,B,D,E} | {A,C,D}   | A     |        1
--  Ravi    | 3 | {B,B,A,E}   | {A}       | B     |        3

SELECT q.student, a.question_no, a.answer
FROM quiz q CROSS JOIN LATERAL unnest(q.answers) WITH ORDINALITY AS a(answer, question_no)
WHERE q.student = 'Ravi';
--  student | question_no | answer
-- ---------+-------------+--------
--  Ravi    |           1 | B
--  Ravi    |           2 | B
--  Ravi    |           3 | A
```
Postgres arrays start at index **1**. `WITH ORDINALITY` adds the position as an extra column.
</details>

### Hard

#### Exercise 21 – Org chart with a recursive CTE
Table `employees(id, name, manager_id)`. Show everyone under Asha (directly or indirectly) with their level and full reporting path.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (id int PRIMARY KEY, name text, manager_id int REFERENCES employees);
INSERT INTO employees VALUES
 (1,'Asha',NULL),(2,'Ravi',1),(3,'Neha',1),(4,'Karan',2),(5,'Meera',2),(6,'Arjun',4),(7,'Pooja',NULL);

WITH RECURSIVE tree AS (
  SELECT id, name, 0 AS depth, ARRAY[name] AS path
  FROM employees WHERE name = 'Asha'
  UNION ALL
  SELECT e.id, e.name, t.depth + 1, t.path || e.name
  FROM employees e JOIN tree t ON e.manager_id = t.id
)
SELECT repeat('  ', depth) || name AS chart, depth, array_to_string(path, ' > ') AS path
FROM tree
ORDER BY path;
--     chart    | depth |            path
-- -------------+-------+-----------------------------
--  Asha        |     0 | Asha
--    Neha      |     1 | Asha > Neha
--    Ravi      |     1 | Asha > Ravi
--      Karan   |     2 | Asha > Ravi > Karan
--        Arjun |     3 | Asha > Ravi > Karan > Arjun
--      Meera   |     2 | Asha > Ravi > Meera
```
Pooja has no manager and is not under Asha, so she is not in the result. Ordering by the `path` array gives a proper tree order.
</details>

#### Exercise 22 – Total cost of a product (recursive bill of materials)
A bike is made of parts, some parts are made of other parts, with quantities. Compute the total raw cost of one bike.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS parts, part_links CASCADE;
CREATE TABLE parts (name text PRIMARY KEY, unit_cost numeric);     -- cost only for raw parts
CREATE TABLE part_links (parent text, child text, qty int);
INSERT INTO parts VALUES ('bike',NULL),('wheel',NULL),('frame',1500),('spoke',4),('rim',300),('tyre',450),('seat',600);
INSERT INTO part_links VALUES
 ('bike','frame',1),('bike','wheel',2),('bike','seat',1),
 ('wheel','rim',1),('wheel','tyre',1),('wheel','spoke',32);

WITH RECURSIVE need AS (
  SELECT child AS part, qty AS total_qty FROM part_links WHERE parent = 'bike'
  UNION ALL
  SELECT l.child, n.total_qty * l.qty
  FROM part_links l JOIN need n ON l.parent = n.part
)
SELECT n.part, n.total_qty, p.unit_cost, n.total_qty * p.unit_cost AS cost
FROM need n JOIN parts p ON p.name = n.part
WHERE p.unit_cost IS NOT NULL
ORDER BY cost DESC;
--  part  | total_qty | unit_cost | cost
-- -------+-----------+-----------+------
--  frame |         1 |      1500 | 1500
--  tyre  |         2 |       450 |  900
--  seat  |         1 |       600 |  600
--  rim   |         2 |       300 |  600
--  spoke |        64 |         4 |  256

WITH RECURSIVE need AS (
  SELECT child AS part, qty AS total_qty FROM part_links WHERE parent = 'bike'
  UNION ALL
  SELECT l.child, n.total_qty * l.qty FROM part_links l JOIN need n ON l.parent = n.part
)
SELECT sum(n.total_qty * p.unit_cost) AS bike_cost FROM need n JOIN parts p ON p.name = n.part;
--  bike_cost
-- -----------
--       3856
```
Quantities **multiply** down the tree: 2 wheels × 32 spokes = 64 spokes.
</details>

#### Exercise 23 – Longest login streak (gaps and islands)
Table `logins(username, day)`. For each user, find their longest run of consecutive days.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS logins CASCADE;
CREATE TABLE logins (username text, day date, PRIMARY KEY (username, day));
INSERT INTO logins VALUES
 ('asha','2026-07-01'),('asha','2026-07-02'),('asha','2026-07-03'),('asha','2026-07-05'),('asha','2026-07-06'),
 ('ravi','2026-07-01'),('ravi','2026-07-03'),('ravi','2026-07-04'),('ravi','2026-07-05'),('ravi','2026-07-06');

WITH grp AS (
  SELECT username, day,
         day - (row_number() OVER (PARTITION BY username ORDER BY day))::int AS island
  FROM logins
),
streaks AS (
  SELECT username, min(day) AS from_day, max(day) AS to_day, count(*) AS days
  FROM grp GROUP BY username, island
)
SELECT DISTINCT ON (username) username, from_day, to_day, days
FROM streaks
ORDER BY username, days DESC, from_day;
--  username |  from_day  |   to_day   | days
-- ----------+------------+------------+------
--  asha     | 2026-07-01 | 2026-07-03 |    3
--  ravi     | 2026-07-03 | 2026-07-06 |    4
```
Trick: inside a run of consecutive days, `day - row_number` stays **constant**, so it labels each "island". `date - int` gives a date in Postgres.
</details>

#### Exercise 24 – PL/pgSQL search function returning a table
Write `find_books(p_word text, p_max_price numeric DEFAULT NULL)` that returns matching books (title contains the word, any case) with a price label. If `p_max_price` is NULL, ignore the price filter.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (id int PRIMARY KEY, title text, price numeric(8,2));
INSERT INTO books VALUES (1,'Learning SQL',650),(2,'PostgreSQL Up and Running',1200),(3,'SQL Cookbook',900),(4,'Clean Code',700);

DROP FUNCTION IF EXISTS find_books(text, numeric);
CREATE FUNCTION find_books(p_word text, p_max_price numeric DEFAULT NULL)
RETURNS TABLE (book_id int, title text, price numeric, label text)
LANGUAGE plpgsql STABLE
AS $$
BEGIN
  RETURN QUERY
  SELECT b.id, b.title, b.price,
         CASE WHEN b.price < 800 THEN 'budget' ELSE 'premium' END
  FROM books b
  WHERE b.title ILIKE '%' || p_word || '%'
    AND (p_max_price IS NULL OR b.price <= p_max_price)
  ORDER BY b.price;
END;
$$;

SELECT * FROM find_books('sql');
--  book_id |           title           |  price  |  label
-- ---------+---------------------------+---------+---------
--        1 | Learning SQL              |  650.00 | budget
--        3 | SQL Cookbook              |  900.00 | premium
--        2 | PostgreSQL Up and Running | 1200.00 | premium

SELECT title, label FROM find_books('sql', p_max_price => 1000);
--     title     |  label
-- --------------+---------
--  Learning SQL | budget
--  SQL Cookbook | premium
```
Columns of `books` are written as `b.title` because `title` is also the name of an output column (a variable inside the function) – without the alias you get "column reference is ambiguous". `=>` passes an argument by name.
</details>

#### Exercise 25 – A safe function with exception handling
Write `safe_int(t text)` that returns the integer, or NULL (with a NOTICE) when the text is not a valid integer. Use it to clean imported data.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS raw_import CASCADE;
CREATE TABLE raw_import (line int, qty_text text);
INSERT INTO raw_import VALUES (1,'12'),(2,' 7 '),(3,'twelve'),(4,'99999999999'),(5,NULL);

DROP FUNCTION IF EXISTS safe_int(text);
CREATE FUNCTION safe_int(t text) RETURNS int
LANGUAGE plpgsql IMMUTABLE
AS $$
BEGIN
  RETURN t::int;
EXCEPTION
  WHEN invalid_text_representation OR numeric_value_out_of_range THEN
    RAISE NOTICE 'bad value "%" (%)', t, SQLSTATE;
    RETURN NULL;
END;
$$;

SELECT line, qty_text, safe_int(qty_text) AS qty FROM raw_import ORDER BY line;
-- NOTICE:  bad value "twelve" (22P02)
-- NOTICE:  bad value "99999999999" (22003)
--  line |  qty_text   | qty
-- ------+-------------+-----
--     1 | 12          |  12
--     2 |  7          |   7
--     3 | twelve      |
--     4 | 99999999999 |
--     5 |             |
```
Since PostgreSQL 16 there is also a built-in check without exceptions: `pg_input_is_valid('twelve', 'integer')` → `false`.
</details>

#### Exercise 26 – Trigger that maintains updated_at and a version number
Every UPDATE on `notes` must set `updated_at` and increase `version` by 1 – even if the app forgets.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS notes CASCADE;
CREATE TABLE notes (id int PRIMARY KEY, body text, version int NOT NULL DEFAULT 1, updated_at timestamptz);

DROP FUNCTION IF EXISTS touch_note() CASCADE;
CREATE FUNCTION touch_note() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  NEW.version    := OLD.version + 1;
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER notes_touch
  BEFORE UPDATE ON notes
  FOR EACH ROW
  WHEN (OLD.body IS DISTINCT FROM NEW.body)      -- only real changes
  EXECUTE FUNCTION touch_note();

INSERT INTO notes (id, body) VALUES (1, 'first draft');
UPDATE notes SET body = 'second draft' WHERE id = 1;
UPDATE notes SET body = 'final' WHERE id = 1;
UPDATE notes SET body = 'final' WHERE id = 1;          -- same text: trigger does not fire

SELECT id, body, version, updated_at IS NOT NULL AS stamped FROM notes;
--  id | body  | version | stamped
-- ----+-------+---------+---------
--   1 | final |       3 | t
```
</details>

#### Exercise 27 – Trigger that keeps stock correct and blocks overselling
Inserting into `order_items` must reduce `products.stock`; if there is not enough stock, the insert must fail with a clear error and SQLSTATE.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS products, order_items CASCADE;
CREATE TABLE products (id int PRIMARY KEY, name text, stock int NOT NULL);
CREATE TABLE order_items (id int GENERATED ALWAYS AS IDENTITY, product_id int REFERENCES products, qty int);
INSERT INTO products VALUES (1,'Keyboard',5),(2,'Mouse',2);

DROP FUNCTION IF EXISTS take_stock() CASCADE;
CREATE FUNCTION take_stock() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE left_over int;
BEGIN
  UPDATE products SET stock = stock - NEW.qty
  WHERE id = NEW.product_id AND stock >= NEW.qty
  RETURNING stock INTO left_over;

  IF NOT FOUND THEN
    RAISE EXCEPTION 'not enough stock for product %', NEW.product_id
      USING ERRCODE = 'check_violation', HINT = 'reduce the quantity';
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER order_items_stock
  BEFORE INSERT ON order_items
  FOR EACH ROW EXECUTE FUNCTION take_stock();

INSERT INTO order_items (product_id, qty) VALUES (1, 3), (2, 2);

DO $$
BEGIN
  INSERT INTO order_items (product_id, qty) VALUES (2, 1);
EXCEPTION WHEN check_violation THEN
  RAISE NOTICE 'rejected: % [%]', SQLERRM, SQLSTATE;
END $$;
-- NOTICE:  rejected: not enough stock for product 2 [23514]

SELECT p.name, p.stock, (SELECT count(*) FROM order_items oi WHERE oi.product_id = p.id) AS lines
FROM products p ORDER BY p.id;
--    name   | stock | lines
-- ----------+-------+-------
--  Keyboard |     2 |     1
--  Mouse    |     0 |     1
```
The `stock >= NEW.qty` check is inside the `UPDATE`, so two sessions buying at the same time cannot both pass it (the row lock makes the second one re-check). `FOUND` is true if the last statement touched a row.
</details>

#### Exercise 28 – Partial unique index: one active email
Users can be soft-deleted (`deleted_at` set). An email must be unique among **active** users only; deleted users may share an email with a new account.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS accounts CASCADE;
CREATE TABLE accounts (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, email text, deleted_at timestamptz);
CREATE UNIQUE INDEX accounts_active_email_uq ON accounts (lower(email)) WHERE deleted_at IS NULL;

INSERT INTO accounts (email) VALUES ('asha@mail.in');
UPDATE accounts SET deleted_at = now() WHERE email = 'asha@mail.in';   -- soft delete
INSERT INTO accounts (email) VALUES ('Asha@mail.in');                   -- allowed: old one is deleted

DO $$
BEGIN
  INSERT INTO accounts (email) VALUES ('ASHA@MAIL.IN');                 -- clash with the active one
EXCEPTION WHEN unique_violation THEN
  RAISE NOTICE 'blocked: %', SQLERRM;
END $$;
-- NOTICE:  blocked: duplicate key value violates unique constraint "accounts_active_email_uq"

SELECT id, email, deleted_at IS NOT NULL AS deleted FROM accounts ORDER BY id;
--  id |    email     | deleted
-- ----+--------------+---------
--   1 | asha@mail.in | t
--   2 | Asha@mail.in | f
```
This index is **partial** (`WHERE deleted_at IS NULL`) and on an **expression** (`lower(email)`), so it is also case-insensitive. A normal `UNIQUE` constraint can do neither.
</details>

#### Exercise 29 – Partial index for a hot subset, and prove it's used
Only 1% of `tickets` are `open`, and the support screen always asks for open tickets. Create a small partial index and check the plan.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS tickets CASCADE;
CREATE TABLE tickets (id int PRIMARY KEY, status text, priority int, opened_on date);
INSERT INTO tickets
SELECT g,
       CASE WHEN g % 100 = 0 THEN 'open' ELSE 'closed' END,
       g % 5,
       DATE '2026-01-01' + (g % 300)
FROM generate_series(1, 50000) AS g;

CREATE INDEX tickets_open_idx ON tickets (priority, opened_on) WHERE status = 'open';
CREATE INDEX tickets_all_idx  ON tickets (priority, opened_on);
ANALYZE tickets;

SELECT indexrelname AS index, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE relname = 'tickets' AND indexrelname <> 'tickets_pkey'
ORDER BY pg_relation_size(indexrelid);
--       index       | size
-- ------------------+--------
--  tickets_open_idx | 16 kB
--  tickets_all_idx  | 360 kB

EXPLAIN (COSTS OFF)
SELECT id FROM tickets WHERE status = 'open' AND priority = 0 ORDER BY opened_on;
--                              QUERY PLAN
-- --------------------------------------------------------------------
--  Sort
--    Sort Key: opened_on
--    ->  Bitmap Heap Scan on tickets
--          Recheck Cond: ((priority = 0) AND (status = 'open'::text))
--          ->  Bitmap Index Scan on tickets_open_idx
--                Index Cond: (priority = 0)
```
- The partial index is about **20× smaller** (16 kB vs 360 kB), because it only stores the 500 open rows.
- The planner chose the small partial index over the full one, even though both have `(priority, opened_on)`.
- The planner can use it only when the query's `WHERE` **implies** the index's `WHERE` (`status = 'open'` here).
- Run `EXPLAIN (ANALYZE, BUFFERS)` on real data to see actual time and pages read.
</details>

#### Exercise 30 – Sync a table from a staging feed with MERGE
A nightly feed `price_feed` has new prices. Update changed prices, insert new products, and mark products missing from the feed as discontinued – in one statement. Report what happened.

<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS catalog, price_feed CASCADE;
CREATE TABLE catalog (sku text PRIMARY KEY, price numeric(8,2), active boolean DEFAULT true);
CREATE TABLE price_feed (sku text PRIMARY KEY, price numeric(8,2));
INSERT INTO catalog VALUES ('PEN-01',20,true),('BOOK-07',350,true),('BAG-02',900,true);
INSERT INTO price_feed VALUES ('PEN-01',22),('BOOK-07',350),('LAMP-01',1200);

MERGE INTO catalog c
USING price_feed f ON f.sku = c.sku
WHEN MATCHED AND c.price <> f.price THEN
  UPDATE SET price = f.price
WHEN NOT MATCHED BY TARGET THEN
  INSERT (sku, price) VALUES (f.sku, f.price)
WHEN NOT MATCHED BY SOURCE AND c.active THEN
  UPDATE SET active = false
RETURNING merge_action() AS action, c.sku, c.price, c.active;
--  action |   sku   |  price  | active
-- --------+---------+---------+--------
--  UPDATE | PEN-01  |   22.00 | t
--  INSERT | LAMP-01 | 1200.00 | t
--  UPDATE | BAG-02  |  900.00 | f

SELECT * FROM catalog ORDER BY sku;
--    sku   |  price  | active
-- ---------+---------+--------
--  BAG-02  |  900.00 | f
--  BOOK-07 |  350.00 | t
--  LAMP-01 | 1200.00 | t
--  PEN-01  |   22.00 | t
```
- `MERGE` arrived in PG 15; `WHEN NOT MATCHED BY SOURCE`, `RETURNING` and `merge_action()` in PG 17.
- `BOOK-07` matched but the price was the same, so no branch ran for it.
- The order of rows from `RETURNING` follows the join and is not guaranteed; add a wrapping query with `ORDER BY` if you need a fixed order.
- `INSERT ... ON CONFLICT` is still the better choice for **concurrent** single-row upserts; `MERGE` is for batch syncs.
</details>

## ===== Interview Questions =====
Short answers – say them in your own words in the interview.

### MVCC
**1. What is MVCC in PostgreSQL?**
Multi-Version Concurrency Control. An `UPDATE` does not overwrite a row; it writes a **new version** and marks the old one as expired. Each transaction sees the versions that were committed when its **snapshot** was taken. Result: **readers never block writers and writers never block readers**.

**2. What are `xmin` and `xmax`?**
Hidden system columns on every row version. `xmin` = id of the transaction that **created** the version; `xmax` = id of the transaction that **deleted/updated** it (0 if still live). Visibility checks compare them with your snapshot. You can see them: `SELECT xmin, xmax, * FROM t;`.

**3. What is a dead tuple, and why does it matter?**
An old row version that no running transaction can see any more. It still takes space in the table and indexes (**bloat**) until `VACUUM` removes it. Many updates/deletes + slow vacuum = big, slow tables.

**4. What is transaction ID wraparound?**
Transaction ids are 32-bit, so after about 2 billion transactions they wrap around and old rows could look like they're "in the future". Vacuum **freezes** old rows (marks them visible to everyone) to prevent this. If freezing falls too far behind, Postgres refuses new writes to protect the data. Watch `age(datfrozenxid)` in `pg_database`.

### VACUUM and autovacuum
**5. What does VACUUM do?**
Marks space of dead tuples as **reusable**, updates the **visibility map** (helps index-only scans), and **freezes** old rows. It does not usually give space back to the OS and does not block normal reads/writes.

**6. VACUUM vs VACUUM FULL?**
`VACUUM` – online, reuses space inside the file. `VACUUM FULL` – rewrites the whole table into a new compact file and returns space to the OS, but takes an **ACCESS EXCLUSIVE lock** (no reads or writes) for the whole time. Tools like `pg_repack` do it online.

**7. What is autovacuum and when does it run on a table?**
A background launcher with workers that run `VACUUM` and `ANALYZE` automatically. A table is vacuumed when dead tuples > `autovacuum_vacuum_threshold` (50) + `autovacuum_vacuum_scale_factor` (0.2) × rows. For big tables, lower the scale factor per table: `ALTER TABLE t SET (autovacuum_vacuum_scale_factor = 0.02);`.

**8. What does ANALYZE do?**
Samples the table and stores **statistics** (`pg_statistic`, readable via `pg_stats`): null fraction, distinct values, most common values, histograms. The planner uses them to estimate row counts. Bad stats → bad plans.

### WAL
**9. What is the WAL?**
Write-Ahead Log. Every change is first written to the WAL (in `pg_wal/`) and flushed to disk at `COMMIT`; the data files are updated later. After a crash, Postgres **replays** the WAL from the last checkpoint. It gives **durability** and is also the base of replication and point-in-time recovery.

**10. What is a checkpoint?**
A point where all dirty pages in shared buffers are written to the data files, so WAL before that point is no longer needed for crash recovery. Controlled by `checkpoint_timeout` and `max_wal_size`. Too frequent → lots of I/O; too rare → long recovery.

**11. What does `synchronous_commit = off` do?**
`COMMIT` returns before the WAL is flushed. Much faster for many small transactions; a crash may lose the last fraction of a second of commits, but the database **stays consistent** (no corruption). Can be set per transaction.

### Isolation levels
**12. Which isolation levels does PostgreSQL support, and what's the default?**
Read Committed (**default**), Repeatable Read, Serializable. Read Uncommitted is accepted but behaves as Read Committed – Postgres never shows dirty reads.

**13. Read Committed vs Repeatable Read?**
Read Committed takes a **new snapshot for every statement**, so two identical `SELECT`s in one transaction may differ. Repeatable Read takes **one snapshot for the whole transaction**. In Postgres Repeatable Read also prevents phantoms.

**14. What does Serializable add?**
It uses **SSI** (Serializable Snapshot Isolation): it watches read/write dependencies and aborts one transaction if the result could not happen in some serial order (e.g. write skew). The app must **retry** on SQLSTATE `40001`.

**15. What is a lost update and how do you prevent it?**
Two transactions read the same value, both compute, the second write overwrites the first. Fix: do it in one statement (`SET qty = qty - 1`), lock the row with `SELECT ... FOR UPDATE`, use Repeatable Read/Serializable (and retry), or optimistic locking with a version column.

### Index types
**16. Which index types does Postgres have?**
- **B-tree** (default): `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'abc%'` (with C collation or `text_pattern_ops`)
- **Hash**: only `=`
- **GIN**: "contains" searches – `jsonb`, arrays, full-text `tsvector`, `pg_trgm`
- **GiST**: geometric/range/nearest-neighbour, PostGIS, exclusion constraints
- **SP-GiST**: space-partitioned data (quad-trees, IP ranges)
- **BRIN**: tiny "block range" summary index for huge, naturally ordered tables (time-series)

**17. What is a partial index and an expression index?**
Partial: has a `WHERE` – only indexes some rows (`WHERE status = 'open'`). Expression: indexes a computed value (`lower(email)`); the query must use the **same expression**, and the function must be IMMUTABLE.

**18. What is a covering index / index-only scan?**
`CREATE INDEX ... (a) INCLUDE (b)` stores extra columns in the index leaves. If a query needs only indexed columns and the visibility map says the pages are all-visible, Postgres answers **from the index alone** (Index Only Scan) without touching the table.

**19. Why create indexes with CONCURRENTLY?**
`CREATE INDEX` blocks writes to the table until it finishes. `CREATE INDEX CONCURRENTLY` lets writes continue (takes longer, can't run in a transaction block, may leave an `INVALID` index if it fails – drop and retry).

### EXPLAIN ANALYZE
**20. EXPLAIN vs EXPLAIN ANALYZE?**
`EXPLAIN` shows the **planned** tree with **estimated** costs and rows. `EXPLAIN ANALYZE` **really runs** the query and adds **actual** time, rows and loops. Careful: it really executes `INSERT/UPDATE/DELETE` – wrap in `BEGIN; ... ROLLBACK;`.

**21. What do you look for in a plan?**
1. Big gap between **estimated rows** and **actual rows** → stale stats or correlated columns (`ANALYZE`, extended statistics).
2. **Seq Scan** on a large table with a selective filter → missing index.
3. **Nested Loop** with many loops over a big inner side.
4. Sort or hash **spilling to disk** ("external merge", "Batches: 4") → raise `work_mem`.
5. With `BUFFERS`: many `read` pages = I/O-bound.

**22. Name the scan and join types.**
Scans: Seq Scan, Index Scan, Index Only Scan, Bitmap Index Scan + Bitmap Heap Scan. Joins: Nested Loop (small/indexed inner side), Hash Join (big unsorted equality joins), Merge Join (both inputs sorted).

### Roles and security
**23. User vs role?**
In Postgres they are the same object. A **role** with `LOGIN` is what other systems call a user (`CREATE USER` = `CREATE ROLE ... LOGIN`). Roles can be members of other roles (groups) and inherit their privileges.

**24. How do you give read-only access to a schema, including future tables?**
`GRANT USAGE ON SCHEMA app TO reader; GRANT SELECT ON ALL TABLES IN SCHEMA app TO reader; ALTER DEFAULT PRIVILEGES IN SCHEMA app GRANT SELECT ON TABLES TO reader;` – or since PG 14 just grant the built-in role `pg_read_all_data`.

**25. What are pg_hba.conf and Row-Level Security?**
`pg_hba.conf` decides **who may connect** from where and with what auth method (`scram-sha-256`, `peer`, `cert`...). **RLS** (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY` + `CREATE POLICY`) decides **which rows** a role can see or change – e.g. each tenant only sees its own rows.

### Extensions
**26. What is an extension? Name useful ones.**
A packaged add-on (types, functions, operators, indexes) installed with `CREATE EXTENSION name;`. Useful: `pg_stat_statements` (query stats), `pg_trgm` (fuzzy/LIKE search), `postgis` (geo), `pgcrypto` (hashing/encryption), `uuid-ossp`, `hstore`, `citext` (case-insensitive text), `pgvector` (vector similarity), `postgres_fdw` (query other servers).

**27. How do you find slow queries?**
Enable `pg_stat_statements` (add it to `shared_preload_libraries`, restart, `CREATE EXTENSION`), then sort `pg_stat_statements` by `total_exec_time` or `mean_exec_time`. Also `log_min_duration_statement` and `auto_explain` for the plans.

### Replication and HA
**28. Streaming vs logical replication?**
**Streaming (physical)**: the standby replays the primary's WAL byte by byte – a full copy of the **whole cluster**, read-only, same major version. **Logical**: publishes row changes of **chosen tables** (`CREATE PUBLICATION` / `CREATE SUBSCRIPTION`); the subscriber is writable and can be another major version – used for upgrades and partial copies.

**29. Synchronous vs asynchronous replication?**
Async (default): the primary commits without waiting – a failover may lose the latest commits. Sync (`synchronous_standby_names`): commit waits until a standby confirms – no data loss, but higher commit latency and writes stall if the standby is down.

**30. What is a replication slot?**
A server object that remembers how far a replica/subscriber has consumed WAL, so the primary **keeps** the WAL it still needs. Danger: an abandoned slot keeps WAL forever and can fill the disk – monitor `pg_replication_slots`.

### Partitioning
**31. What is declarative partitioning and which types exist?**
One logical table split into child tables by a key: `PARTITION BY RANGE` (dates), `LIST` (region codes), `HASH` (spread evenly). Queries see one table; the planner skips irrelevant partitions (**partition pruning**).

**32. Why partition?**
Very large tables: faster queries that hit one partition, cheap removal of old data (`DROP`/`DETACH PARTITION` instead of a huge `DELETE`), smaller indexes and vacuum per partition. Not a fix for small tables – it adds planning overhead.

**33. Limits to remember?**
Primary keys / unique constraints must **include the partition key**. Rows with no matching partition fail unless a `DEFAULT` partition exists. Too many partitions slow down planning.

### Connection pooling
**34. Why is a pooler needed with Postgres?**
Each connection is a separate **OS process** with its own memory; thousands of connections waste RAM and CPU on context switches. A pooler like **PgBouncer** keeps a few real server connections and shares them among many clients.

**35. Session vs transaction pooling?**
Session mode: a client keeps one server connection until it disconnects (safe, little gain). Transaction mode: the server connection is returned after each transaction (big gain), but session state does not survive – `SET`, advisory locks, `LISTEN`, temp tables and (older PgBouncer) prepared statements can break.

### JSON vs JSONB
**36. json vs jsonb?**
`json` stores the **exact text** (keeps spaces, key order, duplicate keys) and re-parses on every use. `jsonb` stores a **parsed binary** form: removes duplicates (last key wins), doesn't keep key order, is slightly slower to insert but much faster to query, and supports **GIN indexes** and operators like `@>`, `?`, `?|`. Use `jsonb` unless you must keep the original text.

**37. How do you index jsonb?**
`CREATE INDEX ON t USING gin (doc);` (supports `@>`, `?`, `?|`, `?&`) or `gin (doc jsonb_path_ops)` (smaller/faster, only `@>`). For one hot key, a B-tree **expression index**: `CREATE INDEX ON t ((doc ->> 'email'));`.

### Sequences vs identity
**38. SERIAL vs IDENTITY?**
`serial` is shorthand that creates a sequence + `DEFAULT nextval(...)` – old, not SQL-standard, and permissions/ownership of the sequence must be handled separately. `GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY` is SQL-standard, tied to the column, and `ALWAYS` blocks accidental manual values (unless `OVERRIDING SYSTEM VALUE`). Prefer identity.

**39. Why do sequence values have gaps?**
`nextval()` is **never rolled back** (so concurrent transactions don't wait for each other). A rolled-back insert, a failed insert, or cached values lost at crash leave gaps. Never rely on ids being gap-free; use a separate counter table if you truly need that.

**40. How do you fix a sequence after loading data with explicit ids?**
`SELECT setval(pg_get_serial_sequence('t', 'id'), (SELECT max(id) FROM t));` – otherwise the next insert collides with existing ids. For identity you can also use `ALTER TABLE t ALTER COLUMN id RESTART WITH n;`.

## ===== Cheat Sheet =====

### psql: connecting and meta-commands
```bash
psql -h localhost -p 5432 -U asha -d college          # connect
psql -d college -c "SELECT count(*) FROM students"    # run one command and exit
psql -d college -f setup.sql -v ON_ERROR_STOP=1       # run a file, stop at first error
psql -d college -At -c "SELECT name FROM students"    # unaligned, tuples only (good for scripts)
createdb college && dropdb college                    # create / drop a database from the shell
pg_dump -Fc -d college -f college.dump                # backup (custom format)
pg_restore -d college_copy college.dump               # restore it
```

| Meta-command | Shows / does |
|---|---|
| `\l` | list databases |
| `\c dbname [user]` | connect to another database |
| `\dn` | schemas |
| `\dt [pattern]` / `\dt+` | tables (with size) |
| `\d name` / `\d+ name` | describe table: columns, indexes, constraints, triggers |
| `\di`, `\dv`, `\dm`, `\ds` | indexes, views, materialized views, sequences |
| `\df [pattern]` / `\sf fn` | functions & procedures / show a function's source |
| `\du` | roles |
| `\dp table` | access privileges |
| `\dx` | installed extensions |
| `\x [auto]` | expanded (vertical) output |
| `\timing on` | show run time of each query |
| `\e` | edit the last query in your editor |
| `\i file.sql` | run a file |
| `\copy t FROM 'f.csv' CSV HEADER` | client-side CSV import (no superuser needed) |
| `\set VERBOSITY verbose` | show SQLSTATE and source location of errors |
| `\watch 2` | re-run the last query every 2 seconds |
| `\conninfo`, `\q` | current connection / quit |
| `\?`, `\h CREATE INDEX` | help on meta-commands / SQL syntax |

### DDL in one block
```sql
DROP TABLE IF EXISTS enrolments, students, courses CASCADE;
DROP TYPE IF EXISTS level_t;
CREATE TYPE level_t AS ENUM ('beginner', 'intermediate', 'advanced');

CREATE TABLE courses (
  id     int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code   text NOT NULL UNIQUE,
  level  level_t NOT NULL DEFAULT 'beginner',
  fee    numeric(10,2) CHECK (fee >= 0)
);
CREATE TABLE students (
  id     int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name   text NOT NULL,
  email  text,
  tags   text[] DEFAULT '{}',
  extra  jsonb  DEFAULT '{}'::jsonb,
  joined date   DEFAULT current_date
);
CREATE TABLE enrolments (
  student_id int REFERENCES students ON DELETE CASCADE,
  course_id  int REFERENCES courses  ON DELETE RESTRICT,
  marks      int,
  PRIMARY KEY (student_id, course_id)
);

ALTER TABLE students ADD COLUMN city text;
ALTER TABLE students ALTER COLUMN city SET DEFAULT 'Pune';
ALTER TABLE students RENAME COLUMN city TO home_city;
ALTER TABLE students ADD CONSTRAINT students_email_uq UNIQUE (email);
ALTER TABLE students ADD COLUMN name_upper text GENERATED ALWAYS AS (upper(name)) STORED;
CREATE INDEX students_tags_gin ON students USING gin (tags);
CREATE INDEX students_extra_gin ON students USING gin (extra jsonb_path_ops);
COMMENT ON TABLE students IS 'one row per learner';

SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'students' ORDER BY ordinal_position;
--  column_name | data_type
-- -------------+-----------
--  id          | integer
--  name        | text
--  email       | text
--  tags        | ARRAY
--  extra       | jsonb
--  joined      | date
--  home_city   | text
--  name_upper  | text
```

### DML in one block
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text, city text, marks int);

INSERT INTO students (name, city, marks) VALUES ('Asha','Pune',88), ('Ravi','Delhi',72)
RETURNING id;                                                    -- 1, 2
INSERT INTO students (name, city, marks) SELECT 'Guest ' || g, 'Online', 0 FROM generate_series(1, 3) g;
UPDATE students SET marks = marks + 5 WHERE city = 'Delhi';
DELETE FROM students WHERE name LIKE 'Guest%' AND id > 4;
SELECT id, name, city, marks FROM students ORDER BY id LIMIT 10 OFFSET 0;
--  id |  name   |  city  | marks
-- ----+---------+--------+-------
--   1 | Asha    | Pune   |    88
--   2 | Ravi    | Delhi  |    77
--   3 | Guest 1 | Online |     0
--   4 | Guest 2 | Online |     0
TRUNCATE students RESTART IDENTITY;                              -- empty it, reset ids
```

### Postgres-only syntax at a glance
| Feature | Example |
|---|---|
| Cast shortcut | `'42'::int`, `now()::date` |
| Case-insensitive match | `name ILIKE 'as%'`, regex `name ~* '^a'` |
| Return changed rows | `INSERT/UPDATE/DELETE ... RETURNING *` |
| Upsert | `ON CONFLICT (key) DO UPDATE SET x = EXCLUDED.x` / `DO NOTHING` |
| First row per group | `SELECT DISTINCT ON (k) ... ORDER BY k, t DESC` |
| Conditional aggregate | `count(*) FILTER (WHERE ok)` |
| Series of rows | `generate_series(1, 10)`, `generate_series(d1, d2, '1 day')` |
| Arrays | `ARRAY[1,2]`, `'{a,b}'::text[]`, `x = ANY(arr)`, `arr @> '{a}'`, `unnest(arr)`, `array_agg(x)` |
| JSONB | `doc->'k'`, `doc->>'k'`, `doc #>> '{a,b}'`, `doc @> '{"k":1}'`, `doc ? 'k'`, `jsonb_set`, `doc - 'k'` |
| Strings | `string_agg(name, ', ' ORDER BY name)`, `format('%s has %s', a, b)`, `split_part`, `regexp_replace` |
| Join with a per-row subquery | `FROM a CROSS JOIN LATERAL (SELECT ... WHERE b.x = a.x LIMIT 3) b` |
| Join shortcut | `JOIN t USING (id)` |
| Data-modifying CTE | `WITH d AS (DELETE ... RETURNING *) INSERT INTO archive SELECT * FROM d` |
| Ranges | `int4range(1,10)`, `daterange(d1, d2) && daterange(...)`, `EXCLUDE USING gist` |
| Anonymous code | `DO $$ BEGIN RAISE NOTICE 'hi'; END $$;` |
| Null-safe compare | `a IS DISTINCT FROM b` |
| Table copy | `CREATE TABLE t2 (LIKE t INCLUDING ALL);` |

```sql
SELECT '2026-12-21'::date + 10                       AS cast_and_add,
       'Asha' ILIKE 'a%'                             AS ilike_ok,
       ARRAY[3,1,2] @> ARRAY[2]                      AS arr_contains,
       '{"k":{"n":5}}'::jsonb #>> '{k,n}'            AS json_path,
       format('%s scored %s', 'Ravi', 72)            AS formatted,
       int4range(1, 10) @> 9                         AS in_range,
       (SELECT count(*) FILTER (WHERE g % 2 = 0) FROM generate_series(1, 9) g) AS evens;
--  cast_and_add | ilike_ok | arr_contains | json_path |   formatted    | in_range | evens
-- --------------+----------+--------------+-----------+----------------+----------+-------
--  2026-12-31   | t        | t            | 5         | Ravi scored 72 | t        |     4
```

### PL/pgSQL skeletons
```sql
-- no-run
CREATE OR REPLACE FUNCTION fn(a int, b text DEFAULT 'x')
RETURNS int                       -- or: RETURNS TABLE (c1 int, c2 text) / RETURNS SETOF t / RETURNS void
LANGUAGE plpgsql STABLE           -- IMMUTABLE | STABLE | VOLATILE
AS $$
DECLARE
  v int := 0;
BEGIN
  IF a > 0 THEN v := a; ELSIF a = 0 THEN v := 1; ELSE v := -1; END IF;
  FOR r IN SELECT * FROM t LOOP ... END LOOP;
  RETURN v;                       -- or RETURN QUERY SELECT ...;
EXCEPTION WHEN others THEN
  RAISE NOTICE '% %', SQLSTATE, SQLERRM;
  RETURN NULL;
END $$;

CREATE OR REPLACE PROCEDURE p(x int) LANGUAGE plpgsql AS $$ BEGIN ...; COMMIT; END $$;
CALL p(1);

CREATE FUNCTION trg_fn() RETURNS trigger LANGUAGE plpgsql AS $$ BEGIN NEW.updated_at := now(); RETURN NEW; END $$;
CREATE TRIGGER trg BEFORE UPDATE ON t FOR EACH ROW EXECUTE FUNCTION trg_fn();
DROP TRIGGER IF EXISTS trg ON t;
```

### Admin queries (pg_* catalog views)
These run on any database; the numbers depend on your server, so the comments show the **shape** of the output.

Database and table sizes:
```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE NOT datistemplate ORDER BY pg_database_size(datname) DESC;
-- result: one row per database, e.g.  postgres | 7700 kB

SELECT n.nspname AS schema, c.relname AS table_name,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,      -- table + indexes + TOAST
       pg_size_pretty(pg_relation_size(c.oid))       AS table_only,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'p') AND n.nspname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 10;
-- result: the 10 biggest tables with total / table / index size
```

Running queries and long transactions:
```sql
SELECT pid, usename, datname, state,
       now() - xact_start  AS xact_age,
       now() - query_start AS query_age,
       wait_event_type, wait_event,
       left(query, 60) AS query
FROM pg_stat_activity
WHERE backend_type = 'client backend' AND pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST;
-- result: one row per other client session; look for state = 'idle in transaction' with a big xact_age
```

Locks and who blocks whom:
```sql
SELECT l.pid, l.locktype, l.relation::regclass AS relation, l.mode, l.granted
FROM pg_locks l
WHERE l.relation IS NOT NULL AND l.pid <> pg_backend_pid()
ORDER BY l.pid;
-- result: one row per relation lock held or waited for (granted = f means waiting)

SELECT blocked.pid               AS blocked_pid,
       left(blocked.query, 40)   AS blocked_query,
       blocker.pid               AS blocking_pid,
       left(blocker.query, 40)   AS blocking_query
FROM pg_stat_activity blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid)) AS b(pid) ON true
JOIN pg_stat_activity blocker ON blocker.pid = b.pid;
-- result: empty when nothing is blocked
```

Stop a query or a session (needs rights over that session):
```sql
-- no-run
SELECT pg_cancel_backend(12345);      -- cancel the running query, keep the session
SELECT pg_terminate_backend(12345);   -- kill the whole session
```

Table health: dead tuples, last vacuum/analyze, unused indexes, cache hit ratio:
```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;
-- result: tables with the most dead rows first

SELECT relname AS table_name, indexrelname AS index_name, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE idx_scan = 0 ORDER BY pg_relation_size(indexrelid) DESC;
-- result: indexes never used since stats reset (candidates to drop – check replicas first)

SELECT datname, round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_pct
FROM pg_stat_database WHERE datname = current_database();
-- result: one row; on a healthy OLTP database usually above 99
```

Settings, version, extensions, roles:
```sql
SELECT current_setting('server_version_num')::int >= 170000 AS is_pg17_or_newer;
--  is_pg17_or_newer
-- ------------------
--  t

SELECT name, setting, unit, source FROM pg_settings
WHERE name IN ('shared_buffers', 'work_mem', 'max_connections', 'autovacuum') ORDER BY name;
-- result: 4 rows with your server's values

SELECT extname, extversion FROM pg_extension ORDER BY extname;
-- result: at least  plpgsql | 1.0

SELECT rolname, rolsuper, rolcanlogin FROM pg_roles WHERE rolname !~ '^pg_' ORDER BY rolname;
-- result: your own roles (built-in pg_* roles hidden)
```

## ===== Projects to Build =====
1. **Library system with PL/pgSQL rules** – borrow/return procedures, a trigger that blocks a 4th active loan, and an overdue-fine function using `generate_series` for the calendar.
2. **Multi-tenant SaaS notes app** – every table has `tenant_id`, Row-Level Security policies per tenant, and a roles setup tested with `SET ROLE`.
3. **Event analytics on jsonb** – store raw click events in a monthly-partitioned `jsonb` table with a GIN index, then build daily funnels and retention with window functions.
4. **Audit-everything module** – one generic trigger that logs `INSERT/UPDATE/DELETE` diffs to an `audit` schema, with an "undo" function that rebuilds old rows.
5. **Job queue in Postgres** – a `jobs` table consumed by many workers with `SELECT ... FOR UPDATE SKIP LOCKED`, retries with back-off, and `LISTEN/NOTIFY` to wake workers.
6. **Query-performance lab** – load 1M rows with `generate_series`, record `EXPLAIN (ANALYZE, BUFFERS)` before and after B-tree, partial, BRIN and covering indexes, and watch `pg_stat_statements`.

## Practice questions

1. Why must the columns inside `DISTINCT ON (...)` come first in `ORDER BY`, and what decides which row is kept?
<details><summary>Answer</summary>

`DISTINCT ON` keeps the **first row of each group**, and "first" only makes sense when the rows are sorted with the group columns leading – Postgres requires the `DISTINCT ON` expressions to be the leftmost `ORDER BY` items. The **remaining** `ORDER BY` items (e.g. `placed_at DESC`) decide which row of each group comes first, and so which row is kept.
</details>

2. A table gets 5 million updates a day and keeps growing even though the row count is stable. What is happening, and what do you check?
<details><summary>Answer</summary>

Each update leaves a **dead tuple** (MVCC). If autovacuum does not keep up, the space is not reused, so the table **bloats**. Check `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables`, look for long-running or `idle in transaction` sessions in `pg_stat_activity` (they stop vacuum from removing rows), and old replication slots. Fix: lower `autovacuum_vacuum_scale_factor` for that table, end the long transactions, and if it's already bloated use `pg_repack` (or `VACUUM FULL` in a maintenance window).
</details>

3. `ON CONFLICT DO UPDATE` vs `MERGE` – when do you use which?
<details><summary>Answer</summary>

`INSERT ... ON CONFLICT` is built for **concurrent upserts**: it uses the unique index to guarantee an insert-or-update with no duplicate-key race. It needs a unique constraint/index on the conflict columns. `MERGE` handles **many cases in one batch statement** (update, insert, delete, and since PG 17 rows "not matched by source"), but under concurrency it can still raise unique-violation errors. So: app upserts → `ON CONFLICT`; nightly syncs from a staging table → `MERGE`.
</details>

4. Your partial index `... WHERE status = 'open'` is not used by `WHERE status = $1` in a prepared statement. Why?
<details><summary>Answer</summary>

The planner may only use a partial index when it can **prove** the query's `WHERE` implies the index's `WHERE`. With a parameter (`$1`) and a **generic plan**, it cannot know the value is `'open'`, so the index is not allowed. Fix: write the literal `status = 'open'` in that query, or let Postgres use a custom plan (`plan_cache_mode = force_custom_plan`).
</details>

### One line to remember
Practise the Postgres-only tools – `ON CONFLICT`, `RETURNING`, `DISTINCT ON`, arrays, `jsonb`, `FILTER`, `generate_series`, window functions, recursive CTEs, PL/pgSQL and partial indexes – and know the engine underneath: MVCC + VACUUM, WAL, isolation levels, index types, `EXPLAIN ANALYZE` and the `pg_*` views.
