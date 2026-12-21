# Categories of End Users
> Part of **Miscellaneous DBMS Topics** (GeeksforGeeks DBMS tutorial, section 10). Notes are in my own words.

**End users** are the people the database is really built for: they **query, update and make reports**. They are grouped by **how they use** the database and **how technical** they are.

```
                       End users
   +--------+---------+---------+------------+-----------+-----------+
 Casual  Naive/      Application Sophisticated Standalone  Specialised
         Parametric  programmers
```

## 1. Casual end users
- Use the database **now and then**, and need **different information each time**.
- Use a fairly powerful **query language / query tool** for their requests.
- Usually **middle or senior managers**, or occasional browsers.
- Learn only a **few features** and keep reusing them.
- Example: the principal once a month asks "how many students failed in each department this term?".

## 2. Naive or parametric end users
- The **largest** group.
- Their job is **constantly querying and updating** the database.
- They use **canned transactions**: pre-written, pre-tested operations behind a button or form.
- They need almost no DBMS knowledge, only the screens of their standard transactions.
- Examples:
  - **Bank staff** checking balances and posting deposits/withdrawals.
  - **Reservation clerks** (airline, railway, hotel, car rental) checking availability and booking.
  - **Shipping/receiving clerks** scanning barcodes on parcels and entering details so the central database knows what has arrived or is on the way.

## 3. Application programmers
- **Write the programs** and build the user interfaces that others use.
- Use languages such as **C, C++, Java** (plus SQL inside them).

## 4. Sophisticated end users
- **Engineers, scientists, business analysts** and similar.
- Learn **most** of the DBMS features to meet **complex** needs (complex queries, analysis).
- Example: a data analyst writing window-function queries to find sales trends.

## 5. Standalone users
- Keep **personal databases** using **ready-made packages** with menu or graphical screens.
- Example: someone using **tax software** to store their own income and expense data.
- Become **experts in that one package**.

## 6. Specialised users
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

---
← [Interfaces in DBMS](01-interfaces-in-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Abstraction and Data Independence](03-data-abstraction-and-data-independence.md) →
