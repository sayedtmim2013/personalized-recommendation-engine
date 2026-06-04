# Personalized Recommendation Engine

Full-stack web application for personalized **music** and **movie** recommendations. Users sign in with Firebase, upload listening history or ratings (CSV), and receive ranked suggestions with optional YouTube previews.

**Live demo:** [personalized-recommendation-engine-chi.vercel.app](https://personalized-recommendation-engine-chi.vercel.app)

---

## Highlights

- **Two-tower retrieval** — Separate user and item embedding towers; recommendations ranked by cosine similarity
- **Music & movies** — Listening-history signals (completion, likes, skips) and collaborative filtering from user ratings
- **Production-style stack** — Node.js/Express API, Firebase Auth + Firestore, static frontend, deployed on Vercel
- **End-to-end flow** — Auth, dashboard, CSV upload, recommendation APIs, and responsive UI
- **Tests** — Playwright specs for navigation and profile flows (`Tests/Playwright/`)

---

## How it works

```mermaid
flowchart LR
  subgraph ingest [Data ingest]
    CSV[CSV upload]
  end
  subgraph towers [Two-tower model]
  UT[User tower]
  IT[Item tower]
  end
  subgraph match [Ranking]
  CS[Cosine similarity]
  TOP[Top-k results]
  end
  CSV --> UT
  CSV --> IT
  UT --> CS
  IT --> CS
  CS --> TOP
  TOP --> YT[YouTube preview optional]
```

| Domain | User signals | Item features | Output |
|--------|--------------|---------------|--------|
| Music | Listening history, engagement | Title, artist, genre, mood, activity | Top songs + YouTube links |
| Movies | Ratings, behavior patterns | Genres, popularity, collaborative signals | Top movies + trailer search |

Core logic lives in `musicrec.js` and `movierec.js`. The Express server in `index.js` handles auth, uploads, and API routes.

---

## Tech stack

| Layer | Technologies |
|-------|----------------|
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Node.js, Express |
| Auth & data | Firebase Authentication, Cloud Firestore |
| Recommendations | Custom two-tower embeddings (128-d music, 64-d movies), cosine similarity |
| Integrations | YouTube search for previews |
| Deployment | Vercel (API + static assets) |
| Testing | Playwright |

---

## Getting started

### Prerequisites

- Node.js 18+
- A Firebase project with **Authentication** (Email/Password) and **Firestore** enabled

### 1. Clone and install

```bash
git clone https://github.com/sayedtmim2013/personalized-recommendation-engine.git
cd personalized-recommendation-engine
npm install
```

### 2. Configure Firebase

1. Create a Firebase project and enable Email/Password auth and Firestore.
2. Add your web app config to `public/firebase-config.js` (see [FIREBASE_SETUP.md](FIREBASE_SETUP.md)).
3. Download a Firebase Admin service account JSON and either:
   - set `FIREBASE_SERVICE_ACCOUNT` to the JSON string in `.env`, or
   - place the file as `personal-recommendation-engine-firebase-adminsdk.json` in the project root (gitignored — do not commit).

See [FIREBASE_SETUP.md](FIREBASE_SETUP.md) for full environment variable details.

### 3. Run locally

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000).

### 4. Try recommendations

1. Sign up or log in.
2. Upload sample data from `sample_music_data.csv` or your own CSV (formats described in `musicrec.js` / `movierec.js`).
3. Open the music or movie recommendations pages from the dashboard.

---

## API overview

All `/api/*` routes require a valid Firebase ID token (`Authorization: Bearer <token>`).

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `GET` | `/api/current-user` | Current authenticated user |
| `POST` | `/api/upload-music-data` | Upload music catalog CSV |
| `POST` | `/api/upload-listening-history` | Upload user listening history |
| `GET` | `/api/recommendations` | Music recommendations for current user |
| `GET` | `/api/recommendations-with-youtube/:userId` | Music recs with YouTube links |
| `POST` | `/api/upload-movie-data` | Upload movie ratings/metadata |
| `GET` | `/api/movie-recommendations/:userId` | Movie recommendations |
| `GET` | `/api/movie-recommendations-with-youtube/:userId` | Movie recs with YouTube trailers |

---

## Project structure

```
personalized-recommendation-engine/
├── public/                 # Frontend pages and assets
│   ├── index.html          # Landing page
│   ├── dashboard.html      # User dashboard
│   ├── music-recommendations.html
│   ├── movie-recommendations.html
│   └── firebase-config.js  # Client Firebase config
├── index.js                # Express server and API routes
├── musicrec.js             # Music two-tower recommender
├── movierec.js             # Movie two-tower recommender
├── sample_music_data.csv   # Sample catalog data
├── schema.sql              # SQLite schema (legacy/local reference)
├── Tests/Playwright/       # E2E tests
├── FIREBASE_SETUP.md       # Firebase configuration guide
├── DEPLOYMENT_GUIDE.md     # Deployment instructions
└── vercel.json             # Vercel routing and build config
```

---

## Scripts

```bash
npm start          # Run development server (port 3000)
npm run build      # Run build script
npx playwright test Tests/Playwright   # Run E2E tests (after installing browsers)
```

---

## Deployment

Production is configured for **Vercel**. See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for environment variables and deploy steps.

Set `FIREBASE_SERVICE_ACCOUNT` in the Vercel project settings — never commit service account keys to the repository.

---

## Author

**Sayed Tamim Hashemi** — [GitHub @sayedtmim2013](https://github.com/sayedtmim2013)

Built as a portfolio project demonstrating full-stack development, recommendation systems, and cloud deployment.
