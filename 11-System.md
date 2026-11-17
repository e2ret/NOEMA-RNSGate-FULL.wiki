# System — System and Maintenance

<!-- screenshot of the old interface (replace with a new one):
<img width="800" alt="system" src="https://github.com/user-attachments/assets/f0a4d400-50b5-4360-a0c1-9eb10223aa07" />
-->


The **SYSTEM** tab contains maintenance tools, component updates, access control, and backup management.

The page has its own tabs on the left (on a phone: a row of buttons above the content): **Operations** (Quick Commands, Maintenance, System, Backup & Restore), **Versions**, **Chat & Access** (Chat Settings, Access Control, Local AI), **Telegram** and **Globe**.

> ℹ️ **Architectural difference from Lite.** In Full, the dashboard keeps the Reticulum (RNS) stack directly inside its own process — there's no separate `rnsd` systemd service (see [[Services|01 Services]]). Commands and settings on this page are still labeled "RNSD" / "rnsd" for consistency with Lite, but they actually control the Reticulum stack running inside `noema_lxmf_bridge`, not a standalone service.

### Quick Commands

Run commands without SSH:

| Command | Description |
|---------|-------------|
| **PORTS** | List connected USB devices (`lsusb`, `ls /dev/ttyUSB*`) |
| **RNSTATUS** | Status of all Reticulum interfaces |
| **RESTART LXMF** | Restart LXMF Bridge |
| **RESTART DASHBOARD** | Restart the dashboard (and the Reticulum stack running inside it). The page reloads automatically once the service is back up. |
| **MEMORY** | RAM usage |
| **UPTIME** | System uptime |
| **CLEAN LOGS** | Clear system logs |
| **⬆ UPDATE NOEMA** | Update the gateway from GitHub and restart services |

> ℹ️ For commands with interactive or long-running output, the built-in terminal on the [[Logs|04 Logs]] tab is more convenient — Quick Commands are meant for short one-shot commands with a single burst of output.

#### Update NOEMA

The **⬆ UPDATE NOEMA** button does:
1. `git fetch` + `git reset --hard origin/main` — brings the local copy exactly in line with the repository
2. Updates Python dependencies
3. Restarts the dashboard and noema_lxmf_bridge services

If an orange **⬆ UPDATE** badge appears in the dashboard header, a new version is available. Click it to trigger the update.

> ⚠️ Any unsaved local changes on the device will be overwritten by the repository version.

#### Manual update via SSH

If the version is old and the **⬆ Update NOEMA** button isn't there yet (or the dashboard won't open):

```bash
cd /root/NOEMA-RNSGate-FULL && git fetch origin && git reset --hard origin/main
systemctl restart dashboard noema_lxmf_bridge
```

This is exactly what the Update NOEMA button does in the dashboard — brings the local copy in line with the repository and restarts the core services. You can also run this from the built-in terminal on the [[Logs|04 Logs]] tab if the dashboard itself opens but you need to run the command by hand.

> ⚠️ **Don't edit project files manually over SSH** (`install.sh`, `app.py`, `index.html`, etc.) — git doesn't track such edits as a commit, and the next auto-update will fail with `Your local changes... would be overwritten by merge`, aborting the update. If you edited something manually for testing, either revert it (`git checkout -- filename`) or accept that it'll be overwritten by the command above on the next update.

> ⚠️ **Don't copy files into the project directory manually** (e.g. via `scp` without committing) — git treats them as untracked and will abort the update with `untracked working tree files would be overwritten by merge`. Fix: remove the untracked files or folder first, then pull:
> ```bash
> rm -rf /path/to/untracked-folder
> git pull
> ```

### Support / error report

**System → Support** builds a sanitized diagnostic zip (service journals, `systemctl` status, versions, ports, redacted configs — **no** identities or passwords).

1. Describe what broke and optionally leave a contact.
2. Press **Collect & download** — save the zip and share it yourself (chat, email, whatever works).

### Uninstall (clean reinstall)

There was no uninstall script in older releases. Current trees include `uninstall.sh` next to `install.sh`:

```bash
cd /root/NOEMA-RNSGate-FULL   # or wherever you cloned
sudo bash uninstall.sh
```

Stops NOEMA services, removes systemd units, the install directory, `lxmf-tools`, rBrowser, `/etc/noema`, and wardrive configs/DB. **Keeps** Reticulum and Nomadnet identities so a reinstall can reuse them. Full wipe (new mesh identity):

