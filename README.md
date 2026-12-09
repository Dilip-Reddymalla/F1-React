# F1-React 🏁

A modern **Formula 1 information, statistics & machine-learning hub** built with React and Vite. It pulls live F1 data and pairs it with a custom **ML race-prediction engine** (Python + Monte Carlo simulation), an interactive **3D world-tour globe**, race animations, and more.

**Live demo →** [f1-react-hazel.vercel.app](https://f1-react-hazel.vercel.app)

---

## ✨ Features

### 🗺️ Interactive 3D Globe Tour (`/globe`)
- A full 3D orbit connecting all **24 Grand Prix circuits** across the globe (`react-globe.gl` + three.js).
- Click any track pin or calendar round to "lock" telemetry on a race.
- **Quick search** by race, circuit, or country with a live results dropdown.
- Season switcher (2024 / 2025 / 2026), a horizontal full-season strip carousel, and race telemetry info panels.
- Offline **calendar fallback** if the live API is unreachable.

### 🤖 ML Race Predictions (`/predictions`)
- A full **machine-learning pipeline** (see [`f1-race-ml/`](f1-race-ml)) with a **DNF model**, **pre- & post-qualifying ranking models**, and a **Monte Carlo race engine** (10,000 simulated races → P1–P20 distribution, win probability, expected rank).
- Three modes: **Pre-Quali**, **Post-Quali**, and **Compare Past** (predicted vs. actual accuracy).
- Dashboard views: winner-probability podium, predicted finishing order, per-driver **position distribution** (P1–P10), and **DNF risk**.
- Accuracy metrics vs. reality: winner hit rate, Spearman correlation, top-3 overlap, and expected MAE (walk-forward backtested).
- **Retrain Models** button — triggers a background retrain job and polls progress.
- Caching tiers: **MongoDB fast-path** → Python backend → committed static snapshot fallback.

### 🏎️ Races & Race Animation (`/races`)
- Race schedule + full results per round, podium (top 3), and a detailed results table.
- **Lap-by-lap race animation** — select up to 5 drivers and watch their progression around the circuit SVG (D3-driven).

### 🏁 Qualifying (`/qualifying`)
- Q1 / Q2 / Q3 session times table with pole highlight.
- **Actual starting grid** (post-penalty) rendered as a staggered grid board, fetched live from OpenF1.

### 🏆 Standings (`/standings`)
- Driver & constructor championships for any year (1950–2026), with podium display, full table, and click-to-expand detail modals.

### 🧑‍✈️ Drivers & Teams (`/drivers`, `/teams`)
- Year-based driver and constructor cards with Wikipedia photo fetching, team mapping, and in-memory caching.

### 🔧 Automation
- **Auto-post system** (`lib/autoPost/`) — detects completed sessions from OpenF1 and generates/syncs race reports (MongoDB-backed).
- Background **auto-retraining** of ML models after each completed race.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 7, React Router 7 |
| 3D Globe | react-globe.gl + three.js |
| Race animation | D3.js + SVG |
| Backend API | Node.js (Vercel serverless), MongoDB / Mongoose |
| ML / predictions | Python 3.10+, FastAPI, scikit-learn, joblib |
| Automation | Playwright (scraper), cron (Vercel) |
| Data sources | Jolpica (Ergast) F1 API, OpenF1 API, Wikipedia |
| Deployment | Vercel (site + API), Procfile (ML service) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/Dilip-Reddymalla/F1-React.git
cd F1-React
npm install
```

### Run everything with one command

```bash
npm run dev
```

`scripts/dev.mjs` starts **both** the ML API and the Vite dev server together. On first run it:
1. Detects/installs Python 3.10+ (winget / brew / apt-get) if missing.
2. Creates a `.venv` virtualenv and installs `requirements.txt`.
3. **Bootstraps the models** — trained model files are not committed (~80 MB DNF model), so it fetches data and trains once (a few minutes). Later runs skip this instantly.
4. Starts FastAPI on `http://127.0.0.1:8000` and Vite on `http://localhost:5173`.

Open **http://localhost:5173/predictions** for live predictions.

### Useful aliases
| Command | What it runs |
|---|---|
| `npm run dev:web` | Vite only |
| `npm run dev:api` | ML API only |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |
| `npm run lint` | ESLint |
| `npm run sync:posts` | Sync historical auto-posts |

> If the ML API isn't running, the Predictions page **falls back** to the committed static snapshot (`public/predictions/race_engine.json`) and shows a "Static snapshot" badge.

---

## 🧠 ML Pipeline (`f1-race-ml/`)

```
F1 data (cron fetch) → Feature engineering (leakage-safe) → DNF model + Ranking model
        → Monte Carlo race engine (10k sims) → Evaluation gate (walk-forward backtest) → API → React
```

| Stage | Directory | Output |
|---|---|---|
| DNF probability | `src/models/dnf/` | P(DNF) per driver |
| Pre-qualifying ranking | `src/models/ranking/` | expected finishing order (grid imputed) |
| Post-qualifying ranking | `src/models/quali/` | order using the real grid |
| Race engine | `src/simulation/race_simulator.py` | P1–P20 distribution, win probability |
| Evaluation gate | `src/evaluation/engine_eval.py` | walk-forward backtest |

Model scripts run from `f1-race-ml/` with the venv Python (see `f1-race-ml/README.md` for the full command list and honest backtest results).

### ML API endpoints
```
GET  /health               # models_ready flag
GET  /next-race
POST /refresh              # download newest data (+ retrain if a race completed)
POST /retrain              # force refit all models
POST /predict              # DNF probabilities
POST /predict/engine       # full race engine (distribution + winner)
POST /predict/quali        # post-qualifying ranking
```

---

## 📁 Project Structure

```
F1-React/
├── src/                      # React frontend
│   ├── pages/                # home, globeTour, drivers, teams, races, qualifying, standings, predictions
│   ├── features/globe/       # 3D globe components, data, hooks
│   ├── components/           # races (animation, podium, results), standings, shared UI
│   └── services/             # f1apis.js, predictions.js (MongoDB-first client)
├── api/                      # Vercel serverless Node API (predictions, posts, refresh, cron)
├── lib/                      # autoPost system, MongoDB/Mongoose connection, post model
├── f1-race-ml/               # Python ML pipeline (DNF + ranking + quali + Monte Carlo engine)
├── scripts/                  # dev orchestrator, data/auto-post utilities
├── public/predictions/       # static snapshot fallback (race_engine.json)
├── vercel.json
├── DEPLOY.md
└── package.json
```

---

## 🌍 Environment Variables

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB connection string (predictions cache, posts) |
| `PREDICT_RETRAIN_POLL_SECONDS` | Auto-retrain poll interval (default 3600) |
| `VITE_PREDICTION_API` | Override the ML API base URL (default `/ml`) |
| OpenF1 / Jolpica | Public APIs — no key required |

Copy any `.env.example` → `.env` where present (see `f1-race-ml/` for the ML service).

---

## 📜 License

MIT — see [LICENSE](LICENSE).

---

## 💌 Contact

**Dilip Reddymalla** · 📧 [reddymaladilip@gmail.com](mailto:reddymaladilip@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/dilip-reddymalla/)
