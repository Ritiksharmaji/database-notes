# Installation and Setup
> Source topics: GeeksforGeeks MongoDB tutorial, section 2. Notes are in my own words.

This section explains how to get MongoDB running on **Windows**, **macOS** and **Ubuntu**, how to install the **Compass** GUI, and how to start a free cloud database on **MongoDB Atlas**.

| Topic | What you learn |
|---|---|
| Programs you will meet (my addition) | `mongod`, `mongosh`, `mongos`, Compass, database tools |
| Install on Windows | requirements, MSI installer, service, PATH, `C:\data\db`, `mongosh`, no-admin ZIP install |
| Install on macOS | requirements, `.tgz` tarball, PATH in `.zprofile`, data folder, run `mongod` + shell; Homebrew way (my addition) |
| Install on Ubuntu | requirements, `apt`, `systemctl`, check connection, start/stop, features and use cases |
| Install Compass on Windows | requirements, steps, connecting |
| Install MongoDB Atlas | features, sign up, free cluster, user, network access, connect shell and app |

**Important:** the install steps for other operating systems are **descriptive only**. I did not run them. The only commands I ran are **read-only checks** on my own Mac, and I quote their real output.

## ===== The programs you will meet (my addition) =====
Before installing, know the names. People often mix them up.

| Program | What it is | Do I need it? |
|---|---|---|
| **`mongod`** | the **database server** (daemon). It stores the data and answers queries. | yes |
| **`mongosh`** | the **MongoDB Shell**, a JavaScript command line to talk to the server | yes |
| `mongo` | the **old shell**. Deprecated in 5.0 and **removed in 6.0** | no — use `mongosh` |
| `mongos` | the **router** for sharded clusters | only for sharding |
| **Compass** | the official **GUI** (graphical tool) | nice to have |
| **Database Tools** | `mongodump`, `mongorestore`, `mongoimport`, `mongoexport`, `bsondump`, ... | for backup / import |

```
  You  --types-->  mongosh / Compass / your app (driver)
                          |
                          |  mongodb://127.0.0.1:27017   (default port 27017)
                          v
                     mongod (server)  ---- writes ---->  data folder (dbPath)
                                      ---- logs  ---->  log file
```

Since MongoDB 6.0, `mongosh` and the database tools are **separate downloads** from the server. On Windows the server installer offers to install `mongosh`, and with Homebrew you get them as dependencies. (my addition)

## ===== Install MongoDB on Windows =====
On Windows, the easiest way is the **official installer (MSI)**. It installs the database server and its tools. After that you can use MongoDB for development or production.
- Use the official **MSI installer**.
- Run MongoDB as a **Windows service** (it starts by itself with Windows).
- Manage your data with the **MongoDB Shell** or the **Compass GUI**.

### Requirements
- **Version:** MongoDB **4.4 or newer**, **64-bit only** (32-bit is not supported).
- **Supported Windows:** Windows Server **2022**, Windows Server **2019**, and Windows **11**. (Check the official "platform support" page for the exact list of your version. — my addition)
- **Permissions:** the user account that runs the `mongod` and `mongos` services must be a member of the **Performance Monitor Users** and **Performance Log Users** groups.

### MongoDB installation with the MSI
The plan: first install the **server**, then the **shell** (`mongosh`).

#### Step 1: Download MongoDB Community Server
1. Open the **MongoDB Download Center** and choose **Community Server**.
2. Choose the **version** (the source picks 7.0.x; today pick the latest stable, for example 8.x/9.x — my addition), **platform: Windows x64**, **package: msi**.
3. Click **Download**.

#### Step 2: Install MongoDB
1. Double-click the downloaded `.msi` file. On the welcome screen click **Next**.
2. **Accept** the licence agreement (End-User License Agreement) and click **Next**.
3. Choose the setup type:
   - **Complete** — install every feature in the default place (recommended).
   - **Custom** — choose features and the install folder yourself.

#### Step 3: Configure the MongoDB service
1. Tick **"Install MongoD as a Service"** and choose **"Run service as Network Service user"**.
2. Note the **Data Directory** path shown on this screen (copy it somewhere), then click **Next**.
3. Click **Install**.
4. Wait while the installer copies files.

#### Step 4: Finish
1. Click **Finish**.

