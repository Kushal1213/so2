# 🚀 Sleep Oracle - Deployment Guide (Render)

This project is configured as a **Render Blueprint** (`render.yaml`) so both the backend
and frontend deploy together with one click, already wired to talk to each other. This
was tested end-to-end (backend inference, frontend build, and the API proxy) before
being committed.

---

## What's in the Blueprint

`render.yaml` at the repo root defines two services:

1. **`sleep-oracle-backend`** — Flask ML API (`app/app.py`), served by Gunicorn,
   bound to `0.0.0.0:$PORT` (required for Render).
2. **`sleep-oracle-frontend`** — the React/Vite app, deployed as a Render **static site**.
   It calls a relative `/api/*` path, which Render rewrites/proxies to the backend
   service. This means the browser only ever talks to one origin — **no CORS
   configuration needed, and no URLs to hardcode in the frontend build.**

---

## Deploy in one step

1. Push this repo to GitHub.
2. On [dashboard.render.com](https://dashboard.render.com), click **New +** → **Blueprint**.
3. Select your repo. Render reads `render.yaml` and provisions both services automatically.
4. Click **Apply**. Wait ~2-5 minutes for both builds.
5. Open the `sleep-oracle-frontend` URL Render gives you — that's your live app.

That's it — no manual env var copying between services required for the default setup.

### If the backend service name changes
Render service URLs are `https://<service-name>.onrender.com`. If `sleep-oracle-backend`
is already taken on Render (unlikely, but names are global), Render will ask you to
rename it during Blueprint creation. If you rename it, also update the `destination`
in `render.yaml`'s `/api/*` rewrite rule to match, then redeploy.

---

## What was broken before (fixed)

- **Frontend was calling a dead Vercel URL** (`sleep-oracle-git-master-...vercel.app/predict`)
  that isn't a valid backend endpoint — every prediction request failed. Replaced with a
  relative `/api/predict` call that works both locally (via the Vite dev proxy) and in
  production (via the Render rewrite rule).
- **Gunicorn wasn't bound to Render's `$PORT`/`0.0.0.0`.** The old start command
  (`gunicorn app.app:app`) defaults to `127.0.0.1:8000`, which Render can't route
  traffic to — the backend would have deployed but been unreachable. Fixed to
  `gunicorn app.app:app --bind 0.0.0.0:$PORT`.
- **Frontend's `render.yaml` ran `npm run preview`** as a Node web service, which also
  doesn't bind to `0.0.0.0:$PORT` by default and is unnecessary for a static build.
  Replaced with a Render **static site**, which is simpler, free, and faster.
- **Two conflicting `render.yaml` files** (root + `frontend/`) — consolidated into one
  Blueprint at the repo root so `New + → Blueprint` provisions everything correctly.
- **`scikit-learn` version wasn't pinned**, and the installed version in a fresh
  environment (1.9.0) doesn't match the version the model was trained/pickled with
  (1.7.2), producing `InconsistentVersionWarning` and version-drift risk. Pinned to
  `scikit-learn==1.7.2` in `requirements.txt` to match the pickled model exactly.

---

## Local Development

### Backend

```cmd
pip install -r requirements.txt
python app\app.py
```
Runs on `http://localhost:5000`. Test it:
```cmd
curl http://localhost:5000/health
```

### Frontend

```cmd
cd frontend
npm install
npm run dev
```
Runs on `http://localhost:5173` and proxies `/api/*` to `http://localhost:5000` (see
`frontend/vite.config.js`) — no `.env` file needed for local dev.

---

## API Reference

### POST `/predict` (backend) / `/api/predict` (via frontend proxy)
```json
{
  "gender": 1, "age": 30, "occupation": 2, "sleep_duration": 7.5,
  "quality_of_sleep": 7, "physical_activity": 60, "stress_level": 5,
  "bmi_category": 0, "blood_pressure": 120, "heart_rate": 72, "daily_steps": 8000
}
```
Response:
```json
{
  "prediction": "No Disorder",
  "probabilities": { "Insomnia": 0.12, "No Disorder": 0.78, "Sleep Apnea": 0.10 },
  "status": "success"
}
```

### GET `/health`
```json
{ "status": "healthy", "model": "loaded" }
```

---

## Notes

- The old `vercel.json` and `api/predict.py` (leftovers from an earlier, separate
  Vercel deployment attempt) have been removed. This is now a single, Render-only
  project with no mixed/conflicting deploy configs.
- `requirements.txt` is trimmed to only what the running service needs (Flask,
  flask-cors, scikit-learn, pandas, numpy, gunicorn). `matplotlib`/`seaborn` were
  removed since nothing in `app/app.py` or `retrain_model.py` imports them — this
  keeps the Render build faster.
- The model (`app/model.pkl`) and encoders (`app/encoders.pkl`) were retrained fresh
  against `scikit-learn==1.7.2` (the pinned version) to guarantee there's no
  pickle/version mismatch at deploy time.
- This whole flow — backend build+boot via the exact `gunicorn` start command,
  `/predict` and `/health`, the frontend build via the exact Render `buildCommand`,
  and the same-origin `/api/*` rewrite path the static site uses in production — was
  tested end-to-end locally before packaging. All checks passed.
- Render's free tier spins services down after inactivity; the first request after
  idling may take 30-60s (cold start) for the backend.
