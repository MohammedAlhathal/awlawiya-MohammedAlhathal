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

Engineering & Verification Breakdown
1. Build & Container Lifecycle (docker compose up --build --wait api)
During container builds and smoke verification runs, the build pipeline executes the following stages:

Context & Base Image Resolution: Reads bake definitions (594B), Dockerfile (446B), and .dockerignore (113B), transfers build context (19.37kB), and resolves docker.io/library/python:3.12-slim@sha256:5b5fe805d367f8f5a359ded6ab2652b7f9a206453ee6ee789c0045ba6ec15016.

Dependency Installation: Sets WORKDIR /service, copies requirements.txt, and installs packages with pip install --no-cache-dir -r requirements.txt (annotated-doc==0.0.4, annotated-types==0.8.0, anyio==4.14.2, click==8.4.2, fastapi==0.141.1, h11==0.16.0, idna==3.18, pydantic==2.13.4, pydantic-core==2.46.4, starlette==1.6.0, typing-extensions==4.16.0, typing-inspection==0.4.3, uvicorn==0.52.1).

Application Layering & Image Export: Copies app, model, and scripts/smoke.py into /service, exports image layers, manifest, config, attestation manifest, and manifest list, and names the local image awlawiya:workshop.

Service Startup & Health Check: Creates network build_default, creates and starts build-api-1, waits until build-api-1 reaches Healthy, and creates the smoke test container (build-smoke-run-...) to run scripts/smoke.py.

2. Red Run (Before Fix)
Observed Behavior: The image awlawiya:workshop built (manifest sha256:2e7fcbf5ecd436a6a63625168e241030a40b70e60217ea18fe7b930f9dd8ebbd, manifest list sha256:93a76b2a801f7145fce8f488ec4961ce20000e89ea9a28a75cf69a04cbd3544b) and build-api-1 reached Healthy, but build-smoke-run-db24e757beaf failed inside /service/scripts/smoke.py (main() -> fetch(cli.base, "/ready")) with urllib.error.URLError: <urlopen error [Errno 111] Connection refused> caused by ConnectionRefusedError: [Errno 111] Connection refused, exiting with code 1.

Red Run Link: https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49402303723/job/152055124885

3. Repaired / Green Run (After Fix)
Observed Behavior: After applying the fix and merging changes via PR #2, the image awlawiya:workshop built (manifest sha256:1d0c971334d5f38b25f3da81896543fe053e97cb8af4880857b6d5d1a7400173, manifest list sha256:8ff0b0b97652a5d5b92374b64aa8002b3af0c1548e93a204cd8b1cd0cea492b1), build-api-1 became Healthy, and build-smoke-run-849bba2b8128 passed all assertions:

PASS prediction=normal model=synthetic-lr-v1

PASS prediction=high model=synthetic-lr-v1

PASS invalid request=422

Repaired / Green Run Link: https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49411223276/job/152086737193

4. Release (v1.0.0), Image Digest & Temporary Staging Verification
Release workflow run 49503481861 executed and succeeded across three jobs:

Verify workshop: Validated the workshop build and checks.

Publish the checked image (job/152399834232): Ran checkout (actions/checkout@v4), verified the release source, downloaded artifacts (actions/download-artifact@v4), authenticated to ghcr.io, and ran Build and publish.

Run published image in temporary staging (job/152400038759): Authenticated to ghcr.io and executed Pull, start and check exact image, pulling ghcr.io/mohammedalhathal/awlawiya-mohammedalhathal@sha256:e7985a5d0b32e37405e502a3e9a4ca9002a98652c2798d2f3555a5679dba1b7a and verifying the published image in temporary staging.

Delivery & Verification Links
Repository: https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal

Reviewed & Merged PR (#2): https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/pull/2

Red Run (before fix): https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49402303723/job/152055124885

Repaired / Green Run (after fix): https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49411223276/job/152086737193

Tag / Release (v1.0.0): https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/releases/tag/v1.0.0

Release Workflow Run (Image Digest & Staging PASS): https://github.com/MohammedAlhathal/awlawiya-MohammedAlhathal/actions/runs/49503481861

Image Digest (sha256): sha256:e7985a5d0b32e37405e502a3e9a4ca9002a98652c2798d2f3555a5679dba1b7a

Actions Artifact: Available in the Artifacts section of workflow run 49503481861
