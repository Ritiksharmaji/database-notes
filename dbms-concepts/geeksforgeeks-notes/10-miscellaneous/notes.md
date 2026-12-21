# Miscellaneous DBMS Topics
> Source topics: GeeksforGeeks DBMS tutorial, section 10. Notes are in my own words.

## ===== Interfaces in DBMS =====
A **DBMS interface** is the "front door" that lets people and programs use the database **without knowing the query language deeply**.
- It gives users a way to **talk to** the database.
- It helps them **store, fetch, update and manage** data.
- It makes access, querying and changes **simpler**.

```
                     +----------------------+
 menus / forms ----> |                      |
 GUI (pgAdmin) ----> |   DBMS interfaces    | ----> DBMS ----> data
 "show my marks" --> |                      |
 voice / ATM / DBA -> +----------------------+
```

### 1. Menu-based interfaces
- The user picks options from **menus**, step by step; the query is built for them.
- No need to remember syntax → **fewer mistakes**, easy navigation.
- Good for **browsing** what is in the database.
- Examples: a library catalogue ("Search → By author → Ravi Kumar"), filters on a shopping site.

### 2. Forms-based interfaces
- The user **fills a ready-made form** to insert or look up data. Built for **naive users**.
- Needs very little technical skill.
- Keeps data **consistent** by limiting fields, formats and allowed values (e.g., a date picker, a dropdown of departments).
- Examples: SQL forms tools, a student admission portal.

### 3. Graphical User Interfaces (GUI)
- Show the **schema as a diagram**; you build a query by **pointing and clicking**.
- Easy to learn even for big databases.
- Usually mix **menus + forms**.
- Examples: **MySQL Workbench, pgAdmin**.

### 4. Natural language interfaces
- Accept a request in **plain English** (or another human language) and try to understand it.
- Keep their **own schema/dictionary**, similar to the database's conceptual schema, to map words to tables.
- Friendly for **non-technical** users.
- Limits: they can do only so much; an **unclear** question may need a back-and-forth to clarify.
- Examples: **Chat-80** (an early research system), modern **text-to-SQL** tools.

```
"Which students scored above 80 in DBMS?"
          |
          v   (interface maps words -> tables/columns)
SELECT name FROM marks WHERE course = 'DBMS' AND score > 80;
```

### 5. Speech input and output interfaces
- You **speak** the query and **hear** the answer.
- Work best with a **small vocabulary**: flight status, bank balance, phone directory.
- Help people who **cannot use a keyboard**.
- Speech → converted to query parameters; result (text/numbers) → converted back to speech.
- Examples: voice assistants connected to a CRM, a custom Python voice assistant.

### 6. Interfaces for parametric users
- **Fixed commands** that need only a few inputs, for **repetitive** jobs.
- For users who do the same few operations all day.
- **Fast** and **fewer input errors**, but **not flexible**.
- Focus: speed, accuracy, consistency.
- Examples: **bank teller screen** (enter account no. + amount → deposit), **ATM**.

### 7. Interfaces for the DBA
- **Privileged** commands, only for administrators:
  - create and manage **user accounts**
  - set **system parameters**
  - **grant** permissions
  - change the **schema**
  - **reorganize storage** structures
- Examples: **SQL Server Management Studio (SSMS)**, **Oracle Enterprise Manager**.

| Interface | Who uses it | Key point |
|---|---|---|
| Menu-based | Browsers, casual users | Pick options, no syntax |
| Forms-based | Naive users | Fill fields; input is restricted |
| GUI | Most users | Schema diagram, point & click |
| Natural language | Non-technical users | Plain English; may need clarification |
| Speech | Phone users, people who can't type | Small vocabulary works best |
| Parametric | Clerks, tellers | Same few commands, very fast |
| DBA | Administrators | Users, rights, schema, storage |

**In short:** every interface hides SQL to a different degree, depending on who the user is.

## ===== Categories of End Users =====
**End users** are the people the database is really built for: they **query, update and make reports**. They are grouped by **how they use** the database and **how technical** they are.

```
                       End users
   +--------+---------+---------+------------+-----------+-----------+
 Casual  Naive/      Application Sophisticated Standalone  Specialised
         Parametric  programmers
```

### 1. Casual end users
- Use the database **now and then**, and need **different information each time**.
- Use a fairly powerful **query language / query tool** for their requests.
- Usually **middle or senior managers**, or occasional browsers.
- Learn only a **few features** and keep reusing them.
- Example: the principal once a month asks "how many students failed in each department this term?".