```bash
sudo bash uninstall.sh --purge --yes
```

Then install again with `sudo bash install.sh`. System packages (`i2pd`, `bluez`, Python, …) are left in place.

### Maintenance

| Setting | Description |
|---------|--------------|
| **Restart rnsd every night at 04:00** | Automatic nightly Reticulum restart via cron — frees up accumulated memory (the routing table grows over time on active networks) |
| **TCP watchdog** | Checks TCP interface status (`rnstatus`) every 5 minutes and automatically restarts Reticulum if a dropped TCP interface is detected — useful on unstable internet or during power outages |

Both toggles control the system cron directly. State is pulled from the real crontab every time you open the tab.

**TCP watchdog** has a 10-minute cooldown between restarts — it won't restart-storm during a long outage, it just waits for the next check. Log: `/var/log/noema_tcp_watchdog.log`.

> ℹ️ The nightly restart and the TCP watchdog solve different problems: the first frees memory from a bloated routing table on a schedule, the second reacts to an actual dropped connection. Recommended to enable both.

### Dashboard polling frequency

A setting that doesn't exist in Lite. The dashboard periodically polls the device's API to refresh metrics, charts, logs, and statuses — by default several times a second/minute in total across all tabs. On weak hardware (e.g. Orange Pi Zero), this can noticeably load the CPU.

| Mode | Polling interval multiplier |
|------|------------------------------|
| **Fast (default)** | 1× — standard refresh rate |
| **Normal** | 2× slower |
| **Slow / Low-power** | 4× slower |

The setting is stored in the browser's localStorage (so it's per browser/device you're viewing the dashboard from) and applies immediately after selection, no page reload needed.

### System — Device Management

| Action | Description |
|--------|-------------|
| **Restart Dashboard** | Restarts the dashboard and the Reticulum stack. The page reloads automatically once the service is back up. |
| **Reboot Device** | Reboots the whole device |
| **Reset All Identity** | Resets all cryptographic keys |

#### Reset All Identity

Deletes all of the gateway's identifiers. Use this before selling or handing off the device.

**What gets deleted:**
- LXMF keys (bridge and chat)
- Reticulum identity
- I2P keys (router + tunnel)
- Nomadnet identity
- Chat history and contacts

**What's kept:**
- MQTT and Reticulum configs
- Nomadnet pages (.mu files)
- Scripts

> ⚠️ **Irreversible.** After a reset, the device gets new addresses. Take a Backup beforehand.

### Chat Settings

| Setting | Description |
|---------|--------------|
| Max messages per contact | Maximum messages kept in history per contact |
| Max files MB | Maximum total size of attachments |
| Notification sound | New message sound (Default, Double beep, High, Low, Bell, Off) |
| Volume | Notification volume 0–100% |

**Buttons:**
- **Save limits** — save the limits
- **Clean files now** — delete files over the limit
- **Clear all history** — clear all chat history and files

### Access Control

Protection against unwanted messages to the gateway's addresses. Two independent whitelists — for the LXMF Bridge and for the built-in NOEMA Chat. Both paths are additionally protected against duplicate messages.

#### Bridge Access Control

Restricts who can send messages to the LXMF Bridge address (the one that forwards to MQTT → Home Assistant).

| Field | Description |
|-------|-------------|
| **Whitelist toggle** | When on — only messages from listed addresses are accepted, everything else is silently dropped |
| **Allowed LXMF addresses** | A list of hex addresses (32 characters), add/remove via buttons |
| **Rate limit** | Max messages per minute from a single sender (default 5) |
| **Cooldown** | Sender blocked when the limit is exceeded, in seconds (default 60) |

Changes are saved to `/etc/noema/bridge.cfg` (section `[access]`) and **automatically restart** `noema_lxmf_bridge` to apply.

> ⚠️ Don't add the gateway's own address to the whitelist — it's shown in the dashboard header and in the bridge logs at startup (`[NOEMA] Address: ...`). The whitelist should contain **sender** addresses (your phone, trusted contacts), not the recipient's.

#### Chat Access Control

Same principle, but for incoming messages to the dashboard's NOEMA Chat (doesn't affect Bridge/MQTT).

| Field | Description |
|-------|-------------|
| **Whitelist toggle** | When on — only messages from listed addresses get saved to chat |
| **Allowed LXMF addresses** | Separate list from the Bridge whitelist |

Saved to `/etc/noema/bridge.cfg` (section `[chat_access]`), applies **immediately**, no dashboard restart needed.

