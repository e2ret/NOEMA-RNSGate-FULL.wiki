# Services: the main page

<!-- screenshot placeholder:
<img width="800" alt="services" src="https://github.com/user-attachments/assets/06cdd224-4ff4-4c1f-a81f-a36125bbdbbd" />
-->

**Services** is the home screen: metrics, globe of TCP/Backbone links, service cards with addresses, and the Reticulum stack diagram.

### Menu and layout

From v1.1.13 the top round buttons are a **left sidebar**:

| Group | Pages |
|-------|-------|
| Monitoring | Services, Nodes, Wardrive, Logs |
| Network | RNode, I2P, SDR |
| Messaging | Chat, Voice, Nomadnet |
| System | Configs, System |

Sidebar header: logo, uptime, dashboard version, clock, gateway IP. EN/RU sits next to the page title. Phone: ☰ slides the sidebar in.

Colour: one cyan-blue scale. Normal = blue, warning = pale ice, error = white.

Wide layout (~1300 px+): three columns (globe | services | diagram). Medium: two columns. Phone: stacked.

From **v1.1.21**, buttons at the top can hide Globe, Services, or Architecture; remaining columns stretch. Choice stays in the browser. Globe has play/pause for auto-rotate and pulses; drag still works.

### System metrics

Refresh about every 10 seconds (or slower; see [[polling frequency|12 System#dashboard-polling-frequency]]):

| Metric | Meaning | Colour bands |
|--------|---------|--------------|
| CPU | Load bar | blue &lt;60% / pale 60-85% / white &gt;85% |
| RAM | Memory bar | blue &lt;70% / pale 70-85% / white &gt;85% |
| DISK | Disk bar | blue &lt;75% / pale 75-90% / white &gt;90% |
| TEMP | CPU temp bar | blue &lt;50°C / pale 50-70°C / white &gt;70°C |
| MQTT BROKER | Broker link | OK / Error |
| LXMF SENT | Sent count | |
| LXMF RECEIVED | Received count | |

### Globe

Arcs from the gateway to each TCP / Backbone **client** interface in the Reticulum config. Solid + pulse = up; dashed = down or no link. Legend: Connected / No link / Gateway.

- Drag to rotate; wheel or buttons to zoom; click a marker to focus
- Positions from an **offline** GeoIP DB (install under **System → Globe**; [[Globe|12 System#globe]]). No IP leaves the gateway for lookup
- Gateway point set in the same place
- No IP (RNode, I2P) and clients of *your* TCP server are omitted. View only; nothing is switched from the globe

### Services and addresses

| Service | Role |
|---------|------|
| **dashboard** | Web UI; owns the Reticulum instance in Full |
| **noema_lxmf_bridge** | LXMF ↔ MQTT bridge (RNS client) |
| **i2pd** | I2P daemon |
| **nomadnet** | Nomadnet node / pages |
| **rbrowser** | Nomadnet browser UI |
| **wardrive_bot** / **wardrive_map** | Beacon collector and map (see [[03 Wardrive]]) |
| **noema-voice** | Voice room server (see [[09 Voice]], **v1.2.0+**) |
| **noema-radio** | LXST radio station / radio-lxst (see [[09 Voice#radio-lxst-station--v121]], **v1.2.1+**; idle until ON AIR) |
| **lxmd** | Optional LXMF Propagation Node (`~/.lxmd/config`, **v1.2.4+**; disabled by default; sets `enable_node = no` in Nomadnet on start) |

> **Lite difference:** Lite runs a separate `rnsd`. Full does not. Routing and interfaces still show on [[Nodes|02 Nodes]].

Each row: status dot, ACTIVE/INACTIVE, start / stop / restart. Addresses sit under the service with a copy button (`lxmd` also shows queued messages and synced peer count from `~/.lxmd/storage/lxmf`).

- **RESTART ALL**: ordered restart of the stack
- **ANNOUNCE**: send an announce now

### Interface diagnostics (⚠)

When interfaces misbehave, a numbered **⚠** appears next to the sidebar IP and blinks until opened (again only when the problem set changes). Text only; it does not flip interfaces.

Examples:

- interface **offline** (dead hub, IPv6 hub on an IPv4-only box)
- link **flaps** (3+ drops in 30 minutes)
- dashboard **restarted 5+ times in 12 hours** (some public hubs may refuse you for a while)

### Network topology

Right side: animated diagram of the gateway and live interfaces/services (RNode, TCP, MQTT, I2P, Voice, **Radio**, **lxmd**, Nomadnet, rBrowser) with state.
