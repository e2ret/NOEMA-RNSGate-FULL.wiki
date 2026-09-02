# Addresses — Gateway Addresses

<img width="800" alt="adresses" src="https://github.com/user-attachments/assets/f6a0b98f-8fc1-4c93-b45e-5287da01ce27" />


The **ADDRESSES** tab — all gateway addresses in one place with copy buttons.

### Addresses

| Address | Description |
|---------|--------------|
| **LXMF Bridge** | Address for receiving commands from Reticulum → MQTT. Add it to Sideband/CrossTalk as a contact |
| **I2P (b32)** | The gateway's I2P network address for anonymous connections to other gateways |
| **Nomadnet Node** | Address of the gateway's info page on the decentralized Nomadnet network |
| **Nomadnet Chat** | Address of the IRC-style chat on the Nomadnet network |
| **NOEMA Chat** | LXMF address of the gateway's built-in P2P chat. Add it to Sideband or CrossTalk |

### How to use

#### LXMF Bridge

Copy the address and add it as a contact in any LXMF client (Sideband, CrossTalk). Send commands — the gateway will forward them to MQTT → Home Assistant.

Built-in bot commands:

| Command | Description |
|---------|-------------|
| `/ping` | Connectivity check (replies 🏓 Pong!) |
| `/status` | MQTT connection status |
| `/info` | Gateway info |
| `/ask <question>` | Ask the local AI (offline, no internet) — requires `[llm]` config in bridge.cfg, see [[System]] |
| `/help` | List of commands |

Anything else (messages without `/`) gets forwarded to MQTT → Home Assistant as-is.

#### NOEMA Chat

The gateway's built-in chat address. Add it to Sideband or CrossTalk to talk directly with the gateway operator. Unlike LXMF Bridge, this is a personal chat, not a bot.

#### I2P (b32)

Share this address with the operator of another gateway to set up an anonymous Reticulum tunnel between gateways. Setup is done in the [[I2P]] tab.

#### Nomadnet Node / Chat

Open the address in any Nomadnet client or the built-in rBrowser.

### Nodes and other gateways' addresses

The addresses on this tab are **your own** gateway's only. To see the addresses and hop counts of **other** nodes the gateway has heard via announces, open the [[Nodes]] tab.

### Note

Running **System → Reset All Identity** changes all of these addresses — the device gets new cryptographic keys. Save your addresses beforehand via [[System#backup--restore|Backup]].
