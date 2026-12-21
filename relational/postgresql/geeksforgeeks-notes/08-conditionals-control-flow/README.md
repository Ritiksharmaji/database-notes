# Conditionals and Control Flow

GeeksforGeeks PostgreSQL tutorial — section 08. Notes are in my own words.

This section has two halves:

| Half | Where it runs | Topics |
|---|---|---|
| **Conditional expressions** | inside normal SQL (`SELECT`, `WHERE`, `UPDATE` ...) | `CASE`, `COALESCE`, `NULLIF`, `CAST` / `::` |
| **Control flow** | inside **PL/pgSQL** code (a `DO` block, function, procedure or trigger) | `IF`, `LOOP`, `WHILE`, `FOR`, `EXIT`, `CONTINUE` |

The first group gives back a **value**. The second group decides **which statements run** and **how many times**.

## Topics

- [x] CASE → [`01-case.md`](01-case.md)
- [x] COALESCE → [`02-coalesce.md`](02-coalesce.md)
- [x] NULLIF → [`03-nullif.md`](03-nullif.md)
- [x] CAST and the :: operator → [`04-cast-and-the-operator.md`](04-cast-and-the-operator.md)
- [x] PL/pgSQL basics for this section (my addition) → [`05-pl-pgsql-basics-for-this-section.md`](05-pl-pgsql-basics-for-this-section.md)
- [x] IF statement → [`06-if-statement.md`](06-if-statement.md)
- [x] LOOP statement → [`07-loop-statement.md`](07-loop-statement.md)
- [x] WHILE loop → [`08-while-loop.md`](08-while-loop.md)
- [x] FOR loop → [`09-for-loop.md`](09-for-loop.md)
- [x] EXIT statement → [`10-exit-statement.md`](10-exit-statement.md)
- [x] CONTINUE statement → [`11-continue-statement.md`](11-continue-statement.md)
- [x] Mini project: exam result processor → [`12-mini-project-exam-result-processor.md`](12-mini-project-exam-result-processor.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
