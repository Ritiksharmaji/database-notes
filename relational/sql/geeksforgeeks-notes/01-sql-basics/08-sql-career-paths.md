# SQL Career Paths
> Part of **SQL Basics** (GeeksforGeeks SQL tutorial, section 1). Notes are in my own words.

SQL is a basic skill in many jobs: developers, data scientists, testers and DBAs all use it to query, update and manage data.

Salary numbers are left out on purpose – they change quickly and differ a lot by country and company.

## Roles that need SQL
| Role | What they do | Key skills |
|---|---|---|
| **Data Analyst** | studies data, finds trends, makes reports so managers can decide; turns raw data into insights | SQL (`SELECT`, `JOIN`, `GROUP BY`), Excel, Power BI, Tableau, basic statistics |
| **Data Engineer** | builds and runs **pipelines** that collect, store and process large data | advanced SQL, Python or Java, big-data tools (Hadoop, Spark) |
| **Software Tester (QA with SQL)** | tests apps and checks the data in the database is right; finds and reports bugs | SQL queries, Selenium, JIRA, testing concepts |
| **Database Administrator (DBA)** | keeps databases fast, safe and available: monitoring, query tuning, backups | strong SQL, MySQL / Oracle / PostgreSQL, performance tuning |
| **Business Intelligence (BI) Analyst** | studies business data and builds dashboards and reports with charts | SQL, Power BI, Tableau, business understanding |
| **Backend Developer** | builds server-side apps and APIs, handles the database layer, makes it fast and scalable | SQL, Java / Python / Node.js, database design |

## A simple path (my addition)
```
 Basics (SELECT, WHERE, ORDER BY)
        │
 Joins, GROUP BY, subqueries
        │
 Design: keys, normalization, indexes
        │
 ┌──────┴───────────────┬────────────────────┐
 Analyst / BI          Backend / QA        DBA / Data Engineer
 (reports, dashboards) (app + DB code)     (tuning, pipelines, backups)
```

**In short:** SQL opens many doors; what you add to it (BI tools, a programming language, admin skills) decides the role.

---
← [Applications of SQL](07-applications-of-sql.md) | [Section overview](README.md) · [Quick view](notes.md)
