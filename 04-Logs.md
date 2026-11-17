# Logs — Service logs, built-in terminal, and LXMF Messages

<!--<img width="800" alt="logs" src="https://github.com/user-attachments/assets/cbdc837a-59e7-46b9-9009-2e40330b1300" />-->


The **LOGS** tab shows system service logs without needing SSH. In Full it's split into three columns: the log viewer on the left, a **full web terminal** in the center, and **LXMF Messages** on the right.

### Log viewer

| Element | Description |
|---------|-------------|
| Service selector | dashboard, noema_lxmf_bridge, nomadnet, rbrowser, wardrive_bot, wardrive_map |
| **↻ Refresh** | Manually refresh the log |
| **Auto** | Auto-refresh every 3 seconds |
| **Clear view** | Clear the display (the log on disk is not deleted) |

> ℹ️ The **rnsd** entry stays in the list for viewing historical/system Reticulum logs, even though in Full the Reticulum stack itself runs inside the `noema_lxmf_bridge` process rather than as a separate service (see [[Services|01 Services]]). Look for the main Reticulum activity in the **noema_lxmf_bridge** logs.

#### What to look at

**noema_lxmf_bridge** — logs for the MQTT bridge and the Reticulum stack running inside it: broker connection, incoming/outgoing messages, errors, interface activity, routes, announces.

Signs of normal operation:
```
Connected to MQTT broker
LXMF message received from ...
Published to MQTT topic message/lxmf/receive
```

**i2pd** — I2P daemon logs: tunnels, peer count, connection errors.

**dashboard** — Dashboard Flask app logs: HTTP requests, API errors.

### Built-in terminal

The center column is a full terminal (built on xterm.js), connected to the device's real shell through the dashboard's server. It lets you run arbitrary commands **right from the browser**, no SSH client needed.

- **↺** — reconnect the terminal (open a new session)
- **Clear** — clear the terminal screen (doesn't end the session itself)
- The terminal reconnects automatically if the connection drops (e.g. after **Restart Dashboard** or a network hiccup)

> ⚠️ **Security note.** This terminal gives full access to the device's command line — it's effectively the same as SSH access, minus the SSH password: if the dashboard is reachable, so is the device. Don't expose the dashboard's port to the internet without additional protection (VPN, a reverse proxy with authentication, IP restrictions, etc.) — otherwise the terminal (and the whole dashboard) becomes reachable by anyone.

Typical uses for the terminal:
- Quick `journalctl`, `systemctl status`, `df -h` checks without switching to an SSH client
- One-off debugging of a [[Nomadnet|09 Nomadnet]] script right on the spot
- Manual config file operations not covered by the [[Configs|10 Configs]] tab

### LXMF Messages

The right column shows a live feed of all LXMF messages passing through the gateway — both incoming and outgoing. Previously shown on the Monitor tab (removed in this version).

Each entry shows the timestamp, direction, sender/recipient address, and message content. The **CLEAR** button clears the display without affecting any stored data.

### SSH equivalent

If the dashboard is unavailable:

```bash
journalctl -u noema_lxmf_bridge -n 100 --no-pager
journalctl -u i2pd -n 50 --no-pager
```

### Freeing up disk space

If the disk is filling up with logs — use **System → Quick Commands → CLEAN LOGS**. This caps the journald size and clears i2pd and syslog logs.