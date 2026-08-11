# Aidssist v3

Status: `3.0.0-rc3` — a local-first demo and controlled-evaluation project.

> **Security and deployment boundary:** Aidssist is not production-ready and is not an autonomous AI service. It is intended for local demos and controlled internal evaluation. Do not expose it to the public internet without a reviewed authentication design, TLS, managed database/object storage, backups, monitoring, rate-limit review, and operational approval. Optional Gemini summaries are disabled unless a reviewed, server-side provider and key are configured.

## Problem

CSV and Excel exploration commonly requires hopping between spreadsheets, charts, and one-off scripts. Aidssist provides one local workspace that makes its data-quality checks, deterministic analysis, forecasts, and exports visible and reproducible from the uploaded dataset.

## Capabilities

- Upload CSV and Excel `.xlsx` files and register them in a dataset workspace.
- Profile columns and score missingness, duplicates, type clarity, cardinality, date parsing, constant columns, and potential outliers.
- Produce deterministic insights and chart recommendations from the stored dataset.
- Render chart data from backend endpoints, answer bounded dataset questions without arbitrary code or SQL, and generate statistical forecasts with assumptions and warnings.
- Export HTML or JSON reports grounded in metadata and deterministic analysis.
- Optionally add a server-side Gemini narrative layer; it remains disabled by default and never replaces deterministic outputs.

## Architecture

```text
React + Vite web client
        |
        | HTTP (local default: http://127.0.0.1:8000)
        v
FastAPI API -> dataset storage + SQLite metadata
        |
        +-> profiling / insights / chart-data / bounded Q&A / forecast / report services
        +-> optional, server-side Gemini narrative provider (disabled by default)
```

The [architecture guide](docs/ARCHITECTURE.md) documents the API, storage, jobs, and migration boundaries. The live frontend can proxy `/api/*` to a backend, but a reachable URL does not establish production readiness or a security guarantee.

## Screenshots

The three fresh `sample-*` captures below use the repository’s public [`sample_data/sales_timeseries.csv`](sample_data/sales_timeseries.csv); no private data or generated UI imagery is included.

| Local browser evidence | What it shows |
| --- | --- |
| ![Selected public sales time-series upload](docs/images/sample-upload-selected.jpg) | The complete upload panel with `sales_timeseries.csv` selected and the enabled Upload Dataset control. |
| ![Sample dashboard metrics](docs/images/sample-dashboard-metrics.jpg) | The dashboard metric cards showing 24 rows and 6 columns. |
| ![Sample data quality summary](docs/images/sample-quality-summary.jpg) | The visible quality summary: 100/100, zero missing cells, and zero duplicate rows. |

The supplied 1440×1000 reference below is a pre-copy **empty upload-page** reference, not sample-run or dashboard evidence. Its visible legacy subtitle, “Autonomous data intelligence,” predates the current copy correction and is retained only because this supplied artifact must remain byte-for-byte unchanged.

![Supplied pre-copy empty Aidssist upload-page reference](docs/images/demo-dashboard.png)

## Verification and evidence

Evidence lanes are deliberately separate:

- **Local browser (fresh):** The public sales sample uploaded successfully and rendered 24 rows, 6 columns, deterministic quality/insights, charts, bounded Q&A, and a 12-period linear-regression forecast. The three `sample-*` captures above are from that local workflow; the separate reference capture is supplied prior evidence.
- **Local source checks:** run `make test`, `make typecheck`, `make build`, and `make release-check`. The release check skips Docker only when the Docker CLI/engine is unavailable; a skip is not a Docker verification.
- **Docker/Compose:** run `docker compose config`, `make docker-build`, `make docker-up`, and `make docker-smoke` only with a running Docker engine. This repository does not treat a static Compose file as runtime proof.
- **Live deployment:** a live URL only proves that endpoint is reachable. It does not prove authentication, storage durability, background jobs, security posture, or production readiness. The Vercel `/api` proxy is documented in [Vercel deployment](docs/VERCEL_DEPLOYMENT.md).
- **CI:** GitHub Actions runs only after a branch is published. Local results do not stand in for CI results.

Before sharing or publishing, run Gitleaks against the current tree and history. Redact scan output: never include secrets, tokens, or private dataset contents in issues, screenshots, or reports.

## Setup

### Prerequisites

- Python 3.9+
- Node.js 20+ and npm 10+ recommended
- A modern browser

### Local development

From the repository root:

```bash
make doctor
npm run dev
```

This starts the frontend at <http://127.0.0.1:5173/> and the backend at <http://127.0.0.1:8000/>. Open the frontend URL in a browser. On macOS, `start-macos.command` invokes the same local development path.

For separate services:

```bash
make backend-install
make backend-migrate
make backend-run

# In another terminal
make frontend-install
make frontend-run
```

Use only the files in [`sample_data/`](sample_data/) for public demos:

- `sales_timeseries.csv`: charts, forecast, Q&A, and report flow
- `data_quality_issues.csv`: quality warnings and scoring
- `no_forecast_dataset.csv`: forecast empty state

## Operational detail

### Docker local evaluation

Docker is an optional local evaluation path, not a production assertion:

```bash
docker compose config
docker compose build
docker compose up -d
curl -fsS http://127.0.0.1:8000/health
make docker-smoke
```

Open <http://127.0.0.1:8080/> after the services are healthy. Stop the stack with `docker compose down`; only use `--volumes` when intentionally discarding disposable Docker data.

### Environment and AI boundary

Copy `.env.example` only for local overrides. Never commit real `.env` files, API keys, JWT secrets, databases, uploaded datasets, generated reports, backups, `node_modules`, or Python environments.

`VITE_API_BASE_URL` selects the web client API base URL. Backend settings use the `AIDSSIST_` prefix. `AIDSSIST_LLM_ENABLED` defaults to false; if an optional Gemini provider is reviewed and enabled, keep `GEMINI_API_KEY` server-side only. See [Development](docs/DEVELOPMENT.md), [Deployment](docs/DEPLOYMENT.md), and [Production readiness](docs/PRODUCTION_READINESS.md) for the constraints and runbooks.

### Commands

```bash
make test
make typecheck
make build
make release-check
make smoke
make smoke-async
make preflight
make fail-safe-check
```

`make smoke` requires a running local backend. The [runbook](docs/RUNBOOK.md), [QA checklist](docs/QA_CHECKLIST.md), [API guide](docs/API.md), [screenshot guide](docs/SCREENSHOT_GUIDE.md), and [release candidate guide](docs/RELEASE_CANDIDATE.md) provide the remaining operational context.
