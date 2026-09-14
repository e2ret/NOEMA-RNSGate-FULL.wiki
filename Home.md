# NOEMA RNSGate Full — Documentation

[![Translate](https://img.shields.io/badge/Translate-To_Your_Language-red)](https://translate.google.com/translate?sl=auto&u=https://github.com/e2ret/NOEMA-RNSGate-FULL/wiki)

NOEMA RNSGate Full is the extended edition of the gateway that combines decentralized communication technologies in a single device with an easy-to-use web management interface. On top of everything in Lite, Full adds a network radar (the **Nodes** tab), deeper LoRa RF diagnostics, a built-in web terminal, and more flexible Reticulum interface control without hand-editing the config.

### Navigation

| Page | Description |
|------|--------------|
| [[01 Services]] | Service management |
| [[02 Addresses]] | All gateway addresses |
| [[03 RNode]] | LoRa telemetry, RF activity, interference |
| [[04 SDR]] | RTL-SDR spectrum waterfall & LoRa packet detection |
| [[05 Nodes]] | Radar of visible Reticulum network nodes |
| [[06 I2P]] | Anonymous network |
| [[07 Nomadnet]] | Pages and scripts |
| [[08 Logs]] | Service logs and the built-in terminal |
| [[09 Chat]] | Built-in P2P chat |
| [[10 Configs]] | Configuration file editor |
| [[11 System]] | Backup, updates, reset |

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

> ⚠️ Full adds a full web terminal with root access to the device right from the dashboard's browser tab (see [[Logs]]). Great for diagnostics, but it raises the stakes of leaving the dashboard exposed to the internet unprotected — see [[Logs#built-in-terminal|Logs → Built-in terminal]].

### Discussion

[→ Telegram channel](https://t.me/reticulum_belgorod/70)
