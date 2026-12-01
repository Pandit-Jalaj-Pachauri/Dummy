# SyncFocus — Full-Stack Productivity Chrome Extension

SyncFocus is a full-stack productivity Chrome Extension (Manifest V3) backed by a Node.js + Express + MongoDB REST API. It combines real-time active browsing analytics, a transparent 0–100 productivity scoring engine, a rule-based adaptive focus system, weekly behavioural reporting, focus timer, website blocker, daily usage limits, and a gentle animal-themed gamification world.

## Architecture

- **`frontend/`**: Chrome Extension Manifest V3 (Vanilla HTML5, CSS3, ES Modules, Chart.js bundled locally)
  - `scripts/background.js`, `tracking.js`, `timer.js`, `blocker.js`, `sync.js`, `api.js`, `auth.js`, `storage.js`
  - `popup/` — Quick focus timer, score, today's summary, blocker toggle, limit progress
  - `dashboard/` — Main Dashboard, Analytics, Adaptive Focus, Weekly Report (4 charts), Blocker & Limits, Animal World
  - `pages/` — `login.html`, `register.html`, `blocked.html`, `settings.html`
  - `assets/animals/` — 8 original pastel animal SVG illustrations
- **`backend/`**: Node.js + Express + Mongoose ODM
  - `models/` — 9 Mongoose schemas (`User`, `Activity`, `DailyProductivity`, `FocusSession`, `WebsiteCategory`, `WebsiteLimit`, `ProductivityScore`, `Achievement`, `UserSettings`)
  - `services/` — Modular business logic (`analyticsService`, `scoringService`, `adaptiveFocusService`, `weeklyService`, `activityService`, `sessionService`, `categoryService`, `limitService`, `achievementService`, `settingsService`, `authService`)
  - `controllers/`, `routes/`, `middleware/`, `utils/`, `tests/`
- **`docs/`**:
  - [SETUP.md](docs/SETUP.md) — Local installation, MongoDB, Chrome loading, verification, and deployment guide
  - [API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md) — Complete REST API specification
  - [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md) — Mongoose schemas, indexes, and relationships
  - [SyncFocus.postman_collection.json](docs/SyncFocus.postman_collection.json) — Postman-compatible API test collection

## Four Core Intelligence Features

1. **Intelligent Productivity Analytics**: Tracks only active, focused, non-idle Chrome tab time at the domain level; categorizes websites into `productive`, `distracting`, and `neutral` with user override support.
2. **Productivity Scoring System (0–100)**: Transparent 5-factor formula (`Productive Ratio 35`, `Distraction Control 20`, `Focus Completion 20`, `Daily Focus Goal 15`, `Consistency 10`, plus an `Excess Screen Time` deduction > 8h and an `Insufficient Data` guard).
3. **Adaptive Focus System**: Rule-based engine analysing 14 days of hourly browsing and session completion rates to recommend best focus window, focus/break durations, and distraction domains to block.
4. **Weekly Behaviour Analysis**: 7-day breakdown with week navigation, partial-week handling, week-over-week comparison (when prior week data exists), and 4 interactive Chart.js visualizations.

## Quick Start

See [docs/SETUP.md](docs/SETUP.md) for full step-by-step instructions.

```bash
# 1. Start MongoDB locally (or configure MongoDB Atlas in backend/.env)
cd backend
cp .env.example .env
npm install
npm start

# 2. Load frontend/ as an unpacked extension in chrome://extensions
```
