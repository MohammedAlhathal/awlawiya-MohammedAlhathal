# Awlawiya | أولوية — System Architecture & Verification Evidence

## Day 1 Baseline (API Service & Merge)
- **Pull Request:** https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/pull/1 (Merged)
- **Branch Flow:** `workshop/mohammed-alhathal` -> `main`
- **Merge Commit SHA:** `7ad6935`
- **Release Tag:** `v1.0.0`

## Day 2 Container & Compose Runtime
- **Image:** `awlawiya:workshop` (OCI title: `Awlawiya workshop`)
- **Host Port Mapping:** `127.0.0.1:8081` (`API_PORT=8081` in `.env.example`)
- **Container Internal Port:** `8000` (Uvicorn listening on `0.0.0.0:8000`)
- **Internal Compose Network Path:** `smoke` -> `http://api:8000`
- **Readiness & Prediction Endpoints:**
  - `GET /health` -> liveness check (`200`)
  - `GET /ready` -> readiness gate (`200` when model loaded, `503` when degraded)
  - `POST /v1/predict` -> priority scoring (`200` valid, `422` invalid schema, `503` degraded)
- **Day 2 Verification Evidence:**
  - Commit SHA: `6836250`
  - GitHub Actions Run: https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49403289907
