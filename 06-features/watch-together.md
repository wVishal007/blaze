# Watch Together (YouTube + WebRTC)

## Overview

The Watch Together feature combines **synchronized YouTube video playback** with **WebRTC peer-to-peer video/audio calls** — allowing users to watch videos simultaneously while seeing and hearing each other.

---

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  User A     │     │   Ably CDN  │     │  User B     │
│             │◄────┤  (signaling)├────►│             │
│  YouTube    │     └──────┬──────┘     │  YouTube    │
│  Player     │            │            │  Player     │
│             │            │            │             │
│  WebRTC Peer│◄───────────────────────►│  WebRTC Peer│
│  (simple)   │    P2P Video/Audio      │  (simple)   │
└─────────────┘                          └─────────────┘
```

### Components

| Component | File | Role |
|-----------|------|------|
| `WatchPlayer` | `components/WatchPlayer.tsx` | YouTube embed via iframe, playback controls |
| `WatchRoomView` | `components/WatchRoomView.tsx` | Full room UI: player, participants, chat, call |
| `WatchCall` | `components/WatchCall.tsx` | WebRTC call overlay with local/remote video |
| `CreateWatchRoom` | `components/CreateWatchRoom.tsx` | Room creation form (name + YouTube URL) |

---

## Key Features

### 1. Synchronized YouTube Playback
- YouTube iframe embed API
- Real-time sync via Ably
- Play, pause, seek events broadcast to all participants
- Host controls playback; guests follow

### 2. WebRTC Video/Audio Calls
- Peer-to-peer connections via `simple-peer`
- Google STUN servers for NAT traversal
- Up to 5 simultaneous participants
- Toggle microphone/camera independently
- Local video preview before joining

### 3. Room Chat
- Text chat alongside video
- Messages broadcast to all room participants
- Persisted for session duration

### 4. Participant Management
- Join/leave room
- See all active participants
- View participant list with avatars

---

## WebRTC Implementation

```typescript
// lib/webrtc.ts
export async function createPeer(initiator, stream, signalCallback) {
  const SimplePeer = (await import("simple-peer")).default;
  const peer = new SimplePeer({
    initiator,
    stream,          // Local media stream
    trickle: true,
    config: {
      iceServers: [
        { urls: "stun:stun.l.google.com:19302" },
        { urls: "stun:stun1.l.google.com:19302" },
      ],
    },
  });
  peer.on("signal", signalCallback);
  return peer;
}
```

### Call Flow
```
1. User A creates room → gets local media stream
2. User A creates peer (initiator=true) → generates offer signal
3. Offer sent via Ably to User B
4. User B creates peer (initiator=false) → receives offer → generates answer
5. Answer sent back via Ably
6. ICE candidates exchanged → direct P2P connection established
7. Video/audio streams flow directly between peers
```

---

## Watch Room Model

```
{
  name: string,
  creator: ref → User,
  participants: [{ user: ref → User, joinedAt: Date }],
  youtubeVideoId: string,
  isPlaying: boolean,
  currentTime: number,
  playbackRate: number,
  isActive: boolean
}
```

---

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/watch-rooms` | List active rooms |
| POST | `/api/watch-rooms` | Create room |
| GET | `/api/watch-rooms/[id]` | Get room details |
| POST | `/api/watch-rooms/[id]/join` | Join room |
| POST | `/api/watch-rooms/[id]/leave` | Leave room |
| PUT | `/api/watch-rooms/[id]/sync` | Sync playback state |
| POST | `/api/watch-rooms/[id]/chat` | Send chat message |

---

## Watch Store (`store/watchStore.ts`)

Manages all WebRTC state:
- `activeRoom`, `participants`
- `peers` Map — all WebRTC peer connections
- `remoteStreams` Map — incoming video streams
- `localStream` — local camera/mic stream
- `isMicOn`, `isCamOn` — toggle states
- `messages` — room chat history

---

> 📸 _Add Watch Together screenshots: `../assets/screenshots/watch-together.png`_
