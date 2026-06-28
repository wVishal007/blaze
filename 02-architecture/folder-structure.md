# Folder Structure

```
social/
│
├── app/                              # Next.js App Router
│   ├── (main)/                       # Protected routes (with AppShell)
│   │   ├── layout.tsx                # AppShell + ErrorBoundary wrapper
│   │   ├── error.tsx                 # Error boundary for protected routes
│   │   ├── feed/                     # Home feed (infinite scroll)
│   │   ├── chat/                     # Real-time messaging
│   │   ├── search/                   # User/post search
│   │   ├── notifications/            # Activity notifications
│   │   ├── post/[id]/                # Single post detail
│   │   ├── profile/[id]/             # User profiles
│   │   │   ├── followers/            # Followers list
│   │   │   └── following/            # Following list
│   │   ├── saved/                    # Saved posts grid
│   │   ├── stories/[id]/             # Story viewer
│   │   ├── hashtag/[tag]/            # Hashtag feed
│   │   ├── highlights/               # Story collections
│   │   ├── settings/                 # Account settings
│   │   ├── blocked/                  # Blocked users
│   │   ├── muted/                    # Muted users
│   │   ├── follow-requests/          # Pending follow requests
│   │   └── watch/                    # Watch Together (YouTube + WebRTC)
│   │       ├── page.tsx              # Room list
│   │       └── [id]/                 # Active room
│   │
│   ├── api/                          # REST API routes (18 endpoint groups)
│   │   ├── auth/[...nextauth]/       # NextAuth handler
│   │   ├── user/                     # CRUD, profile, follow, mute
│   │   ├── posts/                    # CRUD, like, save, comment
│   │   ├── stories/                  # CRUD, view, like
│   │   ├── conversations/            # Chat, messages, read receipts
│   │   ├── notifications/            # List, mark read
│   │   ├── search/                   # Search users/posts
│   │   ├── hashtags/                 # Hashtag search/trending
│   │   ├── highlights/               # Story collections CRUD
│   │   ├── comments/                 # Comment likes
│   │   ├── story-replies/            # Story reactions
│   │   ├── follow-requests/          # Accept/reject
│   │   ├── blocks/                   # Block/unblock
│   │   ├── reports/                  # Content reporting
│   │   ├── reels/                    # Reels CRUD
│   │   ├── watch-rooms/              # Watch room management
│   │   ├── upload/                   # Generic upload endpoint
│   │   └── ably-token/              # Ably auth token
│   │
│   ├── reels/                        # Reels page (outside (main))
│   ├── login/                        # Login page
│   ├── signup/                       # Registration page
│   ├── verify-email/                 # Email verification
│   ├── page.tsx                      # Landing page (redirects logic)
│   ├── layout.tsx                    # Root layout
│   ├── providers.tsx                 # Session, Theme, Ably providers
│   └── globals.css                   # Global styles + CSS variables
│
├── components/                       # React components (14)
│   ├── AppShell.tsx                  # Main layout (sidebar/header/bottom nav)
│   ├── Navbar.tsx                    # Alternative navigation bar
│   ├── Post.tsx                      # Post card with all interactions
│   ├── CreatePost.tsx                # Post creation modal
│   ├── CommentSection.tsx            # Comments display/input
│   ├── Stories.tsx                   # Stories carousel
│   ├── SuggestedUsers.tsx            # Follow suggestions sidebar
│   ├── Reel.tsx                      # Reel player component
│   ├── Skeleton.tsx                  # Loading skeleton variants
│   ├── ErrorBoundary.tsx             # Error boundary wrapper
│   ├── WatchPlayer.tsx               # YouTube player wrapper
│   ├── WatchRoomView.tsx             # Watch room with sync
│   ├── WatchCall.tsx                 # WebRTC video call overlay
│   └── CreateWatchRoom.tsx           # Watch room creation form
│
├── models/                           # Mongoose models (15)
│   ├── index.ts                      # Centralized model registry & exports
│   ├── user.model.ts                 # User profiles
│   ├── post.model.ts                 # Feed posts
│   ├── comment.model.ts              # Post comments
│   ├── story.model.ts                # 24-hour stories
│   ├── message.model.ts              # Direct messages
│   ├── conversation.model.ts         # Chat threads
│   ├── notification.model.ts         # Activity notifications
│   ├── hashtag.model.ts              # Hashtag tracking
│   ├── followRequest.model.ts        # Private account requests
│   ├── highlight.model.ts            # Story collections
│   ├── storyReply.model.ts           # Story reactions
│   ├── postReport.model.ts           # Content moderation
│   ├── userBlock.model.ts            # User blocking
│   ├── reel.model.ts                 # Short video reels
│   └── watchRoom.model.ts            # Watch Together rooms
│
├── lib/                              # Utilities and configurations
│   ├── auth.ts                       # NextAuth configuration
│   ├── db.ts                         # MongoDB connection (cached)
│   ├── cloudinary.ts                 # Cloudinary upload/sign
│   ├── utils.ts                      # cn(), formatTimeAgo()
│   ├── validation.ts                 # Zod schemas (18 schemas)
│   ├── env.ts                        # Environment validation
│   ├── rateLimit.ts                  # API rate limiter
│   ├── email.ts                      # Email sending (nodemailer)
│   ├── otp.ts                        # OTP generation/verification
│   └── webrtc.ts                     # WebRTC peer creation
│
├── store/                            # Zustand state stores
│   ├── index.ts                      # Re-exports
│   ├── authStore.ts                  # Persisted user state
│   ├── chatStore.ts                  # Online users, notifications, conversations
│   ├── postStore.ts                  # Post cache
│   └── watchStore.ts                 # WebRTC + watch room state
│
├── context/                          # React contexts
│   ├── ThemeContext.tsx              # Dark/light theme management
│   └── AblyContext.tsx              # Ably client provider
│
├── types/                            # TypeScript type declarations
│   ├── next-auth.d.ts               # Session type augmentation
│   └── lucide-react.d.ts            # Lucide icon type fixes
│
├── middleware.ts                     # NextAuth route protection
├── next.config.ts                    # Next.js configuration
├── tailwind.config.ts                # Tailwind configuration
├── tsconfig.json                     # TypeScript configuration
├── package.json                      # Dependencies and scripts
├── sitemap.ts                        # SEO sitemap
└── vercel.json                       # Vercel deployment config
```

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Single Next.js app** | No separate frontend/backend — faster development, simpler deployment |
| **Route group `(main)`** | Groups all protected pages under a shared AppShell layout |
| **Centralized `models/index.ts`** | Prevents hot-reload model registration issues in development |
| **Zustand > Redux** | Minimal boilerplate, built-in persistence, great DX |
| **Ably > Socket.io** | Works with Vercel serverless, fully managed WebSocket service |
| **Dynamic imports** | Reduces initial bundle size for heavy components like CreatePost/Post |
