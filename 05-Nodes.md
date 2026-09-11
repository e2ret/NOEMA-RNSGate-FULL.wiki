# Nodes — Radar of visible nodes

<img width="800" alt="nodes" src="https://github.com/user-attachments/assets/2c2dd5f5-b7f0-4018-b733-fe9f52791096" />


The **NODES** tab is a feature that doesn't exist in Lite. The gateway passively listens to announces on the Reticulum network and remembers every node it has ever heard — whether or not you've exchanged any messages with it. This tab shows those nodes on a radar by hop distance and as a table.

### Radar (NETWORK MAP)

The circular diagram on the left: your gateway is the dot at the center, and each ring further out is one more hop (relay hop) away on the Reticulum network. Rings are labeled from 0 (center, directly reachable nodes) to 6 (anything more than 5 hops away, or with an unknown distance, is bucketed into the outer ring).

Each dot on the radar is one node. Its color matches the node type (see the table below). Hover over a dot to see a tooltip: type, name (or the start of the address), and hop count.

### Node table

On the right, a list of every node seen so far:

| Column | Description |
|--------|--------------|
| **Type** | The node's type — a colored badge, see below |
| **Address** | The node's address (hex hash). For Nomadnet nodes, it's a clickable link that opens the node's page in the built-in rBrowser. For other types, clicking copies the full address to the clipboard |
| **Name** | The node's display name, if one was present in the announce |
| **Hops** | Hop count to the node as of its last announce |
| **Last seen** | When the node last announced itself (relative time) |

### Node types

| Type | Meaning |
|------|---------|
| **LXMF** | A node with an LXMF address — a person or bot reachable for direct messages (the same kind of thing you'd see in Sideband/CrossTalk) |
| **Nomadnet** | A Nomadnet node publishing Micron pages — the network's equivalent of a website |
| **PropNode** | An LXMF propagation node — a relay that stores and forwards LXMF messages for offline recipients |
| **RNS** | Other Reticulum nodes that don't fall into the categories above |

### Filters

The buttons above the radar (**All / LXMF / Nomadnet / PropNode / RNS**) only filter the table on the right — the radar always shows the full picture across all node types, so you don't lose the overview.

### Controls

- **REFRESH** — reload the list from the latest received announces
- **🗑 Clear** — wipe the accumulated list of known nodes entirely (start tracking from scratch)

### How to use it

- Get a quick sense of how much of the Reticulum network the gateway can "see" — how many nodes are close (0–1 hop) versus reachable only through relays
- Find a Nomadnet node's address without hunting for it manually — open it in rBrowser with one click
- Check whether your own gateway is visible to others — if the list stays empty long after restarting services, there may be no path into the network (see [[Monitor]] and [[System#troubleshooting|Troubleshooting]])
- Gauge how many PropNode relays are nearby — that affects how reliably LXMF messages get delivered to recipients who are offline

> ℹ️ The node list is built only from passively heard announces — the gateway never actively polls anyone. If a node hasn't announced itself in a while, it stays in the table with a stale **Last seen** value until you click **Clear**.
