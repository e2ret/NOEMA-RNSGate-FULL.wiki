# Logs: journals, terminal, LXMF Messages

<!-- screenshot placeholder -->

Three columns in Full: journal viewer (left), **web terminal** (centre), **LXMF Messages** (right).

### Log viewer

| Control | Role |
|---------|------|
| Service selector | dashboard, noema_lxmf_bridge, nomadnet, **lxmd** (**1.2.4**), rbrowser, wardrive_bot, wardrive_map, noema-voice, **noema-radio** (1.2.1) |
| **Refresh** | Manual reload |
| **Auto** | Refresh every 3 s |
| **Clear view** | Clears the pane only (disk journals stay) |

> **rnsd** may still appear for old journal lines. In Full there is no `rnsd` unit; Reticulum lives in **dashboard**. For live RNS/bridge lines prefer **noema_lxmf_bridge** and **dashboard**.

#### What to watch

**noema_lxmf_bridge:** MQTT link, LXMF in/out, bridge errors.

Healthy scraps:

```
Connected to MQTT broker
LXMF message received from ...
Published to MQTT topic message/lxmf/receive
```

**i2pd:** tunnels, peers, connect errors.

**dashboard:** Flask HTTP, API errors, owned Reticulum boot lines.

### Built-in terminal

xterm.js session to a real shell on the device. No separate SSH client required.

- **Reconnect**: new session
- **Clear**: clear screen; session stays
- Auto-reconnect after dashboard restart or brief network drop

> **Security.** Same reach as shell access without an SSH password gate: if the dashboard is reachable, so is the terminal. Do not expose the dashboard port to the public internet without VPN, authenticated reverse proxy, or IP restriction.

Typical uses: `journalctl`, `systemctl status`, `df -h`; quick [[Nomadnet|10 Nomadnet]] script checks; file ops outside [[Configs|11 Configs]].

### LXMF Messages

Live feed of LXMF through the gateway (in and out). Replaces the old Monitor tab.

Each line: time, direction, addresses, text. **CLEAR** clears the pane only.

### Without the dashboard

```bash
journalctl -u noema_lxmf_bridge -n 100 --no-pager
journalctl -u dashboard -n 100 --no-pager
journalctl -u i2pd -n 50 --no-pager
```

### Disk pressure

**System → Quick Commands → CLEAN LOGS** caps journald and clears i2pd/syslog bulk.
