# Awlawiya | Software Engineering Practices for AI Systems

# awlawiya

A containerized FastAPI service (`synthetic-lr-v1`) built with Python 3.12 (`python:3.12-slim`), orchestrated with Docker Compose, validated via automated smoke tests (`scripts/smoke.py`), and published to GitHub Container Registry (`ghcr.io`) with staging verification under release `v1.0.0`.

---

## Summary

This project packages and verifies the `awlawiya` inference/API service end-to-end across local/containerized builds, pull request review and merge workflows, CI/CD pipelines, and versioned release verification:

- **Service & Model:** Runs a FastAPI web application (`app`) serving model `synthetic-lr-v1` (`model`) over Uvicorn (`uvicorn==0.52.1`, `fastapi==0.141.1`, `pydantic==2.13.4`, `starlette==1.6.0`), built from `docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016`.
- **Container & Smoke Validation:** Builds the `awlawiya:workshop` image via `docker compose up --build --wait api`, waits for the `build-api-1` container to report `Healthy`, and runs `scripts/smoke.py` in a smoke container to verify readiness, valid predictions (`normal` and `high`), and invalid payload handling (`422`).
- **Issue Identified & Fixed (`Red Run` → `Repaired / Green Run`):** Caught and resolved a smoke check failure where `scripts/smoke.py` hit `ConnectionRefusedError: [Errno 111] Connection refused` when querying `/ready` even after `build-api-1` became `Healthy`, then verified a full green run passing `prediction=normal model=synthetic-lr-v1`, `prediction=high model=synthetic-lr-v1`, and `invalid request=422`.
- **Release & Staging Verification (`v1.0.0`):** Merged `PR #2`, tagged release `v1.0.0`, ran the release workflow (`49503481861`) covering `Verify workshop`, `Publish the checked image`, and `Run published image in temporary staging`, and verified the exact image digest `sha256:e7985a5d0b32e37405e502a3e9a4ca9002a98652c2798d2f3555a5679dba1b7a`.

---

## Repository Structure

Based on the build logs, workflow steps, and repository references documented during development and release:

```text
awlawiya-MohammedAlhathal/
├── app/                  # FastAPI application source code and endpoints (e.g., /ready and prediction routes)
├── model/                # Model artifacts and logic for synthetic-lr-v1
├── scripts/
│   └── smoke.py          # Automated smoke test script verifying /ready, normal/high predictions, and 422 validation
├── Dockerfile            # Multi-step container build definition based on python:3.12-slim
├── docker-compose.yml    # Compose orchestration defining the `api` service (build-api-1) and smoke test execution
├── requirements.txt      # Pinned Python dependencies (fastapi==0.141.1, uvicorn==0.52.1, pydantic==2.13.4, etc.)
└── README.md             # Project documentation, engineering notes, verification history, and release references
