# System: maintenance

Left sub-tabs (phone: button row): **Operations** (Quick Commands, Maintenance, System, Backup & Restore), **Versions**, **Chat & Access**, **Telegram**, **Globe**.

> **Lite difference.** Full has no `rnsd` unit. Labels may still say RNSD/rnsd; actions restart the Reticulum stack inside **dashboard** (and related services as listed).

### Quick Commands

| Command | Role |
|---------|------|
| **PORTS** | USB / tty devices |
| **RNSTATUS** | Interface status (`rnstatus`; dashboard also caches this ~8 s since **1.1.27** to stop CPU stampede / HTTP 500) |
| **RESTART LXMF** | Restart bridge |
| **RESTART DASHBOARD** | Restart dashboard + owned RNS; page reloads when up |
| **MEMORY** / **UPTIME** | Host stats |
| **CLEAN LOGS** | Trim journals / syslog bulk |
| **⬆ UPDATE NOEMA** | Pull from GitHub, run `post-update.sh`, restart core services |

Long interactive work: prefer the [[Logs|04 Logs]] terminal. Quick Commands are one-shot output.

#### Update NOEMA

**v1.2.1+** flow (wait until it finishes; pip can take several minutes):

1. `git fetch` + hard reset to `origin/main`
2. `scripts/post-update.sh`: installs Python deps (including **maxminddb**), Voice package + `noema-voice.service`, **Radio** deps (`lxst`, `ffmpeg`) + `noema-radio.service` (enabled, not started without a URL), **`lxmd.service`** (**v1.2.4+**, disabled by default), **wardrive_bot** / **wardrive_map** units, enable/start
3. Restart dashboard, bridge, wardrive, Voice (`noema-radio` try-restart if it was already on air)

Header badge **⬆ UPDATE** appears when the box is behind `origin/main` (hidden when offline/unreachable since **v1.2.4**). The System tab always has **Update NOEMA**.

