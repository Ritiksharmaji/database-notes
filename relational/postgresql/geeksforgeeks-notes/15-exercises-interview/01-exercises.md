# Exercises
> Part of **PostgreSQL Exercises, Interview Questions and Cheat Sheet** (GeeksforGeeks PostgreSQL tutorial, section 15). Notes are in my own words.

How to use them:
1. Read the task and write your own answer first.
2. Open "Answer". Each answer **creates its own small tables** (it drops them first), so you can paste it into any empty database and run it.
3. Compare your output with the `-- result` comment under the query.

Level guide: **1–10 easy**, **11–20 medium**, **21–30 hard**.

## Easy

### Exercise 1 – Case-insensitive search and casts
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

### Exercise 2 – Get generated ids back with RETURNING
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

### Exercise 3 – Insert only if new (ON CONFLICT DO NOTHING)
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

### Exercise 4 – UPSERT that adds to a counter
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

### Exercise 5 – A calendar with generate_series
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

### Exercise 6 – Array column search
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

### Exercise 7 – Group values into a list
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

### Exercise 8 – Conditional counts with FILTER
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

### Exercise 9 – Latest row per group with DISTINCT ON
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

### Exercise 10 – Monthly revenue with date_trunc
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

## Medium

### Exercise 11 – UPDATE with a join (UPDATE ... FROM)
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

### Exercise 12 – DELETE with a join and keep what you deleted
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

### Exercise 13 – Query inside jsonb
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

### Exercise 14 – Build JSON from tables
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

### Exercise 15 – Change and remove keys in jsonb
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

### Exercise 16 – Top 2 earners per department (window function)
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

### Exercise 17 – Running total and 3-day moving average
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

### Exercise 18 – Change from the previous reading (LAG)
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

### Exercise 19 – Fill missing days with zero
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

### Exercise 20 – Array functions and unnest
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

## Hard

### Exercise 21 – Org chart with a recursive CTE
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

### Exercise 22 – Total cost of a product (recursive bill of materials)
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

### Exercise 23 – Longest login streak (gaps and islands)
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

### Exercise 24 – PL/pgSQL search function returning a table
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

### Exercise 25 – A safe function with exception handling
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

### Exercise 26 – Trigger that maintains updated_at and a version number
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

### Exercise 27 – Trigger that keeps stock correct and blocks overselling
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

### Exercise 28 – Partial unique index: one active email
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

### Exercise 29 – Partial index for a hot subset, and prove it's used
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

### Exercise 30 – Sync a table from a staging feed with MERGE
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

---
[Section overview](README.md) · [Quick view](notes.md) | [Interview Questions](02-interview-questions.md) →
