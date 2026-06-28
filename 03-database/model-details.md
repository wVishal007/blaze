# Model Details

---

## 1. User Model

**File:** `models/user.model.ts`
**Collection:** `users`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `username` | String | unique, required, lowercase | Display name |
| `email` | String | unique, required, lowercase | Login identifier |
| `password` | String | required (hashed with bcrypt) | Auth credential |
| `ProfilePicture` | String | optional | Cloudinary URL |
| `Bio` | String | optional, max 150 chars | User biography |
| `gender` | String | "male" \| "female" | Profile info |
| `followers` | ObjectId[] | ref: "User" | Users following this user |
| `following` | ObjectId[] | ref: "User" | Users this user follows |
| `posts` | ObjectId[] | ref: "Post" | Posts created by user |
| `saved` | ObjectId[] | ref: "Post" | Posts saved by user |
| `stories` | ObjectId[] | ref: "Story" | Stories created by user |
| `isPrivate` | Boolean | default: false | Private account mode |
| `isVerified` | Boolean | default: false | Verification badge |
| `isEmailVerified` | Boolean | default: false | Email confirmation |
| `blockedUsers` | ObjectId[] | ref: "User" | Users blocked by this user |
| `mutedUsers` | ObjectId[] | ref: "User" | Users muted by this user |
| `highlights` | ObjectId[] | ref: "Highlight" | Story highlights |
| `lastActive` | Date | — | Online status tracking |

**Indexes:**
- `username` (unique)
- `email` (unique)
- `isPrivate`, `isVerified`
- `followers`, `following` (for social graph queries)
- `createdAt`, `lastActive`

---

## 2. Post Model

**File:** `models/post.model.ts`
**Collection:** `posts`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `caption` | String | default: "", max 2200 chars | Post text content |
| `image` | String | required | Cloudinary URL |
| `author` | ObjectId | ref: "User", required | Post creator |
| `likes` | ObjectId[] | ref: "User" | Users who liked |
| `comments` | ObjectId[] | ref: "Comment" | Comments array |
| `location` | String | optional | Location tag |
| `tags` | String[] | optional | Hashtag array |
| `mentions` | ObjectId[] | ref: "User" | Mentioned users |
| `mediaType` | String | "image" \| "video" | Media type |
| `video` | String | optional | Cloudinary video URL |
| `viewCount` | Number | default: 0 | View counter |
| `shareCount` | Number | default: 0 | Share counter |
| `isEdited` | Boolean | default: false | Caption edited |
| `isArchived` | Boolean | default: false | Archived status |

**Indexes:** Text index on `caption` and `tags`, compound on `author+createdAt`

---

## 3. Comment Model

**File:** `models/comment.model.ts`
**Collection:** `comments`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `text` | String | required, max 500 chars | Comment content |
| `author` | ObjectId | ref: "User", required | Commenter |
| `post` | ObjectId | ref: "Post", required | Parent post |
| `likes` | ObjectId[] | ref: "User" | Users who liked comment |

**Timestamps:** `createdAt`, `updatedAt`

---

## 4. Story Model

**File:** `models/story.model.ts`
**Collection:** `stories`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `image` | String | required | Cloudinary URL |
| `author` | ObjectId | ref: "User", required | Story creator |
| `expiresAt` | Date | required | Auto-delete after 24h |
| `viewers` | ObjectId[] | ref: "User" | Users who viewed |
| `likes` | ObjectId[] | ref: "User" | Users who liked |
| `isArchived` | Boolean | default: false | Archived to highlight |
| `replyAllowed` | Boolean | default: true | Allow replies |

**Special:** TTL index on `expiresAt` — MongoDB auto-deletes expired documents

---

## 5. Message Model

**File:** `models/message.model.ts`
**Collection:** `messages`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `senderID` | ObjectId | ref: "User", required | Message sender |
| `recieverID` | ObjectId | ref: "User", required | Message receiver |
| `message` | String | optional, max 1000 chars | Text content |
| `image` | String | optional | Image URL |
| `PostMessage` | ObjectId | ref: "Post", optional | Shared post |
| `sharedProfile` | ObjectId | ref: "User", optional | Shared user profile |
| `readBy` | ObjectId[] | ref: "User" | Read receipts |

Note: `message` and `image` are both optional, but at least one must be present.

---

## 6. Conversation Model

**File:** `models/conversation.model.ts`
**Collection:** `conversations`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `participants` | ObjectId[] | ref: "User", required (2) | Users in conversation |
| `messages` | ObjectId[] | ref: "Message" | Messages in thread |

---

## 7. Notification Model

