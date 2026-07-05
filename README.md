# 🟢 ScreenShare+ Wiki

Welcome to the official **ScreenShare+** wiki.

**ScreenShare+** is a modern screenshare management plugin for Minecraft servers running **Paper / Folia 26.1.2**.
It is designed to give staff teams a clean, safe and professional workflow for handling screenshare checks.

---

## 📌 What is ScreenShare+?

ScreenShare+ allows staff members to start a controlled screenshare session with a suspect using a simple command.

During the session, the plugin can:

* teleport the suspect and staff member to configured positions
* open a private staff/suspect chat
* protect and restore inventories
* punish suspects who quit during the check
* return players to the configured hub when the session ends
* support Redis and MariaDB for multi-server environments

---

## ✅ Requirements

| Requirement | Version             |
| ----------- | ------------------- |
| Minecraft   | `26.1.2`            |
| Paper       | `26.1.2`            |
| Java        | `25+`               |
| Folia       | Supported structure |

Optional services:

| Service | Purpose                                  |
| ------- | ---------------------------------------- |
| MariaDB | Main source of truth for persistent data |
| Redis   | Multi-server synchronization             |
| SQLite  | Local fallback storage                   |

---

## ⚙️ Installation

1. Download the latest compiled `ScreenSharePlus.jar`.
2. Place it inside your server `plugins` folder.
3. Start the server.
4. Edit the generated configuration file.
5. Restart the server or use:

```text
/screenshare reload
```

---

## 📍 First Setup

Before using screenshare sessions, you need to configure the main positions.

Start setup mode:

```text
/screenshare setup
```

Then go to the position where the **suspect** should be teleported and use:

```text
/screenshare position1
```

Then go to the position where the **staff member** should be teleported and use:

```text
/screenshare position2
```

Finally, set the hub/return location:

```text
/screenshare sethub
```

This is where players will be teleported when the screenshare ends.

---

## 🔍 Starting a Screenshare

To start a screenshare session:

```text
/ss <player>
```

When the command is executed:

* the staff member is teleported to position 2
* the suspect is teleported to position 1
* both inventories are backed up
* both inventories can be cleared during the session
* the suspect receives the configured screenshare warning
* a private staff/suspect chat starts

---

## 💬 Private Screenshare Chat

During an active screenshare, staff and suspect chat is separated from public chat.

| Role    | Prefix    |
| ------- | --------- |
| Staff   | `STAFF`   |
| Suspect | `SUSPECT` |

This keeps the screenshare conversation clean and private.

---

## 🛑 Ending a Screenshare

You can end a screenshare with:

```text
/ssend <player>
```

or:

```text
/endss <player>
```

When the session ends:

* private chat is closed
* staff and suspect are teleported to the hub
* inventories are restored
* sounds and messages are played/sent based on config

---

## 🚪 Ban On Quit

If the suspect quits during a screenshare, ScreenShare+ can automatically execute a configured console command.

Default example:

```text
ban <player> 30d Quit during screenshare -s
```

This works well with punishment plugins such as **BadBans**.

The ban command can be changed in the config.

---

## 🎒 Inventory Backup & Restore

ScreenShare+ protects player inventories during screenshare sessions.

The plugin saves:

* main inventory
* hotbar
* armor
* offhand
* selected slot

Inventories are restored when:

* the screenshare ends normally
* the suspect quits
* the staff member quits
* the server restarts
* the player rejoins later

Pending backups are stored safely so items are not lost after a restart.

---

## 🔊 Sounds

ScreenShare+ includes configurable sounds for:

* screenshare start
* screenshare end
* setup start
* setup step saved
* setup complete
* hub saved
* command errors
* suspect quit

Sounds can be changed or disabled in the config.

---

## 🌐 Multi-Server Support

ScreenShare+ supports multi-server architecture with:

| Component | Purpose                          |
| --------- | -------------------------------- |
| MariaDB   | Main persistent storage          |
| Redis     | Server-to-server synchronization |
| SQLite    | Local fallback                   |

If MariaDB or Redis are not configured, ScreenShare+ safely disables multi-server sync and uses SQLite fallback.

---

## 📜 Commands

| Command                  | Description                              |
| ------------------------ | ---------------------------------------- |
| `/ss <player>`           | Start a screenshare session              |
| `/ssend <player>`        | End a screenshare session                |
| `/endss <player>`        | Alternative command to end a screenshare |
| `/screenshare setup`     | Start setup mode                         |
| `/screenshare position1` | Save suspect position                    |
| `/screenshare position2` | Save staff position                      |
| `/screenshare sethub`    | Save hub/return position                 |
| `/screenshare status`    | View plugin status                       |
| `/screenshare positions` | View saved positions                     |
| `/screenshare reload`    | Reload the plugin                        |
| `/screenshare cancel`    | Cancel setup mode                        |

---

## 🔐 Permissions

| Permission            | Description                           |
| --------------------- | ------------------------------------- |
| `screenshare.admin`   | Full access to all commands           |
| `screenshare.command` | Access to basic ScreenShare+ commands |
| `screenshare.setup`   | Access to setup commands              |
| `screenshare.start`   | Start screenshare sessions            |
| `screenshare.end`     | End screenshare sessions              |
| `screenshare.status`  | View status and saved positions       |
| `screenshare.reload`  | Reload the plugin                     |

---

## 👥 Recommended Permission Groups

### Staff

```text
screenshare.command
screenshare.start
screenshare.end
screenshare.status
```

### Manager

```text
screenshare.command
screenshare.start
screenshare.end
screenshare.status
screenshare.setup
```

### Admin

```text
screenshare.admin
```

---

## 🧩 Technical Notes

ScreenShare+ is built with maintainability and performance in mind.

* Maven project
* Java 25+
* Paper API focused
* `paper-plugin.yml`
* Folia-safe scheduler structure
* No NMS
* No unnecessary reflection
* Runtime-loaded heavy libraries
* ProGuard obfuscation
* Clean modular structure

---

## 🛡️ Support

For support, bug reports or feature requests, contact the official author/distributor.

**Author:** `Bad_0320`

---

## ⚠️ License

ScreenShare+ is proprietary software by **Bad_0320**.

Redistribution, resale, reuploading, modification, reverse engineering, decompilation, leaking or claiming the plugin as your own is not allowed without explicit written permission.
