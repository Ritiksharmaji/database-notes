# SQL Database

GeeksforGeeks SQL tutorial — section 02. Notes are in my own words.

This section is about the **database itself** (the container), not the tables inside it.

Important for practice: commands like `CREATE DATABASE`, `DROP DATABASE` and `ALTER DATABASE ... RENAME` work on the whole server, so they are in `-- no-run` blocks here. I ran each of them by hand in `psql` (connected to the `postgres` database, using throwaway names) and copied the **real PostgreSQL 17 output** into the comments.

```
 One database server (cluster)
 ├── database: postgres
 ├── database: college_db
 │     └── schema: public
 │           ├── table: students
 │           └── table: courses
 └── database: shop_db
       └── schema: public
             └── table: orders
 A database = a separate container for related tables and other objects.
```

## Topics

- [x] SQL CREATE DATABASE → [`01-sql-create-database.md`](01-sql-create-database.md)
- [x] SQL Select Database (USE) → [`02-sql-select-database.md`](02-sql-select-database.md)
- [x] SQL Rename Database → [`03-sql-rename-database.md`](03-sql-rename-database.md)
- [x] SQL DROP DATABASE → [`04-sql-drop-database.md`](04-sql-drop-database.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
