# Authentication

## Overview

Blaze uses **NextAuth.js v4** with a dual-provider strategy:
1. **Credentials Provider** — email/password with bcrypt hashing
2. **Google OAuth Provider** — one-click sign-in via Google

---

## Flow Details

### Sign Up (Credentials)
```
1. User fills registration form (username, email, password, gender)
2. Client-side validation via Zod schema
3. POST /api/user/register
4. Server hashes password with bcrypt (10 rounds)
5. User document created in MongoDB
6. Email verification OTP sent
7. User redirected to /verify-email
```

### Sign In (Credentials)
```
1. User enters email + password
2. NextAuth authorize() checks:
   a. User exists in DB
   b. Email is verified
   c. Password matches bcrypt hash
3. JWT token created with user.id
4. Session cookie set
5. Redirect to /feed
```

### Google OAuth
```
1. User clicks "Continue with Google"
2. NextAuth redirects to Google consent screen
3. On approval, Google sends back profile data
4. signIn callback checks if user exists:
   - New user: auto-created with Google data
   - Existing user: linked and logged in
5. JWT token created
6. Redirect to /feed
```

---

## Security Measures

| Measure | Implementation |
|---------|---------------|
| **Password hashing** | bcrypt with 10 salt rounds |
| **Email verification** | OTP-based verification before first login |
| **Session strategy** | JWT (stateless, no database lookups on every request) |
| **Route protection** | NextAuth middleware on all protected routes |
| **Rate limiting** | In-memory limiter on auth endpoints |

---

## Session Data

The JWT session includes:
```typescript
interface Session {
  user: {
    id: string;
    name: string;     // username
    email: string;
    image: string;     // ProfilePicture URL
  };
}
```

On every session fetch, the `session` callback refreshes the user's profile data (username, avatar) from the database.

---

## Email Verification

```typescript
// lib/otp.ts — OTP generation
import { authenticator } from "otplib";

// lib/email.ts — Email sending via Nodemailer
// Sends verification email with 6-digit OTP
```

---

> 📸 _Add auth flow screenshot: `../assets/screenshots/login.png`_
