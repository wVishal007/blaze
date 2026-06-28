# Data Flow

## 1. Authentication Flow

```
┌──────────┐    ┌─────────────┐    ┌───────────┐    ┌──────────┐
│  Browser │    │ NextAuth    │    │ MongoDB   │    │ JWT      │
│          │    │ (API Route) │    │           │    │          │
└────┬─────┘    └──────┬──────┘    └─────┬─────┘    └────┬─────┘
     │                  │                  │               │
     │  POST /login     │                  │               │
     │─────────────────>│                  │               │
     │                  │  connectDB()     │               │
     │                  │─────────────────>│               │
     │                  │  find user       │               │
     │                  │<─────────────────│               │
     │                  │                  │               │
     │                  │  bcrypt.compare  │               │
     │                  │  (password check)│               │
     │                  │                  │               │
     │                  │  create JWT      │               │
     │                  │─────────────────────────────────>│
     │                  │                  │               │
     │  Set cookie      │                  │               │
     │<─────────────────│                  │               │
     │                  │                  │               │
     │  GET /feed       │                  │               │
     │─────────────────────────────────────────────────────>
     │                  │                  │               │
     │  Middleware      │                  │               │
     │  validates JWT   │                  │               │
     │<─────────────────────────────────────────────────────│
     │                  │                  │               │
     │  Feed page       │                  │               │
     │  rendered        │                  │               │
```

## 2. API Request Flow (Posts Example)

```
User opens feed
      │
      ▼
FeedPage component mounts
      │
      ▼
useEffect → fetch("/api/posts/following?page=1")
      │
      ▼
Next.js API Route (/api/posts/following/route.ts)
      │
      ├── getAuthSession() → validates JWT
      ├── connectDB() → cached MongoDB connection
      ├── Post.find().populate("author comments")
      ├── .sort({ createdAt: -1 }).limit(10)
      │
      ▼
MongoDB returns documents
      │
      ▼
Response { posts: [...], success: true }
      │
      ▼
FeedPage updates state → re-renders Post components
      │
      ▼
IntersectionObserver triggers loadMore → page 2, 3, ...
```

## 3. Real-time Chat Flow (Ably)

```
Sender                                    Receiver
   │                                         │
   │  Types message                          │
   │                                         │
   ▼                                         │
sendMessage()                                │
   │                                         │
   ├── POST /api/conversations/[id]          │
   │       │                                 │
   │       ▼                                 │
   │   API Route saves to MongoDB            │
   │       │                                 │
   │       ▼                                 │
   │   Returns { message }                   │
   │       │                                 │
   ├── socket.emit("sendMessage", data)      │
   │       │                                 │
   ▼       ▼                                 │
   Ably Channel (social-app) ───────────────>│
                                              │
                                         Ably subscription
                                         "newMessage" event
                                              │
                                              ▼
                                         chatStore updates
                                         messages state
                                              │
                                              ▼
                                         UI re-renders
                                         new message bubble
                                              │
                                              ▼
                                         scrollIntoView()
```

## 4. Image Upload Flow

```
User selects image in CreatePost
      │
      ▼
Client-side Canvas compression
  - Resize to max 1200px width
  - JPEG quality 80%
  - Reduced file size by ~60%
      │
      ▼
FormData append(image, caption)
      │
      ▼
POST /api/posts (multipart/form-data)
      │
      ▼
API Route:
  ├── Sharp optimization (resize 800x800, JPEG quality 80)
  ├── cloudinary.uploader.upload_stream()
  │       │
  │       ▼
  │   Cloudinary returns secure_url
  │
  ├── Post.create({ image: secure_url, ... })
  ├── User.posts.push(newPostId)
  │
  ▼
Response { post, success: true }
      │
      ▼
CreatePost calls onPostCreated(post)
      │
      ▼
Feed updates with new post at top
```

## 5. WebRTC Call Flow (Watch Together)

```
User A creates/joins room          User B joins room
      │                                  │
      ▼                                  │
getLocalStream()                         │
(audio + video)                          │
      │                                  │
      ▼                                  │
Create Peer (initiator=true)             │
      │                                  │
      ▼                                  │
Emit "signal" via Ably ──────────────►   │
                                         │
                                    Create Peer (initiator=false)
                                         │
                                         ▼
                                    Receive signal
                                         │
                                         ▼
                                    Emit back "signal" ──────►
      │                                                       │
      ▼                                                       │
Receive signal                                                │
      │                                                       │
      ▼                                                       │
Connection established                                        │
      │                                                       │
      ▼                                                       ▼
Remote stream displayed                       Local stream sent
in Video element                              to other peer
```

## 6. Story Auto-expiry Flow

```
User creates story
      │
      ▼
Story.create({ expiresAt: Date.now() + 24h })
      │
      ▼
MongoDB TTL index on `expiresAt` field
      │
      ▼
After 24 hours:
MongoDB automatically deletes document
      │
      ▼
GET /api/stories no longer returns expired stories
      │
      ▼
UI automatically hides story
```

---

> 📸 _Add data flow diagrams: `../assets/architecture/`_
