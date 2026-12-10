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

History, contacts, and files ride in [[Backup & Restore|12 System#backup--restore]].
