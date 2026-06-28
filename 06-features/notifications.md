# Notifications

## Overview

Blaze features a real-time notification system that alerts users to social interactions. Notifications are persisted in MongoDB and delivered in real-time via Ably.

---

## Notification Types

| Type | Trigger | Description |
|------|---------|-------------|
| `like` | User likes your post | "username liked your post" |
| `comment` | User comments on your post | "username commented: text" |
| `follow` | User follows you | "username started following you" |
| `mention` | User @mentions you in a caption | "username mentioned you in a post" |
| `follow_request` | User requests to follow (private account) | "username wants to follow you" |
| `accept_request` | User accepts your follow request | "username accepted your follow request" |

---

## Notification Model

```
{
  user: ref → User (recipient),
  sender: ref → User (who triggered the notification),
  type: enum ("follow" | "like" | "comment" | "mention" | "follow_request" | "accept_request"),
  post: ref → Post (optional, for post-related notifications),
  comment: ref → Comment (optional, for comment notifications),
  read: boolean (default: false),
  createdAt: Date
}
```

**Unique index on `user + sender + type`** — prevents duplicate notifications (e.g., multiple likes from same user).

---

## Delivery

### Real-time (via Ably)
When a notification is created on the server, it's published to the Ably channel. The recipient's client subscribes to the channel and updates the store immediately.

### Polling Fallback
The AppShell polls `/api/notifications` every 30 seconds for the unread count badge. This ensures the badge stays accurate even if the WebSocket disconnects.

---

## Notification UI

### In AppShell Sidebar
- Bell icon with red badge showing unread count
- Badge shows "99+" for counts over 99

### In Mobile Header
- Heart icon with red badge
- Tapping opens `/notifications` page

### Notifications Page (`/notifications`)
- List of notifications in reverse chronological order
- Each notification shows:
  - Sender's avatar
  - Notification text
  - Time ago
- Unread = slightly highlighted
- Auto-mark as read when page is opened
- Follow request notifications have Accept/Reject buttons

---

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/notifications` | Get notifications + unread count |
| PUT | `/api/notifications/read-all` | Mark all as read |

---

> 📸 _Add notifications screenshot: `../assets/screenshots/notifications.png`_
