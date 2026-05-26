# 🕉️ SoulSadhana — Deploy Guide

## Project Structure

```
soulsadhana-deploy/
├── frontend/    ← React + Vite app  →  Deploy on Vercel / Netlify
└── backend/     ← Express API proxy →  Deploy on Render / Railway / any Node host
```

---

## 🚀 Local Development (Full Setup)

### Step 1 — Backend Setup

```bash
cd backend
npm install

# Edit .env and add your Anthropic API key:
# ANTHROPIC_API_KEY=sk-ant-xxxxxx
# FRONTEND_URL=http://localhost:5173

npm run dev
# ✅ Running on http://localhost:3001
```

### Step 2 — Frontend Setup

```bash
cd frontend
npm install
npm run dev
# ✅ Running on http://localhost:5173
```

Both must be running at the same time during local development.

---

## ☁️ Production Deployment

### Backend → Render (Free)

1. Push `backend/` folder to a GitHub repo
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Set **Build Command**: `npm install`
5. Set **Start Command**: `npm start`
6. Add Environment Variables:
   - `ANTHROPIC_API_KEY` = your key
   - `FRONTEND_URL` = your Vercel URL (after frontend is deployed)

### Frontend → Vercel (Free)

1. Push `frontend/` folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your repo
4. Add Environment Variable:
   - `VITE_API_URL` = your Render backend URL
5. Deploy!

> ⚠️ After deploying both, go back to Render and update `FRONTEND_URL` with your Vercel URL.

---

## 🔑 Environment Variables Summary

| Service  | Variable           | Value                              |
|----------|--------------------|------------------------------------|
| Backend  | `ANTHROPIC_API_KEY`| `sk-ant-...` from console.anthropic.com |
| Backend  | `FRONTEND_URL`     | `https://your-app.vercel.app`      |
| Frontend | `VITE_API_URL`     | `https://your-backend.onrender.com`|

---

*Made with 🕉️ for healing souls worldwide*
