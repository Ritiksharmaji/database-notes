# Install MongoDB Atlas (cloud)
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

**MongoDB Atlas** is MongoDB **as a cloud service**. MongoDB the company **hosts and manages** the database for you, so deploying, scaling and running it is much simpler.
- MongoDB hosts and manages it.
- **No local install** of the server is needed.
- Gives **scalability**, **security** and **analytics** tools.
- **Beginner-friendly**, with a free tier.

## Features of Atlas
- **Strong security** — built-in protection such as **encryption at rest** (data on disk) and **encryption in transit** (TLS on the network). (The source calls it "end-to-end"; TLS in transit is the precise term. — my addition)
- **Data analytics** — tools for real-time insight (Charts, Data Explorer, performance advisor — my addition).
- **Easy scalability** — **auto-scaling** follows your app's needs, from a small project to a big enterprise app.

## Steps to set up Atlas
### Step 1: Sign up
1. Open the **MongoDB Atlas** website.
2. Create an account with your **email** or with **Google** (GitHub also works — my addition).
3. **Verify** the account by following the instructions (email link).

### Step 2: Choose a free cluster
1. Choose the **free** option. (Older screens called it **Shared**; it is the **M0** tier — my addition.)
2. Click **Create** to start building an **M0 free cluster** (the "sandbox" tier).

### Step 3: Choose the cloud provider and region
1. Choose a **cloud provider**: **AWS**, **Google Cloud** or **Azure**.
2. Choose a **region near your users** (for India, for example Mumbai) for lower latency.
3. Keep the **M0** tier for free use.
4. Optionally **rename** the cluster (default `Cluster0`). Creating it takes a few minutes.

### Step 4: Set up database access
1. Create a **database user** with a **username** and **password**. Apps and shells log in with this user.
2. Give it a role. The source picks **`atlasAdmin`**, and allows network access **from anywhere** (`0.0.0.0/0`).

**Safer choice (my addition):** for learning, give the user only **"Read and write to any database"**, and in **Network Access** add **only your current IP**. `0.0.0.0/0` + an admin user is a common way databases get attacked.

### Step 5: Connect with the MongoDB Shell
1. On your cluster click **Connect → Shell** ("Connect with MongoDB Shell").
2. Install `mongosh` if you do not have it.
3. Copy the shown command, paste it in your terminal and run it. If the string contains `<password>`, replace it with your user's password — or better, leave it out and type it when asked.
4. Enter the **database user's password** when prompted.

```bash
# no-run (shape of the command Atlas gives you; placeholders, not real values)
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>
```

Note: the old `mongo` shell is deprecated; use **`mongosh`**.

### Step 6: Connect your application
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

## Also check (related tasks)
- using Atlas to save application data
- creating and deploying an Atlas cluster
- connecting to Atlas with the shell
- connecting an Atlas cluster with Compass

(Section 4 of these notes covers Atlas, Compass and the shell in more depth.)

One line to remember: **Atlas: sign up → free M0 cluster → database user → IP access list → copy the connection string.**

---
← [Install MongoDB Compass on Windows](05-install-mongodb-compass-on-windows.md) | [Section overview](README.md) · [Quick view](notes.md)
