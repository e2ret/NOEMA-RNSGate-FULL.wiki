# Services — Service management

<img width="800" alt="services" src="https://github.com/user-attachments/assets/06cdd224-4ff4-4c1f-a81f-a36125bbdbbd" />


The **SERVICES** tab is the main control panel. It shows the state of all gateway services in real time.

### System metrics

The top bar shows key metrics (refreshed every 10 seconds, or slower — see [[System#dashboard-polling-frequency|polling frequency]]):

| Metric | Description | Color |
|--------|--------------|-------|
| CPU | CPU load | 🟢 <60% / 🟠 60–85% / 🔴 >85% |
| RAM | Memory usage | 🟢 <70% / 🟠 70–85% / 🔴 >85% |
| DISK | Disk usage | 🟢 <75% / 🟠 75–90% / 🔴 >90% |
| TEMP | CPU temperature | 🟢 <50°C / 🟠 50–70°C / 🔴 >70°C |
| MQTT BROKER | MQTT connection status | OK / ERR |
| LXMF SENT | LXMF messages sent | — |
| LXMF RECEIVED | LXMF messages received | — |

### Services

> ℹ️ **Difference from Lite:** in Full, the dashboard keeps the Reticulum (RNS) stack directly inside its own process — there's no separate `rnsd` systemd service, so it doesn't appear in this list. The Reticulum network itself works exactly the same way: interfaces, routing, and topology are still visible on the [[Monitor]] and [[Nodes]] tabs as usual.

| Service | Description |
|---------|--------------|
| **noema_lxmf_bridge** | LXMF ↔ MQTT bridge. The main working service — the Reticulum stack runs inside it |
| **i2pd** | I2P daemon. Anonymous network |
| **nomadnet** | Nomadnet node. Page publishing |
| **rbrowser** | Built-in Nomadnet browser |

### Control buttons

- **START** — start a stopped service
- **STOP** — stop a service
- **RESTART** — restart a service
- **RESTART ALL** — restart all services in the correct order

### Network topology

Below the metrics is an animated diagram of the Reticulum network showing active interfaces and their state (RNode/LoRa, internet nodes over TCP, MQTT, I2P, Nomadnet, rBrowser).
