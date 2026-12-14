# NBA Mantle

NBA similarity guessing game: guess players, read a 0–100 score, and find the hidden player.

Play it: [https://nba-deployment.vercel.app](https://nba-deployment.vercel.app) (deployed from [ddzhang04/nba-deployment](https://github.com/ddzhang04/nba-deployment), which calls the API below for scoring)

Live API: [https://nba-mantle-6-5.onrender.com/api/health](https://nba-mantle-6-5.onrender.com/api/health)

## What it does

The game hides one NBA player. Each guess returns a similarity score and a breakdown of the points behind it. The correct name scores 100, and the API also returns the five closest other players. Every other score is capped at 99. Matching is case-insensitive, and a near misspelling still resolves when it is close to a known name.

Two modes:

- **Daily.** One player per UTC date, the same for everyone. The pool is players at or above the 93rd percentile of a notability score, with at least five seasons and a real accolade (an All-Star season, an award, or at least two All-NBA, All-Defense, or All-Rookie selections). The browser stores that day's guesses in `localStorage`.
- **Hardcore.** A new player on demand. The pool is players at or above the 45th percentile of the same score with at least three seasons, including players with no accolades on file.

Notability comes from accolades, career length, and how recently the player was active. The file has seasons, teams, teammates, position, and accolades.

Similarity points come from shared seasons on the same team, shared teammates, shared franchises, position (exact or adjacent), how close the careers started, career length, overlapping All-Star seasons, same-season All-NBA / All-Defense / All-Rookie selections, and shared awards. Aggregate multi-team rows such as `TOT` and `2TM` are left out of the comparison.

## Tech stack

**Frontend** (`nba-frontend/`): React 18, Create React App (`react-scripts` 5), plain CSS. `public/index.html` loads Firebase Analytics.

**Backend** (`backend/`): Python, Flask, Flask-CORS, and Gunicorn. Player records live in `players_awards.json`. The weekly roster job uses `nba_api` against stats.nba.com and needs no API key. That workflow installs Python 3.12.

## Architecture

`nba-frontend/src/index.js` mounts `src/App.jsx`. The UI calls the Flask API. `API_BASE` in `App.jsx` is `https://nba-mantle-6-5.onrender.com/api`.

`nba_mantle_backend.py` loads `players_awards.json` at startup, builds the Daily and Hardcore pools, and scores guesses in process. The daily target is a SHA-256 of the UTC date, used as an index into the daily pool. Hardcore draws at random. CORS is open on the API.

The Flask app serves a production React `build/` directory at `/` when that folder sits next to the app, and serves JSON under `/api`. On the Render host, `/api/health` responds and `/` returns 404, because no `build/` directory is deployed there. The playable site is the Vercel app built from ddzhang04/nba-deployment; this repo's `nba-frontend/` is not deployed. The routes are:

- `GET /api/health`
- `GET /api/players`
- `GET /api/player_awards`
- `GET /api/players_data`
- `GET /api/player/<name>`
- `GET /api/modes`
- `GET /api/daily-target`
- `GET /api/hardcore-target`
- `POST /api/guess`
- `GET /api/stats`

A push to `main` runs `.github/workflows/deploy.yml`, which POSTs the GitHub Actions secret `RENDER_DEPLOY_HOOK_URL` to the Render service. When that secret is empty, the workflow exits and leaves Render alone.

`.github/workflows/refresh-data.yml` runs Monday mornings UTC, and on demand. `refresh_current_season.py` pulls one season of rosters and merges team and season rows into `players_awards.json`. New rows from that job have an empty position and no accolades.

## Run locally

### Backend

Run from `backend/` so `players_awards.json` resolves.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python nba_mantle_backend.py
```

The process listens on `0.0.0.0`. Environment variable: `PORT` (default `5000`).

Roster refresh uses a separate requirements file, from the same directory:

```bash
pip install -r requirements-refresh.txt
python refresh_current_season.py --season-label 2025-26 --season-year 2026
```

### Frontend

```bash
cd nba-frontend
npm install
npm start
```

Dev server: [http://localhost:3000](http://localhost:3000). `npm run build` writes the production bundle to `nba-frontend/build`.

`App.jsx` sends guesses to the absolute `API_BASE` URL above, so a local UI uses the deployed API. Point `API_BASE` at `http://127.0.0.1:5000/api` to use the backend you just started. `package.json` also sets a dev-server `proxy` of `http://127.0.0.1:5000`. Frontend configuration is that `API_BASE` constant.

## Project structure

```
.
├── .github/workflows/
│   ├── deploy.yml                  # Render deploy hook on push to main
│   └── refresh-data.yml            # weekly roster merge
├── backend/
│   ├── nba_mantle_backend.py       # Flask API, pools, similarity
│   ├── players_awards.json         # file the API loads
│   ├── players.json                # dump read by clean_players.py
│   ├── players_cleaned.json        # cleaned names, TOT seasons removed
│   ├── clean_players.py
│   ├── refresh_current_season.py
│   ├── calibrate_difficulty.py     # simulated Daily vs Hardcore solves
│   ├── play.py                     # terminal client (POST /guess on port 5000)
│   ├── DIFFICULTY_BASELINE.md
│   ├── requirements.txt
│   └── requirements-refresh.txt
└── nba-frontend/
    ├── public/                     # index.html, icons, players_cleaned.json
    ├── src/index.js                # mounts App.jsx
    ├── src/App.jsx                 # game UI
    ├── src/App.js                  # earlier UI, left unmounted
    ├── src/App.css
    ├── package.json
    └── README.md                   # Create React App notes
```
