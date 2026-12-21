# SQL Injection
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

**SQL injection (SQLi)** is a security hole in an application. It happens when the app **builds an SQL statement by gluing user input into the SQL text**. A user can then type input that **changes the meaning of the query** instead of being treated as plain data.

Why it matters:
- Caused by **missing or weak input handling** when queries are built.
- Can **leak private data** – passwords, emails, card or bank records.
- Can **bypass login** (authentication bypass).
- Can lead to **full control** of the database and sometimes the server.
- It is fully **preventable** with safe coding.

## The vulnerable pattern
Application code (illustration, not run):
```python
# no-run: illustration only – DO NOT write code like this
user = request.form["username"]
pwd  = request.form["password"]
sql  = "SELECT * FROM users WHERE username = '" + user + "' AND password = '" + pwd + "'"
cursor.execute(sql)
```
If someone types `' OR '1'='1` as the password, the text becomes:
```sql
-- no-run
SELECT * FROM users WHERE username = 'x' AND password = '' OR '1'='1';
-- AND binds tighter than OR, so this is:  (username = 'x' AND password = '') OR TRUE
-- => every row matches, the login "succeeds"
```
The quote in the input **closed the string early**, and the rest became **SQL code**. That is the whole idea of injection: **data escaping into code**.

## Seeing it safely inside Postgres
The same mistake can happen inside the database, in dynamic SQL (`EXECUTE` with string concatenation). The safe version passes values with `USING` so they are only ever data.
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);   -- plain text only for the demo
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

