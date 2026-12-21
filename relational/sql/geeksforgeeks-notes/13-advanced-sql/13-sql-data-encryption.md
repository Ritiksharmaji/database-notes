# SQL Data Encryption
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

**Data encryption** turns readable data (**plaintext**) into unreadable data (**ciphertext**) using a **key**. Only someone with the right key can turn it back.

Why encrypt:
- Protects **confidential data**: passwords, financial records, personal details.
- Keeps data safe **at rest** (on disk, in backups) and **in transit** (on the network).
- Helps meet **regulations** (privacy and security laws).
- Lowers the risk of **theft and leaks** – a stolen disk or backup is useless without the key.

Databases offer several methods; each fits a different need.

## Type 1: Transparent Data Encryption (TDE)
- Encrypts the **whole database** – data files **and log files** – **at rest**.
- Works in the background at the **file level**: data is encrypted when written to disk and decrypted when read into memory. **Applications do not change** ("transparent").
- No real **schema changes**.
- Uses a **symmetric key** (the database encryption key), which is itself protected by a certificate / master key.

SQL Server steps (T-SQL, cannot run in Postgres):
```sql
-- no-run  (SQL Server)
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<strong password>';     -- 1. root of the key hierarchy
CREATE CERTIFICATE TdeCert WITH SUBJECT = 'TDE certificate';           -- 2. certificate that protects the key
USE CollegeDB;
CREATE DATABASE ENCRYPTION KEY                                          -- 3. the actual data key
  WITH ALGORITHM = AES_256 ENCRYPTION BY SERVER CERTIFICATE TdeCert;
ALTER DATABASE CollegeDB SET ENCRYPTION ON;                             -- 4. switch it on
```
```
 key hierarchy (SQL Server TDE)
 service master key ─► database master key (password) ─► certificate ─► database encryption key (AES-256) ─► data & log files
```
After step 4, `SELECT` still shows normal data to authorised users – only the files on disk are encrypted. **Back up the certificate**, or encrypted backups cannot be restored on another server.

(my addition) PostgreSQL community edition has **no built-in TDE**. The usual equivalents are disk/filesystem encryption (LUKS, cloud-managed encrypted volumes such as encrypted EBS/RDS storage) plus TLS for data in transit.

## Type 2: Column-level encryption (CLE)
- Encrypts **only chosen columns** (e.g. roll number, card number), not the whole database.
- Good when a table mixes **sensitive** and **ordinary** data.
- Data stays encrypted **in memory and in query results** until the app decrypts it with the key – so even a DBA without the key cannot read it.
- Note: CLE works **on column values**, not on files. It can use a symmetric key (fast, most common) or an asymmetric key/certificate (slower, often used only to protect the symmetric key).

SQL Server steps (T-SQL, cannot run in Postgres):
```sql
-- no-run  (SQL Server)
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<strong password>';
CREATE CERTIFICATE StudentCert WITH SUBJECT = 'Protect roll numbers';
CREATE SYMMETRIC KEY StudentKey WITH ALGORITHM = AES_256
       ENCRYPTION BY CERTIFICATE StudentCert;
ALTER TABLE Student ADD RollNumber_enc VARBINARY(MAX);

OPEN SYMMETRIC KEY StudentKey DECRYPTION BY CERTIFICATE StudentCert;
UPDATE Student SET RollNumber_enc = ENCRYPTBYKEY(KEY_GUID('StudentKey'), RollNumber);
SELECT StudentName, CONVERT(VARCHAR(10), DECRYPTBYKEY(RollNumber_enc)) AS RollNumber FROM Student;
CLOSE SYMMETRIC KEY StudentKey;
```

## Column encryption in PostgreSQL with pgcrypto
`pgcrypto` is an extension shipped with Postgres. It gives hashing and encryption functions.

**Passwords: hash, do not encrypt.** A password should never be decryptable. `crypt()` with `gen_salt()` makes a **salted, slow hash** (bcrypt here). To check a login, hash the typed password with the **stored hash as the salt** and compare.
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (username TEXT PRIMARY KEY, pw_hash TEXT NOT NULL);

INSERT INTO member VALUES
 ('asha', crypt('s3cret', gen_salt('bf', 8))),     -- bf = bcrypt, cost 8
 ('ravi', crypt('s3cret', gen_salt('bf', 8)));     -- same password ...

