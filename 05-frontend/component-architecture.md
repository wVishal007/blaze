# Component Architecture

## Component Tree

```
Providers (Session, Theme, Ably)
└── RootLayout
    └── (main)/layout (AppShell + ErrorBoundary)
        └── AppShell
            ├── Desktop Sidebar (lg+)
            │   ├── Logo → /feed
            │   ├── Nav Items (Home, Search, Watch, Reels, Messages, Notifications)
            │   ├── Create button → CreatePost modal
            │   ├── Profile link
            │   ├── Settings link
            │   ├── Theme toggle
            │   └── Logout button
            ├── Mobile Header (lg-)
            │   ├── Logo
            │   ├── Notifications link (with badge)
            │   ├── Messages link (with badge)
            │   └── Menu toggle
            ├── Mobile Menu (overlay)
            │   └── All nav items + Settings + Theme + Logout
            ├── Content Area (main)
            │   ├── FeedPage
            │   │   ├── Stories (dynamic)
            │   │   ├── View Mode Tabs (My Posts / Following / Explore)
            │   │   ├── Explore Sort (Trending / Popular / Recent)
            │   │   ├── Post[] (dynamic, lazy loaded)
            │   │   └── SuggestedUsers (sidebar, xl+)
            │   ├── ChatPage
            │   │   ├── ConversationList
            │   │   └── ChatWindow
            │   │       └── MessageList + Input
            │   ├── ProfilePage
            │   │   ├── ProfileHeader
            │   │   └── PostGrid (Posts / Saved tabs)
            │   ├── PostDetailPage
            │   │   └── Post + CommentSection
            │   ├── StoriesPage
            │   │   └── StoryViewer
            │   ├── SearchPage
            │   ├── NotificationsPage
            │   ├── ReelsPage
            │   │   └── Reel (full-screen player)
            │   ├── WatchPage
            │   │   ├── WatchRoomList
            │   │   ├── WatchRoomView
            │   │   └── WatchCall (WebRTC overlay)
            │   └── Settings, Blocked, Muted, Saved, etc.
            └── Mobile Bottom Nav (lg-)
                ├── Home, Search, Reels, Create(+), Messages, Profile
```

---

## Component List

### Layout Components

| Component | File | Role |
|-----------|------|------|
| `AppShell` | `components/AppShell.tsx` | Main layout with sidebar, header, mobile nav, theme toggle |
| `Navbar` | `components/Navbar.tsx` | Alternative nav (kept for flexibility) |
| `ErrorBoundary` | `components/ErrorBoundary.tsx` | Catches render errors, shows retry UI |

### Feed Components

| Component | File | Role |
|-----------|------|------|
| `Post` | `components/Post.tsx` | Post card with like, comment, share, save, menu, double-tap like |
| `CreatePost` | `components/CreatePost.tsx` | Modal for creating posts with image upload + client-side compression |
| `Stories` | `components/Stories.tsx` | Horizontal stories carousel with gradient rings |
| `SuggestedUsers` | `components/SuggestedUsers.tsx` | Follow suggestions sidebar |
| `CommentSection` | `components/CommentSection.tsx` | Comment list + input for post detail page |

### Reels Components

| Component | File | Role |
|-----------|------|------|
| `Reel` | `components/Reel.tsx` | Full-screen vertical video player with interactions |

### Watch Together Components

| Component | File | Role |
|-----------|------|------|
| `WatchPlayer` | `components/WatchPlayer.tsx` | YouTube embed player with sync controls |
| `WatchRoomView` | `components/WatchRoomView.tsx` | Complete watch room UI with player, chat, participants |
| `WatchCall` | `components/WatchCall.tsx` | WebRTC video call overlay |
| `CreateWatchRoom` | `components/CreateWatchRoom.tsx` | Room creation form |

### Utility Components

| Component | File | Role |
|-----------|------|------|
| `Skeleton` | `components/Skeleton.tsx` | 15 skeleton variants for loading states |

---

## Dynamic Imports

For performance, heavy components are loaded lazily using `next/dynamic`:

```typescript
const Post = dynamic(() => import("@/components/Post"));
const CreatePost = dynamic(() => import("@/components/CreatePost"), { ssr: false });
const Stories = dynamic(() => import("@/components/Stories"), { 
  loading: () => <StoriesSkeleton />
});
```

---

## State Sharing Between Components

```
AppShell
  ├── Reads: useSession(), useChatStore (notifications, conversations)
  ├── Sets: showCreatePost (triggers CreatePost modal)
  │
  FeedPage
  ├── Reads: useChatStore (showCreatePost)
  ├── Sets: usePostStore (posts)
  │
  Post
  ├── Reads: useSession(), useTheme(), useChatStore (share)
  ├── Sets: none (callbacks passed via props)
  │
  ChatPage
  ├── Reads: useSession(), useChatStore (onlineUsers)
  ├── Connects: getSocket() (Ably)
  │
  WatchRoomView / WatchCall
  ├── Reads/Writes: useWatchStore (WebRTC state)
```

---

> 📸 _Add component hierarchy diagram: `../assets/architecture/component-tree.png`_
