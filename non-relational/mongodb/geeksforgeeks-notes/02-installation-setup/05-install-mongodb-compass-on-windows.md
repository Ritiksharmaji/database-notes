# Install MongoDB Compass on Windows
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

**MongoDB Compass** is the official **graphical user interface (GUI)** for MongoDB. You can look at, query and manage data **with the mouse** instead of typing commands.
- An easy interface for **querying** data.
- Shows **indexes** and helps you build **aggregation pipelines**.
- Tools for **schema analysis** and **validation rules**.
- Helps you **optimise** and **manage** databases.

## System requirements
- **OS:** 64-bit **Windows 10 or newer**.
- **MongoDB server:** version **4.4 or newer** (the server you connect to).
- **.NET Framework** must be installed (the Windows installer needs it).

## Steps to install
### Step 1: Download Compass
1. Open the official **MongoDB Compass download page**.
2. Choose the **Windows** build (normally **64-bit**).
3. Click **Download**. (The page offers an `.exe`/`.msi` installer and a `.zip`. — my addition)

### Step 2: Unzip the file (if you downloaded the ZIP)
1. Go to the folder where the file was saved.
2. Right-click the `.zip` → **Extract All**, and choose a folder.

### Step 3: Run the installer
1. Double-click the **MongoDB Compass** installer.
2. Follow the setup screens. Keep the default folder or choose another one.

### Step 4: Configure settings (optional)
You can change some settings during setup, but the **defaults** are fine for most people.

### Step 5: Finish the installation
A confirmation screen appears. Compass is ready.

### Step 6: Launch Compass
1. Double-click the **desktop icon**, or
2. Search **"MongoDB Compass"** in the **Start menu** and open it.

## How to use Compass on Windows
After installing, connect it to a MongoDB server to manage data.

### Connect Compass to your database
1. **Open MongoDB Compass** (desktop icon or Start menu).
2. **Add a new connection.** In the **New Connection** window, paste a **connection string**:
   - local server: `mongodb://localhost:27017`
   - Atlas cluster: `mongodb+srv://<user>:<password>@<cluster-host>/` (copied from Atlas)
3. Click **Connect**. Compass now lists your **databases** and **collections**. You can browse documents, run queries, view the schema and manage indexes.

```
 +-------------------- MongoDB Compass --------------------+
 | Connections          |  college > student               |
 |  localhost:27017     |  [Documents][Aggregations][Schema]
 |   > admin            |  [Indexes][Validation]           |
 |   > college          |  Filter: { marks: { $gt: 400 } } |
 |       student        |  -------------------------------  |
 |   > config           |  { _id: 1, name: "Ravi", ... }   |
 |   > local            |  { _id: 2, name: "Neha", ... }   |
 +---------------------------------------------------------+
```

## Also on other systems
- **Linux:** download the `.deb` (Ubuntu/Debian) or `.rpm` (RHEL/Fedora) and install it with the package manager. (my addition)
- **macOS:** download the `.dmg` and drag Compass to Applications, or run `brew install --cask mongodb-compass`. (my addition — Compass is not installed on my Mac, so I did not run this.)

One line to remember: **Compass = the official MongoDB GUI; install it, paste a connection string, click Connect.**

---
← [Install and Configure MongoDB on Ubuntu](04-install-and-configure-mongodb-on-ubuntu.md) | [Section overview](README.md) · [Quick view](notes.md) | [Install MongoDB Atlas (cloud)](06-install-mongodb-atlas.md) →
