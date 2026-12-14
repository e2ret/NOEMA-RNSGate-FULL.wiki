# Configs: file editor and interfaces

Edit gateway configs in the browser. Left: text tabs. Right: **RNS Interfaces** cards (Full’s main Lite gap: toggles without hunting INI sections).

### Text editor

#### noema_lxmf_bridge

```ini
[mqtt]
host = 192.168.1.100
port = 1883
username = mqtt
password = yourpassword
```

**SAVE** restarts the bridge. Metrics show **MQTT BROKER: OK** when linked.

#### lxmd (**v1.2.4+**)

`~/.lxmd/config` (propagation node limits, `autopeer_maxdepth`, `max_peers`, `remote_peering_cost_max`).

#### nomadnet

Name, description, storage.

#### reticulum

Interfaces, LoRa, TCP. Manual TCP client example:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

After reticulum save, restart **dashboard** so the owned Reticulum instance reloads.

Phone (**v1.1.21**): LXMF / Nomadnet / Reticulum tabs wrap like System.

### RNS Interfaces

Compact header (**v1.2.4+**) keeps `transport` toggle, **Profiles**, **Discovered**, **↻**, and **+ ADD** in one row; **Profiles** and **Discovered** open as collapsible drawers. Category tabs (**All** / **Local** / **Radio** / **Network** / **Active**) and a quick search (`×`) sit directly above the list.

#### enable_transport

Header pill toggles whole-node transit (`ON`/`OFF` writes immediately).

#### Interface profiles

Named set of interfaces that should be on together. Apply turns those on and **all others off**. First use seeds **Дом** (current on set) and **Поход** (radio only). Create / edit / delete; active profile has a dot.

Preview on click; write only after **Apply** + confirm. Only `enabled` lines change; `config.bak-profile-…` first; then restart dashboard.

#### Discovered interfaces (RNS 1.6+)

Public interfaces other nodes announce. Card: type, address, hops, age, distance (if both ends have coordinates via **System → Globe**), whether a network name/key is needed.

- Search; type filter All / TCP / Tor / I2P / Radio; **Only new**; sort by distance / hops / freshness
- **Add** writes a checked entry (backup `config.bak-discovered-…`); then restart dashboard
- Radio rows are informational (you need local hardware)
- If discovery is off, a button sets `discover_interfaces = yes` (with backup). List fills as announces arrive over hours

Nothing auto-connects.

**v1.1.24:** Discovery control is icon-only; status dots kept.

#### Grouping

Local → radio (RNode) → network (TCP, Backbone, I2P). In **All** view, click any group header (`▾`/`▸`) to collapse or expand it (**v1.2.4+**). Disabled cards in a group fold to one line.

#### Cards

- Type icon; status by brightness (Up / Down / OFF·LIVE / disabled)
- Name, type, live metrics when present
- **Power** (`enabled`), **Edit**, **Delete**

#### Pending-restart banner

Config ≠ running instance:

> Config differs from the running instance; restart to apply

**RESTART** restarts dashboard (and Reticulum inside it); page reloads when up.

#### Add interface

**+ ADD** → type → fields → **ADD**. Types include Auto, TCP client/server, Backbone, RNode, I2P, UDP, Serial. **↻** reloads from config + `rnstatus`.

#### Bluetooth RNode pair

For **RNodeInterface**, Port can switch **USB/TCP** ↔ **Bluetooth**:

1. USB once for pairing
2. Pick serial port
3. **Pair via Bluetooth**

Dashboard BlueZ agent catches the short BLE PIN from serial and answers pairing. Port becomes `ble://&lt;mac&gt;`; USB can unplug afterward.

Needs real BLE firmware (not Classic-only boards like some LILYGO V2.1). **v1.1.9+** auto-picks the plugged board and re-pairs cleanly if an old bond exists.

Fail path: disconnect phone BLE from the RNode, `sudo systemctl restart bluetooth`, retry; log `/tmp/ble_autopair.log`.

### Paths

```
/etc/noema/bridge.cfg
~/.reticulum/config
~/.nomadnetwork/config
```
