# RNode — LoRa interface

<!--<img width="800" alt="rnode" src="https://github.com/user-attachments/assets/65f82311-40a5-4350-a488-b12124b289d6" />-->


The **RNODE** tab shows telemetry from the connected LoRa device (RNode) and lets you configure the radio channel parameters. Full can run **multiple RNode devices** at once and adds deeper RF diagnostics that aren't in Lite: a raw packet log, automatic interference detection, and extra charts.

### Multiple RNodes

If more than one RNode board is connected to the gateway (or several are configured in [[Configs|09 Configs]]), tabs appear above the telemetry — one per `RNodeInterface`. The dot next to the name shows its status (🟢 online / 🔴 offline). Clicking a tab switches all charts and metrics below to that device.

### Telemetry

| Metric | Description |
|--------|--------------|
| **Airtime** | Percentage of channel time occupied by transmission |
| **Noise Floor** | Noise level in dBm. Lower is better for antenna positioning |
| **RSSI** | Received signal strength |
| **SNR** | Signal-to-noise ratio |
| **Mode** | RNode operating mode |
| **CPU Temp** | Chip temperature (if the board reports it, e.g. Heltec ESP32) |
| **Battery** | Built-in battery charge, with a 🔌 icon while charging (if the board reports it) |

Charts refresh every 10 seconds (or slower — see [[polling frequency|10 System#dashboard-polling-frequency]]). Clicking any chart's title (Airtime, Noise, RSSI, SNR) opens a popup explaining the metric:

- **Airtime % (15s)** — channel occupancy over the last 15 seconds. A LoRa packet at SF9/BW125kHz takes about 0.5–1 second, so a single packet shows up as roughly 3–7% airtime. High airtime means the channel is busy — more collisions.
- **Noise Floor (dBm)** — background noise, measured constantly, even without packets. −100 to −112 dBm is a very clean channel. Rising noise (e.g. −90 dBm) means interference from other devices.
- **RSSI (dBm)** — the power of the last received packet. −20 dBm — very close, −60 dBm — good signal, −90 dBm — weak, −120 dBm — barely decodable. Measured only when a packet is received.
- **SNR (dB)** — how much stronger the signal is than the noise. +10 dB — excellent, 0 dB — signal equals noise, −10 dB — signal is below noise, but LoRa's spread spectrum can still decode it.

#### Extra charts

If the RNode board reports the relevant data, three more charts appear below the main four:

| Chart | Description |
|-------|--------------|
| **Ch. Load %** | Channel load — including other traffic, not just your own |
| **Rate** | Current data transfer rate (bps/kbps) |
| **TX bps** | Current outgoing traffic rate; the overlay also shows total bytes transmitted since observation began |

### RF Activity (LoRa) — raw packet log

A separate panel next to the telemetry shows a line-by-line log of every received LoRa packet: time, interface, a signal-strength bar, RSSI, and SNR. Noise floor changes are logged as separate lines.

- **↻** — manually refresh the log
- **Clear** — clear the log (resets the packet counter)

Useful for seeing live whether the RNode is hearing anything at all, and how well — faster than waiting for the charts to build up.

### Interference Events

An interference event is logged automatically when the noise floor rises more than 3 dB above the rolling baseline (the average of the last ~6 samples, roughly one minute). Each event shows: time, interface, current noise, the delta above baseline, and the baseline itself.

Common causes: nearby transmitters on the same frequency, industrial equipment, Wi-Fi on adjacent bands, lightning.

- Clicking the **⚡ Interference Events** title opens an explanation of the metric
- **Clear** — clear the event log

### Connecting RNode via USB

RNode connects to the gateway via USB. To find the port, use **System → Quick Commands → PORTS** or over SSH:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Connecting RNode via Wi-Fi

Supported boards: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3).

> ⚠️ Heltec v2 only supports USB — Wi-Fi isn't available in the RNode firmware for it.

Wi-Fi mode setup:

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid NETWORK_NAME --psk PASSWORD
```

After setup, disconnect USB and power it from a charger. RNode will connect to Wi-Fi. Find its IP in your router's client list.

In the Reticulum config ([[Configs|09 Configs]]), add the interface:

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

To connect several RNodes at once (say, a USB board at home and a Wi-Fi board at a remote spot), add several `RNodeInterface` sections to the config with different names — each will show up as its own tab on this page.

> ⚠️ The Wi-Fi network must be 2.4 GHz. ESP32 doesn't support 5 GHz.

### LoRa parameters

#### Frequency

In Russia, license-free bands are **433 MHz** and **868–869 MHz**.

Recommended value for 868 MHz: `869525000` (band center).

#### Bandwidth

| Value | Range | Speed |
|-------|-------|-------|
| 125000 | maximum | low |
| 250000 | medium | medium |
| 500000 | minimum | high |

#### Spreading Factor (SF 7–12)

| SF | Range | Speed |
|----|-------|-------|
| 7 | minimum | maximum |
| 9 | balanced | balanced |
| 12 | maximum | minimum |

#### TX Power (dBm)

Maximum depends on the chip and local regulations. For SX1262, typically 17–22 dBm.

### Diagnosing from telemetry

- **High Noise Floor** (>-90 dBm) — interference; try changing frequency or repositioning the antenna. Check the **Interference Events** panel to see if noise is climbing steadily
- **High Airtime** (>50%) — channel is congested, consider changing frequency
- **RSSI < -120 dBm** — weak signal, needs an antenna with better gain or positioning
- **RF Activity is empty even though a transmitter nearby is active** — check that frequency/bandwidth/SF match the other side, and check the antenna's physical connection

> ℹ️ RNode only tells you about traffic on its own configured channel. To passively scan a wider range, or to detect Meshtastic/MeshCore LoRa traffic that isn't part of your Reticulum network at all, see the [[SDR|06 SDR]] tab (needs a separate RTL-SDR dongle).
