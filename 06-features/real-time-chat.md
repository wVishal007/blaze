# Real-time Chat

## Architecture

Blaze uses **Ably Realtime** (not Socket.io) for all real-time messaging. This allows the app to deploy seamlessly on Vercel's serverless infrastructure.

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client A  │────►│  Ably CDN   │◄────│   Client B  │
│  (Sender)   │     │             │     │  (Receiver) │
└──────┬──────┘     └──────┬──────┘     └─────────────┘
       │                   │
       ▼                   ▼
  API Route            API Route
  (save msg)           (fetch msgs)
       │                   │
       ▼                   ▼
    MongoDB             MongoDB
```

---

## Key Features

### 1. Real-time Messaging
- Messages delivered instantly via Ably WebSocket
- Persisted to MongoDB via API routes
- No polling — true push-based delivery

### 2. Online Presence
- Ably presence channel tracks online/offline status
- Green dot indicator next to online users
- "Online now" status in conversation list

### 3. Typing Indicators
- `typing` event emitted on input change
- Debounced to prevent excessive events
- Animated dots shown when other user is typing

### 4. Read Receipts
- Messages auto-marked as read when conversation is opened
- Unread count displayed on conversation badges
- `PUT /api/conversations/[id]/read` marks messages as read

### 5. Rich Content Sharing
- **Text messages**: Plain text up to 1000 characters
- **Image sharing**: Upload and send images
- **Post sharing**: Share posts via PostMessage reference
- **Profile sharing**: Share user profiles

### 6. Conversation Management
- Conversations auto-created on first message
- Sorted by most recent activity
- Search/filter conversations by username

---

## Implementation Details

### Ably Context (`context/AblyContext.tsx`)
```typescript
// Connects to Ably when user is authenticated
const client = new Ably.Realtime({ clientId: userId, key: ablyKey });
const channel = client.channels.get("social-app");
channel.presence.enter();  // Mark user as online
```

### Socket Helper (`lib/socket.ts`)
```typescript
// Creates and caches Ably connection per user
export function getSocket(userId: string) {
  // Returns Ably realtime client
}
```

### Chat Store (`store/chatStore.ts`)
Manages:
- `onlineUsers` — list of user IDs currently online
- `conversations` — all user conversations
- `notifications` — real-time notification feed
- `notificationCount` — unread badge count

### Chat Page (`app/chat/page.tsx`)
- **Desktop**: Split view (conversation list + chat area)
- **Mobile**: Side-by-side with toggle
- Messages fetched on conversation select
- Real-time updates via Ably subscriptions

---

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/conversations` | List all conversations |
| GET | `/api/conversations/[userId]` | Get messages with user |
| POST | `/api/conversations/[userId]` | Send message |
| POST | `/api/conversations/start/[userId]` | Start new conversation |
| PUT | `/api/conversations/[id]/read` | Mark as read |

---

> 📸 _Add chat screenshots: `../assets/screenshots/chat.png`_
