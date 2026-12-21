# ODBC (Open Database Connectivity)
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

**ODBC** stands for **Open Database Connectivity**. It is an **open, standard API** for talking to databases. A program written against ODBC can work with **many different databases** – it just needs the right **driver**. For relational databases it sends SQL and gets back tables of results.

## Components of ODBC
```
 +-------------+     ODBC API     +----------------+      +-------------------+      +--------------+
 | Application | ───────────────► | Driver Manager | ───► | Driver (e.g.      | ───► | Data source  |
 | (your code) |  SQLConnect,     | loads the      |      | psqlODBC, MySQL   |      | (the actual  |
 |             |  SQLExecDirect.. | right driver   |      | ODBC, SQL Server) |      |  database)   |
 +-------------+                  +----------------+      +-------------------+      +--------------+
```
1. **Application** – calls ODBC functions and submits SQL statements.
2. **Driver Manager** – loads the correct **driver** for the application (on Windows: built in; on Linux/macOS: unixODBC or iODBC).
3. **Driver** – handles the function calls and sends the SQL to the data source, translating it to that database's form.
4. **Data source** – where the data actually lives (a database plus how to reach it). A saved data source is called a **DSN (Data Source Name)**.

## Features of ODBC
- **Error codes** – a standard way to report problems while running SQL.
- **Attributes** – functions that tell you which features and functions a driver supports.
- **Rich metadata** – functions that return information about data: tables, columns, data types, supported functions.
- **Interoperability** – one interface for many DBMSs; switching databases needs few app changes.
- **SQL syntax** – applications use standard SQL (based on **SQL-92**); the driver converts it to the dialect the database understands.
- Works with many development tools – PowerBuilder, Delphi, Visual Basic, Java (through bridges), Excel, Python, etc.

## Advantages
- **Cross-platform** – Windows, Linux, macOS.
- **Wide database support** – almost every SQL database has an ODBC driver.
- **Standardization** – one common way to access data.
- **Easy integration** – plugs into many IDEs and RAD (rapid application development) tools.
- **Flexibility** – change the database without large code changes.

## Disadvantages
- **Slower with large databases** – the extra translation layer adds overhead.
- **Not standardized on the server side** – most of the work happens on the **client**; every client needs its own drivers and DSN names, which is hard to manage across many machines.
- **Hard to build** – drivers are complicated to write and maintain.
- **Depends on the framework** – ODBC only defines the application-level API; reliability depends on the underlying request/response implementation of each driver.

## Example 1: connect from Python with pyodbc (illustration, not run)
```python
# no-run: illustration
import pyodbc

conn_str = (
    "DRIVER={PostgreSQL Unicode};"      # name of the installed ODBC driver
    "SERVER=localhost;PORT=5432;"
    "DATABASE=company;"
    "UID=report_user;PWD=<password>;"
)
conn = pyodbc.connect(conn_str)
cur = conn.cursor()
cur.execute("SELECT emp_id, name FROM employees WHERE dept = ?", "Sales")   # ? = parameter
for row in cur.fetchall():
    print(row.emp_id, row.name)
conn.close()
```

## Example 2: create a DSN
**On Windows:**
1. Open **ODBC Data Source Administrator** (Control Panel → Administrative Tools, or search "ODBC").
2. Go to the **System DSN** tab (available to all users).
3. Click **Add**, choose the driver (e.g. *PostgreSQL Unicode* or *ODBC Driver 18 for SQL Server*).
4. Enter the **data source name**, server, database, user id and password.
5. Click **Test** to check the connection, then save.

**On Linux/macOS with unixODBC** (my addition) – the same thing as config files:
```ini
; no-run: illustration – ~/.odbc.ini
[CompanyDB]
Driver     = PostgreSQL Unicode
Servername = localhost
Port       = 5432
Database   = company
```
Then the app can connect with just `DSN=CompanyDB;UID=report_user;PWD=...`.

## Example 3: run SQL through ODBC
Once connected, ordinary SQL is sent through the driver:
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id INT PRIMARY KEY, first_name VARCHAR(50),
                        last_name VARCHAR(50), email VARCHAR(100));
INSERT INTO customers VALUES (1, 'Ravi', 'Kumar', 'ravi.kumar@example.com');
SELECT * FROM customers;
--  customer_id | first_name | last_name |         email
-- -------------+------------+-----------+------------------------
--            1 | Ravi       | Kumar     | ravi.kumar@example.com
```

## ODBC vs JDBC (my addition)
| | ODBC | JDBC |
|---|---|---|
| Language | C API, usable from many languages | Java only |
| Driver | native library per DB | Java driver (`.jar`) per DB |
| Connection string | `DRIVER={...};SERVER=...;DATABASE=...` | `jdbc:postgresql://localhost:5432/company` |
| Typical users | Excel, BI tools, C/C++, Python (pyodbc) | Java / Spring apps, Hibernate |

```java
// no-run: illustration – JDBC
try (Connection c = DriverManager.getConnection(
        "jdbc:postgresql://localhost:5432/company", "report_user", System.getenv("DB_PASSWORD"));
     PreparedStatement ps = c.prepareStatement("SELECT name FROM employees WHERE dept = ?")) {
    ps.setString(1, "Sales");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) System.out.println(rs.getString("name"));
    }
}
```

**One line to remember:** ODBC = one standard API + a driver per database (Application → Driver Manager → Driver → Data source).

---

---
← [ORM vs ODM](18-orm-vs-odm.md) | [Section overview](README.md) · [Quick view](notes.md)
