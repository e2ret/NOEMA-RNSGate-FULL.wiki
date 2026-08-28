[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Addresses — Адреса шлюза

<img width="800" alt="Addresses" src="https://github.com/user-attachments/assets/b1a64165-c43e-4728-9958-5ed091bf67e2" />

Вкладка **ADDRESSES** — все адреса шлюза в одном месте с кнопками копирования.

### Адреса

| Адрес | Описание |
|-------|----------|
| **LXMF Bridge** | Адрес для приёма команд из Reticulum → MQTT. Добавьте в Sideband/CrossTalk как контакт |
| **I2P (b32)** | Адрес шлюза в сети I2P для анонимного соединения с другими шлюзами |
| **Nomadnet Node** | Адрес страницы-визитки в децентрализованной сети Nomadnet |
| **Nomadnet Chat** | Адрес IRC-чата в сети Nomadnet |
| **NOEMA Chat** | LXMF-адрес встроенного P2P чата шлюза. Добавьте в Sideband или CrossTalk |

### Как использовать

#### LXMF Bridge

Скопируйте адрес и добавьте его как контакт в любой LXMF-клиент (Sideband, CrossTalk). Отправляйте команды — шлюз передаст их в MQTT → Home Assistant.

Встроенные команды бота:

| Команда | Описание |
|---------|----------|
| `/ping` | Проверка связи (ответ 🏓 Pong!) |
| `/status` | Статус MQTT подключения |
| `/info` | Информация о шлюзе |
| `/ask <вопрос>` | Спросить локальный AI (офлайн, без интернета) — требует настройки `[llm]` в bridge.cfg, см. [[System]] |
| `/help` | Список команд |

Всё остальное (сообщения без `/`) передаётся в MQTT → Home Assistant как есть.

#### NOEMA Chat

Адрес встроенного чата шлюза. Добавьте в Sideband или CrossTalk для прямого общения с оператором шлюза. В отличие от LXMF Bridge — это личный чат, не бот.

#### I2P (b32)

Передайте этот адрес оператору другого шлюза для установки анонимного Reticulum-туннеля между шлюзами. Настройка — во вкладке [[I2P]].

#### Nomadnet Node / Chat

Откройте адрес через любой Nomadnet-клиент или через встроенный rBrowser.

### Nodes и адреса других узлов

Адреса на этой вкладке — только адреса **вашего** шлюза. Чтобы увидеть адреса и хопы **других** узлов сети, которые шлюз услышал по анонсам, откройте вкладку [[Nodes]].

### Примечание

При выполнении **System → Reset All Identity** все адреса изменятся — устройство получит новые криптографические ключи. Сохраните адреса заранее через [[System#backup--restore|Backup]].

---

## English

# Addresses — Gateway Addresses

<img width="800" alt="Addresses" src="https://github.com/user-attachments/assets/b1a64165-c43e-4728-9958-5ed091bf67e2" />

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
