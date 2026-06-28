# Technology Stack

## Core Framework

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 15.3.9 | Full-stack React framework with App Router, server components, API routes, and middleware |
| **TypeScript** | 5.7 | Type-safe development across the entire codebase |
| **React** | 19 | UI component library |

**Why Next.js?** The App Router provides a unified model for page routing, API routes, and middleware — eliminating the need for a separate backend framework. Server components reduce client-side JavaScript, and the built-in image optimization, font system, and sitemap generation are invaluable for a social media app.

---

## Database & Storage

| Technology | Version | Purpose |
|------------|---------|---------|
| **MongoDB** | — | NoSQL document database for flexible social graph data |
| **Mongoose** | 8.12 | ODM with schema validation, population, and indexing |
| **Cloudinary** | 2.6 | Cloud-based image/video storage, transformation, and CDN |
| **Sharp** | 0.33 | Server-side image resizing and optimization |

**Why MongoDB?** Social media data is inherently graph-like and schema-flexible. Posts, comments, likes, and followers don't fit neatly into relational tables. MongoDB's document model allows embedding related data and using references with Mongoose's `populate()`.

---

## Authentication

| Technology | Version | Purpose |
|------------|---------|---------|
| **NextAuth.js** | 4.24 | Full authentication with Credentials + Google OAuth |
| **bcryptjs** | 3.0 | Password hashing and verification |
| **otplib** | 13.4 | OTP generation for email verification |

**Why NextAuth?** It's the de facto standard for Next.js authentication. It handles JWT sessions, OAuth flows, and middleware-based route protection out of the box.

---

## Real-time

| Technology | Version | Purpose |
|------------|---------|---------|
| **Ably Realtime** | 2.21 | WebSocket-based real-time messaging, presence tracking, and notifications |
| **simple-peer** | 9.11 | WebRTC peer-to-peer video/audio calls |

**Why Ably instead of Socket.io?** Socket.io requires a persistent Node.js server, which complicates deployment on serverless platforms like Vercel. Ably is a fully managed WebSocket service with a generous free tier — it works seamlessly with Vercel's serverless architecture.

---

## State Management

| Technology | Version | Purpose |
|------------|---------|---------|
| **Zustand** | 5.0 | Lightweight global state management (auth, chat, posts, watch) |
| **React Context** | — | Theme and Ably client contexts |

**Why Zustand?** Minimal boilerplate compared to Redux, excellent TypeScript support, built-in persistence middleware, and no provider wrapping required for most stores.

---

## UI & Styling

| Technology | Version | Purpose |
|------------|---------|---------|
| **Tailwind CSS** | 3.19 | Utility-first CSS framework |
| **Lucide React** | 0.509 | Consistent icon set |
| **React Icons** | 5.6 | Additional icon library (FontAwesome) |
| **Sonner** | 2.0 | Toast notifications |
| **clsx + tailwind-merge** | — | Conditional class name merging |

**Why Tailwind?** Rapid prototyping, consistent design tokens, built-in dark mode, and excellent performance (purges unused CSS in production).

---

## Validation

| Technology | Version | Purpose |
|------------|---------|---------|
| **Zod** | 4.3 | Runtime schema validation for API inputs and environment variables |

---

## Development Tools

| Tool | Purpose |
|------|---------|
| **ESLint** | Code linting with Next.js config |
| **PostCSS** | CSS processing with Tailwind plugin |
| **Vercel** | Deployment platform |

---

## Architecture Diagram

> 📸 _Add architecture diagram: `../assets/architecture/system-architecture.png`_
