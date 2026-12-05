# How it works

### Reticulum

[Reticulum](https://reticulum.network/) (Mark Qvist) is a mesh stack with cryptographic node identities instead of IP/DNS as the primary address.

- No required central server; each device is a node
- Links over Wi-Fi, Ethernet, LoRa (RNode), I2P, TCP, and more
- Traffic encrypted at the protocol layer
- Address is a hash of the public key

Packets take whatever path is available. NOEMA RNSGate Full keeps those links up. In Full, the **dashboard** process owns the Reticulum instance (`RNS.Reticulum` on `~/.reticulum`). Lite runs a separate `rnsd` for that. Bridge, Nomadnet, rBrowser, wardrive_bot, **noema-voice** (from **1.2.0**), and **noema-radio** / radio-lxst (from **1.2.1**) attach as shared-instance clients. Voice rooms and Radio are documented under [[09 Voice]].

Every announce the gateway hears can appear on the [[Nodes|02 Nodes]] radar, including nodes you never messaged.

### LoRa

LoRa here means 433 / 868 / 915 MHz radio with low bitrate and long range.

Typical figures:

| Context | Range / rate |
|---------|----------------|
| City | about 1-3 km |
| Open / elevated | up to about 10-20 km |
| Data rate | about 0.3-50 kbit/s |
| Standby draw | microwatts class |

**RNode** (SX1262 / SX1276 class boards) is a Reticulum radio interface over USB, Wi-Fi (some Heltec), or BLE. Full can run several `RNodeInterface` sections at once. A phone with Sideband / MeshChat / similar can join the mesh over radio without internet.

With **NOEMA Beacon** and a BLE RNode, the phone also sends GPS coverage beacons. The gateway stores RSSI/SNR and draws heat on [[Wardrive|03 Wardrive]].

### LXMF

LXMF is messaging on Reticulum: store-and-forward, encrypted. Addresses are 16-byte hashes. Offline delivery uses **PropNode** relays (also shown on Nodes).

The LXMF Bridge is a gateway address you message from an LXMF client. The bridge publishes to MQTT for Home Assistant (for example a topic that turns lights on). Path can be LoRa only.

### MQTT

MQTT is publish/subscribe through a broker (often Mosquitto on Home Assistant). The bridge:

1. Receives LXMF → publishes to an MQTT topic
2. Subscribes to MQTT → sends replies into Reticulum

That is the two-way link between the mesh and the smart home.

### I2P

I2P is an anonymous overlay. In NOEMA it links two gateways that lack public IPs: each gets a `*.b32.i2p` address and they form a Reticulum tunnel without port forwarding. Setup: [[I2P|06 I2P]].

### Nomadnet

Nomadnet pages use Micron markup and addresses like:

```
5f3d0144348220d7da85331e1e512cfe:/page/index.mu
```

The gateway publishes an editable info page. **rBrowser** views other nodes' pages; Nodes can open a Nomadnet entry there in one click. Details: [[Nomadnet|10 Nomadnet]].
