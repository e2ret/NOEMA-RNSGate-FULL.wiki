# Chat — Built-in P2P chat

<!--<img width="800" alt="chat" src="https://github.com/user-attachments/assets/95e2dce3-4cd9-482e-b624-ec65a231a186" />-->


The **CHAT** tab is the gateway's direct LXMF chat. It lets you message any LXMF client (Sideband, CrossTalk, MeshChat) right from the dashboard.

### Your address

Shown at the bottom of the left panel. Matches the **NOEMA Chat** address on the [[Services|01 Services#services-and-addresses]] page. Share it with whoever you want to start chatting with.

### Display name

The **My name…** field at the bottom of the contacts panel sets your display name — this is the name visible to other users in Sideband and CrossTalk as your gateway name. Type a name and press **Enter** or click **✓** to save. Applied after the next dashboard restart.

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
- **Unread badge** — shown over the Chat button in the navigation bar in any state (collapsed or expanded)

#### Sound settings

In [[System|10 System]] → **Chat Settings**:

| Setting | Description |
|---------|-------------|
| Notification sound | Choose a sound: Default, Double beep, High tone, Low tone, Bell, Off |
| Volume | Volume 0–100% |
| ▶ Test | Preview the selected sound |

Settings are saved in the browser's localStorage.

### History management

In [[System|10 System]] → **Chat Settings**:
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

Chat history, contacts, and files are part of the general Backup ([[Backup & Restore|10 System#backup--restore]]). Restoring from an archive fully restores the conversation history.