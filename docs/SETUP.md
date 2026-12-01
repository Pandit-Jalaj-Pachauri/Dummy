# SyncFocus Setup, Testing & Deployment Guide

## Prerequisites

- **Node.js** v18+ (tested on v25.6.0) and **npm**
- **MongoDB** Community Server (`mongod`) running locally OR a **MongoDB Atlas** connection URI
- **Google Chrome** (or Chromium-based browser) with Developer Mode extensions enabled

---

## 1. Backend Installation & Configuration

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env` as needed:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/syncfocus
JWT_SECRET=replace_with_a_long_random_secret_key_at_least_32_chars
JWT_EXPIRES_IN=7d
CORS_ORIGINS=http://localhost:3000,http://localhost:5000
CORS_ALLOW_EXTENSIONS=true
```

---

## 2. Start MongoDB

### Option A — Local MongoDB (macOS Homebrew)
```bash
brew services start mongodb-community
```
Or run directly in a terminal:
```bash
mongod --dbpath /opt/homebrew/var/mongodb
```

### Option B — MongoDB Atlas
1. Create a free cluster in MongoDB Atlas.
2. Allow network access for your IP and create a database user.
3. Paste your `mongodb+srv://...` connection string into `MONGODB_URI` inside `backend/.env`.

---

## 3. Start the Backend Server

```bash
cd backend
npm start
```

Verify health check:
```bash
curl http://localhost:5000/api/health
```
Expected response (`200 OK`):
```json
{
  "success": true,
  "status": "ok",
  "service": "syncfocus-backend",
  "database": { "connected": true, "state": "connected" }
}
```

---

## 4. Load the Chrome Extension

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** (toggle in the top-right corner).
3. Click **Load unpacked**.
4. Select the `frontend/` directory inside your `SyncFocus` project folder.
5. Pin **SyncFocus** to the Chrome toolbar.

---

## 5. Register, Log In & Verify Data Persistence

1. Click the **SyncFocus** toolbar icon and click **Dashboard** (or **Sign In**).
2. Click **Create an account**, choose your animal companion, and register.
3. Browse a couple of websites (e.g. `github.com`, `youtube.com`) for 15–30 seconds, or start a Focus Timer session in the Popup.
4. Click **Sync** in the Dashboard sidebar (or wait for the 1-minute background sync alarm).
5. Verify in `mongosh`:
```bash
mongosh syncfocus --eval "db.activities.find().pretty(); db.productivityscores.find().pretty();"
```

---

## 6. Running Automated Tests

Unit tests (no database required):
```bash
cd backend
node --test tests/scoringAndUtils.test.js tests/extensionValidation.test.js
```

Full integration tests (requires local `mongod` running on `127.0.0.1:27017` or `TEST_MONGODB_URI`):
```bash
cd backend
npm test
```

You can also import `docs/SyncFocus.postman_collection.json` into Postman to test all endpoints interactively.

---

## 7. Backend Deployment Notes

1. Set `NODE_ENV=production`, a strong 64-char `JWT_SECRET`, and a production `MONGODB_URI` (e.g. MongoDB Atlas).
2. Restrict `CORS_ORIGINS` if hosting a web admin portal; keep `CORS_ALLOW_EXTENSIONS=true` (or restrict to your published `chrome-extension://<EXTENSION_ID>`).
3. Deploy `backend/` to Render, Railway, Fly.io, AWS ECS, or a VPS behind HTTPS/Nginx.
4. Update the **Backend API URL** inside the extension's **Settings** page (or `login.html` → Backend server URL) to your deployed `https://your-domain.com/api` URL, and add that domain to `host_permissions` in `frontend/manifest.json`.