-- UNSAFE: user input is glued into the SQL text
CREATE OR REPLACE FUNCTION login_unsafe(p_user TEXT, p_pass TEXT) RETURNS BIGINT AS $$
DECLARE n BIGINT;
BEGIN
  EXECUTE 'SELECT count(*) FROM site_user WHERE username = ''' || p_user ||
          ''' AND password = ''' || p_pass || '''' INTO n;
  RETURN n;
END $$ LANGUAGE plpgsql;

-- SAFE: placeholders $1, $2 + USING – input can never become SQL
CREATE OR REPLACE FUNCTION login_safe(p_user TEXT, p_pass TEXT) RETURNS BIGINT AS $$
DECLARE n BIGINT;
BEGIN
  EXECUTE 'SELECT count(*) FROM site_user WHERE username = $1 AND password = $2'
    INTO n USING p_user, p_pass;
  RETURN n;
END $$ LANGUAGE plpgsql;

SELECT login_unsafe('asha', 'wrong')        AS unsafe_normal,
       login_unsafe('x', ''' OR ''1''=''1') AS unsafe_injected,
       login_safe('x', ''' OR ''1''=''1')   AS safe_injected,
       login_safe('asha', 's3cret')         AS safe_correct;
--  unsafe_normal | unsafe_injected | safe_injected | safe_correct
-- ---------------+-----------------+---------------+--------------
--              0 |               3 |             0 |            1
```
With the unsafe function, the injected password matched **all 3 users**. With the safe one, the same text is just a (wrong) password.

## Security levels (how protection improves) – from a practice lab
Security trainers use deliberately weak practice apps with "low / medium / high" settings to show the difference:

| Level | What the code does | Result |
|---|---|---|
| **Low** | glues input straight into the query, no checks | a stray quote causes an SQL error; crafted input returns extra rows or other tables |
| **Medium** | **escapes** quotes (adds a backslash before them) | stops simple quote tricks, but **numeric** inputs (no quotes around them) can still be abused – **escaping alone is not enough** |
| **High** | **prepared statements** with placeholders | input is always data; the usual attacks fail |

## Types of SQL injection (concepts only)
SQLi types are grouped by **how the attacker gets information back**.

| Group | Type | How information leaks | Main defence besides parameters |
|---|---|---|---|
| **In-band** (answer comes in the same response) | **Error-based** | the app shows raw database **error messages**, which reveal the DB product, version, table and column names | never show raw DB errors to users |
| | **Union-based** | an extra `SELECT` is attached with `UNION`, so rows from **another table** are shown in the page. It only works when the column **count, order and types match** the original query | least privilege (the app account cannot read other tables) |
| **Blind / inferential** (no data shown) | **Boolean-based** | the attacker asks yes/no questions and watches whether the **page changes** (e.g. "found" vs "not found") | same response for every failure |
| | **Time-based** | the attacker asks yes/no questions and watches whether the **response is slow** (the DB is asked to wait when the answer is "yes") | statement timeouts, monitoring |

Notes:
- **Error-based** steps in principle: find an input that reaches the DB unchecked → break the syntax → read the error → learn the structure → refine. The root cause is the app **printing DB errors**.
- **Union-based** first needs the attacker to discover how many columns the original query returns.
- **Blind** attacks are slow – they extract data **one small fact (or character) at a time** – but they can be automated, so they are still dangerous.
- (my addition) **Out-of-band** SQLi (data sent to another channel such as DNS/HTTP from the DB server) also exists; it is rarer.

## Impact
- Unauthorized **reading** of sensitive data.
- Loss of **integrity** – data changed, deleted or corrupted.
- **Privilege escalation** and **login bypass**.
- **Downtime** and slow service.
- Damage to **reputation** and customer trust; legal fines (my addition).

## Prevention (best practices)
### 1. Prepared statements / parameterized queries (main defence)
The SQL text is sent **first**, with placeholders. Values are sent **separately**. The DB never parses the values as SQL, so the **structure cannot change**.

In Postgres SQL itself, `PREPARE` / `EXECUTE` does the same:
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

PREPARE find_user(TEXT) AS SELECT username FROM site_user WHERE username = $1;
EXECUTE find_user('ravi');
--  username
-- ----------
--  ravi
EXECUTE find_user(''' OR ''1''=''1');     -- treated as a strange user name
--  username
-- ----------
-- (0 rows)
DEALLOCATE find_user;
```

The same idea in application code (illustrations, not run):
```python
# no-run: Python (psycopg) – %s is a placeholder, not string formatting
cur.execute("SELECT * FROM users WHERE username = %s AND password_hash = crypt(%s, password_hash)",
            (user, pwd))
```
```java
// no-run: Java JDBC
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM users WHERE username = ? AND status = ?");
ps.setString(1, user);
ps.setString(2, "active");
ResultSet rs = ps.executeQuery();
```
```php
// no-run: PHP mysqli
$stmt = $conn->prepare("SELECT first_name FROM users WHERE user_id = ?");
$stmt->bind_param("i", $id);
$stmt->execute();
```

### 2. Stored procedures
Keep the SQL **inside the database** and let the app only call the procedure with parameters. This reduces dynamic SQL in the app.
- They are safe only if the procedure itself does **not** build SQL by concatenation (see `login_unsafe` above).
- Watch out: **never give a parameter the same name as a column**. In an SQL-language function the column name wins, so the condition compares the column with itself and returns every row:
```sql
DROP TABLE IF EXISTS site_user CASCADE;
CREATE TABLE site_user (username TEXT PRIMARY KEY, password TEXT);
INSERT INTO site_user VALUES ('asha','s3cret'), ('ravi','pa55'), ('neha','qwerty');

-- BUG: parameter "username" has the same name as the column
CREATE OR REPLACE FUNCTION get_user_bad(username TEXT) RETURNS SETOF site_user AS $$
  SELECT * FROM site_user WHERE username = username;
$$ LANGUAGE sql;

-- FIX: use a different parameter name
CREATE OR REPLACE FUNCTION get_user_ok(p_username TEXT) RETURNS SETOF site_user AS $$
  SELECT * FROM site_user WHERE username = p_username;
$$ LANGUAGE sql;

SELECT (SELECT count(*) FROM get_user_bad('asha')) AS bad_rows,
       (SELECT count(*) FROM get_user_ok('asha'))  AS ok_rows;
--  bad_rows | ok_rows
-- ----------+---------
--         3 |       1
```

### 3. Whitelist (allow-list) input validation
- Accept only the **expected format**: e.g. usernames = letters and digits only, an id = an integer, a sort column = one of a fixed list.
- Reject anything else (quotes, comment markers, semicolons appear in no valid username).
- Common for usernames, emails, ids.
- A **helper layer**, not the main defence – always combine with parameters.

```sql
DROP TABLE IF EXISTS signup CASCADE;
CREATE TABLE signup (username TEXT CHECK (username ~ '^[A-Za-z0-9_]{3,20}$'));
INSERT INTO signup VALUES ('asha_01');
SELECT username ~ '^[A-Za-z0-9_]{3,20}$' AS valid FROM (VALUES ('ravi'), ('x'' OR ''1''=''1')) v(username);
--  valid
-- -------
--  t
--  f
```

### 4. ORM frameworks
ORMs (Hibernate, Entity Framework, Prisma, SQLAlchemy ...) build **parameterized** SQL for you, so there is less hand-written SQL. But their "raw query" features can still be misused with string concatenation.

### 5. Least privilege
Give the application account **only the rights it needs** (e.g. `SELECT`, `INSERT` on its tables) and **not** `DROP`, `DELETE`, `ALTER`, or access to other schemas. Then even a successful injection can do little.
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP ROLE IF EXISTS sqlnotes_app_ro;
CREATE TABLE orders (id INT PRIMARY KEY, amount NUMERIC);
CREATE ROLE sqlnotes_app_ro NOLOGIN;
GRANT SELECT, INSERT ON orders TO sqlnotes_app_ro;      -- nothing else

SELECT has_table_privilege('sqlnotes_app_ro', 'orders', 'SELECT') AS can_select,
       has_table_privilege('sqlnotes_app_ro', 'orders', 'DELETE') AS can_delete,
       has_table_privilege('sqlnotes_app_ro', 'orders', 'TRUNCATE') AS can_truncate;
--  can_select | can_delete | can_truncate
-- ------------+------------+--------------
--  t          | f          | f

-- clean up (roles are cluster-wide)
DROP TABLE orders;
DROP ROLE sqlnotes_app_ro;
```

### 6. Error handling
- Do **not** show raw database errors to users – they help error-based attacks.
- Show a **generic** message ("Something went wrong").
- **Log** the full details securely for developers.

(my addition) Also: keep the DB patched, use a web application firewall as an extra layer, and for identifiers that cannot be parameters (table/column names) use an allow-list or `format('%I', name)` / `quote_ident()` in Postgres.

**One line to remember:** never build SQL by gluing strings with user input – use placeholders, least privilege and hidden errors.

---
← [Mini project: Real-Time Reporting Database](11-mini-project-real-time-reporting-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [SQL Data Encryption](13-sql-data-encryption.md) →
