# SQL Functions — quick view
> Source topics: GeeksforGeeks SQL tutorial, section 8. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Date functions](01-date-functions-in-sql.md) | Get parts, format and do math on dates; MySQL names mapped to Postgres. |
| 02 | [String functions](02-string-functions-in-sql.md) | Join, cut, search, pad and clean text inside a query. |
| 03 | [Numeric functions](03-numeric-functions-in-sql.md) | ceil up, floor down, round nearest, trunc cut, plus mod, power, log. |
| 04 | [Statistical functions](04-statistical-functions-in-sql.md) | avg, variance, stddev, percentiles and correlation; NULLs ignored. |
| 05 | [JSON in SQL](05-working-with-json-in-sql.md) | SQL Server keeps JSON as text; Postgres has real `json` / `jsonb` types. |
| 06 | [Data type conversion](06-data-type-conversion-in-sql.md) | Implicit (automatic) vs explicit `CAST(x AS type)` or `x::type`. |
| 07 | [LTRIM()](07-sql-ltrim-function.md) | Removes spaces (or a set of characters) from the left. |
| 08 | [UPPER()](08-sql-upper-function.md) | Turns letters to uppercase; handy for case-insensitive compare. |
| 09 | [RTRIM()](09-sql-rtrim-function.md) | Removes spaces (or a set of characters) from the right. |
| 10 | [Regular expressions](10-regular-expressions-in-sql.md) | Search, validate, extract and replace text with patterns. |
| 11 | [Mini project: bookstore](11-mini-project-bookstore-analysis.md) | One bookstore database cleaned and analysed with every function type. |

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
-- dates
SELECT now(), current_date, d::date, EXTRACT(YEAR FROM d),
       d + 10, d + INTERVAL '1 month', d1 - d2,          -- days between
       age(d1, d2), to_char(d, 'DD/MM/YY');

-- text
SELECT concat(a, ' ', b), a || ' ' || b, length(s), upper(s), lower(s),
       replace(s, '-', '/'), substring(s FROM 1 FOR 4), left(s, 5),
       strpos(s, '@'), trim(s), ltrim(s, '0'), rtrim(s, '!'),
       lpad(s, 6, '0'), repeat(' ', 3), concat_ws(', ', a, b);

-- numbers
SELECT abs(x), ceil(x), floor(x), round(x, 2), trunc(x, 2),
       mod(a, b), power(b, e), sqrt(x), ln(x), log(x), random();

-- statistics
SELECT avg(c), stddev_pop(c), var_samp(c),
       percentile_cont(0.5) WITHIN GROUP (ORDER BY c) AS median,
       corr(a, b)
FROM t;

-- conversion
SELECT CAST('15000' AS integer), '42'::int, to_date(s, 'DD/MM/YYYY'),
       to_number(s, '9G999D99'), to_char(n, 'FM9,999.00');

-- JSON (jsonb)
SELECT info->'address'->>'city', info#>>'{address,pin}', info->'skills'->>0
FROM t WHERE info @> '{"skills":["SQL"]}' AND info ? 'age';
UPDATE t SET info = jsonb_set(info, '{address,city}', '"Mumbai"');

