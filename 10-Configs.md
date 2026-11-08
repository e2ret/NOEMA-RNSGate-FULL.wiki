# Configs — Configuration file editor

<!-- <img width="800" alt="configs" src="https://github.com/user-attachments/assets/7dcc1943-4596-4a73-8539-39ec3b502cbf" />-->


The **CONFIGS** tab lets you edit all the gateway's configuration files right in the browser, no SSH required.

The tab is split into two halves: the **text editor** on the left, and the **RNS Interfaces** panel on the right.

### Text editor

Raw config text editor. Tabs:

#### noema_lxmf_bridge

The MQTT bridge config. Main parameters:

```ini
[mqtt]
host = 192.168.1.100    # your MQTT broker's IP
port = 1883
username = mqtt          # login
password = yourpassword  # password
```

After clicking **SAVE**, the service restarts automatically. Connection status is shown in the metrics: **MQTT BROKER: OK**.

#### nomadnet

Nomadnet node configuration: name, description, storage settings.

#### reticulum

Reticulum network configuration: interfaces, LoRa parameters, TCP connections.

Example of adding a TCP interface manually:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

After saving the reticulum config, a banner appears prompting a dashboard restart — changes take effect after the restart.

### RNS Interfaces

The right half of the tab is the **RNS Interfaces** panel. This is the most visible difference from Lite: you can manage interfaces without opening the text editor or hunting down the right config section by hand.

#### enable_transport

The top pill toggles packet transit for the whole node (`enable_transport`). The dot shows the current value from the config; the **ON / OFF** button saves the change immediately.

#### Interface profiles

A **profile** is a named set of interfaces that are on together. Applying it turns those interfaces on and **every other one off**, so a dozen switches become one click. Two examples are made on first use from the current state: **Дом** (everything that is on now) and **Поход** (only the radio, for a hike without internet). You can create (**+ New**), change and delete your own profiles; the active one has a dot.

Click a profile to see what will change (which interfaces go on and off); nothing is written until you press **Apply** and confirm. Only the `enabled` lines of the affected interfaces change, the rest of the config stays as it is, and a backup copy `config.bak-profile-…` is written first. Then restart the dashboard (the page offers a button).

#### Discovered interfaces

Reticulum 1.6 and newer can learn the **public interfaces that other nodes announce** (TCP hubs, I2P, radio). The folded **Discovered interfaces** card lists them: type, address, hops, how long ago the node was heard, how far it is from the gateway (when the node announced its coordinates and you set your position in **System → Globe**) and whether it needs a network name / key.

- **Search** by name or address, filter by type (**All / TCP / Tor / I2P / Radio**), **Only new** hides the ones already in your config, and the list can be sorted **by distance**, **by hops** or **by freshness**.
- **Add** writes the interface into the config after a confirmation (a backup `config.bak-discovered-…` is written first); then restart the dashboard. The entry is built from checked values, never copied as text from the announcement.
- Radio entries are shown for information only: a radio needs your own device.
- If discovery is off, the card has a button that writes `discover_interfaces = yes` to the config (also with a backup). The list fills slowly: announcements arrive over hours.

Nothing is connected or announced by itself.

#### Grouping of the interface list

The interface cards are grouped: **local** (for example *Default Interface*) first, then **radio** (RNode and similar), then **network** (TCP, Backbone, I2P). Switched-off interfaces of a group are folded into one line that you can open.

#### Interface cards

Each interface is shown as a card with:

- **Type icon** — AutoInterface, TCPClient/Server, RNode, I2P, etc.
- **Status dot** — bright blue (Up), white (Down), pale ice blue with an **OFF · LIVE** tag (disabled in config but still running, restart needed), dim (disabled). The whole dashboard uses one blue tone, so the states differ by brightness
- **Name** and **type** in monospace, plus live metrics if available (bitrate, ↑TX, ↓RX, peers, noise floor, airtime)
- Three action buttons:
  - **Power** — toggle `enabled = yes/no` and save to config
  - **Edit** (pencil) — open an inline form to edit all parameters for that interface; click **← Back** to close
  - **Delete** (trash) — remove the interface from the config

#### Pending-restart banner

If the saved config differs from what the running Reticulum instance has loaded (e.g. you toggled an interface), a banner appears at the top of the panel:

> Config differs from the running instance — restart to apply

Click **RESTART** to restart the dashboard (and the Reticulum stack inside it). The page reloads automatically once the service is back up.

#### Adding an interface

Click **+ ADD** — an inline form opens above the interface list. Select the type, fill in the fields, click **ADD**. The new interface is saved to the config immediately.

When adding an interface, every type the Reticulum Network Stack supports is available:

| Type | Purpose |
|------|---------|
| **AutoInterface** | Auto-discovery of nodes on the local network/Wi-Fi |
| **TCPClientInterface** | Connect to a TCP server (a public node) |
| **TCPServerInterface** | Accept incoming TCP connections |
| **BackboneInterface** | High-performance TCP interface for backbone links |
| **RNodeInterface** | LoRa radio via RNode |
| **I2PInterface** | I2P anonymous network |
| **UDPInterface** | UDP broadcast |
| **SerialInterface** | Serial port |

The **↻** button reloads the interface list from the live config and refreshes live status from `rnstatus`.

#### Connecting an RNode over Bluetooth

For **RNodeInterface**, the Port field has a **USB / TCP** and **Bluetooth** toggle above it. Switching to Bluetooth swaps the field for a small pairing panel:

1. Plug the RNode in over USB — this is only needed for the one-time pairing handshake.
2. Pick its serial port from the dropdown.
3. Click **Pair via Bluetooth**.

Pairing is fully automated: the RNode's BLE passkey window is open for only a couple of seconds, far too short to relay by hand, so the dashboard runs a BlueZ agent that captures the PIN from the device's serial output and answers the pairing request itself, in-process. Once it succeeds, the Port field is filled in automatically with `ble://<mac>` — the RNode can then be unplugged from USB and keeps working wirelessly.

Requires an RNode firmware/board that exposes real BLE, not just Classic Bluetooth — some boards (e.g. LILYGO LoRa32 V2.1) only support the latter and won't pair this way.

**You don't need to know which board is which.** If several RNodes are already known to the gateway, it picks the one that is plugged in and closest, and if the gateway still holds an old pairing for it, that old pairing is removed and made again from scratch. Pairing the same board a second time is therefore safe. This needs version 1.1.9 or newer.

**If pairing fails:** make sure the RNode's own Bluetooth is not connected to a phone or another device, run `sudo systemctl restart bluetooth` on the gateway and try again. Every step of the last attempt is written to `/tmp/ble_autopair.log` (`cat /tmp/ble_autopair.log`).

### File locations

```
/etc/noema/bridge.cfg          — noema_lxmf_bridge config
~/.reticulum/config            — Reticulum config
~/.nomadnetwork/config         — Nomadnet config
```