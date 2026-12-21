# Set Operators — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 5. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [Rules shared by all set operators](01-rules-shared-by-all-set-operators.md) | Same column count, compatible types, matched by position, one ORDER BY at the end. |
| 02 | [UNION Operator](02-union-operator.md) | Stacks two results and removes duplicate rows. |
| 03 | [UNION ALL](03-union-all.md) | Stacks results and keeps duplicates; faster, so use it by default. |
| 04 | [INTERSECT Operator](04-intersect-operator.md) | Only rows found in **every** query. |
| 05 | [EXCEPT Operator](05-except-operator.md) | Rows of the first query that the second does not have; order matters. |
| 06 | [Combining several set operators (my addition)](06-combining-several-set-operators.md) | INTERSECT binds tighter; UNION and EXCEPT run left to right; use brackets. |
| 07 | [Mini project: Gym branch membership](07-mini-project-gym-branch-membership.md) | Two branches and a trial list, answered only with set operators. |

## Picture

```
   A        B         A UNION B      A INTERSECT B     A EXCEPT B
 ┌───┬─┬───┐        ┌───┬─┬───┐      ┌───┬─┬───┐       ┌───┬─┬───┐
 │   │ │   │        │███│█│███│      │   │█│   │       │███│ │   │
 └───┴─┴───┘        └───┴─┴───┘      └───┴─┴───┘       └───┴─┴───┘
```

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT c1, c2 FROM t1
{ UNION | UNION ALL | INTERSECT | INTERSECT ALL | EXCEPT | EXCEPT ALL }
SELECT c1, c2 FROM t2
ORDER BY c1;                                   -- once, at the very end

SELECT 1 AS id, 'a' AS label
UNION
SELECT 2, NULL;                                -- filler NULL to match column count

SELECT id::text FROM t1 UNION SELECT code FROM t2;   -- cast to make types match

(SELECT x FROM a UNION SELECT x FROM b)
EXCEPT
SELECT x FROM c;                               -- brackets make the order clear
```

## Which operator when

| Operator | Keeps | Duplicates | With `ALL` |
|---|---|---|---|
| `UNION` | rows from either query | removed | — |
| `UNION ALL` | rows from either query | kept | (it is the ALL form) |
| `INTERSECT` | rows in both | removed | row appears **min(m, n)** times |
| `EXCEPT` | rows only in the first | removed | row appears **m − n** times (not below 0) |

| Question | Set operator | Alternative |
|---|---|---|
| "In both" on **whole rows** | `INTERSECT` | `EXISTS` / `JOIN` on a key |
| "Only in A" on **whole rows** | `EXCEPT` | `NOT EXISTS` when you match on a key but need **other columns** |

| Operation | PostgreSQL | MySQL 8.0.31+ | SQL Server | Oracle |
|---|---|---|---|---|
| Intersect | `INTERSECT [ALL]` | `INTERSECT [ALL]` | `INTERSECT` (no ALL) | `INTERSECT` (`ALL` from 21c) |
| Difference | `EXCEPT [ALL]` | `EXCEPT [ALL]` | `EXCEPT` (no ALL) | `MINUS` (`EXCEPT` from 21c) |

## Traps to remember

- **Matched by position, not by name.** Output column names come from the **first** SELECT.
- **ORDER BY / LIMIT inside the first SELECT** is a syntax error; put it at the end or wrap that SELECT in brackets.
- **No promised order:** duplicate removal often uses a hash, so add ORDER BY when order matters.
- **"Missing" rows after UNION** are duplicates it removed — use `UNION ALL`.
- **Duplicates are judged on the whole row:** two "Om" rows with a different second column are both kept.
- **NULLs count as equal** in set operators, unlike `=` in WHERE/JOIN, so INTERSECT can match a NULL-id row that `EXISTS` will not.
- **`A EXCEPT B` ≠ `B EXCEPT A`.**
- **Mixing operators:** INTERSECT runs first; UNION and EXCEPT go left to right.

### One line to remember
UNION (ALL) stacks, INTERSECT keeps the overlap, EXCEPT keeps what only the first query has — same column count, compatible types, one ORDER BY at the end.

## Practice questions
**1.** `SELECT city FROM customers UNION SELECT city FROM suppliers;` returns 8 rows. The same query with `UNION ALL` returns 11. What does that tell you?
<details><summary>Answer</summary>

There are 11 city rows in total, but only 8 distinct cities. So 3 rows were duplicates (a city repeated inside one table, or present in both tables). UNION removed them; UNION ALL kept them.
</details>

**2.** Why does this fail, and how do you fix it? `SELECT id, name FROM a ORDER BY name UNION SELECT id, name FROM b;`
<details><summary>Answer</summary>

`ORDER BY` is not allowed inside a branch of a set operation, so Postgres reports `syntax error at or near "UNION"`. Move it to the end so it sorts the combined result, or wrap the first SELECT in parentheses if you really want to sort/limit just that branch.

```sql
DROP TABLE IF EXISTS a CASCADE;
DROP TABLE IF EXISTS b CASCADE;
CREATE TABLE a (id int, name text); CREATE TABLE b (id int, name text);
INSERT INTO a VALUES (1, 'Ravi'); INSERT INTO b VALUES (2, 'Asha');

SELECT id, name FROM a UNION SELECT id, name FROM b ORDER BY name;
--  id | name
-- ----+------
--   2 | Asha
--   1 | Ravi
```
</details>

**3.** Table `x` holds values 1, 1, 1, 2 and table `y` holds 1, 3. What do `x EXCEPT y`, `x EXCEPT ALL y` and `x INTERSECT ALL y` return?
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS x CASCADE;
DROP TABLE IF EXISTS y CASCADE;
CREATE TABLE x (v int); CREATE TABLE y (v int);
INSERT INTO x VALUES (1), (1), (1), (2);
INSERT INTO y VALUES (1), (3);

SELECT v FROM x EXCEPT SELECT v FROM y;
--  v
-- ---
--  2
SELECT v FROM x EXCEPT ALL SELECT v FROM y ORDER BY v;
--  v
-- ---
--  1
--  1
--  2
SELECT v FROM x INTERSECT ALL SELECT v FROM y;
--  v
-- ---
--  1
```
- `EXCEPT`: every 1 is removed because 1 exists in y -> just 2.
- `EXCEPT ALL`: one copy of 1 is removed for the one 1 in y -> 1, 1, 2.
- `INTERSECT ALL`: min(3, 1) = one 1.
</details>

**4.** `SELECT 1 UNION SELECT 'x';` fails with `invalid input syntax for type integer: "x"`. Why does Postgres try to make `'x'` an integer?
<details><summary>Answer</summary>

`'x'` is an untyped literal. Postgres picks one result type for each column of a UNION, and here the only known type is `integer` (from `1`), so it tries to read `'x'` as an integer and fails. Make the types agree on purpose, e.g. `SELECT 1::text UNION SELECT 'x';`.
</details>