If `git` is missing, the UI says so. Then use SSH with a git clone of FULL, or reinstall from the [release](https://github.com/e2ret/NOEMA-RNSGate-FULL/releases/tag/v1.2.1).

> Uncommitted local edits on the device are overwritten by the update path.
> You should **not** need hand `pip install` / `systemctl enable` after a successful Update.

#### Manual update (SSH / terminal)

```bash
cd /root/NOEMA-RNSGate-FULL
git fetch origin && git reset --hard origin/main
bash scripts/post-update.sh
systemctl restart dashboard noema_lxmf_bridge wardrive_bot wardrive_map noema-voice
systemctl try-restart noema-radio
```

> Do not hand-edit tracked files over SSH and expect the next pull to merge. Revert with `git checkout -- file` or accept overwrite.
>
> Do not drop untracked files into the tree via `scp`; pull aborts with untracked overwrite. Remove them first, then pull.

### Support / error report

**System → Support** builds a sanitized zip (journals, `systemctl`, versions, ports, redacted configs; **no** identities/passwords). Describe the fault, **Collect & download**, send the zip yourself.

### Uninstall

```bash
cd /root/NOEMA-RNSGate-FULL
sudo bash uninstall.sh
```

Stops services, removes units and install trees listed by the script. Keeps Reticulum/Nomadnet identities unless:

```bash
sudo bash uninstall.sh --purge --yes
```

Then `sudo bash install.sh`. Distro packages (`i2pd`, `bluez`, Python, …) stay.

### Maintenance

| Setting | Role |
|---------|------|
| **Restart rnsd every night at 04:00** | Cron restart of the RNS-owning stack; trims growing path tables |
| **TCP watchdog** | Every 5 min via `rnstatus`; restarts RNS if a TCP iface is down. 10 min cooldown between restarts. Log: `/var/log/noema_tcp_watchdog.log` |

State read from real crontab when you open the tab. Nightly = memory; watchdog = dead TCP. Both are useful on busy or flaky links.

### Dashboard polling frequency

Full-only. Multiplier on UI poll intervals (localStorage per browser):

| Mode | Multiplier |
|------|------------|
| **Fast (default)** | 1× |
| **Normal** | 2× slower |
| **Slow / Low-power** | 4× slower |

Orange Pi Zero class hardware often needs Normal or Slow.

### Device management

| Action | Effect |
|--------|--------|
| **Restart Dashboard** | Dashboard + owned RNS |
| **Reboot Device** | Full reboot |
| **Reset All Identity** | New crypto identities |

**Reset All Identity** deletes LXMF (bridge+chat), Reticulum, I2P, Nomadnet identities and chat data. Keeps MQTT/reticulum *config text*, Nomadnet pages, scripts. Irreversible; backup first.

### Sound (v1.1.28)

Under **System** (not Chat Settings):

| Control | Role |
|---------|------|
| Notification sound | Default / Double / High / Low / Bell / Off |
| Volume | 0-100% |
| Test | Browser beep + phone speaker |

Incoming chat triggers phone speaker when the panel is closed (Ubuntu Touch / `phablet` Pulse path). Mini-PC without that user/path silently skips speaker play. **Noema RNS Phone** plays the wav on the Android speaker instead.

### Chat Settings

Message/file retention limits; **Save limits**, **Clean files now**, **Clear all history**. Under **LXMF Propagation Node**, **Own lxmd** (**v1.2.4+**) inserts this gateway's own `lxmd` propagation node address in one click. Sound controls no longer live here.

### Access Control

Two whitelists: Bridge (MQTT path) and NOEMA Chat. Plus automatic 1-hour LXMF dedup across parallel TCP paths (stops double HA triggers / double chat rows).

#### Bridge

| Field | Role |
|-------|------|
| Whitelist on | Only listed senders accepted |
| Allowed addresses | 32-char hex |
| Rate limit | Default 5 msg/min/sender |
| Cooldown | Default 60 s when over limit |

Writes `/etc/noema/bridge.cfg` `[access]` and restarts `noema_lxmf_bridge`.

> Whitelist **senders**, not the gateway’s own address (header / `[NOEMA] Address:` in logs).

#### Chat

Same idea for dashboard chat; `[chat_access]`; applies immediately.

#### Finding your LXMF address

CrossTalk: Settings → LXMF Address. Sideband: identity icon. NomadNet: `!i` or identity settings.

### Local AI (LXMF Bridge)

`/ask` via llama.cpp / Ollama-compatible HTTP. Config only (no dedicated UI):

```ini
[llm]
enabled = 1
url = http://YOUR_LLM_SERVER:8090/completion
max_tokens = 256
timeout = 60
system_prompt = You are a helpful assistant reachable over a Reticulum mesh. Keep answers short.
```

Restart bridge after edit. Reply path: immediate “Thinking…”, then “AI” message. Work runs off the LXMF thread. Gateway does not host the model weights.

### Telegram

BotFather token + chat id → Save → Test. Checkboxes: Bridge messages / Chat messages / **Voice** incoming call ring (**v1.2.0**).

### Backup & Restore

| Category | Contents |
|----------|----------|
| configs | reticulum, bridge (access/chat_access/llm), nomadnet, **`lxmd`** (`~/.lxmd/config`, **v1.2.4+**), i2p tunnels, dashboard_override |
| identity | LXMF bridge/chat, **`lxmd`** (`~/.lxmd/identity`, **v1.2.4+**), reticulum, i2p keys, destinations |
| pages | Nomadnet `.mu` |
| scripts | `.py` / `.sh` |
| data | chat history/contacts/files, monitored_nodes, node_tracker |
| Globe | `netmap.json` |

**DOWNLOAD BACKUP** → `noema_backup_YYYYMMDD_HHMMSS.zip`. Restore: upload zip → reboot. Keys preserved → same LXMF Bridge address after restore.

### Globe

- Gateway lat/lon (or pick on globe) → `dashboard/netmap.json`, in backup
- Offline GeoIP: **Download** DB-IP City Lite (~100 MB, resumes) or **Choose file…** (`.mmdb` / `.mmdb.gz` / `ipcity.bin`). No online IP lookup from the gateway
- `maxminddb` needed for `.mmdb` (`install.sh` / **Update NOEMA** / `post-update.sh` from **1.2.0**); not for `ipcity.bin`. Opening Globe also tries to install the package if missing.

`ipcity.bin` is compact DB-IP City Lite for Noema Snitch format; not shipped in the git tree (size). Monthly DB-IP releases can replace the file anytime.

### Versions

Python, RNS, LXMF, lxmfy, nomadnet, paho-mqtt, Flask. **UPDATE** / **INSTALL** from the UI.

> Updates apply without a second confirm. Major RNS (e.g. 1.6 path DB) can be one-way. Backup first; update one component at a time.

**v1.1.20:** “What’s in this update?” next to the NOEMA badge links GitHub compare/changelog when an update is available.

### Troubleshooting

| Problem | Action |
|---------|--------|
| LoRa missing | PORTS; USB cable |
| MQTT ERR | Configs host/user/password |
| Service down | Logs / `journalctl -u name -n 50` |
| No route | RESTART DASHBOARD; wait 30-60 s; check [[Nodes|02 Nodes]] |
| Dashboard dead | SSH `systemctl restart dashboard` |
| I2P flaky first minutes | Wait 5-10 min |
| Unknown IP | Router clients or `ping noema.local` |
| Telegram silent | Token/chat id + Test |
| No update badge | GitHub poll ~5 min; on phone without git expect **git-missing** text; use System → Update NOEMA or SSH |
| Empty Wardrive iframe / INACTIVE map | **Update NOEMA** once (**1.2.0** installs units); `systemctl status wardrive_map` |
| Globe: maxminddb missing | **Update NOEMA**; refresh Globe after a minute |
| Voice Start stays inactive | **Update NOEMA** then Start; `systemctl status noema-voice` |
| BT: No default controller | Hardware/driver (e.g. Tanix W2); USB BT dongle, see [[09 Voice]] |
| Radio ON AIR / phone cannot dial | Wait for stamps (`journalctl -u noema-radio -f`); Call ID + Sideband **SHQ** half duplex, see [[09 Voice#radio-lxst-station-v121]] |
| Radio `ffmpeg: missing` | **Update NOEMA** once, or `apt install ffmpeg` |
| Whitelist drops you | Your **sender** hex, not gateway |
| RAM climbs | Nightly restart; inspect bridge journal |
| TCP stuck after outage | TCP watchdog; `rnstatus`; watchdog log |
| UI heavy / many 500s on rnstatus | **1.1.27** cache; also lower polling frequency |
| Access UI stale | Hard refresh |
| `/ask` fails | `enabled=1`, `curl` the LLM URL from the terminal |
| Pull blocked by local edits | `git fetch` + `git reset --hard origin/main` + `bash scripts/post-update.sh` |