-- ... but different hashes, because each salt is random
SELECT username, left(pw_hash, 7) AS algo_and_cost, length(pw_hash) AS len,
       (SELECT pw_hash FROM member WHERE username='asha') <>
       (SELECT pw_hash FROM member WHERE username='ravi') AS hashes_differ
FROM member ORDER BY username;
--  username | algo_and_cost | len | hashes_differ
-- ----------+---------------+-----+---------------
--  asha     | $2a$08$       |  60 | t
--  ravi     | $2a$08$       |  60 | t

-- login check
SELECT username, pw_hash = crypt('s3cret', pw_hash) AS right_pw,
                 pw_hash = crypt('guess',  pw_hash) AS wrong_pw
FROM member WHERE username = 'asha';
--  username | right_pw | wrong_pw
-- ----------+----------+----------
--  asha     | t        | f
```

**Sensitive values you need back: symmetric encryption.** `pgp_sym_encrypt(text, key)` returns `bytea`; `pgp_sym_decrypt(bytea, key)` gives the text back. The output is different every time (random session key), but always decrypts to the same value.
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
DROP TABLE IF EXISTS student_secure CASCADE;
CREATE TABLE student_secure (student_id INT PRIMARY KEY, name TEXT, roll_enc BYTEA);

INSERT INTO student_secure VALUES
 (10, 'Asha',  pgp_sym_encrypt('CS-2024-017', 'demo-key-only')),
 (20, 'Ravi',  pgp_sym_encrypt('CS-2024-042', 'demo-key-only')),
 (30, 'Neha',  pgp_sym_encrypt('EC-2024-008', 'demo-key-only'));

-- what someone without the key sees
SELECT name, substr(encode(roll_enc, 'hex'), 1, 4) AS starts_with, octet_length(roll_enc) > 11 AS longer_than_plain
FROM student_secure ORDER BY student_id;
--  name | starts_with | longer_than_plain
-- ------+-------------+-------------------
--  Asha | c30d        | t
--  Ravi | c30d        | t
--  Neha | c30d        | t

-- authorised read with the key
SELECT name, pgp_sym_decrypt(roll_enc, 'demo-key-only') AS roll_no
FROM student_secure ORDER BY student_id;
--  name |   roll_no
-- ------+-------------
--  Asha | CS-2024-017
--  Ravi | CS-2024-042
--  Neha | EC-2024-008

-- a deterministic hash for look-ups / integrity checks (my addition)
SELECT encode(digest('CS-2024-017', 'sha256'), 'hex') = encode(digest('CS-2024-017', 'sha256'), 'hex') AS same_input_same_hash;
--  same_input_same_hash
-- ----------------------
--  t
```
(my addition) In a real app, **never hard-code the key in SQL** – it would appear in logs and `pg_stat_activity`. Pass it as a parameter from a secrets manager, or encrypt in the application before the data reaches the database.

A wrong key fails loudly:
```sql
-- no-run
SELECT pgp_sym_decrypt(pgp_sym_encrypt('x', 'right'), 'wrong');
-- ERROR:  Wrong key or corrupt data
```

## TDE vs CLE
| | TDE | Column-level |
|---|---|---|
| What is encrypted | whole DB files + logs + backups | chosen columns |
| Protects against | stolen disks / files / backups | stolen files **and** curious users/DBAs without the key |
| App changes | none | yes – encrypt/decrypt calls, key handling |
| Performance | small overhead on all I/O | cost only on encrypted columns; cannot index/search the plain values easily |

## Benefits of encryption
- **Data protection** – keeps sensitive data from unauthorised eyes.
- **Better security** – lowers the risk of breaches and leaks.
- **Data integrity** – (with hashes/authenticated encryption) tampering is detected.
- **Selective encryption** – encrypt only critical columns, keeping performance good.
- **Compliance** – helps meet rules such as GDPR and HIPAA.

**One line to remember:** hash passwords (`crypt` + `gen_salt`), encrypt data you must read back (`pgp_sym_encrypt`), and encrypt files at rest (TDE / disk encryption).

---
← [SQL Injection](12-sql-injection.md) | [Section overview](README.md) · [Quick view](notes.md) | [Database Recovery Techniques](14-database-recovery-techniques.md) →
