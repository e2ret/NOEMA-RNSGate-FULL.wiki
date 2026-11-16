# Services — the main page

<!-- screenshot of the old interface (replace with a new one):
<img width="800" alt="services" src="https://github.com/user-attachments/assets/06cdd224-4ff4-4c1f-a81f-a36125bbdbbd" />
-->

**Services** is the first page of the dashboard: system metrics, a globe of the gateway's network links, the services with their addresses, and a live diagram of the Reticulum stack — all on one screen.

### Menu and layout

Since v1.1.13 the round buttons at the top are replaced by a **left sidebar** with four groups:

| Group | Pages |
|-------|-------|
| Monitoring | Services, Nodes, Logs |
| Network | RNode, I2P, SDR |
| Messaging | Chat, Nomadnet |
| Apps | Wardrive map (see [[11 Wardrive]]) |
| System | Configs, System |

The top of the sidebar shows the logo, uptime, dashboard version, the clock and the gateway IP. The language switch (EN / RU) sits in the page header, next to the page title. On a phone the sidebar slides in from the left with the ☰ button.

The whole dashboard uses one cyan-blue tone, from white to dark navy, and no other colours: a normal state is blue, a warning is pale ice blue, an error is white.

On a wide window (about 1300 px and more) the page has three columns: **globe | services and addresses | diagram**. On a medium window two columns and the page scrolls, on a phone everything is stacked.

### System metrics

The row at the top shows key metrics (refreshed every 10 seconds, or slower — see [[polling frequency|10 System#dashboard-polling-frequency]]):

| Metric | Description | Normal / warning / error |
|--------|--------------|-------|
| CPU | CPU load (bar) | blue <60% / pale 60–85% / white >85% |
| RAM | Memory usage (bar) | blue <70% / pale 70–85% / white >85% |
| DISK | Disk usage (bar) | blue <75% / pale 75–90% / white >90% |
| TEMP | CPU temperature (bar) | blue <50°C / pale 50–70°C / white >70°C |
| MQTT BROKER | MQTT connection status | OK / Error |
| LXMF SENT | LXMF messages sent (counter) | — |
| LXMF RECEIVED | LXMF messages received (counter) | — |

### Globe

The globe shows **where the gateway's Reticulum links lead**: an arc from the gateway to every TCP / Backbone client interface from the Reticulum config. Bright arcs with moving pulses are interfaces that are up, dashed ones are down or have no link. The legend in the corner: *Connected / No link / Gateway*.

- Drag to rotate, mouse wheel (or the buttons) to zoom, click a marker to focus it. The globe turns slowly on its own when you leave it alone.
- Positions come from an **offline GeoIP database** — no IP address ever leaves the gateway. Install the database once in **System → Globe** (see [[System → Globe|10 System#globe]]).
- The gateway's own point is set in the same place.
- Interfaces without an IP address (RNode over LoRa, I2P) and clients connected to your own TCP server are not shown. The globe is view-only: it never blocks or changes anything.

### Services and addresses

| Service | Description |
|---------|--------------|
| **dashboard** | The dashboard itself; the Reticulum stack runs inside it |
| **noema_lxmf_bridge** | LXMF ↔ MQTT bridge |
| **i2pd** | I2P daemon. Anonymous network |
| **nomadnet** | Nomadnet node. Page publishing |
| **rbrowser** | Built-in Nomadnet browser |

> ℹ️ **Difference from Lite:** in Full, the dashboard keeps the Reticulum (RNS) stack directly inside its own process — there's no separate `rnsd` systemd service. The Reticulum network itself works exactly the same way: interfaces, routing and topology are visible on the [[Nodes|02 Nodes]] page as usual.

Each service has a status dot, an **ACTIVE / INACTIVE** badge and three buttons: ▶ **start**, ■ **stop**, ↺ **restart**.

The **addresses** (formerly the separate Addresses page) are shown under their service with a short description and a **copy** button.

Two buttons below the list:

- **RESTART ALL** — restart all services in the correct order
- **ANNOUNCE** — send an announce now

### Interface diagnostics (⚠)

When something is wrong with the Reticulum interfaces, a small **⚠** button with a number appears **next to the IP address** in the sidebar and blinks until you open it (it blinks again only when the problems change). The list explains each problem in plain words and what to do. It is view only: nothing is switched off by itself.

- an interface is **offline** (for example a hub that does not respond, or an IPv6 hub on a gateway without IPv6);
- a network interface **keeps losing its connection** (3 or more times in 30 minutes);
- the dashboard was **started 5 or more times in 12 hours**: some public hubs may then refuse your address for a while, so avoid restarting needlessly.

### Network topology

At the right is an animated diagram of the Reticulum stack: the gateway in the middle and around it the active interfaces and services (RNode / LoRa, internet nodes over TCP, MQTT, I2P, Nomadnet, rBrowser) with their state.
