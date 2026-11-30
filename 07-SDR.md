# SDR: spectrum and LoRa packet detection

Full-only. An RTL-SDR USB stick becomes a receive-only monitor: power waterfall (`rtl_power`) and separate LoRa PHY decode (`lorarx` / dxlAPRS) for Meshtastic, MeshCore, and other LoRa PHY (not a power guess).

> Needs its **own** RTL-SDR. RNode is a fixed-channel transceiver (serial/Wi-Fi/BLE). SDR is USB RX across a tunable range. They do not share the stick.

### Receiver badge (v1.1.26+)

Separate from “tools installed”:

| State | Meaning |
|-------|---------|
| connected | Dongle seen (USB / sysfs Realtek `0bda`, or mode already running) |
| in use | Waterfall or Packet Detect holds the device |
| missing | No dongle evidence |

Do not trust only a flaky `lsusb` string; running waterfall/packet or sysfs match counts as present.

### Mode: Waterfall

Scrolling power vs frequency plus a live line. Colormap is **Noema cyan** (navy → ice), not green/amber heat (**v1.1.26**).

| Control | Role |
|---------|------|
| **Range** | Preset or **Custom** start/stop |
| **Gain** | dB; default `40`; `0` = AGC |
| **Save / Delete preset** | Named custom ranges |

Presets include **RU cities** and **world regions** (EU/UK, US/CA, AU/NZ, UA, KZ, JP/KR/TW/SG, IN, CN, BR, 433) for Meshtastic / MeshCore / Reticulum-RNode reference markers on the plot (**v1.1.26**).

Use Waterfall to see activity, then Packet Detect on a slot.

> A wide, uniformly bright band usually means front-end overload (source too close), not a packed band. Lower gain or set `0`.

### Mode: Packet Detect

Demodulates LoRa chirps: SF, BW, CR, level, SNR, CRC. Decoder: [`lorarx`](https://github.com/oe5hpm/dxlAPRS) (same family OpenWebRX+ uses).

> **Metadata only.** Payload is not stored, parsed, or decrypted. You learn that a matching packet existed (SF, level, SNR, CRC), not the message text.

#### Protocol presets

| Preset | Frequency | SF | Bandwidth |
|--------|-----------|----|-----------|
| **Meshtastic EU868** | 869.525 MHz | 7-12 | 250 kHz |
| **Meshtastic US915** | 906.875 MHz | 7-12 | 250 kHz |
| **MeshCore US/Canada** | 910.525 MHz | 7-12 | 62.5 kHz |
| **MeshCore EU/UK** | 869.525 MHz | 7-12 | 62.5 kHz |
| **Custom** | typed | 7-12 | typed |

Meshtastic “LongFast” defaults are fixed per region if name/PSK stay stock. MeshCore has no single algorithm; these are common regional conventions. Custom overrides when your net differs.

MHz fields are wide enough for values like `868.825` (**v1.1.26**). SF is always all of 7-12 (`lorarx` listens in parallel).

World/RU catalogs mirror Waterfall for Packet mode (**v1.1.26**).

#### Scan

**Scan** dwells across known slots for the selected protocol. Off when the preset has only one frequency.

#### Packet log fields

| Field | Meaning |
|-------|---------|
| **Freq** | Hear frequency (moves under Scan) |
| **SF** | Spreading factor |
| **BW** | Bandwidth |
| **lev** | Level |
| **snr** | SNR |
| **CRC** | Payload CRC ok/fail |

> **CRC fail is common** on weak paths. Header FEC often still yields SF/level/SNR; payload CRC needs the whole frame. A fail line still proves a matching packet on that frequency. This tab never shows content.

### Gain

Per-mode memory: Waterfall default `40`, Packet Detect default `0` (AGC). Fixed mid gain can overload a strong nearby signal that looks fine on the waterfall; `0` often decodes cleanly then.

### Mutual exclusion

One stick: starting Waterfall, Packet Detect, or Scan stops the other mode.

### Install

RTL-SDR Blog V4 recommended. `install.sh` builds the V4 driver + udev, builds `lorarx` only (not full dxlAPRS GUI), adds the user to `plugdev`.

Install runs even without a stick; the tab shows “not installed” per missing binary (`rtl_power` / `rtl_sdr` vs `lorarx`).

### Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| “Not installed” | Binary missing from install; rerun `install.sh` |
| No packets on a known freq | SF/BW/freq mismatch or out of range |
| Always CRC fail | Weak source; see note above |
| Waterfall saturated | Overload; lower gain / AGC |
| Device busy | Another tab/session already holds the stick |
| Badge “missing” while mode runs | Bug fixed in 1.1.26; update if still wrong |

### License

`lorarx` is GPL [dxlAPRS](https://github.com/oe5hpm/dxlAPRS) (OE5DXL). Invoked as an external subprocess, not linked into NOEMA code.
