# Content & Posts

## Overview

The core of Blaze is a feature-rich post system supporting images, videos, captions, locations, hashtags, and full engagement metrics.

---

## Post Feed

### Feed Page (`app/(main)/feed/page.tsx`)

Three view modes:
| Mode | API Endpoint | Description |
|------|-------------|-------------|
| **My Posts** | `/api/posts/user` | Current user's own posts |
| **Following** | `/api/posts/following` | Posts from users they follow |
| **Explore** | `/api/posts/explore` | Discovery feed with sort options |

**Infinite scroll** via IntersectionObserver — loads 10 posts per page.

### Explore Sort Options
| Option | Behavior |
|--------|----------|
| **Trending** | Engagement score (likes + comments + shares / time) |
| **Popular** | Highest total engagement |
| **Recent** | Newest first |

---

## Post Component (`components/Post.tsx`)

### Features
| Feature | Implementation |
|---------|---------------|
| **Like** | Optimistic UI update, POST `/api/posts/[id]/like` |
| **Double-tap like** | Animated heart overlay with `heartPop` animation |
| **Comment** | Links to post detail page with CommentSection |
| **Save** | Bookmark toggle, POST `/api/posts/[id]/save` |
| **Share** | Share dialog — search users, select, send with post reference |
| **Report** | Report dialog with reason selection |
| **Edit** | Edit caption and location (owner only) |
| **Archive** | Toggle archive status (owner only) |
| **Delete** | Confirm and delete (owner only) |
| **Likes modal** | Clickable likes count shows user list modal |
| **Hashtags** | Clickable hashtags link to `/hashtag/[tag]` |
| **Mentions** | @username highlighted in caption |
| **Video playback** | Inline video player with play/pause, mute toggle |

### Post Card Layout
```
┌─────────────────────────────────────┐
│ [Avatar] Username  •  Original  [...]│
├─────────────────────────────────────┤
│                                     │
│          Image / Video              │
│         (double-tap to like)        │
│                                     │
├─────────────────────────────────────┤
│ ♥ 50k  💬 1.2k  ✈️ Share  [🔖]   │
│                                     │
│ 1,234 likes                         │
│ username Caption text #hashtag       │
│ View all 12 comments                │
└─────────────────────────────────────┘
```

---

## Create Post (`components/CreatePost.tsx`)

| Step | Description |
|------|-------------|
| 1. **Image select** | File picker for image/video |
| 2. **Client compression** | Canvas API resizes to max 1200px, JPEG 80% quality |
| 3. **Caption & location** | Text fields with character limits |
| 4. **Server optimization** | Sharp resizes to 800×800, JPEG 80% |
| 5. **Cloudinary upload** | Upload to `instaclone` folder |
| 6. **Post creation** | Saved to MongoDB, user.posts updated |
| 7. **Feed update** | New post appears at top of feed |

---

## Post Interactions

### Like Flow
```
User clicks like → Optimistic UI update (heart turns red, +1 count)
    → POST /api/posts/[id]/like
    → Server toggles like in array
    → Response confirms
    → Revert if error (toast notification)
```

### Comment Flow
```
User types comment → POST /api/posts/[id]/comment
    → Comment saved to MongoDB
    → Post.comments array updated
    → Real-time notification sent to post author
```

### Save Flow
```
User clicks save → POST /api/posts/[id]/save
    → Post added/removed from User.saved array
    → Bookmark icon toggles (yellow when saved)
```

---

> 📸 _Add feed and post screenshots: `../assets/screenshots/feed.png`_
