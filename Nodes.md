[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Nodes — Радар видимых узлов

Вкладка **NODES** — это функция, которой нет в Lite. Шлюз пассивно слушает анонсы (announces) в сети Reticulum и запоминает все узлы, которые когда-либо услышал — независимо от того, есть ли у вас с ними переписка. Вкладка показывает эти узлы на радаре по количеству хопов и в виде таблицы.

### Радар (NETWORK MAP)

Круговая диаграмма слева: ваш шлюз — точка в центре, каждое кольцо дальше — на один хоп (переход через ретранслятор) дальше по сети Reticulum. Кольца подписаны от 0 (в центре, узлы в прямой видимости) до 6 (всё, что дальше 5 хопов или расстояние неизвестно, попадает во внешнее кольцо).

Каждая точка на радаре — один узел. Цвет соответствует типу узла (см. таблицу ниже). Наведите курсор на точку, чтобы увидеть всплывающую подсказку: тип, имя (или начало адреса) и число хопов.

### Таблица узлов

Справа — список всех узнанных узлов:

| Колонка | Описание |
|---------|----------|
| **Type** | Тип узла — цветной бейдж, см. ниже |
| **Address** | Адрес узла (hex-хэш). Для Nomadnet-узлов — кликабельная ссылка, открывающая страницу узла во встроенном rBrowser. Для остальных типов — клик копирует полный адрес в буфер обмена |
| **Name** | Отображаемое имя узла, если оно было в анонсе |
| **Hops** | Количество хопов до узла на момент последнего анонса |
| **Last seen** | Когда узел последний раз анонсировал себя (относительное время) |

### Типы узлов

| Тип | Что означает |
|-----|--------------|
| **LXMF** | Узел с LXMF-адресом — человек или бот, доступный для личных сообщений (аналог того, что видно в Sideband/CrossTalk) |
| **Nomadnet** | Узел Nomadnet, публикующий Micron-страницы — аналог веб-сайта в сети |
| **PropNode** | Узел-пропагатор LXMF (propagation node) — ретранслятор, который хранит и пересылает LXMF-сообщения для офлайн-получателей |
| **RNS** | Прочие узлы Reticulum, не подпадающие под перечисленные типы |

### Фильтры

Кнопки над радаром (**All / LXMF / Nomadnet / PropNode / RNS**) фильтруют только таблицу справа — радар всегда показывает полную картину по всем узлам, чтобы не терять общий обзор сети.

### Управление

- **REFRESH** — обновить список из последних полученных анонсов
- **🗑 Clear** — полностью очистить накопленный список узнанных узлов (начать отслеживание заново)

### Как это использовать

- Быстро понять, насколько шлюз "видит" сеть Reticulum — сколько узлов рядом (0–1 хоп) и сколько доступно только через ретрансляторы
- Найти адрес интересующего Nomadnet-узла без ручного поиска — сразу открыть его в rBrowser кликом
- Проверить, виден ли ваш собственный шлюз другим узлам — если после перезапуска сервисов список подолгу пуст, возможно нет пути в сеть (см. [[Monitor]] и [[System#устранение-неполадок|Устранение неполадок]])
- Оценить плотность PropNode-узлов рядом — от этого зависит, насколько надёжно будут доставляться LXMF-сообщения офлайн-получателям

> ℹ️ Список узлов строится только из пассивно услышанных анонсов — шлюз никого не опрашивает активно. Если узел давно не анонсировал себя, он остаётся в таблице со старым значением **Last seen**, пока вы не нажмёте **Clear**.

---

## English

# Nodes — Radar of visible nodes

The **NODES** tab is a feature that doesn't exist in Lite. The gateway passively listens to announces on the Reticulum network and remembers every node it has ever heard — whether or not you've exchanged any messages with it. This tab shows those nodes on a radar by hop distance and as a table.

### Radar (NETWORK MAP)

The circular diagram on the left: your gateway is the dot at the center, and each ring further out is one more hop (relay hop) away on the Reticulum network. Rings are labeled from 0 (center, directly reachable nodes) to 6 (anything more than 5 hops away, or with an unknown distance, is bucketed into the outer ring).

Each dot on the radar is one node. Its color matches the node type (see the table below). Hover over a dot to see a tooltip: type, name (or the start of the address), and hop count.

### Node table

On the right, a list of every node seen so far:

| Column | Description |
|--------|--------------|
| **Type** | The node's type — a colored badge, see below |
| **Address** | The node's address (hex hash). For Nomadnet nodes, it's a clickable link that opens the node's page in the built-in rBrowser. For other types, clicking copies the full address to the clipboard |
| **Name** | The node's display name, if one was present in the announce |
| **Hops** | Hop count to the node as of its last announce |
| **Last seen** | When the node last announced itself (relative time) |

### Node types

| Type | Meaning |
|------|---------|
| **LXMF** | A node with an LXMF address — a person or bot reachable for direct messages (the same kind of thing you'd see in Sideband/CrossTalk) |
| **Nomadnet** | A Nomadnet node publishing Micron pages — the network's equivalent of a website |
| **PropNode** | An LXMF propagation node — a relay that stores and forwards LXMF messages for offline recipients |
| **RNS** | Other Reticulum nodes that don't fall into the categories above |

### Filters

The buttons above the radar (**All / LXMF / Nomadnet / PropNode / RNS**) only filter the table on the right — the radar always shows the full picture across all node types, so you don't lose the overview.

### Controls

- **REFRESH** — reload the list from the latest received announces
- **🗑 Clear** — wipe the accumulated list of known nodes entirely (start tracking from scratch)

### How to use it

- Get a quick sense of how much of the Reticulum network the gateway can "see" — how many nodes are close (0–1 hop) versus reachable only through relays
- Find a Nomadnet node's address without hunting for it manually — open it in rBrowser with one click
- Check whether your own gateway is visible to others — if the list stays empty long after restarting services, there may be no path into the network (see [[Monitor]] and [[System#troubleshooting|Troubleshooting]])
- Gauge how many PropNode relays are nearby — that affects how reliably LXMF messages get delivered to recipients who are offline

> ℹ️ The node list is built only from passively heard announces — the gateway never actively polls anyone. If a node hasn't announced itself in a while, it stays in the table with a stale **Last seen** value until you click **Clear**.