#### Step 5: Add MongoDB to the PATH (environment variable)
So you can type `mongod` in any terminal:
1. Find the install folder and copy its **bin** path, for example `C:\Program Files\MongoDB\Server\<version>\bin`.
2. Open **System Properties → Environment Variables → System variables → Path → Edit**.
3. Click **New**, paste the bin path, and press **OK** on every window.
4. Open a **new** Command Prompt so it picks up the new PATH. (my addition)

### Run the MongoDB server (`mongod`) by hand
If you did **not** install it as a service, start the server yourself.

#### Step 1: Try to start it
```bash
# no-run (Windows Command Prompt)
mongod
```
The first time this **fails**. The server looks for its default data folder **`C:\data\db`**, which does not exist yet, and stops with an error saying the data directory was not found.

#### Step 2: Create the folders
1. On drive **C:**, create a folder **`data`**.
2. Inside it, create a folder **`db`**.

```bash
# no-run (Windows Command Prompt) — same as step 2, typed instead of clicked (my addition)
mkdir C:\data\db
```

#### Step 3: Start it again
```bash
# no-run (Windows Command Prompt)
mongod
```
Now the server starts and prints many log lines. The last ones say it is **waiting for connections on port 27017**. Leave this window open.

### Run the MongoDB Shell (`mongosh`)
Since MongoDB **5.0**, the old `mongo` shell is **deprecated**, and it was **removed in 6.0** (my addition). Use **`mongosh`**.

#### Step 1: Connect with mongosh
1. Keep the `mongod` window **open**.
2. Open a **second** Command Prompt and run `mongosh`.
3. You are now connected to `mongodb://127.0.0.1:27017`.

**Warning:** if you close the `mongod` window, the **server stops**, and the shell loses its connection.

#### Step 2: Create (or switch to) a database
```javascript
// no-run
// shell-only command: creates the database if needed and switches to it
use college
```
`use <name>` **switches** to that database. If it does not exist, it will be **created when you first store data** in it.

#### Step 3: Add data to a collection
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

### Install MongoDB on Windows without admin rights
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

### Important points
- The `mongo` shell command is **deprecated since 5.0** (and gone since 6.0).
- Use **`mongosh`** to get the newer features (syntax highlighting, autocomplete, better errors).
- Keep the **`mongod` server running** while you use `mongosh`.

One line to remember: **Windows: MSI → service (or `mongod` + `C:\data\db`) → add bin to PATH → connect with `mongosh`.**

## ===== Install MongoDB on macOS =====
MongoDB is a popular NoSQL database that is **flexible**, **scalable** and **fast**, good for real-time data.
- Large companies use it (for example Adobe, Uber, IBM and Google).
- It stores data as **BSON documents**, so the schema is flexible.
- It fits **big data** and **real-time analytics**.

### System requirements
- **macOS 11 (Big Sur) or later** is recommended. (Newer MongoDB releases need newer macOS; check the release notes. — my addition)
- A **64-bit** processor. The source says x86_64 (Intel); MongoDB also ships native **arm64** builds for Apple Silicon (M1/M2/M3...) — my Mac uses one (my addition).
- The user that runs MongoDB needs **read and write access** to the **data** and **log** folders.

### Method 1 (from the source): the `.tgz` tarball
The plan: download MongoDB, then set up the command line.

#### Step 1: Download MongoDB
1. Go to the **MongoDB Download Center → Community Server**.
2. Choose:
   - **Version:** the latest stable release.
   - **Platform:** macOS (**x64** for Intel, **arm64** for Apple Silicon — my addition).
   - **Package:** **tgz**.
3. Click **Download**. You get a file like `mongodb-macos-<arch>-<version>.tgz`.

#### Step 2: Extract the `.tgz` file
1. Open **Terminal** and go to the folder with the file (usually `~/Downloads`).
2. Extract it:
   ```bash
   # no-run (descriptive)
   cd ~/Downloads
   tar -xvzf mongodb-macos-<arch>-<version>.tgz
   ```
   `-x` extract, `-v` show files, `-z` it is gzip-compressed, `-f` the file name. (my addition)
3. Look inside the new `bin` folder. Important programs:
   - **`mongod`** — the **server process** (the program that runs the database, not the data itself).
   - **`mongosh`** — the modern shell that replaces `mongo`. (In new releases `mongosh` and `mongodump` are separate downloads. — my addition)
   - **`mongodump`** — makes **backups**.

