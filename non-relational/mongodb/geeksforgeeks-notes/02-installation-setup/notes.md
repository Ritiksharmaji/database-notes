# Installation and Setup — quick view
> Source topics: GeeksforGeeks MongoDB tutorial, section 2. Notes are in my own words.

A one-page summary of this section for revision. The full step-by-step notes are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [The programs you will meet (my addition)](01-the-programs-you-will-meet.md) | `mongod` is the server, `mongosh` the shell, `mongos` the router, Compass the GUI, plus the database tools. |
| 02 | [Install on Windows](02-install-mongodb-on-windows.md) | MSI installer → run as a service (or `mongod` with `C:\data\db`) → add `bin` to PATH → `mongosh`. |
| 03 | [Install on macOS](03-install-mongodb-on-macos.md) | Tarball + PATH + `~/data/db`, or simply Homebrew + `brew services start`. |
| 04 | [Install on Ubuntu](04-install-and-configure-mongodb-on-ubuntu.md) | Use the official `mongodb-org` repo and manage the `mongod` service with `systemctl`. |
| 05 | [Install Compass on Windows](05-install-mongodb-compass-on-windows.md) | Install the official GUI, paste a connection string, click Connect. |
| 06 | [Install MongoDB Atlas](06-install-mongodb-atlas.md) | No local install: free M0 cluster → database user → IP access list → connection string. |

## The programs

| Program | Role | Need it? |
|---|---|---|
| **`mongod`** | the database server; stores data, answers queries (default port **27017**) | yes |
| **`mongosh`** | the JavaScript shell | yes |
| `mongo` | the old shell, deprecated in 5.0, **removed in 6.0** | no |
| `mongos` | router for sharded clusters | only for sharding |
| **Compass** | official GUI | nice to have |
| **Database Tools** | `mongodump`, `mongorestore`, `mongoimport`, `mongoexport`, `bsondump` | backup / import |

## Command cheat sheet

```bash
# no-run  (templates)
# Windows (Command Prompt)
mkdir C:\data\db                       # default data folder must exist
mongod                                 # start the server by hand (keep the window open)
mongod --dbpath C:\Users\<you>\mongo-data   # ZIP install, no admin rights

# macOS
mkdir -p ~/data/db && mongod --dbpath ~/data/db       # tarball way (root disk is read-only)
brew tap mongodb/brew
brew install mongodb-community                         # server + mongosh + tools
brew services start mongodb-community                  # run in background, also after reboot

# Ubuntu (official packages)
sudo apt-get install -y mongodb-org
sudo systemctl start mongod            # service is "mongod", not "mongodb"
sudo systemctl enable mongod           # start on boot
sudo systemctl status mongod

# connect
mongosh                                                # = mongodb://127.0.0.1:27017
mongosh "mongodb+srv://<cluster-host>/" --apiVersion 1 --username <username>   # Atlas
```

## Which way when

| Situation | Choose |
|---|---|
| Windows, admin rights | **MSI** installer, run as a **service** |
| Windows, no admin rights | **ZIP** + your own data folder + `mongod --dbpath` |
| macOS | **Homebrew** (`mongodb-community`) |
| Ubuntu | official **`mongodb-org`** repo |
| no local install at all | **Atlas** free M0 cluster |
| browse data with the mouse | **Compass** + a connection string |

| Ubuntu | Old distro package | Official package |
|---|---|---|
| Package / service | `mongodb` / `mongodb` | `mongodb-org` / `mongod` |
| Shell | `mongo` | `mongosh` |
| Config file | `/etc/mongodb.conf` | `/etc/mongod.conf` |

## Traps to remember

- **"Data directory not found":** `mongod` needs its data folder (`C:\data\db` on Windows); create it or pass `--dbpath`.
- **Closing the `mongod` window stops the server**, and `mongosh` loses its connection.
- **`mongo: command not found`** is expected on new installs; use `mongosh`.
- **macOS Catalina+** cannot create `/data/db` (read-only root), and Gatekeeper may block downloaded binaries until you allow them.
- **Atlas `0.0.0.0/0`** lets the whole internet try to connect; add only your own IP and give the user only the access it needs.
- **`net.bindIp` = localhost** in the config is a safe default: only this machine can connect.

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
