# Deployment Guide

## Prerequisites

- Node.js 18+ installed
- A **MongoDB Atlas** account (free tier works)
- A **Cloudinary** account (free tier)
- An **Ably** account (free tier: 6M messages/month)
- A **Vercel** account (for deployment)
- (Optional) A **Google Cloud Console** project for OAuth

---

## Local Development Setup

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd social
npm install
```

### 2. Environment Variables

Create a `.env` file in the project root:

```env
# MongoDB
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/social

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<generate-a-random-secret>

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Ably Realtime
ABLY_API_KEY=your_ably_api_key
NEXT_PUBLIC_ABLY_CLIENT_KEY=your_ably_client_key

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# SMTP for email verification
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASS=your_app_password
```

### 3. Run Development Server

```bash
npm run dev
```

Visit `http://localhost:3000`

---

## Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | ✅ | MongoDB connection string |
| `NEXTAUTH_SECRET` | ✅ | JWT signing secret |
| `NEXTAUTH_URL` | ✅ | App URL (for Vercel: production URL) |
| `CLOUDINARY_CLOUD_NAME` | ❌* | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | ❌* | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | ❌* | Cloudinary API secret |
| `ABLY_API_KEY` | ❌* | Ably server API key |
| `NEXT_PUBLIC_ABLY_CLIENT_KEY` | ❌* | Ably client-side key |
| `GOOGLE_CLIENT_ID` | ❌ | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | ❌ | Google OAuth client secret |
| `SMTP_HOST` | ❌ | SMTP server hostname |
| `SMTP_PORT` | ❌ | SMTP server port |
| `SMTP_USER` | ❌ | SMTP username |
| `SMTP_PASS` | ❌ | SMTP password |

*\*Required for image upload and real-time features*

---

## Vercel Deployment

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-github-repo>
git push -u origin main
```

### 2. Connect to Vercel
1. Go to [vercel.com](https://vercel.com) → New Project
2. Import your GitHub repository
3. Leave build settings as default (Vercel auto-detects Next.js)
4. Add environment variables
5. Deploy

### 3. Configure Domains (Optional)
- Add custom domain in Vercel dashboard
- Update `NEXTAUTH_URL` to match your domain

---

## Production Checklist

- [ ] All environment variables set in Vercel dashboard
- [ ] MongoDB Atlas IP whitelist includes `0.0.0.0/0` (or Vercel IPs)
- [ ] `NEXTAUTH_URL` set to production URL
- [ ] Ably API keys set for production
- [ ] Cloudinary credentials configured
- [ ] Google OAuth redirect URIs updated (if using Google auth)
- [ ] SMTP configured for email verification
- [ ] Rate limiting tuned for production traffic
- [ ] Image optimization configured for production

---

## NPM Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start development server (localhost:3000) |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run clean` | Remove `.next` build cache |
| `npm run rebuild` | Clean + rebuild |

---

## File Size Information

| Category | Size |
|----------|------|
| Production build | ~1.2 MB (JS) + CSS |
| Initial page load | ~80 KB (gzipped) |
| Node modules | ~400 MB (dev) |
| Docker image (if used) | ~500 MB |

---

> 📸 _Add deployment architecture diagram: `../assets/architecture/deployment.png`_
