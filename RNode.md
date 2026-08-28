[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# RNode — LoRa интерфейс

Вкладка **RNODE** отображает телеметрию подключённого LoRa-устройства (RNode) и позволяет настроить параметры радиоканала. Full умеет работать одновременно с **несколькими RNode** и добавляет расширенную RF-диагностику, которой нет в Lite: лог сырых пакетов, автодетект помех и дополнительные графики.

### Несколько RNode

Если к шлюзу подключено больше одной платы RNode (или несколько сконфигурировано в [[Configs]]), над телеметрией появляются вкладки — по одной на каждый `RNodeInterface`. Точка рядом с именем показывает статус (🟢 online / 🔴 offline). Клик по вкладке переключает все графики и метрики ниже на выбранное устройство.

### Телеметрия

| Показатель | Описание |
|------------|----------|
| **Airtime** | Процент занятости канала передачей |
| **Noise Floor** | Уровень шума в дБм. Чем ниже — тем лучше позиция антенны |
| **RSSI** | Уровень принятого сигнала |
| **SNR** | Отношение сигнал/шум |
| **Mode** | Режим работы RNode |
| **CPU Temp** | Температура чипа платы (если плата её отдаёт, например Heltec ESP32) |
| **Battery** | Заряд встроенного аккумулятора, с иконкой 🔌 при зарядке (если плата его отдаёт) |

Графики обновляются каждые 10 секунд (либо реже — см. [[System#dashboard-polling-frequency|частота опроса]]). Клик по заголовку любого графика (Airtime, Noise, RSSI, SNR) открывает всплывающую подсказку с объяснением метрики:

- **Airtime % (15с)** — занятость канала за последние 15 секунд. Один пакет LoRa SF9/BW125кГц занимает ≈0.5–1 сек, то есть отображается как ≈3–7% airtime. Высокий airtime = канал загружен, больше коллизий.
- **Noise Floor (dBm)** — фоновый шум, измеряется постоянно, даже без пакетов. −100…−112 dBm — очень чистый канал. Рост шума (например −90 dBm) означает помехи от других устройств.
- **RSSI (dBm)** — мощность последнего принятого пакета. −20 dBm — очень близко, −60 dBm — хороший сигнал, −90 dBm — слабый, −120 dBm — едва декодируется. Измеряется только при приёме пакета.
- **SNR (dB)** — насколько сигнал сильнее шума. +10 dB — отлично, 0 dB — сигнал равен шуму, −10 dB — сигнал ниже шума, но LoRa всё равно способен его декодировать благодаря расширенному спектру.

#### Дополнительные графики

Если RNode-плата отдаёт соответствующие данные, ниже основных четырёх графиков появляются ещё:

| График | Описание |
|--------|----------|
| **Ch. Load %** | Загрузка канала — с учётом чужих передач, не только своих |
| **Rate** | Текущая скорость передачи данных (bps/kbps) |
| **TX bps** | Текущая скорость исходящего трафика; поверх графика — суммарный объём переданных байт с начала наблюдения |

### RF Activity (LoRa) — лог сырых пакетов

Отдельная панель рядом с телеметрией показывает построчный журнал каждого принятого LoRa-пакета: время, интерфейс, полоска уровня сигнала, RSSI и SNR. Отдельными строками отмечаются изменения уровня шума (Noise).

- **↻** — обновить лог вручную
- **Clear** — очистить журнал (счётчик пакетов сбрасывается)

Полезно, чтобы увидеть живьём, слышит ли RNode вообще какие-то пакеты, и с каким качеством — быстрее, чем ждать построения графиков.

### Interference Events — события помех

Событие помехи фиксируется автоматически, когда уровень шума поднимается более чем на 3 dB выше скользящего базового уровня (среднее за последние ~6 измерений, то есть примерно за минуту). Для каждого события показаны: время, интерфейс, текущий шум, дельта относительно базового уровня и сам базовый уровень.

Типичные причины помех: передатчики на той же частоте, промышленное оборудование, WiFi на соседних полосах, грозовые разряды.

- Клик по заголовку **⚡ Interference Events** открывает пояснение к метрике
- **Clear** — очистить журнал событий

### Подключение RNode по USB

RNode подключается к шлюзу по USB. Для определения порта используйте **System → Quick Commands → PORTS** или через SSH:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Подключение RNode по WiFi

Поддерживаемые платы: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3).

> ⚠️ Heltec v2 поддерживает только USB — WiFi в прошивке RNode недоступен.

Настройка WiFi режима:

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid ИМЯ_СЕТИ --psk ПАРОЛЬ
```

После настройки отключите USB и подключите питание от зарядника. RNode подключится к WiFi. Найдите его IP в списке клиентов роутера.

В конфиге Reticulum ([[Configs]]) добавьте интерфейс:

```ini
[[RNode-WiFi]]
  type = RNodeInterface
  enabled = yes
  port = tcp://IP_RNODE
  frequency = 869525000
  bandwidth = 125000
  txpower = 17
  spreadingfactor = 9
  codingrate = 8
```

Чтобы подключить сразу несколько RNode (например, USB-плату дома и WiFi-плату на удалённой точке), добавьте в конфиг несколько секций `RNodeInterface` с разными именами — каждая появится отдельной вкладкой на этой странице.

> ⚠️ WiFi сеть должна быть 2.4 ГГц. ESP32 не поддерживает 5 ГГц.

### Параметры LoRa

#### Frequency (частота)

В России для нелицензируемого использования: **433 МГц** и **868–869 МГц**.

Рекомендуемое значение для 868 МГц: `869525000` (центр диапазона).

#### Bandwidth (полоса пропускания)

| Значение | Дальность | Скорость |
|----------|-----------|----------|
| 125000 | максимальная | низкая |
| 250000 | средняя | средняя |
| 500000 | минимальная | высокая |

#### Spreading Factor (SF 7–12)

| SF | Дальность | Скорость |
|----|-----------|----------|
| 7 | минимальная | максимальная |
| 9 | баланс | баланс |
| 12 | максимальная | минимальная |

#### TX Power (мощность, дБм)

Максимум зависит от чипа и местного законодательства. Для SX1262 обычно 17–22 дБм.

### Диагностика по телеметрии

- **Высокий Noise Floor** (>-90 дБм) — помехи, попробуйте сменить частоту или переместить антенну. Проверьте панель **Interference Events** — не растёт ли шум постоянно
- **Высокий Airtime** (>50%) — канал перегружен, рассмотрите смену частоты
- **RSSI < -120 дБм** — слабый сигнал, нужна антенна с лучшим усилением или позицией
- **RF Activity пуст, хотя передатчик рядом работает** — проверьте частоту/bandwidth/SF на совпадение с другой стороной, физическое подключение антенны

---

## English

# RNode — LoRa interface

The **RNODE** tab shows telemetry from the connected LoRa device (RNode) and lets you configure the radio channel parameters. Full can run **multiple RNode devices** at once and adds deeper RF diagnostics that aren't in Lite: a raw packet log, automatic interference detection, and extra charts.

### Multiple RNodes

If more than one RNode board is connected to the gateway (or several are configured in [[Configs]]), tabs appear above the telemetry — one per `RNodeInterface`. The dot next to the name shows its status (🟢 online / 🔴 offline). Clicking a tab switches all charts and metrics below to that device.

### Telemetry

| Metric | Description |
|--------|--------------|
| **Airtime** | Percentage of channel time occupied by transmission |
| **Noise Floor** | Noise level in dBm. Lower is better for antenna positioning |
| **RSSI** | Received signal strength |
| **SNR** | Signal-to-noise ratio |
| **Mode** | RNode operating mode |
| **CPU Temp** | Chip temperature (if the board reports it, e.g. Heltec ESP32) |
| **Battery** | Built-in battery charge, with a 🔌 icon while charging (if the board reports it) |

Charts refresh every 10 seconds (or slower — see [[System#dashboard-polling-frequency|polling frequency]]). Clicking any chart's title (Airtime, Noise, RSSI, SNR) opens a popup explaining the metric:

- **Airtime % (15s)** — channel occupancy over the last 15 seconds. A LoRa packet at SF9/BW125kHz takes about 0.5–1 second, so a single packet shows up as roughly 3–7% airtime. High airtime means the channel is busy — more collisions.
- **Noise Floor (dBm)** — background noise, measured constantly, even without packets. −100 to −112 dBm is a very clean channel. Rising noise (e.g. −90 dBm) means interference from other devices.
- **RSSI (dBm)** — the power of the last received packet. −20 dBm — very close, −60 dBm — good signal, −90 dBm — weak, −120 dBm — barely decodable. Measured only when a packet is received.
- **SNR (dB)** — how much stronger the signal is than the noise. +10 dB — excellent, 0 dB — signal equals noise, −10 dB — signal is below noise, but LoRa's spread spectrum can still decode it.

#### Extra charts

If the RNode board reports the relevant data, three more charts appear below the main four:

| Chart | Description |
|-------|--------------|
| **Ch. Load %** | Channel load — including other traffic, not just your own |
| **Rate** | Current data transfer rate (bps/kbps) |
| **TX bps** | Current outgoing traffic rate; the overlay also shows total bytes transmitted since observation began |

### RF Activity (LoRa) — raw packet log

A separate panel next to the telemetry shows a line-by-line log of every received LoRa packet: time, interface, a signal-strength bar, RSSI, and SNR. Noise floor changes are logged as separate lines.

- **↻** — manually refresh the log
- **Clear** — clear the log (resets the packet counter)

Useful for seeing live whether the RNode is hearing anything at all, and how well — faster than waiting for the charts to build up.

### Interference Events

An interference event is logged automatically when the noise floor rises more than 3 dB above the rolling baseline (the average of the last ~6 samples, roughly one minute). Each event shows: time, interface, current noise, the delta above baseline, and the baseline itself.

Common causes: nearby transmitters on the same frequency, industrial equipment, Wi-Fi on adjacent bands, lightning.

- Clicking the **⚡ Interference Events** title opens an explanation of the metric
- **Clear** — clear the event log

### Connecting RNode via USB

RNode connects to the gateway via USB. To find the port, use **System → Quick Commands → PORTS** or over SSH:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Connecting RNode via Wi-Fi

Supported boards: **Heltec LoRa32 v3**, **Heltec LoRa32 v4** (ESP32-S3).

> ⚠️ Heltec v2 only supports USB — Wi-Fi isn't available in the RNode firmware for it.

Wi-Fi mode setup:

```bash
rnodeconf /dev/ttyACM0 -N
rnodeconf /dev/ttyACM0 --wifi sta --ssid NETWORK_NAME --psk PASSWORD
```

After setup, disconnect USB and power it from a charger. RNode will connect to Wi-Fi. Find its IP in your router's client list.

In the Reticulum config ([[Configs]]), add the interface:

```ini
[[RNode-WiFi]]
  type = RNodeInterface
  enabled = yes
  port = tcp://RNODE_IP
  frequency = 869525000
  bandwidth = 125000
  txpower = 17
  spreadingfactor = 9
  codingrate = 8
```

To connect several RNodes at once (say, a USB board at home and a Wi-Fi board at a remote spot), add several `RNodeInterface` sections to the config with different names — each will show up as its own tab on this page.

> ⚠️ The Wi-Fi network must be 2.4 GHz. ESP32 doesn't support 5 GHz.

### LoRa parameters

#### Frequency

In Russia, license-free bands are **433 MHz** and **868–869 MHz**.

Recommended value for 868 MHz: `869525000` (band center).

#### Bandwidth

| Value | Range | Speed |
|-------|-------|-------|
| 125000 | maximum | low |
| 250000 | medium | medium |
| 500000 | minimum | high |

#### Spreading Factor (SF 7–12)

| SF | Range | Speed |
|----|-------|-------|
| 7 | minimum | maximum |
| 9 | balanced | balanced |
| 12 | maximum | minimum |

#### TX Power (dBm)

Maximum depends on the chip and local regulations. For SX1262, typically 17–22 dBm.

### Diagnosing from telemetry

- **High Noise Floor** (>-90 dBm) — interference; try changing frequency or repositioning the antenna. Check the **Interference Events** panel to see if noise is climbing steadily
- **High Airtime** (>50%) — channel is congested, consider changing frequency
- **RSSI < -120 dBm** — weak signal, needs an antenna with better gain or positioning
- **RF Activity is empty even though a transmitter nearby is active** — check that frequency/bandwidth/SF match the other side, and check the antenna's physical connection
