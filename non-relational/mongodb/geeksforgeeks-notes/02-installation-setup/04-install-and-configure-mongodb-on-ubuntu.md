# Install and Configure MongoDB on Ubuntu
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

MongoDB is a flexible and scalable NoSQL database. On Ubuntu it works well, but it needs a **correct install and configuration**.
- It gives flexibility, scalability and is easy to use.
- It must be installed and configured properly on Ubuntu.
- Then it runs efficiently on Ubuntu systems.

## Requirements
- MongoDB **7.0 Community Edition** supports these **64-bit Ubuntu LTS** releases on **x86_64**:
  - Ubuntu **22.04 LTS** ("Jammy")
  - Ubuntu **20.04 LTS** ("Focal")
- Newer MongoDB versions add newer Ubuntu releases (for example 24.04 "Noble") and **arm64**. Check the official platform list for your version. (my addition)
- Read MongoDB's **Production Notes** before you run it in production (file system, ulimits, NUMA, swap, etc.).

## Steps from the source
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

## The official way on Ubuntu (my addition)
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

## Features of MongoDB (from the Ubuntu page)
- **Document-oriented** — data is stored as flexible **BSON** (JSON-like) documents.
- **Scalability** — **horizontal scaling** for large data sets and heavy traffic.
- **High performance** — **indexes**, **sharding** and **replica sets** keep operations fast.
- **Flexible schema** — the structure can change; no strict schema is forced.
- **Rich query language** — complex queries, **aggregations** and data changes.
- **High availability** — **replica sets** with **automatic failover**.
- **Horizontal scaling** — **sharding** spreads data across servers.

## Use cases of MongoDB
- **Content management and delivery** — store and serve lots of unstructured content (articles, images, videos).
- **Real-time analytics** — fast analysis of large data sets.
- **Mobile and IoT apps** — device and sensor data with flexible schemas and **geospatial** support.
- **E-commerce** — scalable shops with complex **product catalogues** and user data.
- **Social networking** — user posts, relationships and **activity feeds**.
- **Log and event data** — store and analyse large volumes of logs and events.
- **Catalogue and inventory management** — stock and catalogue systems for retail and supply chains.

One line to remember: **Ubuntu: use the official `mongodb-org` repo, manage it with `systemctl ... mongod`, connect with `mongosh`.**

---
← [Install MongoDB on macOS](03-install-mongodb-on-macos.md) | [Section overview](README.md) · [Quick view](notes.md) | [Install MongoDB Compass on Windows](05-install-mongodb-compass-on-windows.md) →
