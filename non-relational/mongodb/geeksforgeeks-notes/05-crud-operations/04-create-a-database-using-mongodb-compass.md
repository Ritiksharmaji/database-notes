# Create a Database using MongoDB Compass
> Part of **CRUD Operations** (GeeksforGeeks MongoDB tutorial, section 5). Notes are in my own words.

**MongoDB Compass** is the **free graphical (GUI) tool** for MongoDB. You click instead of typing commands.

What Compass gives you:
- A **visual interface** for managing databases.
- You can **create, query, update and delete** documents with forms and buttons.
- You do **not** need to write complex MongoDB commands.
- Good for people who prefer a GUI, and for quickly **exploring data** without knowing the query syntax well.

Remember the data model behind it: data is stored as **BSON**, shown to you as JSON. A **collection ≈ table**, a **document ≈ row** (but nested), a **field ≈ column** (but more flexible).

## Install Compass
1. Go to the **official MongoDB website** and open the Compass download page.
2. Pick your operating system and click **Download**.
3. **Double-click** the downloaded file to start the installer.
4. The installer runs and finishes in a few seconds.
5. Compass **opens by itself** when installation is done.

On macOS with Homebrew you can also run this (my addition):

```bash
brew install --cask mongodb-compass
```

## Create a database in Compass
1. Open **MongoDB Compass**.
2. Click **Connect** (or "Add new connection") to reach a server.
3. Give the connection string:
   - for **MongoDB Atlas**, paste the string copied from the Atlas dashboard;
   - for a **local server**, use the default `mongodb://localhost:27017`.
4. In the left sidebar, find **Databases** and click the **plus (+)** sign next to it.
5. A popup opens and asks for **two names**: a **database name** and a **collection name**. (Compass needs both, because an empty database cannot exist.)
6. Type them, for example database `campus` and collection `departments`.
7. Click **Create Database**. The database now appears in the sidebar.
8. Open the collection, click **ADD DATA** → **Insert document**.
9. An **Insert Document** popup appears.
10. Type or paste one document (or an array of documents), then click **Insert**.

```
 +-------------------- Compass ---------------------+
 | Databases (+)        | campus.departments        |
 |  ├─ admin            |  [ADD DATA v]  [EXPORT]   |
 |  ├─ campus  <- new   |   ├─ Import JSON or CSV   |
 |  │   └─ departments  |   └─ Insert document  <-- |
 |  └─ local            |                           |
 +--------------------------------------------------+
```

The same result in mongosh would be `use campus` followed by `db.departments.insertOne({...})`. (my addition)

One line to remember: **in Compass you create a database and its first collection together, then add documents with ADD DATA → Insert document.**

---
← [Create a Database and Collection (mongosh)](03-create-a-database-and-collection.md) | [Section overview](README.md) · [Quick view](notes.md) | [Drop a Collection](05-drop-a-collection.md) →
