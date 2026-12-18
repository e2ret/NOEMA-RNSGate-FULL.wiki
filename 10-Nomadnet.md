# Nomadnet: pages and scripts

Nomadnet is Micron pages on Reticulum, addressed by node hash:

```
5f3d0144348220d7da85331e1e512cfe:/page/index.mu
```

No central DNS. It behaves like a mesh “web” of node-hosted pages.

### Node name

Shown in announces and on [[Nodes|02 Nodes]]. Set **Node name** on this tab → **Save** (nomadnet restarts and re-announces).

`install.sh` asks for a name; default `NOEMA RNSGate (hostname)` so multiple boxes do not collide.

### PAGES

Published info page address is under Nomadnet on [[Services|01 Services#services-and-addresses]].

1. Pick a tab (`index.mu`, `nomadnet.mu`, or your files)
2. Edit
3. **SAVE** (writes immediately without restarting `nomadnet`)

**+ NEW**: filename without extension.

#### MICRON COMPOSER

Built-in offline **Micron Page Composer v1.0** (`v1.2.5`) on the same tab: visual WYSIWYG editor (headings `H1–H3`, bold/italic/underline, alignment, text color & background fill, lists, links, dividers) with reverse `.mu` parsing and live `.mu` compilation.

#### Micron scraps

```
`c`Centered heading
`b`Bold text
`i`Italic
`l`List
>[link to a page]
```

#### Executable `.mu`

Some files are Python that print Micron (e.g. ChatRoom `nomadnet.mu`). Nomadnet runs them when the **execute bit** is set (`chmod +x`). Without `x`, clients get source text.

Dashboard edits usually keep `+x`. After SSH/SFTP edits:

```bash
chmod +x ~/.nomadnetwork/storage/pages/nomadnet.mu
ls -la ~/.nomadnetwork/storage/pages/*.mu
```

Expect `-rwxr-xr-x` for scripts. Raw Python in the browser almost always means lost `+x`.

### SCRIPTS

Paths historically under `/root/NOEMA-RNSGate-Lite/scripts/` on some installs; manage from this tab.

1. **+ NEW** → name → code → **SAVE**
2. **RUN** shows output under the editor
3. **Schedule**: 5 / 15 / 30 min, hourly, daily → **APPLY** (crontab)

Weather-style pattern: markers in `index.mu`

```
##WEATHER_START##
##WEATHER_END##
```

Script rewrites the span; schedule every 15 minutes.

### rBrowser

**OPEN RBROWSER** / **NOMADNET CHAT**. Same browser Nodes uses for Nomadnet links. Default HTTP port **5000**.

### Nomadnet Chat

IRC-style room via Nomadnet browser. Address under Nomadnet on Services.

| Command | Role |
|---------|------|
| `/users` | Active users |
| `/stats` | Stats |
| `/time` | Server time |
| `/cmd` | Full list |

Page does not auto-refresh; use **Reload Page**.

Phone (**v1.1.21**): editor textarea fills remaining height.
