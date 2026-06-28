# API Endpoints Reference

---

## Authentication

### NextAuth Handler
```
GET|POST /api/auth/[...nextauth]
```
Handles all NextAuth flows: sign in, sign out, session, callbacks.
- Credentials provider: email + password
- Google OAuth provider: Google sign-in

### User Registration
```
POST /api/user/register
Body: { username, email, password, gender }
Response: { success, message }
```

---

## Users

### Get Suggested Users
```
GET /api/user/suggested
Response: { success, users: [...], hasMore }
```

### Get User Profile
```
GET /api/user/[id]
Response: { success, user: {...}, posts: [...] }
```

### Follow/Unfollow User
```
POST /api/user/follow/[id]
Response: { success, message, isFollowing }
```

### Update Profile
```
PUT /api/user/update
Body: { username?, Bio?, ProfilePicture?, email?, gender? }
Response: { success, user }
```

### Update Settings
```
PUT /api/user/settings
Body: { isPrivate?, Bio?, ProfilePicture? }
Response: { success, user }
```

### Mute/Unmute User
```
POST /api/user/mute/[id]
Response: { success, isMuted }
```

### Get Muted Users
```
GET /api/user/mute
Response: { success, mutedUsers: [...] }
```

---

## Posts

### Get Posts (Following Feed)
```
GET /api/posts/following?page=1&limit=10
Response: { success, posts: [...], hasMore }
```

### Get Explore Feed
```
GET /api/posts/explore?page=1&limit=10&sort=trending|popular|recent
Response: { success, posts: [...], hasMore }
```

### Get Current User's Posts
```
GET /api/posts/user?page=1&limit=10
Response: { success, posts: [...], hasMore }
```

### Create Post
```
POST /api/posts
Body: FormData { image, caption?, location?, tags?, mediaType?, video? }
Response: { success, post }
```

### Get Single Post
```
GET /api/posts/[id]
Response: { success, post }
```

### Delete Post
```
DELETE /api/posts/[id]
Response: { success, message }
```

### Edit Post
```
PUT /api/posts/[id]/edit
Body: { caption?, location? }
Response: { success, post }
```

### Toggle Archive
```
PUT /api/posts/[id]/archive
Response: { success, post, message }
```

### Like/Unlike Post
```
POST /api/posts/[id]/like
Response: { success, liked, likesCount }
```

### Get Post Likes
```
GET /api/posts/[id]/like
Response: { success, likes: [...] }
```

### Save/Unsave Post
```
POST /api/posts/[id]/save
Response: { success, saved }
```

### Get/Add Comments
```
GET /api/posts/[id]/comment
Response: { success, comments: [...] }

POST /api/posts/[id]/comment
Body: { text }
Response: { success, comment }
```

---

## Stories

### Get Stories
```
GET /api/stories
Response: { success, stories: [...] }
```

### Create Story
```
POST /api/stories
Body: FormData { image }
Response: { success, story }
```

### Like Story
```
POST /api/stories/[id]/like
Response: { success, liked }
```

### View Story
```
POST /api/stories/[id]/view
Response: { success }
```

---

## Conversations

### Get All Conversations
```
GET /api/conversations
Response: { success, conversations: [...] }
```

### Get Messages with User
```
GET /api/conversations/[userId]
Response: { success, messages: [...] }
```

### Send Message
```
POST /api/conversations/[userId]
Body: { message?, image?, PostMessage?, sharedProfile? }
Response: { success, message, conversationId? }
```

### Start New Conversation
```
POST /api/conversations/start/[userId]
Body: { message?, PostMessage? }
Response: { success, message, conversationId }
```

### Mark Messages as Read
```
PUT /api/conversations/[id]/read
Body: { userId }
Response: { success }
```

---

## Notifications

### Get Notifications
```
GET /api/notifications
Response: { success, notifications: [...], unreadCount }
```

### Mark All as Read
```
PUT /api/notifications/read-all
Response: { success }
```

---

## Search

### Search Users & Posts
```
GET /api/search?q=query&type=users|posts|all&page=1&limit=10
Response: { success, users?: [...], posts?: [...] }
```

---

## Hashtags

### Search/Trending Hashtags
```
GET /api/hashtags?q=query&trending=true
Response: { success, hashtags: [...] }
```

### Get Hashtag with Posts
```
GET /api/hashtags/[tag]
Response: { success, hashtag, posts: [...] }
```

---

## Highlights

### Get User Highlights
```
GET /api/highlights
Response: { success, highlights: [...] }
```

### Create Highlight
```
POST /api/highlights
Body: { title, storyIds, coverImage? }
Response: { success, highlight }
```

### Update/Delete Highlight
```
PUT|DELETE /api/highlights/[id]
```

---

## Comments (Likes)

### Like Comment
```
GET|POST /api/comments/[id]/like
Response: { success, likes: [...] }
```

---

## Story Replies

### Get/Add Story Reply
```
GET|POST /api/story-replies
GET Response: { success, replies: [...] }
POST Body: { storyId, message }
POST Response: { success, reply }
```

---

## Follow Requests

### Get Pending Requests
```
GET /api/follow-requests
Response: { success, requests: [...] }
```

### Accept/Reject
```
PUT /api/follow-requests/[id]
Body: { action: "accept" | "reject" }
Response: { success }
```

---

## Blocks

### Get Blocked Users
```
GET /api/blocks
Response: { success, blockedUsers: [...] }
```

### Block/Unblock
```
POST /api/blocks/[id]
Response: { success, isBlocked }
```

---

## Reports

### Get User's Reports
```
GET /api/reports
Response: { success, reports: [...] }
```

### Report Post
```
POST /api/reports
Body: { postId, reason, description? }
Response: { success, report }
```

---

## Reels

### Get Reels
```
GET /api/reels?page=1&limit=10
Response: { success, reels: [...], hasMore }
```

### Create Reel
```
POST /api/reels
Body: FormData { video, caption?, thumbnail? }
Response: { success, reel }
```

### Get Single Reel
```
GET /api/reels/[id]
```

### Delete Reel
```
DELETE /api/reels/[id]
```

### Get/Add Reel Likes
```
GET|POST /api/reels/[id]/like
```

---

## Watch Rooms

### Get Active Rooms
```
GET /api/watch-rooms
Response: { success, rooms: [...] }
```

### Create Room
```
POST /api/watch-rooms
Body: { name, youtubeVideoId }
Response: { success, room }
```

### Get Room Details
```
GET /api/watch-rooms/[id]
Response: { success, room }
```

### Join/Leave Room
```
POST /api/watch-rooms/[id]/join
POST /api/watch-rooms/[id]/leave
```

### Sync Playback State
```
PUT /api/watch-rooms/[id]/sync
Body: { isPlaying, currentTime, playbackRate }
```

### Send Chat Message
```
POST /api/watch-rooms/[id]/chat
Body: { text }
Response: { success, message: { userId, username, text, timestamp } }
```

---

## Ably Token

### Get Ably Auth Token
```
GET /api/ably-token
Response: { success, token }
```
