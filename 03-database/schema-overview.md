# Database Schema Overview

Blaze uses **MongoDB** with **Mongoose ODM** across 15 models. Below is the complete schema landscape with relationships.

---

## Entity Relationship Overview

```
┌───────────┐     ┌────────────┐     ┌─────────────┐
│   User    │────>│   Post     │────>│  Comment    │
│           │     │            │     │             │
│ followers │     │  author    │     │  author     │
│ following │     │  likes[]   │     │  post       │
│ posts[]   │     │  comments[]│     │  likes[]    │
│ saved[]   │     │  tags[]    │     └─────────────┘
│ stories[] │     └────────────┘
└─────┬─────┘
      │
      │ ┌──────────────┐    ┌─────────────┐
      ├─>│ Conversation │───>│  Message    │
      │  │              │    │             │
      │  │ participants │    │ senderID    │
      │  │ messages[]   │    │ recieverID  │
      │  └──────────────┘    │ conversation│
      │                      └─────────────┘
      │ ┌────────────┐    ┌──────────────────┐
      ├─>│   Story   │───>│  StoryReply      │
      │  │           │    │                  │
      │  │ author    │    │  story, author   │
      │  │ viewers[] │    │  message         │
      │  └────────────┘    └──────────────────┘
      │ ┌────────────┐    ┌───────────────┐
      ├─>│ Notifictn │    │  FollowRequest │
      │  │           │    │               │
      │  │ user      │    │  from, to     │
      │  │ sender    │    │  status       │
      │  └────────────┘    └───────────────┘
      │ ┌────────────┐    ┌──────────────┐
      ├─>│ UserBlock │    │  Highlight   │
      │  │           │    │              │
      │  │ blocker   │    │  user        │
      │  │ blocked   │    │  stories[]   │
      │  └────────────┘    └──────────────┘
      │ ┌────────────┐    ┌──────────────┐
      ├─>│ Hashtag   │    │  PostReport  │
      │  │           │    │              │
      │  │ posts[]   │    │  post        │
      │  └────────────┘    │  reporter    │
      │                    └──────────────┘
      │ ┌────────────┐
      └─>│   Reel    │
         │           │
         │ author    │
         │ likes[]   │
         └────────────┘

  ┌────────────────────┐
  │    WatchRoom       │
  │                    │
  │ creator            │
  │ participants[]     │
  │ youtubeVideoId     │
  └────────────────────┘
```

---

## Model Summary

| # | Model | Collection | Key References | Key Features |
|---|-------|-----------|----------------|--------------|
| 1 | **User** | `users` | posts, stories, followers, following, saved | 18 fields, compound indexes, text index |
| 2 | **Post** | `posts` | author, likes, comments | Image/video, location, tags, text index |
| 3 | **Comment** | `comments` | author, post, likes | Timestamps |
| 4 | **Story** | `stories` | author, viewers, likes | **TTL index** auto-expires after 24h |
| 5 | **Conversation** | `conversations` | participants, messages | Simple participant array |
| 6 | **Message** | `messages` | senderID, recieverID | Supports text, image, PostMessage, sharedProfile, read receipts |
| 7 | **Notification** | `notifications` | user, sender, post, comment | Unique compound index (user+sender+type) |
| 8 | **Hashtag** | `hashtags` | posts | postCount, trending flag, compound indexes |
| 9 | **FollowRequest** | `followrequests` | from, to | Unique compound index, status field |
| 10 | **Highlight** | `highlights` | user, stories | Cover image, title |
| 11 | **StoryReply** | `storyreplies` | story, author | Text reply |
| 12 | **PostReport** | `postreports` | post, reporter | Reason enum, status workflow |
| 13 | **UserBlock** | `userblocks` | blocker, blocked | Unique compound index |
| 14 | **Reel** | `reels` | author, likes, comments | Video, music metadata, viewCount, duration |
| 15 | **WatchRoom** | `watchrooms` | creator, participants | YouTube video sync, playback state |

---

> 📸 _Add ER diagram: `../assets/database/er-diagram.png`_
