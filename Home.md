# NOEMA RNSGate Full — Documentation

[![Translate](https://img.shields.io/badge/Translate-To_Your_Language-red)](https://translate.google.com/translate?sl=auto&u=https://github.com/e2ret/NOEMA-RNSGate-FULL)

NOEMA RNSGate Full is the extended edition of the gateway that combines decentralized communication technologies in a single device with an easy-to-use web management interface. On top of everything in Lite, Full adds a network radar (the **Nodes** tab), deeper LoRa RF diagnostics, a built-in web terminal, and more flexible Reticulum interface control without hand-editing the config.

### Navigation

| Page | Description |
|------|--------------|
| [[01 Services]] | The main page: metrics, globe of links, services and addresses |
| [[02 Nodes]] | Radar of visible Reticulum network nodes |
| [[03 Wardrive]] | LoRa coverage map and NOEMA Beacon phone app |
| [[04 Logs]] | Service logs and the built-in terminal |
| [[05 RNode]] | LoRa telemetry, RF activity, interference |
| [[06 I2P]] | Anonymous network |
| [[07 SDR]] | RTL-SDR spectrum waterfall & LoRa packet detection |
| [[08 Chat]] | Built-in P2P chat |
| [[09 Nomadnet]] | Pages and scripts |
| [[10 Configs]] | Configuration file editor |
| [[11 System]] | Backup, updates, reset |

### Interface

The dashboard has a **left sidebar** with the pages in four groups (Monitoring, Network, Messaging, System); on a phone it slides in with the ☰ button. The main page shows system metrics, a **globe** of the gateway's network links, the services with their addresses and a diagram of the Reticulum stack. The whole interface uses one cyan-blue tone (from white to dark navy), with no other colours. Details are on the [[Services|01 Services]] page.

### How Full differs from Lite

| Feature | Lite | Full |
|---------|------|------|
| **Nodes** tab — radar of visible network nodes (LXMF/Nomadnet/PropNode/RNS) by hop count | — | ✅ |
| RF Activity — log of received LoRa packets (RSSI/SNR per line) | — | ✅ |
| Interference Events — automatic detection when the noise floor rises | — | ✅ |
| Extra RNode charts: Ch. Load, Rate, TX bps, Battery, CPU Temp (for boards that report them) | basic charts only | ✅ extended |
| One-click enable/disable toggles for interfaces in Configs, no text editing | — | ✅ |
| Built-in web terminal (a real shell in the browser) on the Logs tab | — | ✅ |
| Dashboard polling frequency setting (Fast/Normal/Slow) for weak hardware | — | ✅ |
| **SDR** tab — RTL-SDR spectrum waterfall and real LoRa packet detection (Meshtastic/MeshCore, SF/BW/CR/level/SNR/CRC per packet) | — | ✅ |
| **Globe** of the gateway's TCP / Backbone links on the main page (offline GeoIP, nothing leaves the gateway) | — | ✅ |
| **Nodes** filters by hops and by origin (📡 radio / 🌐 TCP), RSSI / SNR of nodes heard over LoRa | — | ✅ |
| **Interface diagnostics** — a ⚠ button next to the IP explains offline interfaces, flapping hubs and too many restarts in plain words | — | ✅ |
| **Interface profiles** — named sets of interfaces switched on together (home / hike), one click, config backed up first | — | ✅ |
| **Discovered interfaces** — public hubs and radios that other nodes announce (RNS 1.6+), with search, filters, distance and one-click Add | — | ✅ |
| **Path request / probe** for any node address from the Nodes tab | — | ✅ |
| **Wardrive map** — live LoRa coverage heat from GPS beacons (NOEMA Beacon + RNode), beacon hash filter, signal colours | — | ✅ |
| `rnsd` as a separate systemd service | ✅ separate service | Reticulum runs inside the dashboard process — there's no separate `rnsd` service |

### Home Assistant integration

A separate integration with a Lovelace card is available for monitoring the gateway directly from Home Assistant:

**[→ NOEMA RNSGate HA Integration](https://github.com/e2ret/NOEMA-RNSGate-HA)**

What the integration provides:

- CPU, RAM, disk, and temperature metrics in HA
- Status of all gateway services
- Service restart buttons
- LXMF Bridge, I2P, and Nomadnet addresses as sensors
- Automatic Lovelace card

### Important

> ⚠️ This device is intended for technically capable users. Basic knowledge is required: Linux, TCP/IP, MQTT, general system administration. The project is distributed as-is, with no guarantee of functionality.

> ⚠️ Full adds a full web terminal with root access to the device right from the dashboard's browser tab (see [[Logs|04 Logs]]). Great for diagnostics, but it raises the stakes of leaving the dashboard exposed to the internet unprotected — see [[Logs → Built-in terminal|04 Logs#built-in-terminal]].

### Discussion

[→ Telegram channel](https://t.me/reticulum_belgorod/70)
