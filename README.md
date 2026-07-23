# For Aayushi ❤️

A premium 3D interactive love/portfolio website built with React, Three.js, and Framer Motion.

## ✨ Features

- **3D Hero Section** — Particle heart floating in a starfield with bloom post-processing
- **Glassmorphism UI** — Elegant dark-mode cards with backdrop blur
- **Framer Motion** — Smooth scroll-triggered animations, stagger effects, spring physics
- **Custom Cursor** — Glowing spring-physics cursor with sparkle trail
- **9 Sections** — Hero, About, Gallery, Timeline, Reasons, Wishes, Interactive 3D Heart, Surprise, Footer
- **Interactive 3D Heart** — Click to pulse and burst particles
- **Surprise Button** — Confetti, floating hearts, fireworks message
- **Music Toggle** — Background music toggle (add your audio file)
- **Scroll Progress Bar** — Gradient progress indicator
- **Loading Screen** — Animated heart loading with progress bar
- **Fully Responsive** — Mobile-first design

## 🚀 Quick Start (Local Development)

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## 🏗️ Build

```bash
npm run build
```

## 📸 Adding Photos

Replace the gallery placeholders in `src/sections/GallerySection.tsx` — each frame has a comment marking where to add your image URL.

## 🎵 Adding Background Music

Drop your audio file at `public/music/bg.mp3` — the music toggle is already wired up and ready.

## 🌐 Deploy to GitHub Pages

### Step 1 — Create a GitHub repository

Push this project to a new GitHub repo.

### Step 2 — Configure the base path

In `vite.config.ts`, the `base` is read from the `BASE_PATH` environment variable. For GitHub Pages, set it to your repo name.

Edit `vite.config.ts` — replace the env-based base with your repo name for a static build:

```ts
// For GitHub Pages deployment, change:
base: basePath,
// To (replace 'your-repo-name'):
base: '/your-repo-name/',
```

Or set `BASE_PATH=/your-repo-name/` when running the build command.

### Step 3 — Build and deploy

```bash
# Build with your GitHub Pages base path
BASE_PATH=/your-repo-name/ npm run build
```

The output lands in `dist/public/`. Deploy that folder to GitHub Pages.

### Step 4 — GitHub Pages via Actions (recommended)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm install
      - run: BASE_PATH=/your-repo-name/ npm run build
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist/public
```

> Replace `your-repo-name` with your actual GitHub repository name.

### Step 5 — Enable GitHub Pages

In your GitHub repo → Settings → Pages → Source → select `gh-pages` branch.

Your site will be live at `https://your-username.github.io/your-repo-name/`

## 🎨 Customization

### Colors (in `src/index.css`)
```css
--primary: 338 100% 65%;    /* #FF4D8D — pink */
--secondary: 250 100% 69%;  /* #7B61FF — purple */
--accent: 186 100% 50%;     /* #00E5FF — cyan */
```

### Timeline Events (in `src/sections/TimelineSection.tsx`)
Edit the `events` array to add your own memories and dates.

### Reasons (in `src/sections/ReasonsSection.tsx`)
Edit the `reasons` array to personalize the 12 cards.

### Wishes (in `src/sections/WishesSection.tsx`)
Edit the `wishes` array to customize the quotes.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React + Vite | Framework |
| TypeScript | Type safety |
| Three.js + React Three Fiber | 3D rendering |
| @react-three/drei | 3D helpers |
| @react-three/postprocessing | Bloom, effects |
| Framer Motion | Animations |
| Tailwind CSS | Styling |
| canvas-confetti | Confetti effect |
| Lucide React | Icons |

## 📁 Project Structure

```
src/
├── components/
│   ├── three/          # Three.js / R3F canvas components
│   │   ├── HeroCanvas.tsx
│   │   └── InteractiveHeartCanvas.tsx
│   └── ui/             # Reusable UI components
│       ├── AnimatedBackground.tsx
│       ├── CustomCursor.tsx
│       ├── LoadingScreen.tsx
│       ├── MusicToggle.tsx
│       ├── NavBar.tsx
│       └── ScrollProgressBar.tsx
├── hooks/              # Custom React hooks
│   ├── useMouseParallax.ts
│   ├── useScrollProgress.ts
│   └── useTypingEffect.ts
├── sections/           # Page sections
│   ├── HeroSection.tsx
│   ├── AboutSection.tsx
│   ├── GallerySection.tsx
│   ├── TimelineSection.tsx
│   ├── ReasonsSection.tsx
│   ├── WishesSection.tsx
│   ├── InteractiveHeart3D.tsx
│   ├── SurpriseSection.tsx
│   └── Footer.tsx
└── App.tsx
```

---

Made with ❤️ for Aayushi
