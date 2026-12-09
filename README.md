# Diabetes Risk Intelligence

**AI-assisted diabetes risk screening** — a calibrated ML ensemble estimates risk from routine health
features, explains it with SHAP, and turns it into a plain-language action plan (PDF report, lifestyle
guidance, device history). Built as a real Next.js + FastAPI product, with the original Streamlit
research app kept in-repo for reproducibility.

> ⚠️ **Clinical disclaimer:** This is a screening and educational tool, not a diagnosis and not a
> substitute for professional medical advice. Scores must always be interpreted by a qualified clinician.

[![Live demo](https://img.shields.io/badge/Live%20demo-diabetes--prediction--ten--eta.vercel.app-22c55e)](https://diabetes-prediction-ten-eta.vercel.app)
[![API docs](https://img.shields.io/badge/API%20docs-Render-46e3b7)](https://diabetes-prediction-api-9hx8.onrender.com/docs)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Next.js](https://img.shields.io/badge/Next.js-14-black)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688)

![Hero](assets/hero.svg)

**Live:** [Web app](https://diabetes-prediction-ten-eta.vercel.app) ·
[API docs](https://diabetes-prediction-api-9hx8.onrender.com/docs) *(Render free tier — may take ~1 min to wake)*
· [Full documentation](docs/documentation.md)

<table align="center">
<tr>
<td align="center"><b>0.825</b><br/><sub>AUC-ROC</sub></td>
<td align="center"><b>0.727</b><br/><sub>F1 score</sub></td>
<td align="center"><b>88.9%</b><br/><sub>Recall (screening)</sub></td>
<td align="center"><b>768</b><br/><sub>records · 8 features</sub></td>
<td align="center"><b>0.26</b><br/><sub>risk threshold</sub></td>
</tr>
</table>

**📑 Contents** — [What it does](#-what-it-does) · [Screenshots](#-screenshots) · [Architecture](#-architecture) · [Machine learning](#-machine-learning) · [Quick start](#-quick-start) · [Configuration](#-configuration) · [API reference](#-api-reference) · [Testing](#-testing) · [Deployment](#-deployment) · [Project structure](#-project-structure) · [Contributing](#-contributing) · [Contributors](#-contributors) · [Bundle](#-whats-in-the-bundle) · [Future features](#-future-features-planned--not-yet-shipped) · [License](#-license) · [Citation](#-citation)

---

## ✨ What it does

1. **Screen in under a minute** — guided wizard over the 8 classic PIMA features
   (pregnancies, glucose, blood pressure, skin thickness, insulin, BMI, pedigree function, age).
2. **Calibrated risk score** — a 5-model ensemble with Platt calibration and a recall-tuned
   operating threshold (0.26), so fewer at-risk cases slip through.
3. **Explains itself** — SHAP values show *which* factors drove this person's score.
4. **What-if simulator** — adjust BMI/glucose and watch the score move before committing.
5. **Actionable output** — downloadable clinical PDF report, ADA-style diet/lifestyle plan,
   optional Gemini-powered explanations and chat ("Ask Dr. Gemini").
6. **Tracks over time** — screening history with trends, connected-device telemetry (CGM/blood
   pressure/weight), offline-first PWA sync when the network drops.

<b>Which app should I run?</b>

| Path | What it is | Run it when… |
|---|---|---|
| **Modern web app** (recommended) | Next.js 14 frontend + FastAPI ML service | You want the full product: accounts, history, devices, reports |
| **Legacy Streamlit app** (`app.py`) | Original single-file research app | You want to explore the model interactively on one machine |
| **ML research scripts** (`src/`) | Preprocessing → EDA → training → optimization pipeline | You want to retrain or study the modeling |

---

## 📸 Screenshots

![GUI showcase — screening dashboard mockup](docs/assets/gui-showcase.svg)

*Illustrative GUI mockup of the screening dashboard. Real interface screens:*

| Clinical results, SHAP & what-if simulator | Connected devices & telemetry |
|---|---|
| ![Clinical results](assets/screenshots/05_clinical_results_shap_simulator.png) | ![Devices](assets/screenshots/03_connected_devices_telemetry.png) |

| Lab report OCR extraction | Ask Dr. Gemini chat |
|---|---|
| ![Lab OCR](assets/screenshots/06_lab_report_ocr_extractor.png) | ![Gemini chat](assets/screenshots/02_ask_dr_gemini_chat.png) |

| ADA action plan (diet & lifestyle) | Landing / home |
|---|---|
| ![ADA plan](assets/screenshots/04_ada_action_plan_diet.png) | ![Landing](assets/screenshots/07_modern_dark_landing.png) |

| Gemini dynamic synthesis | Gemini configuration |
|---|---|
| ![Gemini synthesis](assets/screenshots/01_gemini_dynamic_synthesis.png) | ![Gemini settings](assets/screenshots/08_gemini_settings_configuration.png) |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User / Clinician] --> W[Next.js 14 web app<br/>screening wizard · SHAP · PDF · history]
    W -->|"/api/v1/*"| A[FastAPI ML service]
    A --> M[Calibrated ensemble<br/>+ Platt scaling + conformal]
    A --> DB[(Postgres)]
    A --> R[(Redis)]
    W -. optional .-> G[Gemini insights & chat]
    D[Devices: CGM / BP / weight] -. webhooks .-> A
```

**Current live shape (split deployment):** frontend on **Vercel**, API on **Render** (see
[Deployment](#-deployment)). A single all-in-one Docker image (web :3000 + API internal :8000)
is also provided for self-hosting.

### End-to-end flow

`Wizard input → feature validation → ensemble inference → calibration → threshold decision →
SHAP explanation → risk band + action plan → PDF export → saved to history`

---

## 🤖 Machine learning

![Model metrics](docs/assets/model-metrics.svg)

Validation metrics recorded in `api/python/artifacts/ensemble_meta.json` (PIMA dataset, 768 records):

| Model | Accuracy | Precision | Recall | F1 | AUC | Threshold |
|---|---:|---:|---:|---:|---:|---:|
| Gradient boosting (single) | 0.740 | 0.659 | 0.537 | 0.592 | 0.823 | 0.50 |
| Ensemble (uncalibrated) | 0.708 | 0.552 | 0.889 | 0.681 | 0.825 | 0.26 |
| **Ensemble + Platt calibration** | **0.766** | **0.615** | **0.889** | **0.727** | **0.825** | **0.26** |

![Risk threshold](docs/assets/risk-threshold.svg)

![Dataset overview](docs/assets/dataset-overview.svg)

*Dataset computed directly from `data/processed/*.npy` — standardized features, class balance 500 negative / 268 positive.*

![Precision vs recall](docs/assets/precision-recall.svg)

*Why the threshold is 0.26: screening trades precision for recall on purpose — see `ensemble_meta.json`.*

- **Calibration:** Platt (logistic) scaling on held-out data.
- **Uncertainty:** conformal prediction with α = 0.10 (q̂ = 0.696, held-out coverage 0.883).
- **Threshold policy:** 0.26 — deliberately recall-first for a *screening* tool; a missed
  at-risk case costs more than a false alarm that a clinician can dismiss.
- **Retrain:** `python scripts/train_ensemble.py` (regenerates the artifacts in
  `api/python/artifacts/`); research pipeline lives in `src/01_*.py … 04_*.py`.

![Feature correlation heatmap](docs/assets/correlation-heatmap.svg)

*Feature correlations computed from the repo's own dataset (768 records): the strongest relationships are Pregnancies↔Age (0.54), Skin↔BMI (0.54) and Glucose↔Insulin (0.42) — a reminder that several signals cluster together, which is why the ensemble + calibration step matters.*

---

## 🚀 Quick start

**Prerequisites:** Git · Node 20+ (npm) · Python 3.11 · optional Docker

### Option A — Modern web app (recommended)

```bash
git clone https://github.com/sam-black007/diabetes-prediction.git
cd diabetes-prediction

# 1) Configuration — placeholders only, fill in your own values (never commit .env)
cp .env.example .env        # Windows: Copy-Item .env.example .env

# 2) API service (terminal 1)
cd api\python
python -m venv .venv
.venv\Scripts\activate      # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
# API docs: http://localhost:8000/docs   Health: http://localhost:8000/health

# 3) Web app (terminal 2, from repo root)
npm install
npm run dev                 # opens http://localhost:3000
```

Local screening works without accounts (dev sign-in bypass flags are in `.env.example`);
add Clerk/DB keys only when you want auth, persistence and device sync.

### Option B — All-in-one Docker (self-host)

```bash
docker build -t diabetes-prediction .
docker run --rm -p 3000:3000 diabetes-prediction   # web :3000, API internal :8000
```

(API only: `docker build -f api/python/Dockerfile -t diabetes-api .` then
`docker run -p 8000:8000 diabetes-api`.)

### Option C — Legacy Streamlit research app

```bash
pip install -r requirements.txt   # repo root — heavier ML/research stack
streamlit run app.py              # loads data/processed/best_model.joblib + scaler
```

---

## ⚙️ Configuration

Copy `.env.example` → `.env` and set **your own** values. Nothing secret belongs in git.

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Browser-facing API base URL (split deployments) |
| `DATABASE_URL` | Postgres connection (history/devices persistence) |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | Rate-limiting / cache |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_ISSUER`, `CLERK_WEBHOOK_SECRET` | Auth (Clerk) |
| `DEV_AUTH_BYPASS`, `DEV_USER_ID` | Local-dev sign-in bypass — **never in production** |
| `AI_PROVIDER`, `AI_API_KEY` | Optional Gemini/LLM insights & chat |
| `MODEL_PATH` | Path to model artifacts |
| `CORS_ORIGINS` | Allowed browser origins for the API |
| `CRON_SECRET`, `ENVIRONMENT`, `PYTHON_VERSION` | Scheduled jobs / runtime flags |

---

## 🔌 API reference

FastAPI service (`api/python/main.py`). Interactive docs: **`/docs`** · health: **`GET /health`**.

Router groups mounted under `/api/v1`: `screening` · `ml-inference` · `health-score` ·
`features` · `history` · `pdf-export` · `devices` · `third-party` · `webhooks` · `cron`.
Exact request/response schemas are generated from the code — see the live OpenAPI page or
run `npm run openapi:generate`.

---

## 🧪 Testing

```bash
# API unit/integration tests
cd api\python && python -m pytest tests -q

# Legacy ML/research tests (repo root)
python -m pytest tests -q

# Web app (repo root): unit + types + lint, and Playwright e2e
npm run test        # vitest
npm run typecheck
npm run lint
npm run test:e2e    # needs browsers installed: npx playwright install
```

---

## 📦 Deployment

| Shape | When | How |
|---|---|---|
| **Split (current live)** | Free tiers | Frontend → Vercel; API → Render via [`render.yaml`](render.yaml) blueprint, then set the API URL secret on Vercel (`API_INTERNAL_URL` / `NEXT_PUBLIC_API_URL`) and `CORS_ORIGINS` on the API |
| **All-in-one Docker** | Single host ≥ ~2 GB RAM | Root `Dockerfile` (web + API in one container) |
| **API only** | You host the frontend elsewhere | `api/python/Dockerfile` |

`docker-compose.yml` provides only local Postgres + Redis infra (no app services), for
development with persistence. Full walkthrough: [`docs/documentation.md`](docs/documentation.md).

---

## 🗂️ Project structure

```text
diabetes-prediction/
├── app/                     # Next.js 14 frontend (screening, devices, history, doctor, admin, offline PWA)
├── api/python/              # FastAPI ML service + tests + artifacts/ (ensemble, scaler, calibrator)
├── packages/shared-types/   # Shared TypeScript types (npm workspace)
├── src/                     # ML research pipeline (preprocessing, EDA, training, optimization)
├── data/processed/          # Prepared datasets + legacy Streamlit artifacts
├── plots/                   # EDA/training figures from the research pipeline
├── scripts/                 # train_ensemble.py · OpenAPI generation
├── assets/screenshots/      # README screenshots
├── docs/                    # Full documentation + README data-viz assets
├── app.py                   # Legacy Streamlit app (original research version)
└── tests/                   # Legacy app tests
```

---

## 🤝 Contributing

Issues and PRs welcome. Please run the relevant test suite above before opening a PR, and
never commit real API keys, `.env` files, or patient data.

## 👥 Contributors

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/sam-black007.png" width="96" height="96" alt="Sam Joseph Thimothy"/><br/>
      <b><a href="https://github.com/sam-black007">Sam Joseph Thimothy</a></b><br/>
      <sub><b>Creator & Lead Maintainer</b></sub><br/>
      <sub><b>Role:</b> ML Engineer · Full-Stack Developer · DevOps</sub><br/>
      <sub>Designed and built Diabetes Risk Intelligence end-to-end — the calibrated ML ensemble screening engine, Next.js clinical frontend, FastAPI backend, lab-report OCR, connected-device telemetry, and the Vercel + Render + Docker deployment.</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/Thavina22.png" width="96" height="96" alt="Thavina A"/><br/>
      <b><a href="https://github.com/Thavina22">Thavina A</a></b><br/>
      <sub><b>Backend & API Contributor</b></sub><br/>
      <sub><b>Role:</b> Screening API · ML Services · Frontend Configuration</sub><br/>
      <sub>Hardened the screening API — failure logging and exception handling in the screening route, model-artifact resolution refactor, and frontend API routing configuration.</sub>
    </td>
  </tr>
</table>

## 📦 What's in the bundle

Everything needed to run, study, deploy, or publish from this repo — one clone:

| Layer | Included |
|---|---|
| **Modern web app** (Next.js) | Screening wizard, SHAP explanations, what-if simulator, PDF reports, lab-report OCR import, device telemetry, doctor/admin dashboards, PWA offline sync |
| **FastAPI service** | Screening engine, ML inference, health score, PDF export, history, devices, webhooks, cron jobs, feature flags |
| **Trained ML artifacts** | Calibrated 5-model ensemble + scaler + Platt calibrator + `ensemble_meta.json` (metrics, threshold, conformal q) |
| **Legacy + research** | Original Streamlit app (`app.py`) and the `src/01…04` preprocessing → EDA → training → optimization pipeline |
| **Paper package** | `paper/PAPER.md` (full draft), `paper/ABSTRACT.md` (submission-ready), `paper/PRESENTATION.md` (14 slides + speaker notes) |
| **Deployment** | Live split deployment (Vercel + Render), all-in-one Dockerfile, API-only Dockerfile, Postgres/Redis compose infra, Render blueprint |
| **Docs & visuals** | 8 real screenshots, GUI showcase mockup, model/dataset/threshold charts, full documentation in `docs/documentation.md` |

## 🔮 Future features (planned — not yet shipped)

Honest roadmap; **none of the below is implemented today** unless noted as existing:

- [ ] **Real wearable integrations** — CGM/smartwatch vendor APIs (telemetry UI exists today; vendor sync is planned)
- [ ] **FHIR / EHR interoperability** — standards-based records export beyond demo-data pathways
- [ ] **Drift monitoring** — scheduled recalibration checks with alerts when live data drifts from training distribution
- [ ] **External validation** — evaluate the ensemble on non-PIMA cohorts (different populations, multi-site data)
- [ ] **Multilingual, plain-language reports** — patient-facing risk explanations beyond English clinical PDFs
- [ ] **Doctor review queue** — assignment, notes, and teleconsult export workflows in the doctor dashboard
- [ ] **On-device / private inference mode** — local-model path for insights already documented; extend to screening inference
- [ ] **Calibration dashboard** — live reliability curves and threshold simulation for clinical governance

Want to build one of these? Open a [Discussion](https://github.com/sam-black007/diabetes-prediction/discussions) or a PR — contributions welcome (see above).

## ❓ FAQ

**Is this a diagnosis?** No — it's a screening/education aid. Scores indicate statistical risk patterns from 8 routine features and must be interpreted by a qualified clinician.

**Can I run it completely free?** Yes — self-host locally (or the all-in-one Docker image) with your own keys; see [docs/free-providers guidance in Configuration](#-configuration) and the deployment options below. The live demo uses free tiers.

**Which app should I run?** The modern Next.js + FastAPI app (Quick start Option A/B). `app.py` is the legacy Streamlit research app, kept for reproducibility.

**Is my health data safe?** Never commit `.env` files, API keys, or patient data. Issues and PRs must use synthetic/example values only — see the issue templates in `.github/ISSUE_TEMPLATE/`.

**Why is recall prioritized over precision?** For screening, missing an at-risk person costs more than a false alarm a clinician can dismiss — hence threshold 0.26 (recall 88.9%).

## 📄 License

Released under the [MIT License](LICENSE).

Copyright (c) 2026 Sam Joseph Thimothy · Copyright (c) 2026 Thavina A

## 📚 Citation

If this project helps your work, please star the repo and cite:

```bibtex
@software{diabetes_risk_intelligence,
  title = {Diabetes Risk Intelligence},
  author = {Sam Joseph Thimothy and Thavina A},
  url = {https://github.com/sam-black007/diabetes-prediction},
  license = {MIT}
}
```