### 2. Naive or parametric end users
- The **largest** group.
- Their job is **constantly querying and updating** the database.
- They use **canned transactions**: pre-written, pre-tested operations behind a button or form.
- They need almost no DBMS knowledge, only the screens of their standard transactions.
- Examples:
  - **Bank staff** checking balances and posting deposits/withdrawals.
  - **Reservation clerks** (airline, railway, hotel, car rental) checking availability and booking.
  - **Shipping/receiving clerks** scanning barcodes on parcels and entering details so the central database knows what has arrived or is on the way.

### 3. Application programmers
- **Write the programs** and build the user interfaces that others use.
- Use languages such as **C, C++, Java** (plus SQL inside them).

### 4. Sophisticated end users
- **Engineers, scientists, business analysts** and similar.
- Learn **most** of the DBMS features to meet **complex** needs (complex queries, analysis).
- Example: a data analyst writing window-function queries to find sales trends.

### 5. Standalone users
- Keep **personal databases** using **ready-made packages** with menu or graphical screens.
- Example: someone using **tax software** to store their own income and expense data.
- Become **experts in that one package**.

### 6. Specialised users
- Write **special-purpose database applications** for particular needs (e.g., CAD data, expert systems, audio/video data - my addition for examples).
- Work with the data **through these programs**, not through the normal query language.

| Category | Technical skill | How they access data | Example |
|---|---|---|---|
| Casual | Medium | Query tool, different questions each time | Manager checking monthly results |
| Naive / parametric | Low | Canned transactions | Bank teller, railway clerk |
| Application programmer | High | Writes programs (C/C++/Java) | Backend developer |
| Sophisticated | High | Uses most DBMS features directly | Data analyst, scientist |
| Standalone | Low-medium | Ready-made package | Tax software user |
| Specialised | High | Own special-purpose programs | Engineer building a CAD data app |

**One line to remember:** naive users push buttons, casual users ask new questions, sophisticated users use everything, programmers build the buttons.

## ===== Data Abstraction and Data Independence =====
A DBMS holds huge amounts of data, so it must **hide the messy details**. **Data abstraction** = show each user **only what they need**. Abstraction is what makes **data independence** possible: a change at one level does not break the levels above it.

### Data abstraction
Goals: **simplify** database management and **achieve data independence**. Users work with data without knowing how it is stored inside, which cuts complexity.

There are **three levels** (this is the three-schema architecture):

```
          View level (external)     Asha's view   HR's view   Student portal view
                 ^                       \           |           /
                 | logical data independence
                 |                        \          |          /
       Logical level (conceptual)   tables, columns, keys, relationships
                 ^
                 | physical data independence
                 |
      Physical level (internal)     files, blocks, B+ trees, hashing, disk paths
```

#### 1. Physical (internal) level
- **Lowest** level: **how** data is actually stored.
- Decides **file organization** (hashing, B+ tree, ...) and **access methods** (sequential or random).
- Handles **block size, memory allocation, storage paths**.
- Hidden from end users.
- Example: a clerk looking up employee records never needs to know how many disk blocks the `employees` table uses.

#### 2. Logical (conceptual) level
- Describes **what** data is stored and **how it is related**.
- Shows the whole database as **tables, attributes, relationships**.
- Gives **physical data independence**: changes below do not affect it.
- **DBAs** mostly work here (defining schema and relationships).
- Example: `employees(emp_id, emp_name, dept, manager_id)`.

#### 3. View (external) level
- **Highest** level, where users interact.
- **Different views** of the same data for different users → **security + simplicity**.
- Users reach it through a GUI or command line without seeing the complexity.
- Example: the reception desk sees only `emp_name` and `dept`, never salary.

### Data independence
**Data independence** = you can **change the schema at one level without changing the level above it**. It separates the data from the programs that use it → more flexibility, less maintenance.

Example with a customer database:
- Physical: data in files, memory blocks.
- Logical: `customers(customer_id, name, phone)`.
- View: a support agent sees only `name, phone`.
- If we change the storage method **or add an `email` column**, the agent's view keeps working.

#### 1. Physical data independence
- Changing **physical storage** does **not** affect the **logical schema**.
- Examples: adding or changing an **index**, switching from **sequential to hashed** file organization, moving to a **new storage device**, changing **access paths**.
- Benefit: tune performance below without touching anything above.

#### 2. Logical data independence
- Changing the **logical schema** does **not** affect **user views or application programs**.
- Examples: **adding/removing attributes**, **changing relationships** between entities.
- Benefit: the database can grow without breaking existing apps.
- It is **harder to achieve** than physical independence, because apps depend directly on the logical structure (my addition).

