# RNode: LoRa interface

<!-- screenshot placeholder -->

Telemetry and channel settings for connected RNode boards. Full supports **multiple** RNodes plus RF Activity, Interference Events, and extra charts Lite lacks.

### Multiple RNodes

One tab per `RNodeInterface` (🟢 online / 🔴 offline). Click a tab to bind charts and metrics to that board.

### Telemetry

| Metric | Meaning |
|--------|---------|
| **Airtime** | Channel busy fraction from TX |
| **Noise Floor** | dBm; lower is cleaner |
| **RSSI** | Last packet receive level |
| **SNR** | Signal vs noise |
| **Mode** | RNode mode |
| **CPU Temp** | Chip temp when reported (e.g. Heltec ESP32) |
| **Battery** | Charge; 🔌 while charging when reported |

Charts about every 10 s (or slower; [[polling|12 System#dashboard-polling-frequency]]). Title click explains:

- **Airtime % (15s):** occupancy last 15 s. SF9/BW125 packet ~0.5-1 s → roughly 3-7% for one packet. High airtime → more collisions.
- **Noise Floor (dBm):** continuous. About −100 to −112 dBm is clean; −90 dBm class often means interference.
- **RSSI (dBm):** last packet only. Rough guide: −20 close, −60 good, −90 weak, −120 barely decodable.
- **SNR (dB):** +10 strong, 0 at noise, −10 below noise but LoRa may still decode.

#### Extra charts (when the board reports them)

| Chart | Meaning |
|-------|---------|
| **Ch. Load %** | Channel load including foreign traffic |
| **Rate** | Current bitrate |
| **TX bps** | Outgoing rate; overlay can show bytes since observation start |

### RF Activity (LoRa)

Per-packet log: time, interface, bar, RSSI, SNR. Noise-floor changes as separate lines.

- Refresh / **Clear** (also resets the counter)

Faster than waiting for charts to prove the radio hears anything.

### Interference Events

Logged when noise rises more than **3 dB** above a rolling baseline (~6 samples, ~1 minute). Fields: time, interface, noise, delta, baseline.

Common causes: co-channel TX, industrial gear, adjacent Wi-Fi, lightning.

- Title click explains the metric; **Clear** wipes the list

### USB

**System → Quick Commands → PORTS**, or:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Wi-Fi RNode

Boards: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3). Heltec v2 is USB-only in RNode firmware.

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid NETWORK_NAME --psk PASSWORD
```

Then power from a charger; find the IP on the LAN. In [[Configs|11 Configs]]:

```ini
[[RNode-WiFi]]
  type = RNodeInterface
  enabled = yes
  port = tcp://RNODE_IP
  frequency = 869525000
  bandwidth = 125000
  txpower = 17
  spreadingfactor = 9
  codingrate = 8
```

Several named `RNodeInterface` blocks → several tabs. Wi-Fi must be **2.4 GHz** (ESP32 has no 5 GHz).

### LoRa parameters

#### Frequency

Russia licence-free: **433 MHz** and **868-869 MHz**. Common 868 centre: `869525000`.

#### Bandwidth

| Value | Range | Speed |
|-------|-------|-------|
| 125000 | max | low |
| 250000 | mid | mid |
| 500000 | min | high |

#### Spreading Factor (SF 7-12)

| SF | Range | Speed |
|----|-------|-------|
| 7 | min | max |
| 9 | mid | mid |
| 12 | max | min |

#### TX Power (dBm)

Chip and law limit the ceiling. SX1262 often 17-22 dBm.

### Reading the meters

- Noise **&gt; −90 dBm**: interference; move freq/antenna; watch Interference Events
- Airtime **&gt; 50%**: congested channel
- RSSI **&lt; −120 dBm**: weak path / antenna
- Empty RF Activity while a known TX is near: SF/BW/freq mismatch or bad RF cable

> RNode only sees its configured channel. For wide scans or Meshtastic/MeshCore PHY that is not your Reticulum net, use [[SDR|07 SDR]] with a separate RTL-SDR stick.
