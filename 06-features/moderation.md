# Moderation & Privacy Controls

## Overview

Blaze provides comprehensive moderation and privacy features to give users control over their experience and content.

---

## Privacy Controls

### Public vs Private Accounts
| Setting | Behavior |
|---------|----------|
| **Public** (default) | Anyone can follow, see posts, and interact |
| **Private** | Follow requests must be approved; content hidden from non-followers |

Users can toggle privacy in **Settings** → `PUT /api/user/settings { isPrivate: boolean }`.

### Follow Requests
When a user with a private account receives a follow request:
1. Request stored in `FollowRequest` model (status: "pending")
2. Notification sent: "username wants to follow you"
3. User can **Accept** or **Reject** on the notifications page or `/follow-requests`
4. On accept: follower is added, notification sent back
5. On reject: request is removed

---

## Blocking

### How Blocking Works
1. User A blocks User B via `POST /api/blocks/[userId]`
2. Record created in `UserBlock` model
3. Effects:
   - Blocked user can't view profile/posts
   - Existing conversation hidden
   - No notifications from blocked user
   - Both users effectively unfollow each other

### Unblocking
- From **Settings → Blocked Users** (`/blocked`)
- Click "Unblock" → `POST /api/blocks/[userId]` (toggles off)

---

## Muting

### How Muting Works
1. User A mutes User B — they remain followers, but:
   - Posts don't appear in feed
   - Stories are hidden
   - No notifications

2. View muted users: `GET /api/user/mute`
3. Unmute: `POST /api/user/mute/[userId]` (toggles off)

---

## Content Reporting

### Report Reasons
| Reason | Description |
|--------|-------------|
| Spam | Unwanted promotional content |
| Harassment | Bullying or targeted harassment |
| Violence | Violent or dangerous content |
| Misinformation | False or misleading information |
| Copyright | Copyright infringement |
| Other | Anything else |

### Report Flow
```
1. User opens post menu → "Report"
2. Selects reason (optional description)
3. POST /api/reports { postId, reason, description }
4. Report stored with status "pending"
5. Admin (future) reviews and takes action
```

### Report Model
```
{
  post: ref → Post,
  reporter: ref → User,
  reason: enum,
  description: string,
  status: enum ("pending" | "reviewed" | "dismissed" | "action_taken")
}
```

---

## API Endpoints Summary

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/user/follow/[id]` | Follow/unfollow (handles private check) |
| POST | `/api/user/mute/[id]` | Mute/unmute toggle |
| GET | `/api/user/mute` | Get muted users |
| GET | `/api/follow-requests` | Get pending follow requests |
| PUT | `/api/follow-requests/[id]` | Accept/reject request |
| GET | `/api/blocks` | Get blocked users |
| POST | `/api/blocks/[id]` | Block/unblock toggle |
| POST | `/api/reports` | Report a post |
| GET | `/api/reports` | Get user's reports |

---

> 📸 _Add moderation screenshots: `../assets/screenshots/moderation.png`_