#### Step 3: Put MongoDB on the PATH
To run `mongod` from any folder, add its `bin` folder to `PATH` in your **shell profile file**:
1. Which file?
   - macOS **Mojave or older** (default shell bash): **`~/.bash_profile`**.
   - macOS **Catalina or newer** (default shell zsh): **`~/.zprofile`** (or `~/.zshrc`).
2. Create the file if it is missing, then edit it:
   ```bash
   # no-run (descriptive)
   cd ~/                 # go to your home folder
   touch .zprofile       # create the file (use .bash_profile on old macOS)
   open -e .zprofile     # open it in TextEdit
   ```
   Tip: in Finder, **Command + Shift + .** shows hidden files (names that start with a dot).
3. Add one line that puts MongoDB's `bin` **in front of** the existing PATH. Keep `:$PATH` at the end, or your other commands stop working:
   ```bash
   # no-run (line inside ~/.zprofile)
   export PATH="$HOME/mongodb-macos-<arch>-<version>/bin:$PATH"
   ```
4. Save the file and reload it in the current terminal:
   ```bash
   # no-run (descriptive)
   source ~/.zprofile
   ```

**Gatekeeper note:** on Catalina and later, macOS may block the downloaded binaries ("cannot be opened because the developer cannot be verified"). Allow them in **System Settings → Privacy & Security → Allow Anyway**, then run the command again.

**Same idea for `mongod`:** the shell can only connect if the **`mongod` server is running** on your machine, so `mongod` must also be on the PATH.

#### Step 4: Create a data folder
`mongod` needs a folder for its data files.
- **Mojave or older:** the default is **`/data/db`**.
- **Catalina or newer:** the root of the disk is **read-only**, so `/data/db` cannot be created. Use a folder in your home, for example **`~/data/db`**.

```bash
# no-run (descriptive)
mkdir -p ~/data/db      # -p also creates the parent folder "data"
```

#### Step 5: Run the server
```bash
# no-run (descriptive) — start the server and tell it where the data lives
mongod --dbpath ~/data/db
```
- If you get **permission** errors, the source suggests `sudo mongod --dbpath ...`. Better fix (my addition): make sure **you own the folder** (`ls -ld ~/data/db`). Running a database as root is not a good habit, and it leaves root-owned files behind.
- Use the **same path** you created in step 4 (the source mixes `/data/db` and `~/MongoDB`; any folder works as long as it exists and you can write to it).

#### Step 6: Connect with the shell
1. Keep the `mongod` terminal **open**.
2. Open a **new** terminal window and run **`mongosh`** (the source shows `mongo`, which is deprecated/removed).
3. You are connected and can start writing queries.

If you close the `mongod` window, the server stops and the shell loses its connection.

### Method 2: Homebrew — how my Mac is set up (my addition)
On a Mac, most developers use **Homebrew** instead of the tarball. It handles PATH, folders, config and the background service for you.

```bash
# no-run (descriptive — I did not re-run the install)
brew tap mongodb/brew                       # add MongoDB's own formula repository
brew install mongodb-community              # server + mongosh + database tools
brew services start mongodb-community       # run mongod in the background, also after reboot
```

Read-only checks on my Mac (real output):

```bash
$ mongod --version
db version v9.0.4
Build Info: {
    "version": "9.0.4",
    "gitVersion": "64ade602b836c9adeffba7fa038c887ffab56196",
    "modules": [],
    "allocator": "system",
    "javascriptEngine": "mozjs-wasm",
    "environment": {
        "distarch": "arm64",
        "target_arch": "arm64"
    }
}

$ mongosh --version
2.14.1

$ brew services list        # (only the MongoDB line shown)
Name              Status  User  File
mongodb-community started apple ~/Library/LaunchAgents/sh.brew.mongodb-community.plist

$ brew list --versions | grep -i mongo
mongodb-community 9.0.4
mongodb-database-tools 100.16.1
mongosh 2.14.1

$ which mongod mongosh mongodump
/opt/homebrew/bin/mongod
/opt/homebrew/bin/mongosh
/opt/homebrew/bin/mongodump
```

Homebrew's config file is **`/opt/homebrew/etc/mongod.conf`** (Apple Silicon). This is mine:

```bash
# no-run (contents of /opt/homebrew/etc/mongod.conf)
systemLog:
  destination: file
  path: /opt/homebrew/var/log/mongodb/mongo.log
  logAppend: true
storage:
  dbPath: /opt/homebrew/var/mongodb
net:
  bindIp: 127.0.0.1, ::1
  ipv6: true
```

