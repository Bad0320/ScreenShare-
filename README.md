<div align="center">

## 🟢 ScreenShare+ Wiki

**Modern screenshare management for Paper & Folia servers**

![Paper](https://img.shields.io/badge/Paper-26.1.2-red?style=for-the-badge)
![Folia](https://img.shields.io/badge/Folia-Supported-brightgreen?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-25+-orange?style=for-the-badge)
![Storage](https://img.shields.io/badge/Storage-MariaDB%20%2F%20SQLite-blue?style=for-the-badge)
![Sync](https://img.shields.io/badge/Sync-Redis-critical?style=for-the-badge)

**Author:** `Bad_0320`
**Minecraft:** `26.1.2`
**Platform:** `Paper / Folia`
**Java:** `25+`

</div>

---

## 📖 About

**ScreenShare+** is a staff screenshare system designed to handle the complete SS workflow directly inside Minecraft.

It manages teleports, private communication, inventory protection, quit handling, session timers and persistent screenshare history.

The plugin is built around modern Paper APIs and Folia-safe scheduling without NMS or unnecessary reflection.

---

## ⚙️ Installation

1. Download `ScreenSharePlus.jar`.
2. Place it inside the server's `plugins` folder.
3. Start the server.
4. ScreenShare+ will generate its configuration and storage files.
5. Configure the screenshare positions in-game.

Java `25+` is required.

---

## 📍 First Setup

Start setup mode:

```text
/screenshare setup
```

Move to the position where the suspect should stand and use:

```text
/screenshare position1
```

Then move to the staff position:

```text
/screenshare position2
```

Finally, move to the location where players should return after the screenshare and use:

```text
/screenshare sethub
```

During guided setup you can also type:

```text
position1
position2
```

directly in chat.

You can inspect the currently saved locations with:

```text
/screenshare positions
```

---

## 🔍 Starting a Screenshare

Start a session with:

```text
/ss <player>
```

ScreenShare+ will automatically:

* back up the staff inventory
* back up the suspect inventory
* save armor and offhand items
* clear both inventories
* teleport the suspect to `position1`
* teleport the staff member to `position2`
* start the private screenshare chat
* display the live screenshare sidebar
* start the session timer
* begin recording the session history
* enable quit protection
* play the configured sounds

---

## 📊 Live Screenshare Sidebar

During an active screenshare, staff and suspect receive a dedicated sidebar.

It displays information such as:

```text
ѕᴄʀᴇᴇɴѕʜᴀʀᴇ+

Suspect
PlayerName

Staff
ModeratorName

Time
04:32

ʙʏ Bad_0320
```

The timer updates while the session is active.

The sidebar is packet-based instead of relying on Bukkit's normal scoreboard creation system, allowing it to work correctly with Folia.

When the screenshare ends, the ScreenShare+ sidebar is removed.

---

## 💬 Private Screenshare Chat

Staff and suspect are placed into a private conversation while the session is active.

Staff messages use the `STAFF` role.

Suspect messages use the `SUSPECT` role.

Public chat is kept separate from the screenshare conversation.

Every message sent during the session can also be stored in the screenshare history.

---

## 🕘 Screenshare History

ScreenShare+ keeps records of previous screenshare sessions.

Use:

```text
/sschat <player>
```

to open the screenshare history GUI.

The interface displays previous sessions using player heads.

Hovering over a session can show:

* session ID
* suspect name
* staff member
* server
* start time
* end time
* duration
* session result
* private chat transcript
* suspect quit events
* staff quit events
* ban-on-quit events
* punishment command executed

This can be useful when a player later claims they were punished unfairly or disputes what happened during a screenshare.

History is persistent and remains available after server restarts.

---

## 🚪 Ban On Quit

If the suspect disconnects during an active screenshare, ScreenShare+ can execute a configurable console command.

Default example:

```text
ban <player> 30d Quit during screenshare -s
```

This works well with punishment plugins such as **BadBans**.

When the suspect quits:

* the screenshare ends
* private chat closes
* the quit is saved in history
* the punishment command is executed
* the command itself is recorded
* the staff member is returned to the configured hub
* the staff inventory is restored
* the suspect inventory remains safely backed up until they return

Ban on quit can be changed or disabled from the config.

---

## 🎒 Inventory Backup & Restore

ScreenShare+ protects both players' inventories before modifying them.

The backup includes:

* main inventory
* hotbar
* armor
* offhand
* selected hotbar slot

Inventories are restored when:

* `/ssend` is used
* `/endss` is used
* the suspect quits
* the staff member quits
* the server restarts
* the player rejoins later

Pending backups are stored persistently instead of existing only in memory.

This prevents a restart or disconnect from permanently deleting items.

---

## 🛑 Ending a Screenshare

Use:

```text
/ssend <player>
```

or:

```text
/endss <player>
```

A normal session end will:

* stop private chat
* stop the timer
* remove the ScreenShare+ sidebar
* finalize the history record
* teleport both players to the configured hub
* restore both inventories
* play the configured end sound

---

## 🔊 Sounds

ScreenShare+ has configurable sound feedback for different events.

Available events include:

```text
ss-start
ss-end
error
setup-open
setup-step-saved
setup-complete
hub-saved
suspect-quit
```

Each sound has configurable:

```yaml
enabled: true
name: 'minecraft:entity.player.levelup'
volume: 1.0
pitch: 1.0
```

Sounds can also be disabled individually or globally.

---

## 🌐 Storage

ScreenShare+ supports different storage modes depending on the server setup.

| Backend     | Usage                                              |
| ----------- | -------------------------------------------------- |
| **MariaDB** | Main source of truth for multi-server environments |
| **Redis**   | Synchronization between servers                    |
| **SQLite**  | Local fallback for standalone servers              |

MariaDB is used as the persistent network backend when configured.

Redis handles fast synchronization between ScreenShare+ instances.

If the required network services are not available, ScreenShare+ falls back to SQLite and disables multi-server synchronization.

---

## 🗄️ Screenshare Records

Session records can contain:

| Field      | Description                               |
| ---------- | ----------------------------------------- |
| Session ID | Unique identifier for the screenshare     |
| Suspect    | Player being checked                      |
| Staff      | Staff member performing the check         |
| Server     | Server where the session occurred         |
| Start      | Session start time                        |
| End        | Session end time                          |
| Duration   | Total screenshare duration                |
| Result     | How the session ended                     |
| Events     | Chat, quits, punishments and other events |

Possible results can include normal completion, suspect quit, staff quit or server interruption.

---

## 📜 Commands

| Command                  | Description                         |
| ------------------------ | ----------------------------------- |
| `/ss <player>`           | Start a screenshare                 |
| `/ssend <player>`        | End a screenshare                   |
| `/endss <player>`        | Alternative screenshare end command |
| `/sschat <player>`       | Open screenshare history            |
| `/screenshare setup`     | Start guided setup                  |
| `/screenshare position1` | Save suspect position               |
| `/screenshare position2` | Save staff position                 |
| `/screenshare sethub`    | Save return hub                     |
| `/screenshare positions` | Show configured locations           |
| `/screenshare status`    | Show ScreenShare+ status            |
| `/screenshare reload`    | Reload configuration                |
| `/screenshare cancel`    | Cancel setup mode                   |

Commands support tab completion where applicable.

Player commands such as `/ss`, `/ssend`, `/endss` and `/sschat` provide online player suggestions.

---

## 🔐 Permissions

| Permission            | Access                      |
| --------------------- | --------------------------- |
| `screenshare.admin`   | Full ScreenShare+ access    |
| `screenshare.command` | Basic `/screenshare` access |
| `screenshare.setup`   | Setup commands              |
| `screenshare.start`   | `/ss <player>`              |
| `screenshare.end`     | `/ssend` and `/endss`       |
| `screenshare.status`  | Status and positions        |
| `screenshare.reload`  | Configuration reload        |
| `screenshare.chatlog` | `/sschat <player>`          |

A typical staff group can use:

```text
screenshare.command
screenshare.start
screenshare.end
screenshare.status
screenshare.chatlog
```

Administrators can simply receive:

```text
screenshare.admin
```

---

## 🧩 Technical Design

ScreenShare+ currently uses:

```text
Maven
Java 25+
Paper API
paper-plugin.yml
PacketEvents
MariaDB
Redis
SQLite
HikariCP
```

The codebase is designed around:

```text
No NMS
No unnecessary reflection
Folia-safe schedulers
Entity schedulers
Region schedulers
Async database operations
Runtime-loaded heavy libraries
Modular services
Persistent inventory recovery
Persistent screenshare history
```

---

## 🟢 Paper & Folia

ScreenShare+ targets both Paper and Folia.

Folia-specific work uses the appropriate scheduler model instead of assuming a traditional single main server thread.

The live screenshare sidebar uses PacketEvents because Folia does not support creating Bukkit scoreboards through the normal `ScoreboardManager#getNewScoreboard()` implementation.

---

## 🔄 Reloading

Configuration changes can be loaded with:

```text
/screenshare reload
```

For changes involving dependencies, database configuration or major storage changes, a full server restart is recommended instead of relying on reload.

---

## 🛡️ License

ScreenShare+ is proprietary software by **Bad_0320**.

You may use the compiled plugin jar on your own Minecraft server.

Redistribution, resale, reuploading, modification, reverse engineering, decompilation, publishing, leaking or claiming ScreenShare+ as your own is prohibited without explicit written permission from **Bad_0320**.

See the repository `LICENSE` file for the complete license terms.

---

<div align="center">

**ScreenShare+**

**Clean checks. Safe inventories. Persistent evidence.**

`Bad_0320`

</div>
