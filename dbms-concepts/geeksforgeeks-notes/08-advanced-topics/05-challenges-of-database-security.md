# Challenges of Database Security
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

Databases hold **critical data**: customer records, money transactions, research. As data grows in size and sensitivity, threats grow too.

**Database security** = protecting data from **unauthorized access, misuse, corruption and loss**, while keeping the **CIA triad**:
- **Confidentiality**: only the right people can see it.
- **Integrity**: data stays correct and is not changed wrongly.
- **Availability**: data is there when needed.

## The challenges
### 1. Authentication and authorization
- **Authentication** = proving **who you are** (password, biometrics, **multi-factor**).
- **Authorization** = deciding **what you may do**, based on your role.
- Weak setup → unauthorized access and **data breaches**.

### 2. Encryption
- Protects data **in transit** (over the network) and **at rest** (on disk).
- Challenges: managing and **protecting keys**; keeping the **performance cost** low; stopping attackers from intercepting or decrypting.

### 3. Access control
- Users should see **only the data they need** (least privilege).
- Challenges: rules too strict slow people down; **misconfigured** rules leak data; fine-grained rules need constant updates as roles change.

### 4. Auditing and logging
- An **audit trail** records who touched which data, and when.
- Challenges: **huge** log volume; protecting logs from **tampering**; finding the suspicious events inside them.

### 5. Database design weaknesses
- **SQL injection** from unsafe query building.
- Poor normalization or schema design that **exposes** data.
- Missing **indexes or constraints** that let bad data in (hurts integrity).

### 6. Malicious attacks
- **Hacking and malware** that steal or damage data.
- **Phishing** that tricks users into giving their login.
- **Denial of Service (DoS)** that makes the database unreachable.
- Defenses: continuous monitoring, **firewalls**, **intrusion detection systems**, quick **patching**.

### 7. Physical security
- Risks: stolen disks, tampering with servers, **power cuts**, natural disasters.
- Defenses: locked server rooms, cameras (surveillance), **backup power**.

## Features that improve security
| Feature | What it does |
|---|---|
| **Backup and recovery** | Regular backups let you restore after attack, corruption or failure |
| **Role-Based Access Control (RBAC)** | Privileges are given to **roles**, users get roles |
| **Auditing and testing tools** | Watch activity, find weak points |
| **Data masking** | Hide real sensitive values (e.g. show `XXXX-1234`) from third parties |

Related idea: store passwords as **salted hashes**, never as plain text.

## RBAC with GRANT / REVOKE (my addition)
```sql
DROP TABLE IF EXISTS patient CASCADE;
DROP ROLE IF EXISTS nurse_role;
DROP ROLE IF EXISTS neha_user;

CREATE TABLE patient (id INT PRIMARY KEY, name TEXT, diagnosis TEXT);
INSERT INTO patient VALUES (1, 'Ravi', 'Flu'), (2, 'Karan', 'Asthma');

-- 1. A ROLE groups privileges (RBAC)
CREATE ROLE nurse_role NOLOGIN;
GRANT SELECT ON patient TO nurse_role;          -- nurses may only read

-- 2. A user gets privileges by joining the role
CREATE ROLE neha_user LOGIN;
GRANT nurse_role TO neha_user;

SELECT has_table_privilege('neha_user', 'patient', 'SELECT') AS can_read,
       has_table_privilege('neha_user', 'patient', 'DELETE') AS can_delete;
-- result:
--  can_read | can_delete
--  t        | f

-- 3. Take the privilege away again
REVOKE SELECT ON patient FROM nurse_role;
SELECT has_table_privilege('neha_user', 'patient', 'SELECT') AS can_read_after_revoke;
-- result:
--  can_read_after_revoke
--  f

-- clean up (roles are cluster-wide in PostgreSQL)
DROP TABLE patient;
DROP ROLE neha_user;
DROP ROLE nurse_role;
```
Neha never got a privilege directly. She got it **through the role**, so one `REVOKE` on the role removes it for every nurse.

## SQL injection and parameterized queries (my addition)
**Unsafe:** the app glues user text into the SQL string.
```sql
-- no-run
-- app code builds:  "SELECT * FROM app_user WHERE username = '" + input + "'"
-- attacker types:   ' OR '1'='1
-- final SQL becomes:
SELECT * FROM app_user WHERE username = '' OR '1'='1';
-- '1'='1' is always true → every user row is returned
```
**Safe:** a **parameterized (prepared) query** sends the SQL and the value **separately**. The value can never become SQL code.
```sql
DROP TABLE IF EXISTS app_user CASCADE;
CREATE TABLE app_user (username TEXT PRIMARY KEY, full_name TEXT);
INSERT INTO app_user VALUES ('asha', 'Asha Verma'), ('ravi', 'Ravi Kumar');

-- Parameterized (prepared) statement: $1 is ONLY data, never SQL code
PREPARE find_user(TEXT) AS
  SELECT username, full_name FROM app_user WHERE username = $1;

EXECUTE find_user('asha');            -- normal input
-- result:
--  username | full_name
--  asha     | Asha Verma

EXECUTE find_user($$' OR '1'='1$$);   -- attack text is treated as a plain string
-- result: (0 rows)   no user is literally named  ' OR '1'='1

DEALLOCATE find_user;
```
In app code it is the same idea: JDBC `PreparedStatement` with `?`, or `pg` in Node with `$1` and a values array.

**One line to remember:** security = CIA; enforce it with authentication, least-privilege roles, encryption, auditing, backups — and always use parameterized queries.

---
← [RDBMS vs HBase](04-rdbms-vs-hbase.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Management Issues in Mobile Databases](06-data-management-issues-in-mobile-databases.md) →
