[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

---

## Русский

# Chat — Встроенный P2P чат

<img width="800" alt="Chat" src="https://github.com/user-attachments/assets/2da3eea4-7e0c-4515-9404-f2e5f45386a0" />

Вкладка **CHAT** — прямой LXMF-чат шлюза. Позволяет вести переписку с любым LXMF-клиентом (Sideband, CrossTalk, MeshChat) прямо из дашборда.

### Ваш адрес

Отображается внизу левой панели. Совпадает с адресом **NOEMA Chat** во вкладке [[Addresses]]. Передайте его собеседнику для начала переписки.

### Контакты

#### Добавление контакта

1. Вставьте LXMF-адрес в поле **LXMF address...**
2. Нажмите **+**

#### Удаление контакта

Откройте чат с контактом → кнопка **Remove** в правом верхнем углу.

> ⚠️ При удалении контакта история переписки и прикреплённые файлы также удаляются.

#### Переименование контакта

Кнопка **✏** рядом с именем контакта.

### Переписка

- Введите текст в поле **Message...**
- Отправка: **Enter** или кнопка **Send**

#### Прикрепление файлов

- Кнопка **📎** — выбрать файл
- Или перетащите файл в область сообщений (drag & drop)
- Превью прикреплённого файла отображается над полем ввода
- Кнопка **✕** — отменить прикрепление

Можно одновременно отправить файл и текст-подпись.

### Уведомления

При получении нового сообщения:

- **Звук** — воспроизводится всегда, независимо от открытого чата
- **Toast** — всплывающее уведомление внизу экрана
- **Браузерный push** — если разрешён в браузере

#### Настройка звука

В [[System]] → **Chat Settings**:

| Настройка | Описание |
|-----------|----------|
| Notification sound | Выбор звука: Default, Double beep, High tone, Low tone, Bell, Off |
| Volume | Громкость 0–100% |
| ▶ Test | Проверить выбранный звук |

Настройки сохраняются в localStorage браузера.

### Управление историей

В [[System]] → **Chat Settings**:

- **Save limits** — ограничение хранения (количество сообщений, размер файлов)
- **Clean files now** — удалить файлы вложений сверх лимита
- **Clear all history** — полностью очистить историю и файлы всех чатов

Или в открытом чате → **Remove** — удаляет контакт, историю и файлы.

### Мобильная версия

На экранах ≤600px чат работает в режиме одной панели:

- Стартовый экран — список контактов
- Тап по контакту — переход в чат
- Кнопка **‹** — возврат к контактам

### Резервное копирование

История чата, контакты и файлы входят в общий Backup ([[System#backup--restore|Backup & Restore]]). При восстановлении из архива переписка восстанавливается полностью.

---

## English

# Chat — Built-in P2P chat

<img width="800" alt="Chat" src="https://github.com/user-attachments/assets/2da3eea4-7e0c-4515-9404-f2e5f45386a0" />

The **CHAT** tab is the gateway's direct LXMF chat. It lets you message any LXMF client (Sideband, CrossTalk, MeshChat) right from the dashboard.

### Your address

Shown at the bottom of the left panel. Matches the **NOEMA Chat** address in the [[Addresses]] tab. Share it with whoever you want to start chatting with.

### Contacts

#### Adding a contact

1. Paste the LXMF address into the **LXMF address...** field
2. Click **+**

#### Removing a contact

Open the chat with the contact → click **Remove** in the top-right corner.

> ⚠️ Removing a contact also deletes the chat history and attached files.

#### Renaming a contact

The **✏** button next to the contact's name.

### Messaging

- Type text into the **Message...** field
- Send with **Enter** or the **Send** button

#### Attaching files

- **📎** button — pick a file
- Or drag & drop a file into the messages area
- A preview of the attached file appears above the input field
- **✕** button — cancel the attachment

You can send a file and a text caption at the same time.

### Notifications

When a new message arrives:

- **Sound** — always plays, regardless of which chat is open
- **Toast** — a pop-up notification at the bottom of the screen
- **Browser push** — if allowed in the browser

#### Sound settings

In [[System]] → **Chat Settings**:

| Setting | Description |
|---------|-------------|
| Notification sound | Choose a sound: Default, Double beep, High tone, Low tone, Bell, Off |
| Volume | Volume 0–100% |
| ▶ Test | Preview the selected sound |

Settings are saved in the browser's localStorage.

### History management

In [[System]] → **Chat Settings**:

- **Save limits** — set storage limits (message count, file size)
- **Clean files now** — delete attachment files over the limit
- **Clear all history** — completely clear history and files for all chats

Or, in an open chat → **Remove** — deletes the contact, history, and files.

### Mobile version

On screens ≤600px, chat runs in a single-pane mode:

- Starting screen — contact list
- Tap a contact — go to chat
- **‹** button — back to contacts

### Backup

Chat history, contacts, and files are part of the general Backup ([[System#backup--restore|Backup & Restore]]). Restoring from an archive fully restores the conversation history.
