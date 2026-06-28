# Blaze — Social Media Platform (Documentation)

> A full-stack, feature-rich social media platform built with **Next.js 15**, **MongoDB**, **Ably Realtime**, and **WebRTC**.

This folder contains the complete documentation for the Blaze project. It is organized to give recruiters, developers, and stakeholders a deep understanding of the system's architecture, features, and design decisions.

---

## Sections

| # | Section | Description |
|---|---------|-------------|
| 01 | [Overview](./01-overview/project-summary.md) | Project goals, key features, high-level description |
| 02 | [Architecture](./02-architecture/system-design.md) | System design, folder structure, data flow |
| 03 | [Database](./03-database/schema-overview.md) | All 15 Mongoose models, relationships, indexes |
| 04 | [API Reference](./04-api/overview.md) | RESTful API design, all endpoints documented |
| 05 | [Frontend](./05-frontend/component-architecture.md) | Component tree, state management, routing, UI design |
| 06 | [Features](./06-features/authentication.md) | Deep dives into each feature |
| 07 | [Deployment](./07-deployment/deployment-guide.md) | Setup, environment variables, deployment guides |
| 08 | [Versions](./08-versions/changelog.md) | Changelog and future roadmap |

---

## Quick Facts

| Attribute | Detail |
|-----------|--------|
| **Framework** | Next.js 15.3.9 (App Router) |
| **Language** | TypeScript |
| **Database** | MongoDB + Mongoose 8 |
| **Authentication** | NextAuth v4 (Credentials + Google OAuth) |
| **Real-time** | Ably Realtime (WebSocket) |
| **Media** | Cloudinary + Sharp |
| **Video Calls** | WebRTC via simple-peer |
| **State** | Zustand 5 + React Context |
| **Styling** | Tailwind CSS 3 (Dark/Light themes) |

---

## Visual Assets

Screenshots and diagrams are stored in the [`assets/`](./assets/) folder:

| Folder | Contents |
|--------|----------|
| [`assets/architecture/`](./assets/architecture/) | System architecture diagrams |
| [`assets/screenshots/`](./assets/screenshots/) | UI screenshots (feed, chat, profile, etc.) |
| [`assets/database/`](./assets/database/) | ER diagrams and schema visualizations |

---

*Documentation structure designed for clarity and technical depth.*
