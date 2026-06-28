# Project Summary — Blaze

## What is Blaze?

Blaze is a **full-stack social media platform** inspired by Instagram, built from scratch using modern web technologies. It supports content sharing, real-time messaging, stories, reels, video calls, and much more — all within a single Next.js application.

The project demonstrates proficiency in:

- **Full-stack development** (Next.js, TypeScript, MongoDB)
- **Real-time systems** (Ably WebSocket, WebRTC)
- **Cloud media processing** (Cloudinary, Sharp)
- **Authentication & security** (NextAuth, bcrypt, rate limiting)
- **Modern UI/UX** (Tailwind, dark/light theme, animations)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Posts & Feed** | Create, like, comment, save, share, archive posts with infinite scroll |
| **Real-time Chat** | Direct messaging with typing indicators, read receipts, image sharing |
| **Stories** | 24-hour auto-expiring stories with view tracking, likes, replies |
| **Reels** | Full-screen short-form video feed with like/comment/share |
| **Watch Together** | YouTube video sync + WebRTC video/audio calls |
| **User Profiles** | Follow/unfollow, private accounts, follower requests |
| **Notifications** | Real-time notifications for likes, comments, follows |
| **Search** | Search users and posts with filters (trending, popular, recent) |
| **Hashtags** | Hashtag tracking, trending, and post categorization |
| **Content Moderation** | Post reporting, user blocking/muting |
| **Dark/Light Theme** | Full theme system with CSS variables |
| **Responsive Design** | Mobile-first with desktop sidebar and mobile bottom nav |

---

## Project Goals

1. Build a production-grade social media platform with real-world complexity
2. Demonstrate mastery of the Next.js 15 App Router ecosystem
3. Implement real-time features without relying on a separate Socket.io server (using Ably for Vercel compatibility)
4. Showcase clean code architecture, type safety, and best practices
5. Deliver a polished, modern UI that rivals mainstream social apps

---

## Technical Highlights

- **No Socket.io server needed** — Ably Realtime handles WebSocket connections, making deployment on Vercel simple
- **WebRTC video calls** — Peer-to-peer video/audio using simple-peer for the Watch Together feature
- **Image optimization pipeline** — Client-side Canvas compression + server-side Sharp optimization + Cloudinary CDN
- **Centralized model registry** — All 15 Mongoose models registered through a single `models/index.ts`
- **Rate limiting** — In-memory rate limiter for API protection
- **Dynamic imports** — Heavy components lazy-loaded for performance
- **Skeleton loading** — Custom skeleton components for every page

---

## Screenshots

> 📸 _Add screenshots here: `../assets/screenshots/`_
