# Deploy Backend to Render

Express + MongoDB runs reliably on **Render** as a always-on web service.  
**Do not** host this backend on Vercel (serverless) — Mongoose connections time out there.

## 1. MongoDB Atlas

1. Open [MongoDB Atlas](https://cloud.mongodb.com) → your cluster.
2. **Network Access** → Add IP Address → **Allow Access from Anywhere** (`0.0.0.0/0`).  
   Required for Render (and Vercel). Restrict in production if you use static IPs later.
3. **Database Access** → confirm your DB user/password.
4. **Connect** → Drivers → copy the connection string.  
   - Prefer `mongodb+srv://...` on Render (Linux).  
   - If connection fails, use the **standard** URI with shard hosts (see `backend/.env.example`).

Database name: `catering` (seed with `npm run seed` locally if empty).

## 2. Create Render Web Service

1. Push this repo to GitHub.
2. Go to [render.com](https://render.com) → **New** → **Web Service**.
3. Connect the repo.
4. Settings:

| Field | Value |
|--------|--------|
| **Root Directory** | *(leave blank — this repo is the backend)* |
| **Runtime** | Node |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Health Check Path** | `/api/health` |

Or use the repo-root **Blueprint**: New → **Blueprint** → select repo (uses `render.yaml`).

## 3. Environment Variables (Render → Environment)

| Key | Example / notes |
|-----|------------------|
| `MONGODB_URI` | Your Atlas URI, database `catering` |
| `JWT_SECRET` | Long random string (same as local is OK for dev) |
| `JWT_EXPIRES_IN` | `7d` |
| `FRONTEND_URL` | `https://YOUR-FRONTEND.vercel.app` (no trailing slash) |
| `DEFINITIONS_PATH` | `./definitions` |
| `NODE_ENV` | `production` |

Render sets `PORT` automatically — do not override.

## 4. Deploy & verify

After deploy, open:

```
https://YOUR-SERVICE.onrender.com/api/health
```

Expected: `{"status":"ok","timestamp":"..."}`

If health fails, check **Render Logs** for `MONGODB_URI is not defined` or Atlas network errors.

## 5. Point frontend to Render

On **Vercel** (frontend project) → Settings → Environment Variables:

```
VITE_API_URL=https://YOUR-SERVICE.onrender.com/api
```

Redeploy the frontend (Vercel rebuilds so Vite picks up the variable).

## 6. Seed Atlas (if database is empty)

From your machine (with `MONGODB_URI` in `backend/.env`):

```bash
cd backend
npm run seed
```

## 7. Turn off Vercel backend (optional)

Remove or pause the `catering-backend` Vercel project so traffic only hits Render.

---

## Quick test login

- URL: your Vercel frontend  
- Email: `admin@fsmp.com`  
- Password: `admin123`  

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `buffering timed out` | Wrong host, missing `MONGODB_URI` on Render, or Atlas IP not whitelisted |
| `querySrv ECONNREFUSED` | Use standard `mongodb://` URI with shard hosts (not `mongodb+srv`) |
| CORS / network error in browser | Set `FRONTEND_URL` on Render to exact frontend origin; redeploy |
| 404 on `/api/...` | `VITE_API_URL` must end with `/api` |
| Cold start slow on free tier | First request after idle may take ~30s on Render free plan |
| `Publish directory npm start does not exist` | You created a **Static Site** by mistake. Delete it and create a **Web Service** instead. `npm start` goes in **Start Command**, not Publish Directory |
