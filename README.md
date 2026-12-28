# PashuPoshan (SIH26111)

Dairy feed and silage screening prototype built for Smart India Hackathon 2026 (Problem Statement 26111). Farmers, cooperatives, and veterinarians capture a sample record with optional images, observations, and simulated sensor measurements, then review a risk-graded advisory alongside the evidence provenance.

![PashuPoshan sample walkthrough](qa/polish/polish_en_dark_hero_demo_1440x900.png)

## Architecture and stack

- **Web and Android shell (`apps/web`):** Next.js 14 (`output: "export"`), React 18, Tailwind CSS, Dexie (IndexedDB offline storage), Capacitor 6 Android wrapper.
- **API (`apps/api`):** FastAPI, SQLAlchemy, Alembic, ReportLab PDF export, HMAC-SHA256 verification tokens. Uses SQLite by default; `psycopg2-binary` is commented in `apps/api/requirements.txt` for PostgreSQL via `docker-compose.yml`.
- **ML and rules (`ml/`):** Scikit-learn PLSR/SVR/RandomForest benchmarks trained on synthetic spectra from `ml/synthetic/generator.py`, classical OpenCV RGB heuristics, silage fermentation rules, and `ml/claims_lint.py`.

## Running locally

Install Node dependencies with `pnpm`, Python dependencies in a virtual environment, train demo models, and seed local demo accounts:

```bash
cp .env.example .env
pnpm install
python -m pip install -r apps/api/requirements.txt
python ml/train.py
python tools/seed/seed_data.py
```

Start the API and web dev server in separate terminals:

```bash
python -m uvicorn apps.api.app.main:app --reload --port 8000
pnpm --filter web dev
```

Open `http://localhost:3000`. Seeded demo role credentials are defined in `tools/seed/seed_data.py`.

## Checks

```bash
python ml/claims_lint.py
python -m pytest apps/api/tests ml/tests
pnpm --filter web test:run
```

## Security notice

An Android release keystore (`apps/web/android/app/pashuposhan-release.jks`) and hardcoded signing passwords were previously committed in git history. This branch removes the keystore file from the working tree and reads `PASHUPOSHAN_STORE_PASSWORD`, `PASHUPOSHAN_KEY_PASSWORD`, and optional `PASHUPOSHAN_KEY_ALIAS` from environment variables in `apps/web/android/app/build.gradle`. The previously committed keystore must be treated as compromised and rotated; do not reuse it for release signing.

## What does not work yet (or is mocked)

- **Synthetic-only ML benchmarks:** All metrics in `ml/metrics/model_registry_summary.json` come from clean synthetic Gaussian spectra (`ml/synthetic/generator.py`), not field samples. SVR overfits synthetic data (`R² = 0.9999` on dry matter), while PLSR gets negative `R²` on several individual crops (for example, dry matter `compound_feed = -2.41`, `green_fodder = -15.80`).
- **Disconnected field pipelines:** Real field NIR, Indian feed RGB, and urea assay models are not connected in `/analyze`.
- **Mocked and hardcoded endpoints:** `apps/web/app/verify/[id]/VerifyClient.tsx` simulates verification client-side without calling the API (and Next.js static export limits routes to `generateStaticParams`). `/analytics/trends` returns simulated 7-day data, `/analyses/{id}/explain` returns fixed band descriptions, and `/health` hardcodes `"database": "connected"`.
- **Traceability and access control gaps:** `compute_result_hash()` in `apps/api/app/services/traceability_service.py` hashes only ID, risk, decision, and prediction count (excluding prediction values). `POST /reports/{analysis_id}/pdf` has no authentication dependency, and several sample/analysis endpoints lack per-owner checks.
- **Deployment and naming drift:** `apps/web/lib/api.ts` hardcodes `https://pashuposhann.vercel.app/api/v1` (no API deployment exists at that Vercel host), and `apps/web/app/download/page.tsx` hardcodes `https://pashuposhann.vercel.app/PashuPoshan.apk`. Legacy `FeedShield` identifiers remain in code (e.g., `FeedShieldLocalDB`, `FeedShield_Report_*.pdf`).
- **Repo hygiene & license:** `apps/web/public/PashuPoshan.apk` (~5.4 MB) and ~98.6 MB of `qa/` screenshots remain tracked, and there is no CI setup. Licensed under [Apache-2.0](LICENSE).

Supporting notes: [data sources](docs/DATA_SOURCES.md), [model limitations](docs/MODEL_LIMITATIONS.md), [validation plan](docs/VALIDATION_PLAN.md), [architecture](docs/ARCHITECTURE.md).
