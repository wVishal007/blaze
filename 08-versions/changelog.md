# Changelog

## v1.0.0 (Initial Release)

### Core Features
- [x] User authentication (Credentials + Google OAuth)
- [x] Email verification with OTP
- [x] User profiles with avatar, bio, followers/following
- [x] Post creation with image upload and client-side compression
- [x] Feed with infinite scroll (Following, Explore, My Posts)
- [x] Like, comment, save, share posts
- [x] Real-time messaging via Ably
- [x] Typing indicators and read receipts
- [x] 24-hour auto-expiring stories
- [x] Story viewer with tap navigation, likes, replies
- [x] Full-screen reels with video playback
- [x] Real-time notifications
- [x] Search users and posts
- [x] Hashtag support and trending
- [x] Dark/Light theme system
- [x] Responsive design (mobile + desktop)

### Social Features
- [x] Follow/unfollow with private account support
- [x] Follow requests for private accounts
- [x] User blocking and muting
- [x] Post reporting system
- [x] Suggested users
- [x] Saved posts collection
- [x] Story highlights

### Watch Together
- [x] YouTube synchronized playback
- [x] WebRTC peer-to-peer video/audio calls
- [x] Room creation and management
- [x] In-room text chat

### Technical
- [x] Next.js 15 App Router with route groups
- [x] TypeScript throughout
- [x] MongoDB with Mongoose (15 models)
- [x] Ably Realtime for WebSocket
- [x] Zustand state management (4 stores)
- [x] Cloudinary + Sharp image pipeline
- [x] Rate limiting on API routes
- [x] Skeleton loading for all pages
- [x] Dynamic imports for performance
- [x] Error boundaries
- [x] SEO sitemap
- [x] Vercel-ready configuration

---

## Future Releases

### v1.1.0 (Planned)
- [ ] Push notifications via Ably
- [ ] Message encryption
- [ ] Voice notes in chat
- [ ] Post scheduling
- [ ] Advanced search filters

### v2.0.0 (Planned)
- [ ] Mobile app (React Native)
- [ ] Live streaming
- [ ] Stories with video
- [ ] E-commerce integration
- [ ] Admin dashboard
- [ ] Analytics dashboard for users

---

## How to Version

This project follows [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH
```

| Increment | When |
|-----------|------|
| **MAJOR** | Incompatible API changes |
| **MINOR** | New features (backward-compatible) |
| **PATCH** | Bug fixes (backward-compatible) |

To create a new version:
```bash
git tag v1.1.0
git push origin v1.1.0
```
