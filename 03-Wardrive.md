# Wardrive map

Live LoRa coverage from GPS beacons this gateway hears. The phone announces coordinates; the gateway records RSSI/SNR into SQLite; the map on port **5001** draws a heat layer.

`wardrive_bot` attaches to the dashboard's shared Reticulum instance. `wardrive_map` only reads the DB. Both must be up for new points.

From **wardrive_bot 0.2.0** (gateway **v1.1.20+**) the bot is **beacon-only**: listens for `wardrive.beacon` from NOEMA Beacon. LXMF chat/collector/probe/ping destinations from older builds are gone. Config is mainly `display_name` + `db_path`.

**v1.2.0+:** if the map iframe is empty after upgrading from 1.1.x, run **System → Update NOEMA** once. `post-update.sh` creates and starts `wardrive_bot` / `wardrive_map` (older Update only tried to enable units that were never installed). Globe / GeoIP needs `maxminddb` in the dashboard venv — the same Update installs it.

## Phone: NOEMA Beacon

Supported path from **v1.1.18**: APK under `noema-beacon/` in the release. BLE **RNode** + GPS beacons.

1. Install `noema-beacon.apk`; allow Bluetooth, location, notifications.
2. Close Sideband / Columba so the RNode is free.
3. **RNode settings**: match gateway frequency / BW / SF / CR / power. Beacon **0.1.5** (with **v1.1.19**) allows TX power **0-30 dBm**.
4. **GPS** (satellites / fake GPS) or **Maps** (fused GPS + Wi-Fi + network).
5. **Start**. **Send now** for one immediate beacon.
6. Copy the **beacon hash** from the status panel.

Sideband's older wardrive plugin is legacy. Beacon is the primary phone client.

## Dashboard filter

Paste the beacon hash → **Show**. Embedded map reloads with `?sender=…`. **All** clears the filter.

## Clear coverage database

**Clear DB** wipes `wardrive_bot.db` after confirm, then reloads the map. Show/All filter is unchanged.

## Map colours and UI

| Colour | Meaning |
|--------|---------|
| Red | Weak RSSI |
| Yellow | Medium |
| Green | Strong |

Missing RSSI (RNode floor near −157 dBm) still draws a point.

Beacon list on the right: time, coordinates, RSSI. Discovery limited to **RNode** (+ Labels). Node List / Open file / Share hidden; heat + live beacons are the focus.

**v1.1.23+:** theme / size / tileset sit in a bottom bar, separate from OSM credit. Attribution is an **i** control; full OpenStreetMap text opens on tap (**v1.1.25** fixes the empty pill).

**v1.1.20+:** with `basemap_provider: "osm"`, tileset dropdown Dark / Liberty / Light ([OpenFreeMap](https://openfreemap.org/), no API key) plus OSM raster. Choice in the browser; chrome theme is separate. **Signal Overlay** is on/off for gateway-heard heat (no uplink/downlink cycle).

Phone (**v1.1.21**): full-width map; beacons as collapsible bottom bar; overlay top-right.

## Services and logs

```sh
systemctl status wardrive_bot wardrive_map
journalctl -u wardrive_bot -b | grep 'Collector Destination'
journalctl -u wardrive_map -b
```

Map: `http://<gateway-ip>:5001` (also embedded). DB path defaults under `/etc/reticulum/` (`wardrive_bot.json` / `wardrive_map.json`).

## Gateway marker

**NOEMA Gateway** uses coordinates from [[System → Globe|12 System#globe]] (`netmap.json`).

## Port

Map default **5001**; rBrowser stays on **5000**. Nomadnet has no HTTP bind. If map fails with "address already in use":

```bash
ss -tlnp | grep -E ':5000|:5001|:8082'
```

Example move to **8082**: set `"port": 8082` in `/etc/reticulum/wardrive_map.json`, then `sudo systemctl restart wardrive_map`. Dashboard reads that port; reinstall does not overwrite an existing `wardrive_map.json`.
