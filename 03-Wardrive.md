# Wardrive map

The **Wardrive map** tab shows live LoRa coverage from GPS beacons heard by this gateway. The phone announces coordinates; the gateway measures RSSI/SNR on receive and stores points in SQLite. The map (port `5001`) draws a heat layer from that database.

`wardrive_bot` attaches to the dashboard’s shared Reticulum instance. `wardrive_map` only reads the database — both services must be running for new points to appear.

## Phone: NOEMA Beacon

From **v1.1.18** the supported phone path is **NOEMA Beacon** (APK in the release under `noema-beacon/`). It talks to a BLE **RNode** and sends `wardrive.beacon` announces with GPS.

1. Install `noema-beacon.apk` and allow Bluetooth, location, and notifications.
2. Close Sideband / Columba so the RNode is free.
3. Open **RNode settings**, find the module, set frequency / bandwidth / SF / CR / power to match the gateway RNode. Beacon **0.1.5** (shipped with **v1.1.19**) accepts TX power from **0 to 30 dBm**.
4. Choose **GPS** (satellites / fake GPS) or **Maps** (fused: GPS + Wi‑Fi + network).
5. **Start**. Use **Send now** for an immediate beacon while running.
6. Copy the **beacon hash** from the status panel.

The gateway does not need Sideband for this path. Sideband’s older wardrive plugin is optional legacy tooling; NOEMA Beacon is the primary phone client.

## Dashboard filter

On the Wardrive map tab, paste the phone’s beacon hash and press **Show**. The embedded map reloads with `?sender=…` so only that beacon’s points are drawn. **All** clears the filter.

## Clear coverage database

On the Wardrive map tab, **Clear DB** deletes every row in the local coverage SQLite database (`wardrive_bot.db`) after a confirmation prompt, then reloads the map. Beacon filtering (**Show** / **All**) is unchanged.

## Map colours and UI

Heat and dots use RSSI intensity:

| Colour | Meaning |
|--------|---------|
| Red | Weak signal |
| Yellow | Medium |
| Green | Strong signal |

Missing RSSI (RNode floor around −157 dBm) still paints a visible point.

The **beacon list** panel stays open on the right (time, coordinates, RSSI). Discovery is limited to **RNode** (plus Labels). Node List and Open file / Share are hidden in this build — live beacons and the heat layer are the focus.

## Services and logs

```sh
systemctl status wardrive_bot wardrive_map
journalctl -u wardrive_bot -b | grep 'Collector Destination'
journalctl -u wardrive_map -b
```

Map URL: `http://<gateway-ip>:5001` (also embedded in the dashboard). Database path defaults under `/etc/reticulum/` (see `wardrive_bot.json` / `wardrive_map.json`).

## Gateway marker

The map marks **NOEMA Gateway** at the coordinates set in [[System → Globe|11 System#globe]] (`netmap.json`).

## Port

Default map port is **5001** (`rbrowser` stays on **5000**). Nomadnet itself does not bind an HTTP port — if `wardrive_map` fails with “address already in use”, check who owns it:

```bash
ss -tlnp | grep -E ':5000|:5001|:8082'
```

To move the map (example: **8082**), edit `/etc/reticulum/wardrive_map.json` (`"port": 8082`), then:

```bash
sudo systemctl restart wardrive_map
```

The dashboard Wardrive tab reads that port from the config (reinstall does **not** overwrite an existing `wardrive_map.json`).
