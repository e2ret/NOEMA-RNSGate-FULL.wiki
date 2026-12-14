# Nodes: radar of heard nodes

<!-- screenshot placeholder:
<img width="800" alt="nodes" src="https://github.com/user-attachments/assets/2c2dd5f5-b7f0-4018-b733-fe9f52791096" />
-->

**Nodes** is Full-only. The gateway records announces it hears and shows them on a hop radar and in a table. No active polling of peers.

### Radar (NETWORK MAP)

Gateway at the centre. Each ring is one more hop. Labels 0 (direct) through 6 (more than 5 hops or unknown, outer bucket).

Dot = one node. Brightness follows type. Hover: type, name or address prefix, hops.

### Node table

| Column | Content |
|--------|---------|
| **Type** | Badge (brightness by type) |
| **Address** | Hex hash. Nomadnet: opens rBrowser. Others: click copies full address |
| **Name** | Display name from announce, if any |
| **Hops** | Hops at last announce |
| **Last seen** | Relative time of last announce |

### Node types

| Type | Meaning |
|------|---------|
| **LXMF** | Messaging endpoint (person or bot) |
| **Nomadnet** | Publishes Micron pages |
| **PropNode** | LXMF store-and-forward relay |
| **Beacon** | `wardrive.beacon` GPS tracker (**v1.2.4+**) |
| **RNS** | Other Reticulum nodes |

### Filters

Filters apply to the **table** only; the radar always shows everyone.

**Type:** All / LXMF / Nomadnet / PropNode / RNS, plus **LoRa** (📡) for announces heard on radio.

**Hops:** Any · 0 · 1 · 2 · 3 · 4+ · 0-3, plus **TCP** (🌐). Chips combine (example: *0-3 + TCP* = near in hop count, path over network). Counter: `shown / total`.

### Marks and signal

| Mark | Meaning |
|------|---------|
| 📡 | Announce heard on an **RNode**. Shows **RSSI (dBm)** and **SNR (dB)** of that announce; stronger from about −95 dBm. Tooltip: interface and time |
| 🌐 | Announce over TCP / network |

Both marks can appear. Tracking of marks starts with dashboard **v1.1.13+**; older known nodes stay unmarked until they announce again. Treat RSSI/SNR as indication, not a lab measurement.

### Path request and probe

Click a non-Nomadnet address for the path window (known hops, interface, next hop). Buttons send traffic only when pressed:

- **Request path**: like `rnpath -r`, wait up to 12 s, show hops and interface
- **Probe**: like `rnprobe`; RTT, hops, and radio signal if applicable. Many chat/Nomad nodes never answer probes; silence ≠ down

### Controls

- **REFRESH**: reload from stored announces
- **Clear**: wipe the known-node list
- **Search (`×`)**: filter by name, hash, or type with one-click clear (**v1.2.4+**)
- **Air log (`Via`)**: shows `Local` for `Local shared instance` and keeps all 7 columns compact without horizontal scroll (**v1.2.4+**)

### Practical use

- See how many nodes sit at 0-1 hop vs deeper relays
- Open a Nomadnet page from the address link
- Empty list long after restart often means no path into the mesh ([[Troubleshooting|12 System#troubleshooting]])
- Count nearby PropNodes for offline LXMF delivery odds

> The list is passive. Stale **Last seen** stays until **Clear**.