-- regex
SELECT * FROM t WHERE email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$';
SELECT regexp_replace(phone, '[^0-9]', '', 'g'), substring(s FROM '[0-9]+');
```

## Same thing in other databases

| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| Today | `CURDATE()` | — | `current_date` |
| Add days | `DATE_ADD(d, INTERVAL 1 MONTH)` | — | `d + INTERVAL '1 month'` |
| Days between | `DATEDIFF(d1, d2)` | — | `d1 - d2` |
| Format a date | `DATE_FORMAT(d, '%W %M %Y')` | — | `to_char(d, 'Day Month YYYY')` |
| Position of text | `INSTR(s, sub)` | — | `strpos(s, sub)` |
| Natural log | `LOG(x)` | `LOG(x)` | `ln(x)` (`log(x)` is base 10) |
| Cut decimals | `TRUNCATE(x, d)` | — | `trunc(x, d)` |
| Text → date | `STR_TO_DATE(s, '%d/%m/%Y')` | `CONVERT(date, s, 103)` | `to_date(s, 'DD/MM/YYYY')` |
| JSON value | — | `JSON_VALUE(j, '$.a')` | `j->>'a'` |
| Edit JSON | — | `JSON_MODIFY(j, '$.a', v)` | `jsonb_set(j, '{a}', v)` |
| Regex match | `REGEXP_LIKE(s, p)` | — | `s ~ p` |

## Traps to remember

- **`concat()` skips NULL, but `||` with a NULL gives NULL.**
- **Postgres `log(x)` is base 10**; use `ln(x)` for the natural log (MySQL/SQL Server `LOG(x)` is natural).
- **`ceil(-4.7)` is -4 and `floor(-4.2)` is -5**; `trunc` always moves towards zero.
- **`date + integer` stays a date, `date + interval` becomes a timestamp.** 31 Jan + 1 month = 28 Feb.
- **MySQL `LENGTH()` counts bytes**; in Postgres `length()` counts characters (`octet_length` counts bytes).
- **Plain `variance()` / `stddev()` are the sample versions in Postgres** (n − 1) but population versions in MySQL.
- **Every aggregate ignores NULL except `count(*)`.**
- **Casting 9.99 to integer rounds to 10** in Postgres; a bad value like `'abc'` fails the whole query.
- **The second argument of LTRIM/RTRIM is a set of characters, not a word:** `ltrim('SQLServer', 'SQL')` strips more than you expect.
- **Postgres `regexp_replace` changes only the first match** unless you add the `'g'` flag.
- **Use `jsonb`, not `json`**: it is parsed, indexable, and removes duplicate keys.

### One line to remember
Functions turn raw columns into answers: **dates** with `+ - EXTRACT to_char`, **text** with `trim upper substring replace`, **numbers** with `round ceil floor`, **stats** with `avg stddev percentile_cont`, **JSON** with `-> ->> @>`, and **patterns** with `~ regexp_replace`.

## Practice questions

1. What does `ltrim('SQLServer', 'SQL')` return in PostgreSQL, and why?
<details><summary>Answer</summary>

It returns `erver`. The second argument is a **set of characters** {S, Q, L}, not a prefix. LTRIM keeps removing any of those letters from the left, so after removing `SQL` it also removes the `S` of `Server`. Use `regexp_replace(s, '^SQL', '')` to remove an exact prefix.
</details>

2. Table `t(x int)` has values 10, 20, NULL, 30. What do `count(*)`, `count(x)` and `avg(x)` return?
<details><summary>Answer</summary>

`count(*)` = 4, `count(x)` = 3, `avg(x)` = 60 / 3 = **20**. Aggregates skip NULL; only `count(*)` counts every row.
</details>

3. Convert this MySQL query to PostgreSQL: `SELECT DATEDIFF('2026-04-10', '2026-03-31'), DATE_ADD('2026-03-31', INTERVAL 7 DAY), DATE_FORMAT('2026-03-31', '%d/%m/%Y');`
<details><summary>Answer</summary>

```sql
SELECT DATE '2026-04-10' - DATE '2026-03-31'  AS days,     -- 10
       DATE '2026-03-31' + 7                  AS plus_7,   -- 2026-04-07
       to_char(DATE '2026-03-31', 'DD/MM/YYYY') AS shown;  -- 31/03/2026
--  days |   plus_7   |   shown
-- ------+------------+------------
--    10 | 2026-04-07 | 31/03/2026
```
</details>

4. In a `jsonb` column `info`, what is the difference between `info->'age'` and `info->>'age'`? How do you find rows where age > 21?
<details><summary>Answer</summary>

`->` returns a **jsonb** value (e.g. `21` as JSON); `->>` returns **text** (`'21'`). To compare as a number, cast the text: `WHERE (info->>'age')::int > 21`.
</details>
