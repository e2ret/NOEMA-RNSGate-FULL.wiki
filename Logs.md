# Logs — Service logs and the built-in terminal

The **LOGS** tab shows system service logs without needing SSH. In Full it's split into two columns: the log viewer on the left (same as Lite), and a **full web terminal** on the right, which Lite doesn't have.

### Log viewer

| Element | Description |
|---------|-------------|
| Service selector | noema_lxmf_bridge, rnsd, nomadnet, dashboard, rbrowser |
| **↻ Refresh** | Manually refresh the log |
| **Auto** | Auto-refresh every 3 seconds |
| **Clear view** | Clear the display (the log on disk is not deleted) |

> ℹ️ The **rnsd** entry stays in the list for viewing historical/system Reticulum logs, even though in Full the Reticulum stack itself runs inside the `noema_lxmf_bridge` process rather than as a separate service (see [[Services]]). Look for the main Reticulum activity in the **noema_lxmf_bridge** logs.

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

To the right of the logs is a full terminal (built on xterm.js), connected to the device's real shell through the dashboard's server. It lets you run arbitrary commands **right from the browser**, no SSH client needed.

- **↺** — reconnect the terminal (open a new session)
- **Clear** — clear the terminal screen (doesn't end the session itself)
- The terminal reconnects automatically if the connection drops (e.g. after **Restart Dashboard** or a network hiccup)

> ⚠️ **Security note.** This terminal gives full access to the device's command line — it's effectively the same as SSH access, minus the SSH password: if the dashboard is reachable, so is the device. Don't expose the dashboard's port to the internet without additional protection (VPN, a reverse proxy with authentication, IP restrictions, etc.) — otherwise the terminal (and the whole dashboard) becomes reachable by anyone.

Typical uses for the terminal:

- Quick `journalctl`, `systemctl status`, `df -h` checks without switching to an SSH client
- One-off debugging of a [[Nomadnet]] script right on the spot
- Manual config file operations not covered by the [[Configs]] tab

### SSH equivalent

If the dashboard is unavailable:

```bash
journalctl -u noema_lxmf_bridge -n 100 --no-pager
journalctl -u i2pd -n 50 --no-pager
```

### Freeing up disk space

If the disk is filling up with logs — use **System → Quick Commands → CLEAN LOGS**. This caps the journald size and clears i2pd and syslog logs.