**File:** `models/notification.model.ts`
**Collection:** `notifications`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `user` | ObjectId | ref: "User", required | Notification recipient |
| `sender` | ObjectId | ref: "User", required | Triggering user |
| `type` | String | enum, required | "follow", "like", "comment", "mention", "follow_request", "accept_request" |
| `post` | ObjectId | ref: "Post", optional | Related post |
| `comment` | ObjectId | ref: "Comment", optional | Related comment |
| `read` | Boolean | default: false | Read status |

**Indexes:** Unique compound on `user+sender+type` (prevents duplicate notifications)

---

## 8. Hashtag Model

**File:** `models/hashtag.model.ts`
**Collection:** `hashtags`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `name` | String | unique, required, lowercase | Tag name |
| `postCount` | Number | default: 0 | Number of posts |
| `posts` | ObjectId[] | ref: "Post" | Posts with tag |
| `trending` | Boolean | default: false | Trending flag |

**Indexes:** `postCount` descending, compound `trending+postCount`

---

## 9. FollowRequest Model

**File:** `models/followRequest.model.ts`
**Collection:** `followrequests`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `from` | ObjectId | ref: "User", required | Requester |
| `to` | ObjectId | ref: "User", required | Target user |
| `status` | String | "pending" \| "accepted" \| "rejected", default: "pending" | Request status |

**Indexes:** Unique compound on `from+to`, compound on `to+status`

---

## 10. Highlight Model

**File:** `models/highlight.model.ts`
**Collection:** `highlights`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `user` | ObjectId | ref: "User", required | Owner |
| `title` | String | required, max 20 chars | Highlight name |
| `stories` | ObjectId[] | ref: "Story" | Stories in highlight |
| `coverImage` | String | optional | Custom cover URL |

---

## 11. UserBlock Model

**File:** `models/userBlock.model.ts`
**Collection:** `userblocks`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `blocker` | ObjectId | ref: "User", required | User doing the blocking |
| `blocked` | ObjectId | ref: "User", required | Blocked user |

**Indexes:** Unique compound on `blocker+blocked`

---

## 12. StoryReply Model

**File:** `models/storyReply.model.ts`
**Collection:** `storyreplies`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `story` | ObjectId | ref: "Story", required | Target story |
| `author` | ObjectId | ref: "User", required | Replier |
| `message` | String | required, max 500 chars | Reply text |

---

## 13. PostReport Model

**File:** `models/postReport.model.ts`
**Collection:** `postreports`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `post` | ObjectId | ref: "Post", required | Reported post |
| `reporter` | ObjectId | ref: "User", required | Reporter |
| `reason` | String | enum, required | "spam", "harassment", "violence", "misinformation", "copyright", "other" |
| `description` | String | optional, max 1000 chars | Additional details |
| `status` | String | "pending" \| "reviewed" \| "dismissed" \| "action_taken", default: "pending" | Moderation status |

---

## 14. Reel Model

**File:** `models/reel.model.ts`
**Collection:** `reels`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `video` | String | required | Cloudinary video URL |
| `thumbnail` | String | optional | Video thumbnail |
| `caption` | String | optional, max 2200 chars | Reel caption |
| `author` | ObjectId | ref: "User", required | Creator |
| `likes` | ObjectId[] | ref: "User" | Users who liked |
| `comments` | ObjectId[] | ref: "Comment" | Comments |
| `tags` | String[] | optional | Hashtags |
| `mentions` | ObjectId[] | ref: "User" | Mentions |
| `viewCount` | Number | default: 0 | View counter |
| `shareCount` | Number | default: 0 | Share counter |
| `duration` | Number | optional | Seconds |
| `music` | String | optional | Music URL |
| `musicTitle` | String | optional | Song title |
| `musicArtist` | String | optional | Artist name |
| `isEdited` | Boolean | default: false | Edited indicator |

**Indexes:** `tags`, `viewCount`, `createdAt`, compound `author+createdAt`

---

## 15. WatchRoom Model

**File:** `models/watchRoom.model.ts`
**Collection:** `watchrooms`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `name` | String | required | Room name |
| `creator` | ObjectId | ref: "User", required | Room creator |
| `participants` | Array | see below | Active participants |
| `youtubeVideoId` | String | required | YouTube video ID |
| `isPlaying` | Boolean | default: false | Playback state |
| `currentTime` | Number | default: 0 | Sync timestamp |
| `playbackRate` | Number | default: 1 | Playback speed |
| `isActive` | Boolean | default: true | Room status |

**Participant Sub-document:**
| Field | Type | Description |
|-------|------|-------------|
| `user` | ObjectId, ref: "User" | Participant |
| `joinedAt` | Date | Join timestamp |

---

> 📸 _Add detailed ER diagram: `../assets/database/er-diagram.png`_