Both kinds shown in PostgreSQL: the view (external level) is unaffected by a new index (physical change) and a new column (logical change).
```sql
DROP VIEW IF EXISTS support_view CASCADE;
DROP TABLE IF EXISTS customers CASCADE;

CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(15));
INSERT INTO customers VALUES (1, 'Neha', '98000-11111'), (2, 'Karan', '98000-22222');

-- external level: what the support team sees
CREATE VIEW support_view AS SELECT name, phone FROM customers;

-- physical change: new index (storage / access path)
CREATE INDEX idx_customers_name ON customers(name);

-- logical change: new column in the conceptual schema
ALTER TABLE customers ADD COLUMN email VARCHAR(40);
UPDATE customers SET email = 'neha@example.com' WHERE customer_id = 1;

-- the old view and the old query still work, unchanged
SELECT * FROM support_view ORDER BY name;
-- result:
--  name  | phone
--  Karan | 98000-22222
--  Neha  | 98000-11111
```

| Point | Physical data independence | Logical data independence |
|---|---|---|
| Change made at | Internal (physical) level | Conceptual (logical) level |
| Protects | Logical schema | Views and application programs |
| Typical change | New index, file organization, device | Add/remove column, change relationship |
| Difficulty | Easier | Harder |

**One line to remember:** abstraction hides details in 3 levels; independence means changing a lower level does not break the upper one.

## ===== Database Objects =====
A **database object** is any named thing defined in a database to **store or refer to data**. Simple rule: **anything you make with `CREATE` is a database object**. The main ones: **table, view, sequence, index, synonym**.

### 1. Table
- The **basic unit of storage**: rows and columns.
- Form: `CREATE TABLE [schema.]table_name ( column datatype [DEFAULT value], ... );`
- You can see its structure afterwards (Oracle/MySQL: `DESCRIBE`; PostgreSQL psql: `\d table_name`).

```sql
DROP TABLE IF EXISTS branch CASCADE;
CREATE TABLE branch (
  branch_no   NUMERIC(3),
  branch_name VARCHAR(15),
  city        VARCHAR(15) DEFAULT 'Pune'
);
INSERT INTO branch (branch_no, branch_name) VALUES (10, 'Kothrud');

-- PostgreSQL way to "describe" the table
SELECT column_name, data_type, column_default
FROM information_schema.columns
WHERE table_name = 'branch' ORDER BY ordinal_position;
-- result:
--  column_name | data_type         | column_default
--  branch_no   | numeric           |
--  branch_name | character varying |
--  city        | character varying | 'Pune'::character varying
```

### 2. View
- A **logical (virtual) table** built from one or more tables or other views.
- Stores **no data of its own**; it is a **window** to see or change the base tables.
- Its definition is saved as a **SELECT statement** in the data dictionary.
- Full Oracle form (template):

```sql
-- no-run (Oracle syntax template)
CREATE [OR REPLACE] [FORCE | NOFORCE] VIEW view_name [(alias, ...)]
AS subquery
[WITH CHECK OPTION [CONSTRAINT name]]
[WITH READ ONLY [CONSTRAINT name]];
```
| Option | Meaning |
|---|---|
| `OR REPLACE` | Redefine the view if it already exists |
| `FORCE` / `NOFORCE` | Create even if base tables don't exist yet / only if they exist (default) |
| alias list | New column names for the view |
| `WITH CHECK OPTION` | Inserts/updates through the view must still satisfy the view's WHERE |
| `WITH READ ONLY` | No DML allowed through the view |

My example: yearly pay of staff in department 20.
```sql
DROP VIEW IF EXISTS dept20_pay CASCADE;
DROP TABLE IF EXISTS staff CASCADE;

CREATE TABLE staff (staff_id INT PRIMARY KEY, name VARCHAR(20), monthly_pay INT, dept INT);
INSERT INTO staff VALUES (1, 'Asha', 50000, 20), (2, 'Ravi', 42000, 20), (3, 'Neha', 61000, 30);

CREATE OR REPLACE VIEW dept20_pay AS
SELECT staff_id, name, monthly_pay * 12 AS yearly_pay
FROM staff WHERE dept = 20;

SELECT * FROM dept20_pay ORDER BY staff_id;
-- result:
--  staff_id | name | yearly_pay
--  1        | Asha | 600000
--  2        | Ravi | 504000
```

`WITH CHECK OPTION` in action (my addition): inserting a dept-30 row through a dept-20 view is rejected.
```sql
-- no-run (deliberate error)
CREATE VIEW dept20_staff AS SELECT * FROM staff WHERE dept = 20 WITH CHECK OPTION;
INSERT INTO dept20_staff VALUES (4, 'Karan', 30000, 30);
-- ERROR:  new row violates check option for view "dept20_staff"
```

