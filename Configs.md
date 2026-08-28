[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Configs — Редактор конфигурационных файлов

Вкладка **CONFIGS** позволяет редактировать все конфигурационные файлы шлюза прямо в браузере, без SSH.

### Режим TEXT

Редактор сырого текста конфига. Вкладки:

#### noema_lxmf_bridge

Конфиг MQTT-моста. Основные параметры:

```ini
[mqtt]
host = 192.168.1.100    # IP вашего MQTT брокера
port = 1883
username = mqtt          # логин
password = yourpassword  # пароль
```

После нажатия **SAVE** сервис перезапускается автоматически. Статус подключения отображается в метриках: **MQTT BROKER: OK**.

#### nomadnet

Конфигурация узла Nomadnet: имя, описание, параметры хранения.

#### reticulum

Конфигурация сети Reticulum: интерфейсы, LoRa параметры, TCP соединения.

Пример добавления TCP-интерфейса вручную:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

### Режим RETICULUM FORM

Визуальный редактор конфига Reticulum. Разделён на два раздела:

#### Основные параметры

- `enable_transport` — включить транзит пакетов через шлюз
- `share_instance` — разрешить подключение локальных приложений
- Порты shared instance

#### Интерфейсы (INTERFACES)

Карточки интерфейсов в два столбца. Для каждого доступно редактирование всех параметров.

**Кнопки:**

- **+ ADD INTERFACE** — добавить новый интерфейс с выбором типа
- **DELETE** — пометить интерфейс для удаления (применяется при сохранении)
- **SAVE & RESTART** — сохранить конфиг и перезапустить Reticulum

При добавлении интерфейса доступны все типы, которые поддерживает Reticulum Network Stack:

| Тип | Назначение |
|-----|------------|
| **AutoInterface** | Автообнаружение узлов в локальной сети/WiFi |
| **TCPClientInterface** | Подключение к TCP-серверу (публичный узел) |
| **TCPServerInterface** | Приём входящих TCP-подключений |
| **BackboneInterface** | Высокопроизводительный TCP-интерфейс для магистральных каналов |
| **RNodeInterface** | LoRa-радио через RNode |
| **I2PInterface** | Анонимная сеть I2P |
| **UDPInterface** | Широковещание по UDP |
| **SerialInterface** | Последовательный порт |

### RNS Interfaces — быстрые тумблеры

Справа от редактора — панель **RNS Interfaces**. Это самое заметное отличие от Lite: включать и выключать `enable_transport` и отдельные интерфейсы можно в один клик, не заходя в текстовый редактор и не находя нужную секцию конфига вручную.

- Индикатор-точка показывает состояние (зелёная — включено, серая — выключено)
- Кнопка **On / Off** у каждой карточки переключает интерфейс
- Верхняя карточка **enable_transport** переключает транзит пакетов для всего узла
- Кнопка **↻** обновляет список из актуального конфига

После переключения появляется статус **✓ Saved — restart to apply** — изменение сохранено в конфиг, но применится после перезапуска (кнопка **SAVE & RESTART** выше или **System → Quick Commands → RESTART RNSD**).

### Расположение файлов

```
/etc/noema/bridge.cfg          — конфиг noema_lxmf_bridge
~/.reticulum/config            — конфиг Reticulum
~/.nomadnetwork/config         — конфиг Nomadnet
```

---

## English

# Configs — Configuration file editor

The **CONFIGS** tab lets you edit all the gateway's configuration files right in the browser, no SSH required.

### TEXT mode

Raw config text editor. Tabs:

#### noema_lxmf_bridge

The MQTT bridge config. Main parameters:

```ini
[mqtt]
host = 192.168.1.100    # your MQTT broker's IP
port = 1883
username = mqtt          # login
password = yourpassword  # password
```

After clicking **SAVE**, the service restarts automatically. Connection status is shown in the metrics: **MQTT BROKER: OK**.

#### nomadnet

Nomadnet node configuration: name, description, storage settings.

#### reticulum

Reticulum network configuration: interfaces, LoRa parameters, TCP connections.

Example of adding a TCP interface manually:

```ini
[[Public Node]]
  type = TCPClientInterface
  enabled = yes
  target_host = rmap.world
  target_port = 4242
```

### RETICULUM FORM mode

A visual editor for the Reticulum config. Split into two sections:

#### Core parameters

- `enable_transport` — enable packet transit through the gateway
- `share_instance` — allow local apps to connect
- Shared instance ports

#### Interfaces (INTERFACES)

Interface cards in two columns. Every parameter can be edited for each one.

**Buttons:**

- **+ ADD INTERFACE** — add a new interface, choosing its type
- **DELETE** — mark an interface for deletion (applied on save)
- **SAVE & RESTART** — save the config and restart Reticulum

When adding an interface, every type the Reticulum Network Stack supports is available:

| Type | Purpose |
|------|---------|
| **AutoInterface** | Auto-discovery of nodes on the local network/Wi-Fi |
| **TCPClientInterface** | Connect to a TCP server (a public node) |
| **TCPServerInterface** | Accept incoming TCP connections |
| **BackboneInterface** | High-performance TCP interface for backbone links |
| **RNodeInterface** | LoRa radio via RNode |
| **I2PInterface** | I2P anonymous network |
| **UDPInterface** | UDP broadcast |
| **SerialInterface** | Serial port |

### RNS Interfaces — quick toggles

To the right of the editor is the **RNS Interfaces** panel. This is the most visible difference from Lite: you can flip `enable_transport` and individual interfaces on and off in one click, without opening the text editor or hunting down the right config section by hand.

- The status dot shows the state (green — enabled, gray — disabled)
- Each card's **On / Off** button toggles that interface
- The top **enable_transport** card toggles packet transit for the whole node
- The **↻** button reloads the list from the live config

After toggling, a **✓ Saved — restart to apply** status appears — the change is saved to the config, but takes effect after a restart (the **SAVE & RESTART** button above, or **System → Quick Commands → RESTART RNSD**).

### File locations

```
/etc/noema/bridge.cfg          — noema_lxmf_bridge config
~/.reticulum/config            — Reticulum config
~/.nomadnetwork/config         — Nomadnet config
```
