# Database Management

GeeksforGeeks PostgreSQL tutorial — section 02. Notes are in my own words.

How the commands in this file were tested (my addition): database-level commands were run by hand with psql against the `postgres` database using throwaway names that start with `pgnotes_tmp_`, and dropped afterwards. The ```sql blocks that are not marked `-- no-run` create and drop their own throwaway databases, so they run as they are. Throwaway roles start with `pgnotes_role_` and are dropped at the end of each block.

```
 One PostgreSQL server ("cluster")
 +-----------------------------------------------------------+
 |  roles (users) - shared by all databases                  |
 |  tablespaces   - shared by all databases                  |
 |                                                           |
 |  +-----------+  +-----------+  +-----------+  +--------+  |
 |  | postgres  |  | template1 |  | template0 |  | school |  |
 |  | (default) |  | (copied   |  | (clean,   |  | (yours)|  |
 |  |           |  |  for new  |  |  read-    |  |        |  |
 |  |           |  |  DBs)     |  |  only)    |  |        |  |
 |  +-----------+  +-----------+  +-----------+  +--------+  |
 |        each database: schemas -> tables, views, ...       |
 +-----------------------------------------------------------+
 A connection is always to ONE database. To use another one, you reconnect (\c).
```

## Topics

- [x] Create Database → [`01-create-database.md`](01-create-database.md)
- [x] Show Databases → [`02-show-databases.md`](02-show-databases.md)
- [x] ALTER DATABASE → [`03-alter-database.md`](03-alter-database.md)
- [x] Rename Database → [`04-rename-database.md`](04-rename-database.md)
- [x] DROP DATABASE → [`05-drop-database.md`](05-drop-database.md)
- [x] Mini project: Database lifecycle script → [`06-mini-project-database-lifecycle-script.md`](06-mini-project-database-lifecycle-script.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
