# Install MongoDB on Windows
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

On Windows, the easiest way is the **official installer (MSI)**. It installs the database server and its tools. After that you can use MongoDB for development or production.
- Use the official **MSI installer**.
- Run MongoDB as a **Windows service** (it starts by itself with Windows).
- Manage your data with the **MongoDB Shell** or the **Compass GUI**.

## Requirements
- **Version:** MongoDB **4.4 or newer**, **64-bit only** (32-bit is not supported).
- **Supported Windows:** Windows Server **2022**, Windows Server **2019**, and Windows **11**. (Check the official "platform support" page for the exact list of your version. — my addition)
- **Permissions:** the user account that runs the `mongod` and `mongos` services must be a member of the **Performance Monitor Users** and **Performance Log Users** groups.

## MongoDB installation with the MSI
The plan: first install the **server**, then the **shell** (`mongosh`).

### Step 1: Download MongoDB Community Server
1. Open the **MongoDB Download Center** and choose **Community Server**.
2. Choose the **version** (the source picks 7.0.x; today pick the latest stable, for example 8.x/9.x — my addition), **platform: Windows x64**, **package: msi**.
3. Click **Download**.

### Step 2: Install MongoDB
1. Double-click the downloaded `.msi` file. On the welcome screen click **Next**.
2. **Accept** the licence agreement (End-User License Agreement) and click **Next**.
3. Choose the setup type:
   - **Complete** — install every feature in the default place (recommended).
   - **Custom** — choose features and the install folder yourself.

### Step 3: Configure the MongoDB service
1. Tick **"Install MongoD as a Service"** and choose **"Run service as Network Service user"**.
2. Note the **Data Directory** path shown on this screen (copy it somewhere), then click **Next**.
3. Click **Install**.
4. Wait while the installer copies files.

### Step 4: Finish
1. Click **Finish**.

### Step 5: Add MongoDB to the PATH (environment variable)
So you can type `mongod` in any terminal:
1. Find the install folder and copy its **bin** path, for example `C:\Program Files\MongoDB\Server\<version>\bin`.
2. Open **System Properties → Environment Variables → System variables → Path → Edit**.
3. Click **New**, paste the bin path, and press **OK** on every window.
4. Open a **new** Command Prompt so it picks up the new PATH. (my addition)

## Run the MongoDB server (`mongod`) by hand
If you did **not** install it as a service, start the server yourself.

### Step 1: Try to start it
```bash
# no-run (Windows Command Prompt)
mongod
```
The first time this **fails**. The server looks for its default data folder **`C:\data\db`**, which does not exist yet, and stops with an error saying the data directory was not found.

### Step 2: Create the folders
1. On drive **C:**, create a folder **`data`**.
2. Inside it, create a folder **`db`**.

```bash
# no-run (Windows Command Prompt) — same as step 2, typed instead of clicked (my addition)
mkdir C:\data\db
```

### Step 3: Start it again
```bash
# no-run (Windows Command Prompt)
mongod
```
Now the server starts and prints many log lines. The last ones say it is **waiting for connections on port 27017**. Leave this window open.

## Run the MongoDB Shell (`mongosh`)
Since MongoDB **5.0**, the old `mongo` shell is **deprecated**, and it was **removed in 6.0** (my addition). Use **`mongosh`**.

### Step 1: Connect with mongosh
1. Keep the `mongod` window **open**.
2. Open a **second** Command Prompt and run `mongosh`.
3. You are now connected to `mongodb://127.0.0.1:27017`.

**Warning:** if you close the `mongod` window, the **server stops**, and the shell loses its connection.

### Step 2: Create (or switch to) a database
```javascript
// no-run
// shell-only command: creates the database if needed and switches to it
use college
```
`use <name>` **switches** to that database. If it does not exist, it will be **created when you first store data** in it.

### Step 3: Add data to a collection
```javascript
// no-run
// syntax template
db.collection_name.insertOne({ field: value })
```

The collection is created automatically by the first insert. Runnable version (on the current database):

```javascript
db.student.drop();

printjson(db.student.insertOne({ _id: 1, name: "Ravi", marks: 450 }));
// result: { acknowledged: true, insertedId: 1 }

printjson(db.student.find().toArray());
// result: [ { _id: 1, name: 'Ravi', marks: 450 } ]
```

## Install MongoDB on Windows without admin rights
If you cannot run installers on your PC (for example an office laptop):
1. Download the **ZIP** version of MongoDB Community Server (not the MSI).
2. **Extract** it to a folder where you can write, for example `C:\Users\<you>\mongodb`.
3. Open the extracted folder, go to **`bin`**, and open a Command Prompt there.
4. Make a data folder you own and start the server with it:
   ```bash
   # no-run (Windows Command Prompt)
   mkdir C:\Users\<you>\mongo-data
   mongod.exe --dbpath=C:\Users\<you>\mongo-data
   ```
5. In another window, connect with the shell. The source says `mongo.exe`, but that program no longer ships with MongoDB 6.0+. Download the **mongosh ZIP** too and run `mongosh.exe`. (my addition — correction)

MongoDB now runs **locally**, only while that window is open, without admin rights.

## Important points
- The `mongo` shell command is **deprecated since 5.0** (and gone since 6.0).
- Use **`mongosh`** to get the newer features (syntax highlighting, autocomplete, better errors).
- Keep the **`mongod` server running** while you use `mongosh`.

One line to remember: **Windows: MSI → service (or `mongod` + `C:\data\db`) → add bin to PATH → connect with `mongosh`.**

---
← [The programs you will meet (my addition)](01-the-programs-you-will-meet.md) | [Section overview](README.md) · [Quick view](notes.md) | [Install MongoDB on macOS](03-install-mongodb-on-macos.md) →
