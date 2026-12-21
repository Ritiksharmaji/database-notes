# BETWEEN Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**BETWEEN** keeps rows where a value lies **inside a range**. **Both ends are included**: `x BETWEEN 10 AND 20` = `x >= 10 AND x <= 20`.
- Works on **numbers**, **dates** and **text**.
- Ideal for range filters (price bands, date windows).

## Syntax
```sql
-- no-run
SELECT column_name(s) FROM table_name
WHERE column_name BETWEEN value_1 AND value_2;
```

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (first_name text, last_name text, age int, hire_date date, salary int);
INSERT INTO employees VALUES
 ('Asha','Bose',24,'2021-03-15',52000),
 ('Ravi','Kapoor',29,'2022-07-01',41000),
 ('Neha','Mehta',31,'2020-11-20',68000),
 ('Karan','Rao',22,'2023-01-10',35000),
 ('Meera','Shah',27,'2022-02-05',45000);

-- intro: age from 24 to 29 (ends included)
SELECT first_name, age FROM employees WHERE age BETWEEN 24 AND 29 ORDER BY age;
--  Asha  | 24
--  Meera | 27
--  Ravi  | 29

-- 1) NOT BETWEEN on text: last names NOT in the range 'C'..'N'
--    text compares letter by letter: 'Kapoor' and 'Mehta' are inside, 'Bose','Rao','Shah' are outside
SELECT first_name, last_name FROM employees
WHERE last_name NOT BETWEEN 'C' AND 'N'
ORDER BY last_name;
--  Asha  | Bose
--  Karan | Rao
--  Meera | Shah

-- 2) BETWEEN dates: hired in 2021 or 2022
SELECT first_name, hire_date FROM employees
WHERE hire_date BETWEEN '2021-01-01' AND '2022-12-31'
ORDER BY hire_date;
--  Asha  | 2021-03-15
--  Meera | 2022-02-05
--  Ravi  | 2022-07-01

-- 3) NOT BETWEEN on numbers: age outside 23..30
SELECT first_name, age FROM employees WHERE age NOT BETWEEN 23 AND 30 ORDER BY age;
--  Karan | 22
--  Neha  | 31

-- 4) BETWEEN together with IN
SELECT first_name, salary FROM employees
WHERE salary BETWEEN 40000 AND 60000
  AND first_name IN ('Asha', 'Ravi', 'Karan')
ORDER BY salary;
--  Ravi | 41000
--  Asha | 52000
-- (Karan is in the name list but 35000 is outside the range)
```
Text trap (my addition): `last_name BETWEEN 'C' AND 'N'` does **not** include `'Nair'`, because `'Nair'` > `'N'`. Use `< 'O'` if you mean "all names starting with C..N".

**In short:** `BETWEEN a AND b` = `>= a AND <= b`.

---
← [EXCEPT Operator](09-except-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [ALL and ANY Operators](11-all-and-any-operators.md) →
