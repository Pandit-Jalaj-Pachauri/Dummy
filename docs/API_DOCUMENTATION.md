# SyncFocus REST API Documentation

Base URL: `http://localhost:5000/api`

All protected endpoints require header:
`Authorization: Bearer <JWT_TOKEN>`

Standard error format:
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message"
  }
}
```

---

## Health

### `GET /api/health`
Verifies Express server and MongoDB connection status. Returns `200` when connected or `503` when disconnected.

---

## Authentication (`/api/auth`)

- **`POST /api/auth/register`** — Body: `{ name, email, password, avatarAnimal? }` -> `201 { token, user }`
- **`POST /api/auth/login`** — Body: `{ email, password }` -> `200 { token, user }`
- **`GET /api/auth/me`** *(Auth)* -> `200 { user }`
- **`POST /api/auth/logout`** *(Auth)* -> `200 { message }`
- **`GET /api/auth/export`** *(Auth)* — Exports all user-owned collections as JSON (`200`).
- **`DELETE /api/auth/account`** *(Auth)* — Permanently deletes user account and all associated records (`200`).

---

## Activity Tracking (`/api/activity`)

- **`POST /api/activity`** *(Auth)* — Record a single activity segment `{ eventId?, domain, durationSeconds, visitCount?, date?, hour?, startedAt?, endedAt?, source? }`. Deduplicates on `eventId`.
- **`POST /api/activity/bulk`** *(Auth)* — Body: `{ events: [...] }` (max 500). Idempotent batch sync using `eventId`; returns `{ receivedCount, insertedCount, duplicateCount, acknowledgedEventIds, affectedDates }`.
- **`GET /api/activity`** *(Auth)* — Query: `date`, `startDate`, `endDate`, `domain`, `limit`.
- **`GET /api/activity/daily`** *(Auth)* — Query: `date` (`YYYY-MM-DD`). Returns today's aggregated analytics.

---

## Analytics (`/api/analytics`)

- **`GET /api/analytics/today`** *(Auth)* — Query: `date`. Returns totals, productivity %, top websites, most visited, most productive, most distracting, hourly distribution, and peak distraction/productive hours.
- **`GET /api/analytics/overview`** *(Auth)* — Query: `days` (default 7), `endDate`. Multi-day totals, average daily browsing, top lists, and peak distraction hours.
- **`GET /api/analytics/websites`** *(Auth)* — Query: `days`, `endDate`. Complete domain-level breakdown with share percentages.
- **`GET /api/analytics/trends`** *(Auth)* — Query: `days`, `endDate`. Daily time-series + 24-hour distribution.

---

## Productivity Score (`/api/score`)

Transparent 0–100 scoring formula:
- Productive Browsing Ratio: `0–35`
- Distraction Control: `0–20`
- Focus Session Completion: `0–20`
- Daily Focus Goal Progress: `0–15`
- Multi-day Consistency: `0–10`
- Excess Screen Time Deduction (`> 8h/day`): `0 to -10`
- Insufficient Data Guard (`< 5m` activity & `0` sessions): `score = 0, insufficientData = true`

Endpoints:
- **`GET /api/score/today`** *(Auth)* — Query: `date`. Includes comparison with yesterday.
- **`GET /api/score/history`** *(Auth)* — Query: `days`, `endDate`. Historical daily scores.
- **`GET /api/score/breakdown`** *(Auth)* — Query: `date`. Factor-wise breakdown, metrics snapshot, comparison, and actionable suggestions.

---

## Adaptive Focus (`/api/focus`)

- **`GET /api/focus/recommendations`** *(Auth)* — Query: `endDate`. Analyses up to 14 days of activity and sessions using a transparent rule-based engine. Returns onboarding guidance if insufficient data exists.
- **`POST /api/focus/recommendations/apply`** *(Auth)* — Body: `{ focusMinutes?, breakMinutes?, blockDomains? }`. Saves preferred focus settings and updates `blockDuringFocus` rules.

---

## Focus Sessions (`/api/sessions`)

- **`POST /api/sessions`** *(Auth)* — Body: `{ clientSessionId?, date?, plannedMinutes, actualMinutes?, actualSeconds?, status, mode?, blockedDomains?, startedAt, endedAt, notes? }`. Recalculates daily score and checks achievements.
- **`GET /api/sessions`** *(Auth)* — Query: `limit`, `startDate`, `endDate`.
- **`GET /api/sessions/today`** *(Auth)* — Query: `date`.

---

## Weekly Reports (`/api/weekly`)

- **`GET /api/weekly/summary`** *(Auth)* — Query: `weekOffset` (0 = current 7 days), `endDate`. Returns 7-day summary, daily series, most/least productive days, partial-week metadata, navigation flags (`canGoOlder`, `canGoNewer`), and week-over-week comparison when prior week data exists.
- **`GET /api/weekly/trends`** *(Auth)* — Query: `weekOffset`, `endDate`.

---

## Website Categories & Blocker (`/api/websites`)

- **`GET /api/websites/categories`** *(Auth)* — Returns user overrides, default rules, and combined list.
- **`POST /api/websites/categories`** *(Auth)* — Body: `{ domain, category, isBlocked?, blockDuringFocus?, date? }`. Upserts rule and recalculates daily score.
- **`PUT /api/websites/categories/:id`** *(Auth)* — Updates rule by ID.
- **`DELETE /api/websites/categories/:id`** *(Auth)* — Deletes custom override (falls back to system default).

---

## Website Limits (`/api/limits`)

- **`GET /api/limits`** *(Auth)* — Query: `date`. Returns configured limits enriched with today's `consumedMinutes`, `remainingMinutes`, `percentUsed`, `isWarning`, `isExceeded`.
- **`POST /api/limits`** *(Auth)* — Body: `{ domain, dailyLimitMinutes, blockOnExceed?, warnAtPercent?, isActive? }`.
- **`PUT /api/limits/:id`** *(Auth)* — Updates limit.
- **`DELETE /api/limits/:id`** *(Auth)* — Deletes limit.

---

## Achievements (`/api/achievements`)

- **`GET /api/achievements`** *(Auth)* — Evaluates and returns unlocked achievements, full catalog, and gamification stats (`points`, `stars`, `level`, `companionStage`, `currentStreak`).
- **`POST /api/achievements/check`** *(Auth)* — Triggers evaluation and returns newly unlocked achievements.

---

## Settings (`/api/settings`)

- **`GET /api/settings`** *(Auth)* — Returns user settings (auto-created with defaults if absent).
- **`PUT /api/settings`** *(Auth)* — Updates goals, preferred focus/break durations, idle threshold, theme, favorite animal, blocker toggles, and notification preferences.
