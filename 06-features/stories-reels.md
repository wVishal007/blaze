# Stories & Reels

---

## Stories

### Overview
Stories are temporary posts that auto-delete after 24 hours using MongoDB's **TTL index**.

### Story Model
```
{
  image: Cloudinary URL,
  author: ref → User,
  expiresAt: Date (createdAt + 24h) [TTL INDEX],
  viewers: [ref → User],
  likes: [ref → User],
  isArchived: boolean,
  replyAllowed: boolean
}
```

### Features
| Feature | Implementation |
|---------|---------------|
| **24hr auto-expiry** | MongoDB TTL index on `expiresAt` |
| **View tracking** | POST `/api/stories/[id]/view` adds user to viewers array |
| **Likes** | POST `/api/stories/[id]/like` toggles like |
| **Replies** | POST `/api/story-replies` with storyId + message |
| **Archive to highlights** | Stories can be saved to highlight collections |
| **Gradient rings** | Unviewed stories show gradient ring; viewed show gray |
| **Story viewer** | Full-screen modal with tap-to-advance, auto-advance timer |

### Story Viewer Page
```
/stories/[id]
- Full-screen image display
- Tap left → previous story, tap right → next story
- Auto-advance after 5 seconds
- Like button with heart animation
- Reply input (if replyAllowed)
- Progress bar at top for each story
```

---

## Reels

### Overview
Full-screen short-form video content similar to TikTok/Instagram Reels.

### Reel Model
```
{
  video: Cloudinary URL (required),
  thumbnail: Cloudinary URL,
  caption: string (max 2200),
  author: ref → User,
  likes: [ref → User],
  comments: [ref → Comment],
  tags: [string],
  mentions: [ref → User],
  viewCount: number,
  shareCount: number,
  duration: number (seconds),
  music: URL,
  musicTitle: string,
  musicArtist: string
}
```

### Features
| Feature | Implementation |
|---------|---------------|
| **Full-screen player** | Vertical video fills viewport |
| **Auto-play** | Plays when in viewport (IntersectionObserver) |
| **Vertical swipe** | Swipe up/down to navigate reels |
| **Like** | Double-tap or button press |
| **Comment** | Modal overlay with CommentSection |
| **Share** | Share dialog |
| **Mute toggle** | Unmute/mute video audio |
| **Music info** | Music title and artist displayed |
| **Pagination** | 5 reels per page, load more on scroll |

### Reel Player Layout
```
┌─────────────────────┐
│   [Info overlay]    │
│                     │
│                     │
│     VIDEO           │
│     PLAYING         │
│                     │
│                     │
│                     │
│  ♥  💬  ✈️  [Avatar]│
│  Music Title - Artist│
│  Caption text...     │
└─────────────────────┘
```

### API Endpoints
| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/reels` | Paginated reels (forYou/following) |
| POST | `/api/reels` | Create reel (multipart video upload) |
| GET | `/api/reels/[id]` | Single reel |
| DELETE | `/api/reels/[id]` | Delete (owner only) |
| GET/POST | `/api/reels/[id]/like` | Like/unlike |

---

> 📸 _Add stories and reels screenshots: `../assets/screenshots/stories.png`, `../assets/screenshots/reels.png`_
