# Routing & Navigation

## Route Structure

Blaze uses Next.js 15's **App Router** with route groups and dynamic routes.

```
/                                    # Landing page (redirects based on auth status)
├── /login                           # Sign in page
├── /signup                          # Registration page
├── /verify-email                    # Email verification page
│
├── /feed                            # Main feed (protected) ← default redirect
├── /chat                            # Real-time messaging
├── /search                          # Search users/posts
├── /notifications                   # Activity notifications
├── /reels                           # Short-form video feed
│
├── /post/[id]                       # Individual post detail
├── /profile/[id]                    # User profile
│   ├── /profile/[id]/followers      # Followers list
│   └── /profile/[id]/following      # Following list
├── /stories/[id]                    # Story viewer
├── /hashtag/[tag]                   # Hashtag feed
│
├── /saved                           # Saved posts
├── /highlights                      # Story highlights
├── /settings                        # Account settings
├── /blocked                         # Blocked users
├── /muted                           # Muted users
├── /follow-requests                 # Pending follow requests
│
└── /watch                           # Watch Together rooms
    └── /watch/[id]                  # Active watch room
```

---

## Route Groups

### `(main)` — Protected Route Group

All protected pages are inside the `(main)` route group, which applies the `AppShell` layout:

```
app/(main)/
├── layout.tsx    # Wraps with AppShell + ErrorBoundary
├── error.tsx     # Error boundary fallback
├── feed/
├── chat/
├── search/
├── notifications/
├── post/[id]/
├── profile/[id]/
├── saved/
├── stories/[id]/
├── hashtag/[tag]/
├── highlights/
├── settings/
├── blocked/
├── muted/
├── follow-requests/
└── watch/
```

---

## Middleware Protection

The `middleware.ts` file uses NextAuth's `withAuth` to protect routes:

```typescript
export const config = {
  matcher: [
    "/feed/:path*",
    "/chat/:path*",
    "/search/:path*",
    "/notifications/:path*",
    "/profile/:path*",
    "/post/:path*",
    "/saved/:path*",
    "/stories/:path*",
    "/hashtag/:path*",
    "/highlights/:path*",
    "/settings/:path*",
    "/blocked/:path*",
    "/muted/:path*",
    "/follow-requests/:path*",
    "/watch/:path*",
  ],
};
```

**Behavior:**
- Unauthenticated users → redirected to `/login`
- Authenticated users trying to access `/login` or `/signup` → redirected to `/feed`

---

## Navigation Components

### Desktop Sidebar (lg+)
- Fixed left sidebar with logo, nav links, profile, settings, theme toggle, logout
- Collapsible to icon-only mode (w-64 → w-20)

### Mobile Bottom Nav (lg-)
- 6 icons: Home, Search, Reels, Create, Messages, Profile
- Create button has distinct red background

### Mobile Header (lg-)
- Sticky top bar with logo, notification/message badges, hamburger menu
- Glassmorphism effect on scroll

### Mobile Menu (overlay)
- Full nav list, settings, theme toggle, logout
- Slides down from header
