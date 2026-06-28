# UI Design System

## Theme System

Blaze features a complete dark/light theme system powered by **CSS custom properties** defined on `:root` and `[data-theme="dark"]`.

### CSS Variable Architecture

```css
:root {
  /* Light Theme */
  --bg-primary: #ffffff;
  --bg-secondary: #f8f9fa;
  --bg-card: #ffffff;
  --text-primary: #0a0a0a;
  --text-secondary: #525252;
  --text-muted: #a1a1aa;
  --border: rgba(0, 0, 0, 0.08);
  --primary: #ef4444;
  --primary-hover: #dc2626;
  /* ... 25+ variables */
}

[data-theme="dark"] {
  /* Dark Theme */
  --bg-primary: #050505;
  --bg-secondary: #0a0a0a;
  --bg-card: #0f0f0f;
  --text-primary: #fafafa;
  --text-secondary: #a1a1aa;
  --text-muted: #525252;
  --border: rgba(255, 255, 255, 0.08);
  --primary: #ef4444;
}
```

### Tailwind Integration

Custom colors in `tailwind.config.ts` map directly to CSS variables:
```typescript
colors: {
  background: "var(--bg-primary)",
  foreground: "var(--text-primary)",
  card: "var(--bg-card)",
  primary: { DEFAULT: "var(--primary)", foreground: "var(--primary-foreground)" },
  secondary: { DEFAULT: "var(--bg-secondary)" },
  muted: { DEFAULT: "var(--bg-secondary)" },
  border: "var(--border)",
}
```

---

## Typography

| Usage | Font | Weight | Size |
|-------|------|--------|------|
| Headings | Clash Display | 500-700 | text-xl to text-3xl |
| Body | Inter | 400-600 | text-sm to text-base |
| Labels | Inter | 700 | text-[10px] uppercase |
| Buttons | Inter | 600 | text-sm |

---

## Core UI Components

### Cards
```css
.card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 1.5rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.card:hover { transform: translateY(-2px); }
```

### Buttons
```css
.btn-primary {
  background: var(--primary);
  color: white;
  border-radius: 999px;
  padding: 10px 20px;
  font-weight: 600;
}
.btn-secondary {
  background: transparent;
  border: 1px solid var(--border);
}
```

### Inputs
```css
.input {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: 1rem;
  padding: 12px 16px;
}
.input:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}
```

### Chat Bubbles
```css
.chat-bubble-sent {
  background: var(--primary);
  border-radius: 16px;
  border-bottom-right-radius: 6px;
}
.chat-bubble-received {
  background: var(--bg-secondary);
  border-radius: 16px;
  border-bottom-left-radius: 6px;
}
```

### Glass Effect
```css
.glass {
  background: var(--glass-bg);
  backdrop-filter: blur(20px);
  border: 1px solid var(--glass-border);
}
```

---

## Animations

| Animation | Use Case |
|-----------|----------|
| `heartPop` | Double-tap like heart icon |
| `likeBounce` | Like button click feedback |
| `unlikeShake` | Unlike click feedback |
| `shimmer` | Skeleton loading state |
| `fadeIn` | Page transitions |
| `slideUp` | Element entrance |
| `animate-pulse` | Loading states and indicators |
| `animate-bounce` | Badge emphasis |
| `animate-spin` | Loading spinners |

---

## Key UI Patterns

### Post Card
- Rounded-2xl card with subtle border
- Square aspect ratio image with hover scale
- Double-tap to like (animated heart overlay)
- Like/comment/save with icon buttons
- Caption with clickable hashtags and mentions

### Stories
- Horizontal scrollable row
- Gradient ring (unviewed) vs gray ring (viewed)
- Blue add button for own story
- User avatar with gradient border

### Reels Player
- Full-screen vertical video
- Auto-play when in viewport
- Mute toggle overlay
- Like, comment, share buttons
- Music info display

### Chat
- Split view: conversation list + chat area
- Online status indicators (green dot)
- Sent/received message bubble styles
- Typing indicator animation
- Smooth scroll to new messages

### Profile
- Large avatar with gradient blur behind
- Stats row (posts, followers, following)
- Tabbed content (posts, saved, reels, tagged)
- 3-column grid for posts with hover overlay
