[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# NOEMA RNSGate Full — Документация

NOEMA RNSGate Full — расширенная версия шлюза, объединяющего децентрализованные технологии связи в одном устройстве с удобным веб-интерфейсом управления. Полная версия добавляет к базовому набору Lite сетевой радар (вкладка **Nodes**), расширенную RF-диагностику LoRa, встроенный веб-терминал и более гибкую настройку интерфейсов Reticulum без перезаписи конфига вручную.

### Навигация

| Страница | Описание |
|----------|----------|
| [[Services]] | Управление сервисами |
| [[Addresses]] | Все адреса шлюза |
| [[RNode]] | Телеметрия LoRa, RF-активность, помехи |
| [[Nodes]] | Радар видимых узлов Reticulum-сети |
| [[I2P]] | Анонимная сеть |
| [[Nomadnet]] | Страницы и скрипты |
| [[Monitor]] | Мониторинг LXMF и интерфейсов |
| [[Logs]] | Журналы сервисов и встроенный терминал |
| [[Chat]] | Встроенный P2P чат |
| [[Configs]] | Редактор конфигурационных файлов |
| [[System]] | Резервное копирование, обновления, сброс |

### Чем Full отличается от Lite

| Возможность | Lite | Full |
|--------------|------|------|
| Вкладка **Nodes** — радар видимых узлов сети (LXMF/Nomadnet/PropNode/RNS) по количеству хопов | — | ✅ |
| Несколько подключённых RNode одновременно (переключение вкладками) | одна плата | ✅ несколько |
| RF Activity — лог принятых LoRa-пакетов (RSSI/SNR построчно) | — | ✅ |
| Interference Events — автодетект помех по росту уровня шума | — | ✅ |
| Доп. графики RNode: Ch. Load, Rate, TX bps, Battery, CPU Temp (для плат, которые их отдают) | базовые графики | ✅ расширенные |
| Быстрые тумблеры включения/выключения интерфейсов в Configs без правки текста | — | ✅ |
| Встроенный веб-терминал (полноценный shell в браузере) на вкладке Logs | — | ✅ |
| Настройка частоты опроса дашборда (Fast/Normal/Slow) для слабого железа | — | ✅ |
| Демон `rnsd` как отдельный systemd-сервис | ✅ отдельный сервис | Reticulum работает внутри процесса dashboard — отдельного сервиса `rnsd` нет |

### Home Assistant интеграция

Для мониторинга шлюза прямо из Home Assistant доступна отдельная интеграция с Lovelace карточкой:

**[→ NOEMA RNSGate HA Integration](https://github.com/e2ret/NOEMA-RNSGate-HA)**

Что даёт интеграция:

- Метрики CPU, RAM, диск, температура в HA
- Статус всех сервисов шлюза
- Кнопки перезапуска сервисов
- Адреса LXMF Bridge, I2P, Nomadnet как сенсоры
- Автоматическая Lovelace карточка

### Важно

> ⚠️ Устройство предназначено для технически подготовленных пользователей. Необходимо понимание основ: Linux, TCP/IP, MQTT, базовое администрирование. Проект распространяется как есть, без гарантий работоспособности.

> ⚠️ Full добавляет полноценный веб-терминал с root-доступом к устройству прямо из браузера дашборда (см. [[Logs]]). Это удобно для диагностики, но повышает требования к тому, чтобы дашборд не был открыт в интернет без защиты — подробности в [[Logs#встроенный-терминал|Logs → Встроенный терминал]].

### Обсуждение

[→ Telegram канал](https://t.me/reticulum_belgorod/70)

---

## English

# NOEMA RNSGate Full — Documentation

NOEMA RNSGate Full is the extended edition of the gateway that combines decentralized communication technologies in a single device with an easy-to-use web management interface. On top of everything in Lite, Full adds a network radar (the **Nodes** tab), deeper LoRa RF diagnostics, a built-in web terminal, and more flexible Reticulum interface control without hand-editing the config.

### Navigation

| Page | Description |
|------|--------------|
| [[Services]] | Service management |
| [[Addresses]] | All gateway addresses |
| [[RNode]] | LoRa telemetry, RF activity, interference |
| [[Nodes]] | Radar of visible Reticulum network nodes |
| [[I2P]] | Anonymous network |
| [[Nomadnet]] | Pages and scripts |
| [[Monitor]] | LXMF and interface monitoring |
| [[Logs]] | Service logs and the built-in terminal |
| [[Chat]] | Built-in P2P chat |
| [[Configs]] | Configuration file editor |
| [[System]] | Backup, updates, reset |

### How Full differs from Lite

| Feature | Lite | Full |
|---------|------|------|
| **Nodes** tab — radar of visible network nodes (LXMF/Nomadnet/PropNode/RNS) by hop count | — | ✅ |
| Multiple RNode devices connected at once (switch via tabs) | one board | ✅ several |
| RF Activity — log of received LoRa packets (RSSI/SNR per line) | — | ✅ |
| Interference Events — automatic detection when the noise floor rises | — | ✅ |
| Extra RNode charts: Ch. Load, Rate, TX bps, Battery, CPU Temp (for boards that report them) | basic charts only | ✅ extended |
| One-click enable/disable toggles for interfaces in Configs, no text editing | — | ✅ |
| Built-in web terminal (a real shell in the browser) on the Logs tab | — | ✅ |
| Dashboard polling frequency setting (Fast/Normal/Slow) for weak hardware | — | ✅ |
| `rnsd` as a separate systemd service | ✅ separate service | Reticulum runs inside the dashboard process — there's no separate `rnsd` service |

### Home Assistant integration

A separate integration with a Lovelace card is available for monitoring the gateway directly from Home Assistant:

**[→ NOEMA RNSGate HA Integration](https://github.com/e2ret/NOEMA-RNSGate-HA)**

What the integration provides:

- CPU, RAM, disk, and temperature metrics in HA
- Status of all gateway services
- Service restart buttons
- LXMF Bridge, I2P, and Nomadnet addresses as sensors
- Automatic Lovelace card

### Important

> ⚠️ This device is intended for technically capable users. Basic knowledge is required: Linux, TCP/IP, MQTT, general system administration. The project is distributed as-is, with no guarantee of functionality.

> ⚠️ Full adds a full web terminal with root access to the device right from the dashboard's browser tab (see [[Logs]]). Great for diagnostics, but it raises the stakes of leaving the dashboard exposed to the internet unprotected — see [[Logs#built-in-terminal|Logs → Built-in terminal]].

### Discussion

[→ Telegram channel](https://t.me/reticulum_belgorod/70)