### 3. Sequence
- A user-created object that **many users can share** to get **unique integers**.
- Most common use: generating **primary key** values.
- The DBMS generates the next number itself (increment or decrement).
- Options: `INCREMENT BY n`, `START WITH n`, `MAXVALUE n | NO MAXVALUE`, `MINVALUE n | NO MINVALUE`, `CYCLE | NO CYCLE`, `CACHE n | NO CACHE`.
- In Oracle you verify it in the `user_sequences` dictionary view; in PostgreSQL use `pg_sequences`.

```sql
DROP TABLE IF EXISTS departments CASCADE;
DROP SEQUENCE IF EXISTS dept_no_seq;

CREATE SEQUENCE dept_no_seq INCREMENT BY 10 START WITH 200 MAXVALUE 9990 NO CYCLE;
CREATE TABLE departments (dept_no INT PRIMARY KEY DEFAULT nextval('dept_no_seq'), name VARCHAR(20));

INSERT INTO departments (name) VALUES ('Accounts'), ('Design'), ('Support');
SELECT * FROM departments ORDER BY dept_no;
-- result:
--  dept_no | name
--  200     | Accounts
--  210     | Design
--  220     | Support

SELECT sequencename, min_value, max_value, increment_by, last_value
FROM pg_sequences WHERE sequencename = 'dept_no_seq';
-- result:
--  sequencename | min_value | max_value | increment_by | last_value
--  dept_no_seq  | 1         | 9990      | 10           | 220
```
(Note: PostgreSQL's `CACHE` default is 1, which already means "no caching"; there is no `NOCACHE` keyword.)

### 4. Index
- A schema object that **speeds up finding rows**; it works like a **pointer** to the data (like the index at the back of a book).
- Created **explicitly** (`CREATE INDEX`) or **automatically** (for PRIMARY KEY / UNIQUE).
- Without an index on the searched column → **full table scan**.
- Gives **fast, direct access** and **less disk I/O**.
- The DBMS **uses and maintains** it automatically; users do nothing extra.
- **Independent** of the table, logically and physically: you can create or drop it anytime without affecting the table or other indexes.
- Form: `CREATE INDEX index_name ON table (column[, column]...);`

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id INT PRIMARY KEY, last_name VARCHAR(20));
INSERT INTO employees VALUES (1, 'Sharma'), (2, 'Verma'), (3, 'Iyer');

CREATE INDEX emp_lastname_idx ON employees(last_name);

SELECT indexname FROM pg_indexes WHERE tablename = 'employees' ORDER BY indexname;
-- result:
--  indexname
--  emp_lastname_idx      <- made by us
--  employees_pkey        <- made automatically for the PRIMARY KEY

DROP INDEX emp_lastname_idx;                 -- table and its data are untouched
SELECT COUNT(*) AS still_there FROM employees;
-- result: still_there = 3
```

### 5. Synonym
- An **alias (second name)** for an object.
- Makes it easy to use **another user's tables** without writing `owner.table` every time.
- Makes **long names short** (useful for long view names).
- Can point to **tables, views, sequences, procedures** and more.
- Form (Oracle): `CREATE [PUBLIC] SYNONYM syn_name FOR object;` - `PUBLIC` makes it usable by **all users**.

```sql
-- no-run (Oracle only; PostgreSQL has no synonyms)
CREATE SYNONYM pay20 FOR dept20_yearly_pay_summary_vw;
SELECT * FROM pay20;
```
PostgreSQL alternatives (my addition): put the other schema in `search_path`, or create a tiny view with the short name.

| Object | Stores data? | Main purpose |
|---|---|---|
| Table | Yes | Store rows |
| View | No (only the query) | Simplify / restrict what users see |
| Sequence | Only its counter | Generate unique numbers |
| Index | Yes (keys + pointers) | Faster lookups |
| Synonym | No | Short / alternate name |

**One line to remember:** anything you `CREATE` is an object: table stores, view shows, sequence counts, index speeds up, synonym renames.

## ===== Impedance Mismatch =====
**Impedance mismatch** = the **gap** between how **application code** holds data (objects, classes, lists) and how a **relational database** holds it (tables, rows, columns).

The gap comes from three places:
- **Data types** differ.
- **Organization** differs (nested objects vs flat rows).
- **Relationships and access** differ (object references vs foreign keys and joins).

Results: lots of **conversion code**, **performance** issues, and risk of **inconsistent** data.

### Example: a Student object
In Java, a student **contains** an address object:
```java
class Address { String city; String pin; }
class Student {
    int id;
    String name;
    Address address;          // nested object
}
```
In the database, the same thing is **split** into two flat tables linked by a foreign key:
```sql
DROP TABLE IF EXISTS student CASCADE;
DROP TABLE IF EXISTS address CASCADE;

