# Mini project: Healthcare Data Analysis
> Part of **SQL Joins** (GeeksforGeeks SQL tutorial, section 9). Notes are in my own words.

My own small hospital database to practise every join from this section.

```
departments (dept_id PK, dept_name)
     │ 1
     │ N
doctors (doctor_id PK, doctor_name, dept_id FK, senior_id FK -> doctors)   <- self reference
     │ 1
     │ N
appointments (appt_id PK, patient_id FK, doctor_id FK, appt_date, fee, status)
     │ N
     │ 1
patients (patient_id PK, patient_name, city, birth_year)

prescriptions (appt_id FK, medicine)
```

Each block below creates the same data so it can run alone.

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q1. INNER JOIN x3: who saw which doctor in which department
SELECT a.appt_date, p.patient_name, d.doctor_name, dp.dept_name
FROM hc_appointments a
JOIN hc_patients    p  ON p.patient_id = a.patient_id
JOIN hc_doctors     d  ON d.doctor_id  = a.doctor_id
JOIN hc_departments dp ON dp.dept_id   = d.dept_id
WHERE a.status = 'done'
ORDER BY a.appt_date;
--  appt_date  | patient_name |   doctor_name    |  dept_name
-- ------------+--------------+------------------+-------------
--  2026-01-10 | Sunil        | Dr. Asha Rao     | Cardiology
--  2026-01-12 | Priya        | Dr. Neha Kapoor  | Orthopedics
--  2026-02-03 | Sunil        | Dr. Ravi Iyer    | Cardiology
--  2026-02-15 | Rohan        | Dr. Meera Das    | Pediatrics
--  2026-03-01 | Imran        | Dr. Karan Shah   | Orthopedics
--  2026-03-05 | Lata         | Dr. Ravi Iyer    | Cardiology
--  2026-03-09 | Priya        | Dr. Arjun Pillai | Orthopedics

