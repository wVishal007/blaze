# State Management

Blaze uses a hybrid approach with **Zustand** for global state and **React Context** for provider-based state.

---

## Zustand Stores

### 1. Auth Store (`store/authStore.ts`)

Persisted to localStorage for session continuity.

```typescript
interface AuthState {
  user: User | null;          // { id, name, email, image, username }
  setUser: (user) => void;    // Update user data
  clearUser: () => void;      // Logout cleanup
}
```

**Persistence**: Uses `zustand/middleware/persist` with key `auth-storage`.
**Consumed by**: AppShell (profile display), Post (owner check), Chat (sender identity)

---

### 2. Chat Store (`store/chatStore.ts`)

The most feature-rich store. Manages real-time state.

```typescript
interface ChatState {
  // Online presence
  onlineUsers: string[];
  isUserOnline: (userId) => boolean;

  // Notifications
  notifications: Notification[];
  notificationCount: number;
  
  // Conversations
  conversations: Conversation[];
  conversationsFetched: boolean;
  selectedConversation: Conversation | null;

  // UI
  showCreatePost: boolean;
}
```

**Actions**: `setOnlineUsers`, `addNotification`, `setConversations`, `updateConversationUnread`, `updateConversationLastMessage`, `decrementConversationUnread`, `setShowCreatePost`

**Consumed by**: AppShell (badges), Navbar, Post (share), ChatPage (online status)

---

### 3. Post Store (`store/postStore.ts`)

Simple cache for feed posts with optimistic updates.

```typescript
interface PostState {
  posts: any[];
  setPosts: (posts) => void;
  addPost: (post) => void;
  updatePost: (postId, updates) => void;
  removePost: (postId) => void;
}
```

---

### 4. Watch Store (`store/watchStore.ts`)

Manages WebRTC state for the Watch Together feature.

```typescript
interface WatchState {
  activeRoom: Room | null;
  participants: Participant[];
  peers: Map<string, Peer>;        // WebRTC peer connections
  remoteStreams: Map<string, MediaStream>;
  localStream: MediaStream | null;
  isMicOn: boolean;
  isCamOn: boolean;
  messages: ChatMessage[];
  
  // Actions
  toggleMic, toggleCam, cleanup;
  addPeer, removePeer;
  setRemoteStream, removeRemoteStream;
}
```

**Consumed by**: WatchRoomView, WatchCall, WatchPlayer

---

## React Contexts

### 1. Theme Context (`context/ThemeContext.tsx`)

```typescript
interface ThemeContextType {
  theme: "light" | "dark";
  colors: Theme["colors"];    // All CSS variable values
  setTheme: (theme) => void;
}
```

- Persisted to localStorage (`blaze-theme`)
- Sets CSS variables on `document.documentElement`
- Exposes color values for inline styles
- Toggle between dark/light with smooth transitions

### 2. Ably Context (`context/AblyContext.tsx`)

```typescript
interface AblyContextType {
  client: Ably.Realtime | null;
  isConnected: boolean;
  publish: (channelName, event, data) => void;
}
```

- Connects to Ably when user is authenticated
- Manages connection lifecycle
- Provides `publish` helper
- Channel: `social-app` (presence + messaging)

---

## State Flow Diagram

```
                    ┌──────────────────┐
                    │   Ably Realtime  │
                    │   (WebSocket)    │
                    └────────┬─────────┘
                             │ events
                             ▼
                    ┌──────────────────┐
                    │   Chat Store     │
                    │   (Zustand)      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ AppShell  │  │ ChatPage │  │  Post    │
        │ (badges)  │  │ (msgs)   │  │ (share)  │
        └──────────┘  └──────────┘  └──────────┘

                    ┌──────────────────┐
                    │   Auth Store     │
                    │   (Zustand)      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ AppShell │  │  Post    │  │  Chat    │
        │ (avatar) │  │ (owner)  │  │ (sender) │
        └──────────┘  └──────────┘  └──────────┘
```