#### Message deduplication

Works automatically, no separate settings in the dashboard. With multiple TCP interfaces to the same contact (rmap.world, relay nodes, etc.), an LXMF message can arrive more than once over different routes at the same time. Both Bridge and Chat remember each message's unique ID for **1 hour** and silently drop repeats — prevents double-triggering Home Assistant automations and duplicate entries in chat history.

#### How to find your LXMF address to add to the whitelist

- **CrossTalk**: Settings → LXMF Address (bottom of the chat list)
- **Sideband**: identity icon in the app header
- **NomadNet**: `!i` command in the console, or in identity settings

### Local AI — Local AI in the LXMF Bridge

The LXMF Bridge can answer questions using a local LLM (llama.cpp or an Ollama-compatible server) right in the chat — fully offline, no internet required. It's configured only via the config file — there's no dedicated dashboard UI for it.

#### Setup

Add a `[llm]` section to `/etc/noema/bridge.cfg`:

```ini
[llm]
enabled = 1
url = http://YOUR_LLM_SERVER:8090/completion
max_tokens = 256
timeout = 60
system_prompt = You are a helpful assistant reachable over a Reticulum mesh. Keep answers short.
```

| Parameter | Description |
|-----------|--------------|
| `enabled` | `1` enables the `/ask` command, defaults to `0` (off) |
| `url` | Your llama.cpp server's (`llama-server`) `/completion` endpoint address |
| `max_tokens` | Maximum length of the model's reply |
| `timeout` | Reply wait timeout, in seconds |
| `system_prompt` | System prompt that shapes the model's behavior |

After editing the config, restart the bridge:

```bash
systemctl restart noema_lxmf_bridge
```

#### Usage

Send `/ask <question>` to the LXMF Bridge address from any LXMF client (Sideband, CrossTalk). The bot immediately replies "🤖 Thinking…", then sends the model's answer as a separate message titled "AI" a few seconds later.

The query to the model runs in a separate thread — it doesn't block processing of other LXMF messages while the answer is being generated.

> ℹ️ Requires an LLM server (llama.cpp/llama-server with an OpenAI-compatible `/completion` API) already running and reachable on the network. The gateway itself doesn't run or store the model.

### Telegram Notifications

The gateway can send Telegram notifications when it receives incoming messages.

#### Setup

