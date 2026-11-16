# SDR — Spectrum & LoRa packet detection

<!--<img width="800" alt="sdr" src="https://github.com/user-attachments/assets/f8a96293-eed0-4d4e-bca0-f495e0def72f" />-->

The **SDR** tab is a feature that doesn't exist in Lite. It turns a cheap RTL-SDR USB dongle into a passive monitor for the RF environment around your gateway: a power-sweep waterfall, and — separately — real LoRa packet detection (Meshtastic, MeshCore, and other LoRa PHY traffic) via an actual PHY-layer demodulator, not just a signal-strength guess.

> ℹ️ This needs its own RTL-SDR dongle, plugged in separately from RNode. RNode and SDR use the radio in different ways (RNode transmits and receives on a fixed LoRa channel over serial/Wi-Fi; SDR only receives, over USB, across a wide tunable range) and don't share hardware.

### Mode: Waterfall

A classic power-sweep spectrum display, built on `rtl_power`. Shows relative signal power across a frequency range over time, rendered as a scrolling waterfall plus a live line chart.

| Control | Description |
|---------|--------------|
| **Range** | A saved preset range, or **Custom** to type your own start/stop frequency |
| **Gain** | RTL-SDR gain in dB. Default `40`. `0` selects the dongle's automatic gain (AGC) |
| **Save / Delete preset** | Store a custom range under a name for quick reuse later, or remove one you saved |

Use Waterfall to get a general feel for what's active in a band — nearby transmitters, birdies, general noise floor — before narrowing in on a specific signal with Packet Detect.

> ⚠️ A signal that saturates the whole waterfall (a wide, uniformly bright band) usually means the source is very close to the antenna, overloading the front end — not that the band is unusually busy. Try lowering gain or setting it to `0` (auto).

### Mode: Packet Detect

Real LoRa PHY demodulation — spreading factor, bandwidth, coding rate, signal level, SNR, and CRC status per packet — using [`lorarx`](https://github.com/oe5hpm/dxlAPRS) from the dxlAPRS toolchain (the same decoder OpenWebRX+ uses internally for LoRa monitoring). This is not a power sweep: it demodulates the actual LoRa chirp and reports genuine per-packet metadata.

> ⚠️ **Metadata only.** Payload bytes are never stored, parsed, or decrypted. This can tell you that a matching LoRa packet was heard — sender, SF, level, SNR, whether its CRC checked out — never what it says. There is no way to read message content through this tab, by design.

#### Protocol presets

| Preset | Frequency | SF | Bandwidth |
|--------|-----------|----|-----------|
| **Meshtastic EU868** | 869.525 MHz | all (7–12) | 250 kHz |
| **Meshtastic US915** | 906.875 MHz | all (7–12) | 250 kHz |
| **MeshCore US/Canada** | 910.525 MHz | all (7–12) | 62.5 kHz |
| **MeshCore EU/UK** | 869.525 MHz | all (7–12) | 62.5 kHz |
| **Custom** | typed manually | all (7–12) | typed manually |

These match each project's regional default channel. Meshtastic's default "LongFast" channel resolves to a fixed frequency per region as long as the channel name/PSK haven't been changed from default. MeshCore has no single algorithmic default — these are the de-facto regional conventions the MeshCore community has settled on (US/Canada has one fixed, commonly used frequency; EU/UK commonly uses SF8/BW62.5 kHz, but without one universal fixed frequency — adjust the Custom fields if your local MeshCore network uses something else).

There's no manual spreading-factor selection — every listen always demodulates all of SF7–12 simultaneously, since `lorarx` supports that natively and there's no reason to guess.

#### Scan

Check **Scan** to have the dongle automatically cycle through a small set of known frequencies for the selected protocol (dwelling briefly on each) instead of listening on one fixed frequency. Useful when you're not sure which slot a nearby network is actually using. Scan is only available for presets that have more than one candidate frequency — picking a preset with one fixed frequency (e.g. MeshCore US/Canada) turns Scan off automatically.

#### Reading the packet log

| Field | Meaning |
|-------|---------|
| **Freq** | Frequency the packet was heard on (varies per line when Scan is active) |
| **SF** | Spreading factor the packet was decoded with |
| **BW** | Bandwidth |
| **lev** | Signal level |
| **snr** | Signal-to-noise ratio |
| **CRC** | Whether the packet's payload CRC checked out |

> ℹ️ **CRC fail is common and expected**, especially for a weak or distant source. LoRa's header (SF/bandwidth/coding rate/payload length) is protected by a very robust code and decodes reliably even at low SNR — that's why level/SF/SNR still show up correctly. The payload CRC needs nearly every symbol in the whole frame to be right, so it's the first thing to fail as the signal gets weaker. A CRC-fail line still proves a real matching packet was heard on that frequency; it just wasn't strong enough to fully verify the contents (which, again, this tab never looks at anyway).

### Gain

Shared between both modes but tracked separately — switching modes restores whatever gain you last used in that mode (Waterfall defaults to `40`, Packet Detect defaults to `0`/auto). `0` is a real, valid RTL-SDR gain value (automatic gain control), not "no gain" — a strong nearby signal can fail to decode at a fixed gain like 20 or 40 dB due to front-end overload/distortion even though it's clearly visible on the waterfall, and only decodes cleanly at `0`.

### Mutual exclusion

Waterfall and Packet Detect share the one USB dongle and can't run at the same time — starting one stops the other. Starting a Scan also fully stops the other mode first.

### Requirements & installation

An RTL-SDR dongle (RTL-SDR Blog V4 recommended). `install.sh` sets everything up automatically:

- Builds and installs the RTL-SDR Blog V4 driver (with proper udev rules)
- Builds `lorarx` from the dxlAPRS toolchain (only the `lorarx` make target — not the full toolchain with its GUI/X11 dependencies)
- Adds the dashboard user to the `plugdev` group, which the udev rules grant USB access to

Installation happens automatically regardless of whether you actually have an RTL-SDR dongle — it just won't have anything to talk to. If either piece failed to build (rare, but possible on unusual distros), the tab shows a "not installed" hint instead of the controls; Waterfall and Packet Detect fail independently, since only lorarx is needed for Packet Detect and only `rtl_power`/`rtl_sdr` for Waterfall.

### Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| "Not installed" hint shown | The relevant binary (`rtl_power`, `rtl_sdr`, or `lorarx`) failed to build during install — check `install.sh` output, or rerun it |
| No packets ever, on a known-active frequency | Frequency or bandwidth mismatch (check the other side's exact config) — or the source is simply out of range |
| Every packet is CRC fail | Normal for a weak/distant source — see the note under **Reading the packet log** above |
| Waterfall saturated across a wide band | Front-end overload from a very close source — lower Gain, or set it to `0` |
| Start fails / device busy | Something else already has the dongle open — check that Waterfall, Packet Detect and Scan aren't already running in another browser tab or session |

### License note

`lorarx` is part of the GPL-licensed [dxlAPRS](https://github.com/oe5hpm/dxlAPRS) toolchain by OE5DXL/Christian Rabler. It's used here exactly as it's used inside OpenWebRX+ — as an external decoder invoked as a subprocess, not embedded into this project's own code.