| Setting | Meaning |
|---|---|
| `systemLog.path` | where the server writes its **log** |
| `logAppend: true` | add to the old log on restart instead of overwriting it |
| `storage.dbPath` | the **data folder** (instead of `/data/db`) |
| `net.bindIp` | only accept connections **from this machine** (IPv4 and IPv6 localhost) — safe default |

Quick check from inside mongosh that the server answers:

```javascript
print(db.version());
// result: 9.0.4
printjson(db.runCommand({ ping: 1 }));
// result: { ok: 1 }
```

One line to remember: **macOS: tarball + PATH + `~/data/db` + `mongod --dbpath`, or simply `brew install mongodb-community` + `brew services start`.**

## ===== Install and Configure MongoDB on Ubuntu =====
MongoDB is a flexible and scalable NoSQL database. On Ubuntu it works well, but it needs a **correct install and configuration**.
- It gives flexibility, scalability and is easy to use.
- It must be installed and configured properly on Ubuntu.
- Then it runs efficiently on Ubuntu systems.

### Requirements
- MongoDB **7.0 Community Edition** supports these **64-bit Ubuntu LTS** releases on **x86_64**:
  - Ubuntu **22.04 LTS** ("Jammy")
  - Ubuntu **20.04 LTS** ("Focal")
- Newer MongoDB versions add newer Ubuntu releases (for example 24.04 "Noble") and **arm64**. Check the official platform list for your version. (my addition)
- Read MongoDB's **Production Notes** before you run it in production (file system, ulimits, NUMA, swap, etc.).

### Steps from the source
**Warning (my addition):** the source installs Ubuntu's own `mongodb` package and uses the `mongo` shell. That package is **old**, **no longer in recent Ubuntu releases**, and **not maintained by MongoDB**. I show the source's steps first, then the **official way**.

1. **Update the package lists and upgrade the system**
   ```bash
   # no-run (Ubuntu)
   sudo apt update && sudo apt upgrade
   ```
