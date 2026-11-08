# Nomadnet — Pages and scripts

<!--<img width="800" alt="nomadnet" src="https://github.com/user-attachments/assets/de35aa03-8c9d-4559-97b1-c34a4950ab30" />-->


Nomadnet is a decentralized information network built on top of Reticulum. Think of it as the web without servers or DNS. Pages are written in **Micron** markup and addressed by the node's hash:

```
5f3d0144348220d7da85331e1e512cfe:/page/index.mu
```

### Node name

Every Nomadnet node can have a display name — visible to other nodes on the network in the announce stream, instead of a bare hex address (and it's what shows up in the node table on the [[02 Nodes|Nodes]] tab too). If you run several gateways (say, one at home and one at a cabin), give each a distinct name so you can tell them apart.

Set it right in this tab: the **Node name** field above the page list. Enter a name → click **Save** → the nomadnet service restarts and announces the new name on the network.

During installation (`install.sh`), a node name is also requested — it defaults to `NOEMA RNSGate (hostname)`, where the hostname comes from the device itself, so different gateways won't end up with the same name even without manual configuration.

### PAGES — Page editor

The gateway automatically publishes an info page. Its address is shown on the [[01 Services#services-and-addresses|Services]] page, under the Nomadnet service.

#### Editing

1. Select a file from the tabs (index.mu, nomadnet.mu, or ones you've created)
2. Edit the content in the editor
3. Click **SAVE** — the page is saved and nomadnet restarts

To create a new page: click **+ NEW**, enter a filename (no extension).

#### MICRON COMPOSER

A built-in visual Micron markup editor is available right in the tab.

#### Micron format

```
`c`Centered heading
`b`Bold text
`i`Italic
`l`List
>[link to a page]
```

#### Executable pages (.mu scripts)

Some `.mu` files aren't static text — they're **executable Python scripts** that generate Micron markup on the fly (for example `nomadnet.mu` from the built-in ChatRoom IRC chat). Nomadnet tells these apart by their execute permission (`chmod +x`) — if the `x` bit is missing, the client is served the raw file content instead of the script's output, so you see the source code instead of the page.

If you edit such a file **through the dashboard** (this tab), permissions are usually preserved automatically. But if you edit the file **manually over SSH/SFTP**, make sure to reapply the execute bit after saving:

```bash
chmod +x ~/.nomadnetwork/storage/pages/nomadnet.mu
```

Check permissions for all pages:

```bash
ls -la ~/.nomadnetwork/storage/pages/*.mu
```

Executable scripts should show `-rwxr-xr-x`, not `-rw-r--r--`.

> ⚠️ If a page suddenly shows raw Python code instead of a chat/interface after editing, 99% of the time the cause is a lost `chmod +x`.

### SCRIPTS — Automation

Python scripts are stored in `/root/NOEMA-RNSGate-Lite/scripts/` and managed from this tab.

#### Creating a script

1. Click **+ NEW**
2. Enter a name (no extension)
3. Write the code in the editor
4. Click **SAVE**

#### Running manually

Click **RUN** — the script's output appears below the editor.

#### Scheduled auto-run

In the **Schedule** block, choose an interval: every 5 / 15 / 30 minutes, hourly, daily. Click **APPLY** — the script gets added to crontab.

#### Example: weather update

A script fetches data and writes it into a Nomadnet page. In index.mu, add markers:

```
##WEATHER_START##
##WEATHER_END##
```

The script replaces the content between the markers with current data. Set the schedule to every 15 minutes.

### rBrowser

A built-in Nomadnet browser for viewing other nodes' pages. The same rBrowser is what the [[02 Nodes|Nodes]] tab uses to jump straight to a discovered Nomadnet node's page.

- **OPEN RBROWSER** button — opens the browser
- **NOMADNET CHAT** button — opens the IRC chat in rBrowser

### Nomadnet Chat

An IRC-like chat available to all Reticulum network users via the Nomadnet browser.

Chat address: on the [[01 Services#services-and-addresses|Services]] page, under the Nomadnet service

Chat commands:

| Command | Description |
|---------|-------------|
| `/users` | List of active users |
| `/stats` | Message statistics |
| `/time` | Server time |
| `/cmd` | Full command list |

> The page doesn't refresh automatically — click **Reload Page** to see new messages.
