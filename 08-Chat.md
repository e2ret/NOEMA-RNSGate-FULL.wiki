# Chat: built-in LXMF chat

Dashboard LXMF chat with other LXMF clients (Sideband, CrossTalk, MeshChat, and similar).

### Your address

Bottom of the left panel; same **NOEMA Chat** address as on [[Services|01 Services#services-and-addresses]].

### Display name

**My name…** at the bottom of contacts: name other clients show for this gateway. Enter / ✓. Applies after the next dashboard restart.

### Contacts

1. Paste LXMF address → **+**
2. **Remove** in an open chat deletes contact, history, and files
3. **✏** renames the contact

### Messaging

Text in **Message…**; Enter or **Send**.

Attachments: 📎 or drag-drop; preview above the field; ✕ cancels. Text + file in one send is allowed.

### RF on incoming bubbles (v1.1.28)

When a message arrives over an RNode, the bubble can show **RSSI (dBm)**, **SNR (dB)**, and **hops**. Values come from the radio at receive time. Older history without those fields stays blank. TCP/I2P-only arrivals usually omit RSSI/SNR.

### Notifications

On new message:

- **Browser WebAudio** beep (if the panel is open and sound ≠ Off)
- **Phone speaker** beep on the device itself (**v1.1.28**), even if the browser tab is closed (PulseAudio/`paplay` as user `phablet` on Ubuntu Touch builds). **Noema RNS Phone** (1.2.3) plays the same beep on the Android speaker when the in-app panel is closed
- Toast at the bottom of the page
- Browser push, if permitted
- Unread badge on Chat in the nav

#### Sound settings (v1.1.28)

Under [[System|12 System]] → **System** (not Chat Settings):

| Setting | Values |
|---------|--------|
| Notification sound | Default, Double beep, High, Low, Bell, Off |
| Volume | 0-100% |
| Test | Plays browser beep and phone speaker |

Stored on the gateway (`~/.config/noema/sound.json` on the phone path). The old Chat Settings / localStorage sound controls are removed.

### History

[[System|12 System]] → **Chat Settings**: max messages, max attachment MB, **Save limits**, **Clean files now**, **Clear all history**. Or **Remove** in a chat.

### Mobile

≤600 px: contact list first; tap opens chat; **‹** returns. **v1.1.21** full-height layout keeps compose usable. **v1.1.20** pins compose when the contact list is long.

### Backup

History, contacts, room state, and files ride in [[Backup & Restore|12 System#backup--restore]].

### Common Room & LXMF Group Hub (v1.2.5)

The **Common** room at the top of the contact list works both between NOEMA gateways and as a Group Hub for standard LXMF clients (**Sideband**, **Columba**, **MeshChat**, **NomadNet**):

- `/join [nick]` — join the room, set nickname, and receive the last 5 messages
- `/leave` — leave the room
- `/who` — list current members
- `/history` — last 10 messages

Deliveries fan out in parallel per member so an offline peer does not delay online members. Click **⚙** on the room card (or header) to manage members, rename the room, or toggle **Group Hub mode**. Telegram notifications for the room can be toggled separately via **Room messages** (`notify_room`).

### Echo / Signal bot (v1.2.5)

Enable **Echo /ping** in Chat Settings (`~/dashboard/chat_echo.json`) to auto-reply to `/ping` or `/signal` with `PONG · Via: <iface> · Hops: <n> · RSSI: <dBm> · SNR: <dB>` (omitting RSSI/SNR for non-LoRa links).
