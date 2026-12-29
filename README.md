# PashuPoshan (SIH26111)

An offline-first prototype for recording dairy feed samples. Capture a sample, inspect its simulated measurements and see which rules produced a risk label. Built for Smart India Hackathon 2026, problem 26111.

**Research demo with synthetic data.** The estimates have no field validation. Use the fixtures to explore the workflow and keep real feeding decisions outside this demo.

[Example cases](ml/tests/golden/silage_cases.json) · [Model limitations](docs/MODEL_LIMITATIONS.md) · [Validation plan](docs/VALIDATION_PLAN.md)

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

## What the demo measures

The [synthetic generator](ml/synthetic/generator.py) creates the spectra behind the benchmark. Strong scores on those samples provide no evidence of accuracy on farms. Some crop-specific models have negative R². The analysis route has no connected field NIR, RGB or urea assay models.

Verification, trends and parts of the explanations use simulated responses. Report downloads and ownership checks need access controls. The traceability hash omits individual prediction values. Use a local instance with sample records and set `NEXT_PUBLIC_API_URL` to your own API ending in `/api/v1` for any hosted build. The default hosted URL has no deployed API.

[Screening checks](.github/workflows/checks.yml) · [Data sources](docs/DATA_SOURCES.md) · [Architecture](docs/ARCHITECTURE.md) · [Apache-2.0](LICENSE)
