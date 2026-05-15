# 🎬 Movixa — Premium Movie Streaming UI

A Netflix-style movie discovery app with 3D hover effects, smooth Framer Motion animations, parallax hero, and real data from TMDB.

---

## ✅ Features
- **Hero Section** — Full-screen auto-sliding carousel with parallax scroll
- **Movie Rows** — Trending, Top Rated, Now Playing, Action, Comedy, Drama
- **3D Movie Cards** — Real 3D tilt + glow on hover using mouse tracking
- **Movie Detail Page** — Banner, trailer (YouTube embed), cast, similar movies
- **Search** — Live search with autocomplete suggestions
- **Genre Filter** — Filter movies by genre across all browse pages
- **Watchlist** — Saved to localStorage, persists across sessions
- **Trailer Modal** — Cinematic YouTube embed overlay
- **Responsive** — Mobile + desktop optimized

---

## 🚀 Getting Started

### 1. Get a TMDB API Key (free)
1. Go to [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
2. Sign up (free) → request an API key → copy it

### 2. Set up your environment
```bash
# In the project root, open .env and replace the placeholder:
REACT_APP_TMDB_API_KEY=your_actual_key_here
```

### 3. Install & run
```bash
npm install
npm start
```
Open [http://localhost:3000](http://localhost:3000)

---

## 📁 Folder Structure
```
src/
├── api/
│   └── tmdb.js            # All TMDB API calls
├── components/
│   ├── Navbar.js           # Sticky nav + live search dropdown
│   ├── Hero.js             # Full-screen parallax hero slider
│   ├── MovieCard.js        # 3D tilt card with hover overlay
│   ├── MovieRow.js         # Horizontal scroll row with arrows
│   ├── GenreFilter.js      # Pill genre filter bar
│   ├── TrailerModal.js     # YouTube trailer modal
│   ├── Loader.js           # Animated spinner
│   └── Footer.js
├── context/
│   └── MovieContext.js     # Watchlist state + search state
├── hooks/
│   └── useFetch.js         # Generic data fetching hook
└── pages/
    ├── HomePage.js         # Main Netflix-style home
    ├── MovieDetailPage.js  # Full movie detail + trailer
    ├── MoviesPage.js       # Browse / filter all movies
    ├── SearchPage.js       # Search results page
    └── WatchlistPage.js    # Saved movies list
```

---

## ☁️ Deploy to Vercel
```bash
npm install -g vercel
vercel
# Add REACT_APP_TMDB_API_KEY in Vercel dashboard → Project Settings → Environment Variables
```

---

## 🎨 Tech Stack
| Tool | Purpose |
|------|---------|
| React 18 | UI framework |
| React Router v6 | Client-side routing |
| Framer Motion | Animations & transitions |
| Tailwind CSS v3 | Utility styling |
| Axios | API calls |
| TMDB API | Movie data |
| localStorage | Watchlist persistence |

---

## 🔑 Key Design Decisions
- **CSS custom properties** for theming (`--red`, `--dark`, `--gold`, etc.)
- **Bebas Neue** for display headings — cinematic feel
- **DM Sans** for body text — clean and readable
- **3D card tilt** calculated from mouse position relative to card center
- **Parallax hero** via `useScroll` + `useTransform` from Framer Motion
- **Glassmorphism** cards using `backdrop-filter: blur()`
