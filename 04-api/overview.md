# API Overview

## Design Philosophy

The Blaze API follows RESTful conventions with JSON responses. All endpoints are built using Next.js API routes within the App Router (`/app/api/`).

### Base URL
```
Development: http://localhost:3000/api
Production:  https://your-domain.vercel.app/api
```

### Authentication
Most endpoints require authentication via NextAuth JWT session. The `getAuthSession()` helper extracts the user from the session cookie.

- **Public routes**: Login, signup, email verification
- **Protected routes**: Everything else (requires valid session)
- **Auth header**: Automatically handled by NextAuth cookies (no manual JWT passing)

### Response Format
All endpoints follow a consistent response pattern:

```typescript
// Success
{
  "success": true,
  "data": { ... }  // or "posts", "user", "messages", etc.
}

// Error
{
  "success": false,
  "message": "Error description"
}
```

### HTTP Status Codes
| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized (not logged in) |
| 403 | Forbidden (not owner) |
| 404 | Not Found |
| 429 | Rate Limited |
| 500 | Internal Server Error |

### Pagination
List endpoints support cursor-based pagination:
```typescript
// Request
GET /api/posts/explore?page=1&limit=10

// Response includes
{
  "posts": [...],
  "hasMore": boolean,
  "page": number
}
```

### Rate Limiting
The API uses an in-memory rate limiter (`lib/rateLimit.ts`) that tracks requests per user/IP. Configured limits vary by endpoint sensitivity.

---

## Endpoint Groups

| Group | Base Path | Description |
|-------|-----------|-------------|
| Auth | `/api/auth/[...nextauth]` | NextAuth authentication |
| Users | `/api/user/` | Profile CRUD, follow, settings |
| Posts | `/api/posts/` | Posts CRUD, like, save, comment |
| Stories | `/api/stories/` | Stories CRUD, view, like |
| Conversations | `/api/conversations/` | Chat, messages |
| Notifications | `/api/notifications/` | Activity feed |
| Search | `/api/search/` | User/post search |
| Hashtags | `/api/hashtags/` | Hashtag listing |
| Highlights | `/api/highlights/` | Story collections |
| Comments | `/api/comments/` | Comment likes |
| Story Replies | `/api/story-replies/` | Story reactions |
| Follow Requests | `/api/follow-requests/` | Accept/reject |
| Blocks | `/api/blocks/` | Block/unblock |
| Reports | `/api/reports/` | Content reporting |
| Reels | `/api/reels/` | Short video CRUD |
| Watch Rooms | `/api/watch-rooms/` | Watch Together |
| Upload | `/api/upload/` | Media upload |
| Ably Token | `/api/ably-token/` | WebSocket auth |

---

> 📸 _Add API flow diagram: `../assets/architecture/api-flow.png`_