CREATE TABLE address (address_id INT PRIMARY KEY, city VARCHAR(20), pin VARCHAR(6));
CREATE TABLE student (id INT PRIMARY KEY, name VARCHAR(20), address_id INT REFERENCES address(address_id));

INSERT INTO address VALUES (1, 'Indore', '452001');
INSERT INTO student VALUES (7, 'Asha', 1);

-- to rebuild ONE Student object, the program must join and then copy each column into fields
SELECT s.id, s.name, a.city, a.pin
FROM student s JOIN address a ON a.address_id = s.address_id;
-- result:
--  id | name | city   | pin
--  7  | Asha | Indore | 452001
```
That extra join-and-copy work to turn rows back into objects **is** the mismatch.

### Relational model parts involved
- **Attributes + data types** → what each column can hold.
- **Tuples** → single rows/records.
- **Tables (relations)** → the structure holding tuples.

Fitting these onto classes, fields and object references is where the friction appears.

### Problems it causes
| Problem | What happens | Usual fix |
|---|---|---|
| **Data type mismatch** | SQL `CHAR`, `VARCHAR`, `NUMERIC` vs language `int`, `float`, `String` | **Bindings / type mapping** to avoid conversion errors |
| **Structural mismatch** | SQL returns a **set** of rows; programs handle **one record at a time** | **Cursors / iterators** (e.g., JDBC `ResultSet.next()`) |
| **ORM complexity** | Class hierarchies, **inheritance**, one-to-many lists must be flattened into tables | Mapping strategies; but they add complexity and can slow queries and updates |

### Solutions
1. **ORM (Object-Relational Mapping) tools** - convert automatically, **generate SQL**, keep objects and rows in sync:
   - **Hibernate** (Java), **Entity Framework** (C#/.NET), **SQLAlchemy** (Python).
2. **Database programming languages** - mix procedural logic **inside** the database with SQL, so less data travels back and forth:
   - **Oracle PL/SQL**, **PostgreSQL PL/pgSQL**.

```
 Java objects  <-->  ORM (Hibernate)  <-->  SQL  <-->  tables
  Student.address      maps fields,          JOINs     student, address
                       writes SQL for you
```

### Benefits (of using your own object structures on top of the DB)
- **Flexibility**: apps can use whatever data structures suit them.
- **Performance**: custom structures can allow optimized handling / faster queries.
- **Easier development**: developers work with **object APIs** instead of writing SQL all the time.

### Limitations
- **More complexity**: two models plus the mapping between them to maintain.
- **Higher error risk**: conversions can produce wrong or inconsistent mappings.
- **Limited features**: some DBMS features are hard to use fully through an object layer → less efficient and costlier to maintain.

**One line to remember:** objects are nested graphs, tables are flat sets; ORMs and PL/SQL-style languages bridge the gap.

## ===== Practice questions =====

**Q1.** A railway booking clerk uses the same "check seat / book seat" screens all day. Which end-user category is this, and which interface type suits them?
<details><summary>Answer</summary>

**Naive (parametric) end user**, using **canned transactions** through an **interface for parametric users** (fixed commands, few inputs, very fast).
</details>

**Q2.** The DBA moves the `orders` table to faster SSDs and adds a hash index. No application changes are needed. Which kind of data independence is this?
<details><summary>Answer</summary>

**Physical data independence**: the internal level changed, the logical schema and apps did not.
</details>

**Q3.** Which database object would you use to: (a) hand out unique invoice numbers to many users, (b) hide the salary column from interns, (c) speed up search by email?
<details><summary>Answer</summary>

(a) **Sequence**, (b) **View** (select only the allowed columns and grant interns access to it), (c) **Index** on `email`.
</details>

**Q4.** A Java `Order` object has a `List<Item> items`. Why is saving it to a relational DB an example of impedance mismatch, and what tool reduces the pain?
<details><summary>Answer</summary>

A list inside an object cannot be stored in a single row; it must be flattened into a separate `order_items` table with a foreign key, and rebuilt with a join when reading. This **structural mismatch** is impedance mismatch. An **ORM** like **Hibernate** maps the one-to-many list to the table automatically.
</details>

### One line to remember
**Interfaces and user types decide how people reach data; abstraction gives 3 levels and data independence; tables, views, sequences, indexes and synonyms are the objects you create; impedance mismatch is the object-vs-table gap that ORMs bridge.**
