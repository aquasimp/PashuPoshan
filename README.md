# PashuPoshan

A feed and silage screening prototype for dairy farmers, cooperatives and advisers. A sample record brings together a photograph, observations and any available measurements. The report distinguishes measured inputs from model estimates and flags cases that need laboratory confirmation.

Smart India Hackathon 2026 · SIH26111

## Follow a sample

Start with a farmer account, record a sample and inspect the evidence shown beside the result. The prototype includes simulated sensor inputs and models trained on synthetic spectra. Its model scores describe those experiments. Field validation needs paired farm samples and laboratory reference measurements.

![PashuPoshan sample walkthrough](qa/polish/polish_en_dark_hero_demo_1440x900.png)

## Run the demo

Use Python, Node.js and pnpm. Clone the project, then run the installation steps with a Python virtual environment active.

```bash
git clone https://github.com/aquasimp/PashuPoshan.git
cd PashuPoshan
cp .env.example .env
pnpm install
python -m pip install -r apps/api/requirements.txt
python ml/train.py
python tools/seed/seed_data.py
```

Start the API with `python -m uvicorn apps.api.app.main:app --reload --port 8000`. In a second terminal at the root, start the web app with `pnpm --filter web dev` and open [localhost:3000](http://localhost:3000). The [seed script](tools/seed/seed_data.py) defines the four demo roles and their local sign-in details.

## Evidence and checks

- [Data sources](docs/DATA_SOURCES.md) and [model limitations](docs/MODEL_LIMITATIONS.md) describe the provenance of each input.
- [The demo guide](docs/DEMO_SCRIPT.md) walks through sample capture, interpretation and referral.
- Run `python ml/claims_lint.py` to check the project's evidence wording, `python -m pytest apps/api/tests ml/tests` for the backend, and `pnpm --filter web test:run` for the web app.

[Architecture](docs/ARCHITECTURE.md) · [Hardware and simulator scope](docs/HARDWARE.md) · [Validation plan](docs/VALIDATION_PLAN.md)
