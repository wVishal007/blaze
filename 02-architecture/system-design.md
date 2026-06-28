# System Design

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Client (Browser)                             │
│                                                                      │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────────┐  │
│  │  Next.js     │  │  Tailwind    │  │  Ably Realtime Client     │  │
│  │  (App Router)│  │  (UI)        │  │  (WebSocket)              │  │
│  └──────┬───────┘  └──────────────┘  └───────────┬───────────────┘  │
│         │                                         │                  │
└─────────┼─────────────────────────────────────────┼──────────────────┘
          │                                         │
          ▼                                         ▼
┌─────────────────────┐              ┌────────────────────────────┐
│  Vercel (Serverless) │              │     Ably CDN (Managed)     │
│                      │              │                            │
│  ┌─────────────────┐ │              │  ┌──────────────────────┐  │
│  │ Next.js API Routes│              │  │  Presence Channel    │  │
│  │ (REST API)      │ │              │  │  (online users)      │  │
│  ├─────────────────┤ │              │  ├──────────────────────┤  │
│  │ Server Actions  │ │              │  │  Message Channel     │  │
│  ├─────────────────┤ │              │  │  (chat, notifs)      │  │
│  │ Middleware      │ │              │  └──────────────────────┘  │
│  │ (Auth Guard)    │ │              └────────────────────────────┘
│  └────────┬────────┘ │
└───────────┼───────────┘
            │
            ▼
┌──────────────────────┐    ┌──────────────────────┐
│     MongoDB Atlas     │    │     Cloudinary        │
│                      │    │                       │
│  ┌────────────────┐  │    │  ┌─────────────────┐  │
│  │ Users           │  │    │  │ Images           │  │
│  │ Posts           │  │    │  │ Videos           │  │
│  │ Comments        │  │    │  │ Optimizations    │  │
│  │ Conversations   │  │    │  └─────────────────┘  │
│  │ Messages        │  │    └──────────────────────┘
│  │ Stories         │  │
│  │ Notifications   │  │
│  │ Reels           │  │
│  │ ...             │  │
│  └────────────────┘  │
└──────────────────────┘
```

## System Components

### 1. Next.js Application (Vercel)

The entire application runs on a single Next.js 15 deployment:
- **Pages**: App Router with route groups (`(main)` for protected pages)
- **API Routes**: RESTful endpoints under `/api/`
- **Middleware**: Route protection using NextAuth middleware
- **Server Components**: Static pages and layouts
- **Client Components**: Interactive features with `"use client"`

### 2. MongoDB Atlas (Database)

All persistent data is stored in MongoDB with Mongoose ODM:
- 15 models with schema validation
- Indexed for performance (text indexes, compound indexes, TTL indexes)
- Connection pooling with caching (prevents hot-reload connection leaks)

### 3. Ably Realtime (WebSocket)

Ably handles all real-time communication:
- **Presence**: Tracks online/offline users
- **Channels**: `social-app` channel for messages and notifications
- **Publish/Subscribe**: Real-time message delivery without polling

### 4. Cloudinary (Media CDN)

All media assets are uploaded to Cloudinary:
- Server-side uploads via the SDK
- Automatic optimization and CDN delivery
- Image transformations (resize, crop, quality)

### 5. WebRTC (P2P Video/Audio)

For the Watch Together feature:
- **simple-peer** library wraps WebRTC for easier API
- Google STUN servers for NAT traversal
- Peer-to-peer direct connection (no media server needed)

---

## Request Flow

### Typical API Request
```
User Action → Client Component → fetch() → API Route → connectDB()
    → Mongoose Query → MongoDB Response → JSON Response → State Update → UI Re-render
```

### Real-time Message Flow
```
Sender types message → API saves to DB → Emits via Ably
    → Receiver's Ably subscription → Zustand store update → UI update
```

### Image Upload Flow
```
User selects image → Canvas compression (client-side) → FormData → API Route
    → Sharp optimization (server-side) → Cloudinary upload → URL saved to DB
```

---

> 📸 _Add detailed architecture diagram: `../assets/architecture/system-architecture.png`_
