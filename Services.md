[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Services — Управление сервисами

Вкладка **SERVICES** — главная панель управления. Показывает состояние всех сервисов шлюза в реальном времени.

### Метрики системы

В верхней полосе отображаются ключевые показатели (обновление каждые 10 секунд, либо реже — см. [[System#dashboard-polling-frequency|частота опроса]]):

| Метрика | Описание | Цвет |
|---------|----------|------|
| CPU | Загрузка процессора | 🟢 <60% / 🟠 60–85% / 🔴 >85% |
| RAM | Использование памяти | 🟢 <70% / 🟠 70–85% / 🔴 >85% |
| DISK | Использование диска | 🟢 <75% / 🟠 75–90% / 🔴 >90% |
| TEMP | Температура CPU | 🟢 <50°C / 🟠 50–70°C / 🔴 >70°C |
| MQTT BROKER | Статус подключения к MQTT | OK / ERR |
| LXMF SENT | Отправлено LXMF сообщений | — |
| LXMF RECEIVED | Получено LXMF сообщений | — |

### Сервисы

> ℹ️ **Отличие от Lite:** в Full дашборд держит стек Reticulum (RNS) прямо в своём процессе — отдельного systemd-сервиса `rnsd` нет, поэтому в списке сервисов на этой вкладке он не показывается. Сеть Reticulum при этом работает точно так же: интерфейсы, маршрутизация, топология видны во вкладках [[Monitor]] и [[Nodes]] как обычно.

| Сервис | Описание |
|--------|----------|
| **noema_lxmf_bridge** | Мост LXMF ↔ MQTT. Основной рабочий сервис — внутри него же работает Reticulum-стек |
| **i2pd** | Демон I2P. Анонимная сеть |
| **nomadnet** | Узел Nomadnet. Публикация страниц |
| **rbrowser** | Встроенный браузер Nomadnet |

### Кнопки управления

- **START** — запустить остановленный сервис
- **STOP** — остановить сервис
- **RESTART** — перезапустить сервис
- **RESTART ALL** — перезапустить все сервисы в правильном порядке

### Топология сети

Ниже метрик отображается анимированная схема Reticulum-сети с активными интерфейсами и их состоянием (RNode/LoRa, интернет-узлы по TCP, MQTT, I2P, Nomadnet, rBrowser).

---

## English

# Services — Service management

The **SERVICES** tab is the main control panel. It shows the state of all gateway services in real time.

### System metrics

The top bar shows key metrics (refreshed every 10 seconds, or slower — see [[System#dashboard-polling-frequency|polling frequency]]):

| Metric | Description | Color |
|--------|--------------|-------|
| CPU | CPU load | 🟢 <60% / 🟠 60–85% / 🔴 >85% |
| RAM | Memory usage | 🟢 <70% / 🟠 70–85% / 🔴 >85% |
| DISK | Disk usage | 🟢 <75% / 🟠 75–90% / 🔴 >90% |
| TEMP | CPU temperature | 🟢 <50°C / 🟠 50–70°C / 🔴 >70°C |
| MQTT BROKER | MQTT connection status | OK / ERR |
| LXMF SENT | LXMF messages sent | — |
| LXMF RECEIVED | LXMF messages received | — |

### Services

> ℹ️ **Difference from Lite:** in Full, the dashboard keeps the Reticulum (RNS) stack directly inside its own process — there's no separate `rnsd` systemd service, so it doesn't appear in this list. The Reticulum network itself works exactly the same way: interfaces, routing, and topology are still visible on the [[Monitor]] and [[Nodes]] tabs as usual.

| Service | Description |
|---------|--------------|
| **noema_lxmf_bridge** | LXMF ↔ MQTT bridge. The main working service — the Reticulum stack runs inside it |
| **i2pd** | I2P daemon. Anonymous network |
| **nomadnet** | Nomadnet node. Page publishing |
| **rbrowser** | Built-in Nomadnet browser |

### Control buttons

- **START** — start a stopped service
- **STOP** — stop a service
- **RESTART** — restart a service
- **RESTART ALL** — restart all services in the correct order

### Network topology

Below the metrics is an animated diagram of the Reticulum network showing active interfaces and their state (RNode/LoRa, internet nodes over TCP, MQTT, I2P, Nomadnet, rBrowser).