2. **Install MongoDB with apt** (source's way)
   ```bash
   # no-run (Ubuntu, old distro package)
   sudo apt install -y mongodb
   ```
3. **Check that the service is running**
   ```bash
   # no-run (Ubuntu) — old package's service name is "mongodb"
   sudo systemctl status mongodb
   ```
   Look for **`active (running)`** in the output.
4. **Check the connection**
   ```bash
   # no-run (Ubuntu) — source uses the old "mongo" shell
   mongo --eval 'db.runCommand({ connectionStatus: 1 })'
   ```
   If the answer contains **`ok: 1`**, the server is working. The modern version of this check runs on my Mac:

   ```javascript
   const st = db.runCommand({ connectionStatus: 1 });
   print("ok =", st.ok);
   // result: ok = 1
   ```
5. **Stop and start the service**
   ```bash
   # no-run (Ubuntu)
   sudo systemctl stop mongodb      # stop the server
   sudo systemctl status mongodb    # now shows "inactive (dead)"
   sudo systemctl start mongodb     # start it again
   ```
6. **Open the shell**
   ```bash
   # no-run (Ubuntu)
   mongo        # source's command; with the official packages use: mongosh
   ```
   In the shell you can create databases, collections and documents.

### The official way on Ubuntu (my addition)
Use MongoDB's own **apt repository** and the **`mongodb-org`** package. Replace `<ver>` with the version (for example `8.0`) and `<codename>` with your Ubuntu codename (`jammy`, `noble`).

```bash
# no-run (Ubuntu, descriptive)
sudo apt-get install -y gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-<ver>.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-<ver>.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-<ver>.gpg ] https://repo.mongodb.org/apt/ubuntu <codename>/mongodb-org/<ver> multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-<ver>.list
sudo apt-get update
sudo apt-get install -y mongodb-org          # server, mongosh, tools
sudo systemctl start mongod                  # note: service is "mongod", not "mongodb"
sudo systemctl enable mongod                 # start on boot
sudo systemctl status mongod
mongosh
```

| | Source (distro package) | Official package |
|---|---|---|
| Package | `mongodb` | `mongodb-org` |
| Service name | `mongodb` | `mongod` |
| Shell | `mongo` | `mongosh` |
| Config file | `/etc/mongodb.conf` | `/etc/mongod.conf` |
| Data folder | `/var/lib/mongodb` | `/var/lib/mongodb` |
| Logs | `/var/log/mongodb/` | `/var/log/mongodb/mongod.log` |

### Features of MongoDB (from the Ubuntu page)
- **Document-oriented** — data is stored as flexible **BSON** (JSON-like) documents.
- **Scalability** — **horizontal scaling** for large data sets and heavy traffic.
- **High performance** — **indexes**, **sharding** and **replica sets** keep operations fast.
- **Flexible schema** — the structure can change; no strict schema is forced.
- **Rich query language** — complex queries, **aggregations** and data changes.
- **High availability** — **replica sets** with **automatic failover**.
- **Horizontal scaling** — **sharding** spreads data across servers.

### Use cases of MongoDB
- **Content management and delivery** — store and serve lots of unstructured content (articles, images, videos).
- **Real-time analytics** — fast analysis of large data sets.
- **Mobile and IoT apps** — device and sensor data with flexible schemas and **geospatial** support.
- **E-commerce** — scalable shops with complex **product catalogues** and user data.
- **Social networking** — user posts, relationships and **activity feeds**.
- **Log and event data** — store and analyse large volumes of logs and events.
- **Catalogue and inventory management** — stock and catalogue systems for retail and supply chains.

One line to remember: **Ubuntu: use the official `mongodb-org` repo, manage it with `systemctl ... mongod`, connect with `mongosh`.**

## ===== Install MongoDB Compass on Windows =====
**MongoDB Compass** is the official **graphical user interface (GUI)** for MongoDB. You can look at, query and manage data **with the mouse** instead of typing commands.
- An easy interface for **querying** data.
- Shows **indexes** and helps you build **aggregation pipelines**.
- Tools for **schema analysis** and **validation rules**.
- Helps you **optimise** and **manage** databases.

### System requirements
- **OS:** 64-bit **Windows 10 or newer**.
- **MongoDB server:** version **4.4 or newer** (the server you connect to).
- **.NET Framework** must be installed (the Windows installer needs it).

### Steps to install
#### Step 1: Download Compass
1. Open the official **MongoDB Compass download page**.
2. Choose the **Windows** build (normally **64-bit**).
3. Click **Download**. (The page offers an `.exe`/`.msi` installer and a `.zip`. — my addition)

#### Step 2: Unzip the file (if you downloaded the ZIP)
1. Go to the folder where the file was saved.
2. Right-click the `.zip` → **Extract All**, and choose a folder.

#### Step 3: Run the installer
1. Double-click the **MongoDB Compass** installer.
2. Follow the setup screens. Keep the default folder or choose another one.

#### Step 4: Configure settings (optional)
You can change some settings during setup, but the **defaults** are fine for most people.

#### Step 5: Finish the installation
A confirmation screen appears. Compass is ready.

#### Step 6: Launch Compass
1. Double-click the **desktop icon**, or
2. Search **"MongoDB Compass"** in the **Start menu** and open it.

### How to use Compass on Windows
After installing, connect it to a MongoDB server to manage data.

#### Connect Compass to your database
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

### Also on other systems
- **Linux:** download the `.deb` (Ubuntu/Debian) or `.rpm` (RHEL/Fedora) and install it with the package manager. (my addition)
- **macOS:** download the `.dmg` and drag Compass to Applications, or run `brew install --cask mongodb-compass`. (my addition — Compass is not installed on my Mac, so I did not run this.)

One line to remember: **Compass = the official MongoDB GUI; install it, paste a connection string, click Connect.**

## ===== Install MongoDB Atlas (cloud) =====
**MongoDB Atlas** is MongoDB **as a cloud service**. MongoDB the company **hosts and manages** the database for you, so deploying, scaling and running it is much simpler.
- MongoDB hosts and manages it.
- **No local install** of the server is needed.
- Gives **scalability**, **security** and **analytics** tools.
- **Beginner-friendly**, with a free tier.

### Features of Atlas
- **Strong security** — built-in protection such as **encryption at rest** (data on disk) and **encryption in transit** (TLS on the network). (The source calls it "end-to-end"; TLS in transit is the precise term. — my addition)
- **Data analytics** — tools for real-time insight (Charts, Data Explorer, performance advisor — my addition).
- **Easy scalability** — **auto-scaling** follows your app's needs, from a small project to a big enterprise app.

### Steps to set up Atlas
#### Step 1: Sign up
1. Open the **MongoDB Atlas** website.
2. Create an account with your **email** or with **Google** (GitHub also works — my addition).
3. **Verify** the account by following the instructions (email link).

#### Step 2: Choose a free cluster
1. Choose the **free** option. (Older screens called it **Shared**; it is the **M0** tier — my addition.)
2. Click **Create** to start building an **M0 free cluster** (the "sandbox" tier).

#### Step 3: Choose the cloud provider and region
1. Choose a **cloud provider**: **AWS**, **Google Cloud** or **Azure**.
2. Choose a **region near your users** (for India, for example Mumbai) for lower latency.
3. Keep the **M0** tier for free use.
4. Optionally **rename** the cluster (default `Cluster0`). Creating it takes a few minutes.

#### Step 4: Set up database access
1. Create a **database user** with a **username** and **password**. Apps and shells log in with this user.
2. Give it a role. The source picks **`atlasAdmin`**, and allows network access **from anywhere** (`0.0.0.0/0`).

**Safer choice (my addition):** for learning, give the user only **"Read and write to any database"**, and in **Network Access** add **only your current IP**. `0.0.0.0/0` + an admin user is a common way databases get attacked.

#### Step 5: Connect with the MongoDB Shell
1. On your cluster click **Connect → Shell** ("Connect with MongoDB Shell").
2. Install `mongosh` if you do not have it.
3. Copy the shown command, paste it in your terminal and run it. If the string contains `<password>`, replace it with your user's password — or better, leave it out and type it when asked.
4. Enter the **database user's password** when prompted.

```bash
# no-run (shape of the command Atlas gives you; placeholders, not real values)
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>
```

Note: the old `mongo` shell is deprecated; use **`mongosh`**.

#### Step 6: Connect your application
1. Click **Connect → Drivers** ("Connect your application").
2. Choose your **driver** and version (for example **Node.js**).
3. Copy the **connection string** into your app's config and put the user's password in place of `<password>`.

```javascript
// no-run
// Node.js app — keep the real URI in an environment variable, never in code (my addition)
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI); // mongodb+srv://<user>:<password>@cluster0.abcde.mongodb.net/
```

Your application is now connected to the cloud database.

```
  your laptop / app                        MongoDB Atlas (AWS / GCP / Azure)
 +-----------------+   TLS, port 27017   +----------------------------------+
 | mongosh/Compass | ------------------> | Cluster0 (M0)                    |
 | Node/Java app   |  user + password    |  replica set: 3 nodes            |
 +-----------------+  IP must be in the  |  primary + 2 secondaries         |
                      Network Access list +----------------------------------+
```

### Also check (related tasks)
- using Atlas to save application data
- creating and deploying an Atlas cluster
- connecting to Atlas with the shell
- connecting an Atlas cluster with Compass

(Section 4 of these notes covers Atlas, Compass and the shell in more depth.)

One line to remember: **Atlas: sign up → free M0 cluster → database user → IP access list → copy the connection string.**

### One line to remember
**Install the server (`mongod`) and the shell (`mongosh`) — by MSI on Windows, Homebrew on macOS, the official `mongodb-org` repo on Ubuntu — or skip installing entirely with a free Atlas cluster; then connect with `mongosh` or Compass using a connection string.**

**Practice question 1:** You run `mongod` on a fresh Windows machine and it stops at once with a "data directory not found" error. Why, and what are two fixes?
<details><summary>Answer</summary>

By default `mongod` stores data in `C:\data\db`, and that folder does not exist. Fix 1: create it (`mkdir C:\data\db`). Fix 2: point the server at another folder you own: `mongod --dbpath C:\Users\me\mongo-data`. (Or install it as a **service**, which uses the data folder from its config file.)
</details>

**Practice question 2:** A tutorial tells you to type `mongo` to open the shell, but your terminal says "command not found". What happened?
<details><summary>Answer</summary>

The legacy `mongo` shell was deprecated in 5.0 and removed in 6.0. Install and use **`mongosh`** instead. Most commands are the same.
</details>

**Practice question 3:** On Ubuntu with the official packages, which command starts the server, and how do you check from mongosh that it answers?
<details><summary>Answer</summary>

`sudo systemctl start mongod` (the service is `mongod`, not `mongodb`). Then in mongosh:

```javascript
printjson(db.runCommand({ ping: 1 }));
// result: { ok: 1 }
```
</details>

**Practice question 4:** In Atlas, why is `0.0.0.0/0` in the network access list risky?
<details><summary>Answer</summary>

It lets **any IP address on the internet** try to connect. Then only the password protects the data. Add only your own IP (or your server's IP) instead.
</details>
