# Monitor

The **MONITOR** tab shows incoming and outgoing LXMF messages and the state of Reticulum network interfaces in real time.

### LXMF Messages

Message log. Shows:

- Direction (incoming / outgoing)
- Sender / recipient address
- Message text (first characters)
- Time received/sent

**Buttons:**

- **↻ Refresh** — manually refresh the log
- **CLEAR** — clear the log display

### RNS Interfaces

List of active Reticulum interfaces with traffic stats. Refreshes every 10 seconds (or slower — see [[System#dashboard-polling-frequency|polling frequency]]).

Metrics for each interface:

| Metric | Description |
|--------|-------------|
| **Status** | Active / inactive |
| **TX** | Bytes transmitted |
| **RX** | Bytes received |
| **Bitrate** | Current rate |

Typical interfaces:

- **Shared Instance** — local app connections
- **AutoInterface** — auto-discovery of nodes on the local network (UDP multicast)
- **TCPServer** — incoming TCP connections (port 4242)
- **TCPClient** — outgoing connections to public nodes
- **RNodeInterface** — LoRa interface via RNode (Full can run several at once, see [[RNode]])
- **I2PInterface** — tunnel over I2P

### Usage

For diagnosing connections, check for non-zero TX/RX values on key interfaces. If RX stays at 0 on a TCPClient for a while, the node is unreachable or the interface is down.

The interface list on this tab is about **your own** links. To see which nodes the gateway can hear in the Reticulum network itself (via announces, with hop counts), open the [[Nodes]] tab.