1. Create a bot via [@BotFather](https://t.me/BotFather) → get a **Bot Token**
2. Find your **Chat ID** via [@userinfobot](https://t.me/userinfobot)
3. Enter the token and chat_id in the fields → click **Save**
4. Click **Test** — you should receive a test message

#### Notification sources

| Checkbox | Description |
|----------|-------------|
| **LXMF Bridge messages** | Notifications for messages to the LXMF Bridge (bot) address |
| **Chat messages** | Notifications for messages in the gateway's personal chat (NOEMA Chat) |

### Backup & Restore
#### What's included in a Backup
| Category | Files |
|----------|-------|
| **configs** | reticulum.cfg, noema_bridge.cfg (including access/chat_access/llm settings), nomadnet.cfg, i2p tunnels, dashboard_override.conf (systemd watchdog) |
| **identity** | LXMF Bridge identity (`lxmfy_data`/`lxmfy_config`), reticulum identity, i2p router keys, tunnel keys, i2p_reticulum.dat, rns destinations, chat lxmf identity |
| **pages** | All Nomadnet .mu files |
| **scripts** | All .py and .sh scripts |
| **data** | chat_history, chat_contacts, chat_files, monitored_nodes, node_tracker.json (Node Tracker node list) |
| **Globe** | `netmap.json` (gateway position) |

> ℹ️ **monitored_nodes** is the accumulated node list shown on the [[Nodes|02 Nodes]] tab. It's part of the backup, so the node radar doesn't start from a blank slate after a restore.


#### Creating a backup

Click **DOWNLOAD BACKUP** — downloads a `noema_backup_YYYYMMDD_HHMMSS.zip` archive.

#### Restoring from a backup

1. Click **RESTORE FROM BACKUP**
2. Select the `.zip` archive
3. Click **UPLOAD**
4. Reboot the device

After restoring, all gateway addresses (including LXMF Bridge), chat history, whitelists, pages, and scripts return to their original state.

> ✅ Backup preserves all cryptographic keys, including the LXMF Bridge identity — gateway addresses stay the same after restoring.

### Globe

Settings of the globe on the [[Services|01 Services]] page.

- **Gateway position** — latitude and longitude of your gateway (or pick the point on the globe). It is the point the arcs start from. It is stored in `dashboard/netmap.json` and included in backup/restore.
- **GeoIP database** — the offline database that turns the IP addresses of your TCP interfaces into places. No IP address is ever looked up online. Two ways to install it:
  - **Download** (shown while no database is installed): DB-IP City Lite (CC BY 4.0) from db-ip.com, about 100 MB; the download resumes after a broken connection. On a slow link it can take long.
  - **Choose file…**: upload a file yourself — a `.mmdb` / `.mmdb.gz`, or an `ipcity.bin` (the format of the Noema Snitch database). It is checked and unpacked on the gateway. The same button replaces an installed database with a newer file.
- The Python package `maxminddb` is needed for `.mmdb` files (installed by `install.sh`; not needed with `ipcity.bin`).

**What `ipcity.bin` is.** A compact version of the same free database, **DB-IP City Lite** (CC BY 4.0, [db-ip.com](https://db-ip.com/db/download/ip-to-city-lite)), in the format used by Noema Snitch. It is smaller and loads without extra packages. It is **not part of the GitHub repository** (it is too large), so it is never installed together with the dashboard: either press **Download** (the dashboard fetches the original database itself) or, if you already have the file, install it once with **Choose file…** on this tab. The database is stored on the gateway; nothing is looked up online, so no IP address leaves the gateway. A new database is published every month; replace it the same way whenever you like, the globe works with any version.

### Versions

Table of installed and latest component versions:

| Component | Description |
|-----------|-------------|
| Python | Interpreter version |
| RNS | Reticulum Network Stack |
| LXMF | Messaging protocol |
| lxmfy | LXMF bot framework |
| nomadnet | Nomadnet node |
| paho-mqtt | MQTT client |
| Flask | Dashboard web framework |

If an update is available — an **UPDATE** button appears. If a component is missing — **INSTALL**. Updates run without SSH.

> ⚠️ **UPDATE applies at once, without asking again**, and a new major version of RNS can change how Reticulum stores its data (RNS 1.6 moves the path table to a database, and the change cannot be undone). Make a backup first (see [[Backup & Restore|11 System#backup--restore]]) and update one component at a time.

### Troubleshooting

| Problem | Solution |
|---------|----------|
| LoRa not detected | Quick Commands → PORTS, check the USB cable |
| MQTT BROKER: ERR | Check the broker IP in Configs, login, password |
| Service crashed | Logs → pick the service, or the built-in terminal: `journalctl -u service_name -n 50` |
| No route to contact | Quick Commands → RESTART DASHBOARD, wait 30–60 sec; check network visibility on the [[Nodes|02 Nodes]] tab |
| Dashboard won't open | `systemctl restart dashboard` over SSH (the built-in terminal isn't reachable in this case, since the dashboard itself isn't responding) |
| I2P unstable | Normal for the first 5–10 minutes after startup |
| Forgot the gateway's IP | Check your router's client list, or `ping noema.local` |
| Telegram not sending | Check the token and chat_id, click Test in settings |
| No update notification | The gateway checks GitHub every 5 minutes |
| Whitelist enabled, messages don't get through | Check that the list has your **sender** address, not the gateway's; verify the hex character by character |
| Memory usage grows over time | Enable Maintenance → nightly rnsd restart, or check the routing table via `journalctl -u noema_lxmf_bridge` |
| TCP interface stuck after an internet outage | Enable Maintenance → TCP watchdog; check manually with `rnstatus`, log: `/var/log/noema_tcp_watchdog.log` |
| Dashboard feels sluggish / high CPU on weak hardware | System → Maintenance → Dashboard polling frequency → Normal or Slow |
| Access Control settings not showing in the UI | Refresh the page (Ctrl+Shift+R), usually a browser cache from an older dashboard version |
| `/ask` doesn't respond / LLM error | Check that `enabled=1` under `[llm]`, and the LLM server is reachable at the configured `url`: `curl SERVER_URL/health` (can be run right in the built-in terminal) |
| Update fails with `local changes would be overwritten by merge` | A file on the device was edited manually and no longer matches the repository. Fix: `cd /root/NOEMA-RNSGate-FULL && git fetch origin && git reset --hard origin/main`, then `systemctl restart dashboard noema_lxmf_bridge`. Manual edits will be lost — save them elsewhere first if they matter |