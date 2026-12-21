# Cursors
> Part of **Miscellaneous SQL Topics** (GeeksforGeeks SQL tutorial, section 14). Notes are in my own words.


A **cursor** lets you walk through a query result **one row at a time**, like a pointer moving down the rows. Use it when each row needs **its own logic** (conditional work, step-by-step updates). Cursors are mostly used in procedural SQL: **PL/SQL** (Oracle), **T-SQL** (SQL Server) and **PL/pgSQL** (Postgres).

```
result set           cursor
+--------+-------+
| Asha   | 90000 |  <-- FETCH 1
| Ravi   | 75000 |  <-- FETCH 2
| Neha   | 60000 |  <-- FETCH 3
+--------+-------+
```

## Types of cursors

### Implicit cursors
Created **automatically** by the database for every `INSERT`, `UPDATE`, `DELETE` (and single-row `SELECT INTO`). You don't declare them. In Oracle PL/SQL you read their status with attributes:

| Oracle attribute (`SQL%...`) | Meaning | PL/pgSQL equivalent (my addition) |
|---|---|---|
| `%FOUND` | the last statement touched at least one row | `FOUND` |
| `%NOTFOUND` | it touched no rows | `NOT FOUND` |
| `%ROWCOUNT` | how many rows were touched | `GET DIAGNOSTICS n = ROW_COUNT` |
| `%ISOPEN` | always FALSE for implicit cursors (closed automatically) | — |

With `FORALL` (bulk DML) Oracle adds `%BULK_ROWCOUNT` (rows touched by each element) and `%BULK_EXCEPTIONS` (errors per element, with `SAVE EXCEPTIONS`).

```sql
-- no-run
-- Oracle PL/SQL: implicit cursor after a bulk salary update
BEGIN
    UPDATE employees SET salary = salary * 1.10 WHERE dept = 'IT';
    IF SQL%FOUND THEN
        DBMS_OUTPUT.PUT_LINE(SQL%ROWCOUNT || ' rows updated');
    END IF;
END;
```

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    n int;
BEGIN
    UPDATE staff SET salary = salary + 5000 WHERE dept = 'IT';
    GET DIAGNOSTICS n = ROW_COUNT;
    IF FOUND THEN
        RAISE NOTICE '% rows updated', n;
    END IF;
END;
$$;
-- NOTICE:  2 rows updated
```

A **`FOR row IN query LOOP`** also uses an implicit cursor — the database opens, fetches and closes it for you:

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    r record;
BEGIN
    FOR r IN SELECT name FROM staff ORDER BY name LOOP
        RAISE NOTICE 'employee: %', r.name;
    END LOOP;
END;
$$;
-- NOTICE:  employee: Asha
-- NOTICE:  employee: Neha
-- NOTICE:  employee: Ravi
```

### Explicit cursors
**You** declare them and control every step. Use them when you need manual looping, per-row logic, or to move around the result.

## Cursor life cycle

1. **DECLARE** — tie a name to a query.
2. **OPEN** — run the query and prepare the result.
3. **FETCH** — read rows. Directions: `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ABSOLUTE n`, `RELATIVE n` (moving backward needs a **scrollable** cursor).
4. **CLOSE** — release the result set.
5. **DEALLOCATE** — remove the cursor definition from memory (SQL Server). In Postgres, `CLOSE` is enough.

```sql
-- no-run
-- SQL Server T-SQL
DECLARE emp_cur SCROLL CURSOR FOR SELECT name, salary FROM employees;
OPEN emp_cur;
FETCH FIRST FROM emp_cur;
FETCH NEXT  FROM emp_cur;
FETCH LAST  FROM emp_cur;
CLOSE emp_cur;
DEALLOCATE emp_cur;
```

### Explicit cursor in PL/pgSQL

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000);

DO $$
DECLARE
    cur CURSOR FOR SELECT name, salary FROM staff ORDER BY salary DESC;
    v_name   text;
    v_salary int;
BEGIN
    OPEN cur;
    LOOP
        FETCH cur INTO v_name, v_salary;
        EXIT WHEN NOT FOUND;
        RAISE NOTICE '% earns %', v_name, v_salary;
    END LOOP;
    CLOSE cur;
END;
$$;
-- NOTICE:  Asha earns 90000
-- NOTICE:  Ravi earns 75000
-- NOTICE:  Neha earns 60000
```

### SQL-level cursor: DECLARE / FETCH inside a transaction

In plain SQL (outside PL/pgSQL) a cursor must live **inside a transaction** (unless declared `WITH HOLD`).

```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (name text, dept text, salary int);
INSERT INTO staff VALUES ('Asha','IT',90000), ('Ravi','IT',75000), ('Neha','HR',60000), ('Karan','HR',58000);

BEGIN;
DECLARE staff_cur SCROLL CURSOR FOR SELECT name, salary FROM staff ORDER BY salary DESC;
FETCH FIRST FROM staff_cur;        -- Asha  | 90000
FETCH NEXT FROM staff_cur;         -- Ravi  | 75000
FETCH LAST FROM staff_cur;         -- Karan | 58000
FETCH PRIOR FROM staff_cur;        -- Neha  | 60000
FETCH ABSOLUTE 2 FROM staff_cur;   -- Ravi  | 75000
FETCH RELATIVE 1 FROM staff_cur;   -- Neha  | 60000
FETCH 2 FROM staff_cur;            -- Karan | 58000  (only 1 row left)
CLOSE staff_cur;
COMMIT;
```

## Common cursor errors

| Error | Cause | Fix |
|---|---|---|
| **Duplicate value** | the per-row insert breaks a unique key | catch it in an `EXCEPTION` block, or check `EXISTS` / use `ON CONFLICT` first |
| **Invalid cursor state** | fetching from a cursor that is not open or already closed | open before fetch; don't use after close |
| **Lock timeout** | a cursor holds row locks (e.g. `FOR UPDATE`) too long | right isolation level, short transactions, release locks quickly |

## Implicit vs explicit cursors

| | Implicit | Explicit |
|---|---|---|
| Created | automatically by the DB | declared by you |
| Control | none — DB opens/closes it | full — open, fetch, close |
| Typical use | single DML statements, simple `FOR` loops | complex row-by-row logic, scrolling |
| Flexibility / speed | less flexible, faster | more flexible, more overhead |

## Advantages
- Row-by-row processing with **custom logic per row**.
- Good for **iterative** jobs.
- Can handle complex / **hierarchical** processing.
- Easy **conditional** actions per row.
- A fallback when a set-based query can't express the logic.

## Limitations
- **Slow** — one row at a time instead of a set.
- More **memory** and **lock** overhead.
- Multi-step, **verbose** code.
- **Bad on large tables** — prefer a single `UPDATE ... FROM` or window functions.

**One line to remember:** Cursor = row-by-row pointer (declare, open, fetch, close); use it only when a set-based query can't do the job.

---
← [Window Functions](07-window-functions.md) | [Section overview](README.md) · [Quick view](notes.md) | [CTE (Common Table Expression)](09-cte.md) →