-- Q2. LEFT JOIN + COUNT: visits per patient, including patients with none
SELECT p.patient_name, count(a.appt_id) AS visits
FROM hc_patients p
LEFT JOIN hc_appointments a ON a.patient_id = p.patient_id AND a.status = 'done'
GROUP BY p.patient_id, p.patient_name
ORDER BY visits DESC, p.patient_name;
--  patient_name | visits
-- --------------+--------
--  Priya        |      2
--  Sunil        |      2
--  Imran        |      1
--  Lata         |      1
--  Rohan        |      1
--  Farah        |      0
```
Note in Q2: `a.status = 'done'` is in the **ON**, so Farah (no visits) stays. Lata's cancelled visit is not counted but she still has one done visit. `count(a.appt_id)` counts only non-NULL ids, so Farah gets 0, not 1.

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q3. RIGHT JOIN: revenue per department, including departments with no doctors/visits
SELECT dp.dept_name, coalesce(sum(a.fee), 0) AS revenue
FROM hc_appointments a
JOIN hc_doctors d ON d.doctor_id = a.doctor_id AND a.status = 'done'
RIGHT JOIN hc_departments dp ON dp.dept_id = d.dept_id
GROUP BY dp.dept_name
ORDER BY revenue DESC;
--   dept_name  | revenue
-- -------------+---------
--  Cardiology  |    2200
--  Orthopedics |    1800
--  Pediatrics  |     500
--  Dermatology |       0

-- Q4. Anti-join: patients who never had a completed appointment (follow-up call list)
SELECT p.patient_name, p.city
FROM hc_patients p
LEFT JOIN hc_appointments a ON a.patient_id = p.patient_id AND a.status = 'done'
WHERE a.appt_id IS NULL;
--  patient_name | city
-- --------------+-------
--  Farah        | Delhi

-- Q5. Self join: each doctor with their senior
SELECT d.doctor_name AS doctor, coalesce(s.doctor_name, '-') AS senior
FROM hc_doctors d
LEFT JOIN hc_doctors s ON s.doctor_id = d.senior_id
ORDER BY d.doctor_id;
--       doctor      |     senior
-- ------------------+-----------------
--  Dr. Asha Rao     | -
--  Dr. Ravi Iyer    | Dr. Asha Rao
--  Dr. Neha Kapoor  | -
--  Dr. Karan Shah   | Dr. Neha Kapoor
--  Dr. Meera Das    | -
--  Dr. Arjun Pillai | Dr. Karan Shah
```

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
CREATE TABLE hc_prescriptions (appt_id int REFERENCES hc_appointments, medicine text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');
INSERT INTO hc_prescriptions VALUES
  (1,'Aspirin'), (1,'Atorvastatin'), (2,'Ibuprofen'), (3,'Aspirin'),
  (5,'Paracetamol'), (6,'Calcium'), (7,'Atorvastatin');

-- Q6. Recursive: the full chain of seniors above Dr. Arjun Pillai
WITH RECURSIVE chain AS (
    SELECT doctor_id, doctor_name, senior_id, 0 AS steps FROM hc_doctors WHERE doctor_id = 15
    UNION ALL
    SELECT d.doctor_id, d.doctor_name, d.senior_id, c.steps + 1
    FROM hc_doctors d JOIN chain c ON d.doctor_id = c.senior_id
)
SELECT steps, doctor_name FROM chain ORDER BY steps;
--  steps |   doctor_name
-- -------+------------------
--      0 | Dr. Arjun Pillai
--      1 | Dr. Karan Shah
--      2 | Dr. Neha Kapoor

-- Q7. FULL JOIN: compare February and March visit counts per doctor
WITH feb AS (SELECT doctor_id, count(*) AS n FROM hc_appointments
             WHERE status = 'done' AND appt_date >= '2026-02-01' AND appt_date < '2026-03-01' GROUP BY doctor_id),
     mar AS (SELECT doctor_id, count(*) AS n FROM hc_appointments
             WHERE status = 'done' AND appt_date >= '2026-03-01' AND appt_date < '2026-04-01' GROUP BY doctor_id)
SELECT d.doctor_name, coalesce(feb.n, 0) AS feb, coalesce(mar.n, 0) AS mar
FROM feb
FULL JOIN mar ON mar.doctor_id = feb.doctor_id
JOIN hc_doctors d ON d.doctor_id = coalesce(feb.doctor_id, mar.doctor_id)
ORDER BY d.doctor_id;
--     doctor_name    | feb | mar
-- ------------------+-----+-----
--  Dr. Ravi Iyer    |   1 |   1
--  Dr. Karan Shah   |   0 |   1
--  Dr. Meera Das    |   1 |   0
--  Dr. Arjun Pillai |   0 |   1

-- Q8. Medicines prescribed by each department (join through 4 tables, string_agg)
SELECT dp.dept_name, string_agg(DISTINCT pr.medicine, ', ' ORDER BY pr.medicine) AS medicines
FROM hc_prescriptions pr
JOIN hc_appointments a ON a.appt_id = pr.appt_id
JOIN hc_doctors d      ON d.doctor_id = a.doctor_id
JOIN hc_departments dp ON dp.dept_id = d.dept_id
GROUP BY dp.dept_name ORDER BY dp.dept_name;
--   dept_name  |      medicines
-- -------------+----------------------
--  Cardiology  | Aspirin, Atorvastatin
--  Orthopedics | Calcium, Ibuprofen
--  Pediatrics  | Paracetamol
```

```sql
DROP TABLE IF EXISTS hc_prescriptions, hc_appointments, hc_patients, hc_doctors, hc_departments CASCADE;
CREATE TABLE hc_departments (dept_id int PRIMARY KEY, dept_name text);
CREATE TABLE hc_doctors (doctor_id int PRIMARY KEY, doctor_name text,
                         dept_id int REFERENCES hc_departments, senior_id int REFERENCES hc_doctors);
CREATE TABLE hc_patients (patient_id int PRIMARY KEY, patient_name text, city text, birth_year int);
CREATE TABLE hc_appointments (appt_id int PRIMARY KEY, patient_id int REFERENCES hc_patients,
                              doctor_id int REFERENCES hc_doctors, appt_date date, fee int, status text);
INSERT INTO hc_departments VALUES (1,'Cardiology'), (2,'Orthopedics'), (3,'Pediatrics'), (4,'Dermatology');
INSERT INTO hc_doctors VALUES
  (10,'Dr. Asha Rao',1,NULL), (11,'Dr. Ravi Iyer',1,10), (12,'Dr. Neha Kapoor',2,NULL),
  (13,'Dr. Karan Shah',2,12), (14,'Dr. Meera Das',3,NULL), (15,'Dr. Arjun Pillai',2,13);
INSERT INTO hc_patients VALUES
  (100,'Sunil','Pune',1960), (101,'Priya','Mumbai',1992), (102,'Imran','Pune',1985),
  (103,'Lata','Delhi',1955), (104,'Rohan','Mumbai',2015), (105,'Farah','Delhi',1999);
INSERT INTO hc_appointments VALUES
  (1,100,10,'2026-01-10',800,'done'),   (2,101,12,'2026-01-12',600,'done'),
  (3,100,11,'2026-02-03',700,'done'),   (4,103,10,'2026-02-07',800,'cancelled'),
  (5,104,14,'2026-02-15',500,'done'),   (6,102,13,'2026-03-01',650,'done'),
  (7,103,11,'2026-03-05',700,'done'),   (8,101,15,'2026-03-09',550,'done');

-- Q9. CROSS JOIN: a city x department grid of patients seen (zeros included)
SELECT c.city, dp.dept_name, count(a.appt_id) AS patients_seen
FROM (SELECT DISTINCT city FROM hc_patients) c
CROSS JOIN hc_departments dp
LEFT JOIN hc_doctors d       ON d.dept_id = dp.dept_id
LEFT JOIN hc_appointments a  ON a.doctor_id = d.doctor_id AND a.status = 'done'
                            AND a.patient_id IN (SELECT patient_id FROM hc_patients WHERE city = c.city)
WHERE dp.dept_id <= 3
GROUP BY c.city, dp.dept_name
ORDER BY c.city, dp.dept_name;
--   city  |  dept_name  | patients_seen
-- --------+-------------+---------------
--  Delhi  | Cardiology  |             1
--  Delhi  | Orthopedics |             0
--  Delhi  | Pediatrics  |             0
--  Mumbai | Cardiology  |             0
--  Mumbai | Orthopedics |             2
--  Mumbai | Pediatrics  |             1
--  Pune   | Cardiology  |             2
--  Pune   | Orthopedics |             1
--  Pune   | Pediatrics  |             0

-- Q10. UPDATE ... FROM and DELETE ... USING: 10% fee rise for Cardiology, remove cancelled visits
UPDATE hc_appointments a
SET    fee = round(a.fee * 1.10)
FROM   hc_doctors d
JOIN   hc_departments dp ON dp.dept_id = d.dept_id
WHERE  a.doctor_id = d.doctor_id AND dp.dept_name = 'Cardiology';

DELETE FROM hc_appointments a
USING  hc_patients p
WHERE  a.patient_id = p.patient_id AND a.status = 'cancelled'
RETURNING a.appt_id, p.patient_name;
--  appt_id | patient_name
-- ---------+--------------
--        4 | Lata

SELECT appt_id, doctor_id, fee FROM hc_appointments WHERE doctor_id IN (10, 11) ORDER BY appt_id;
--  appt_id | doctor_id | fee
-- ---------+-----------+-----
--        1 |        10 | 880
--        3 |        11 | 770
--        7 |        11 | 770
```

---
← [Recursive Join in SQL](10-recursive-join-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md)
