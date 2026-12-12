<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/banner-dark.svg?v=2">
    <img alt="GridWise: Plain-English directives, provably optimal schedules." src="docs/brand/banner-light.svg?v=2" width="100%">
  </picture>
</p>

<h1 align="center">GridWise</h1>

<p align="center">Plain-English operator notes in, provably optimal microgrid schedules out: an LLM interprets, deterministic code enforces the maths</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SciPy-HiGHS%20LP-8CAAE6?logo=scipy&logoColor=white" alt="SciPy HiGHS LP">
  <img src="https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white" alt="OpenAI gpt-4o-mini">
  <img src="https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB" alt="React 19">
  <img src="https://img.shields.io/badge/tests-99%20passing-2ea44f" alt="99 tests passing">
  <img src="https://img.shields.io/badge/API-live%20on%20Render-46E3B7?logo=render&logoColor=black" alt="API live on Render">
  <img src="https://img.shields.io/badge/Docker-image-2496ED?logo=docker&logoColor=white" alt="Docker image">
</p>

<p align="center">Built for the <b>BUP CSE Fest 2026</b> Software &amp; AI Hackathon, where it reached the finals.</p>

| | |
|---|---|
| **Live console** | <https://gridwise-hampton.onrender.com> |
| **Upstream** | [fairuz-anadi/gridWise](https://github.com/fairuz-anadi/gridWise) |
| **Repository** | <https://github.com/Turjo101365/gridWise> |

<p align="center">
  <img src="docs/screens/overview.webp" width="1200" alt="GridWise console: battery, expected demand, plan status and today’s energy chart">
</p>

## Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Request lifecycle](#request-lifecycle)
- [Directives and guardrails](#directives-and-guardrails)
- [Optimization model](#optimization-model)
- [Results](#results)
- [Quick start](#quick-start)
- [Deploy](#deploy)
- [Configuration](#configuration)
- [Reliability](#reliability)
- [Limitations](#limitations)
- [Security and privacy](#security-and-privacy)
- [Credits](#credits)
- [Team](#team)

## Overview

A campus microgrid has rooftop solar, a battery and a grid connection with time-of-day tariffs. Operators know things the forecast does not: a panel inspection, a broken charging circuit, a feeder limit. GridWise lets them type those notes in plain English and returns the cheapest 24-hour schedule that respects every one of them, with every rule checked again by an independent validator.

One rule holds everywhere: **the language model interprets human language; deterministic code enforces mathematics, physics and validation.** The model never does arithmetic, and a note it cannot handle becomes a visible `no_op`, never a guess.

### Key features

- **Plain-English directives:** solar derating, battery reserve floors, no-charge and no-discharge windows, grid caps.
- **Robust to phrasing:** colloquial times ("from dusk until 9 PM"), partial hours, kW vs kWh, implicit numbers and off-day distractors.
- **Exact optimisation:** a linear program solved by HiGHS, with a soft re-solve when notes contradict each other.
- **Independent validator:** a replay simulation checks energy balance, battery bounds, C-rates and every directive before the answer is returned.
- **Operator console:** battery, demand and plan status, the interpreted directives and the 24-hour energy chart.
- **Hedged providers:** OpenAI first, Groq as hedge and fallback, with a 20 s overall deadline.

### Endpoints

| Method and path | Purpose |
|---|---|
| `GET` / `HEAD /health` | Readiness: `{"status":"ok"}`, no model or solver call |
| `POST /optimize-energy` | Scenario (battery, 24 hours of demand, solar and tariff) + operator notes → schedule, directives and checks |
| `GET /` | Operator console (when the frontend is built) |

## Screenshots

Every page, one picture each. Captured from the live site.

<table>
<tr><td width="50%" valign="top"><img src="docs/screens/pages/overview.webp" alt="Overview"><br><sub><b>Overview</b></sub></td><td width="50%" valign="top"><img src="docs/screens/pages/scenario.webp" alt="Scenario"><br><sub><b>Scenario</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/screens/pages/schedule.webp" alt="Generated 24-hour schedule"><br><sub><b>Generated 24-hour schedule</b></sub></td><td></td></tr>
</table>

## Architecture

```mermaid
flowchart LR
    C["Judge harness / operator console"] -- "POST /optimize-energy" --> API["API layer<br/>Pydantic validation"]
    API --> GR["Guardrails<br/>hours 0–23, bounds, no_op fallback"]
    GR --> CA[("Interpretation cache<br/>in-memory LRU")]
    GR --> LLM["LLM interpreter<br/>one request per note, 20 s deadline"]
    LLM --> OAI["OpenAI gpt-4o-mini"]
    LLM -. "silent or failing" .-> GQ["Groq gpt-oss / Llama"]
    GR -- "validated directives" --> OPT["LP optimizer<br/>SciPy HiGHS, 96 variables"]
    OPT --> VAL["Replay validator"]
    OPT -. "infeasible" .-> SOFT["Soft re-solve"]
    VAL -. "violations" .-> SOFT
    SOFT --> VAL
```

| File | Responsibility |
|---|---|
| `app/main.py` | FastAPI app, routes, static console |
| `app/schemas.py` | Request, response and directive contracts |
| `app/llm/interpreter.py` | Prompt, JSON schema, OpenAI / Groq client, hedging, cache |
| `app/directives.py` | Guardrails: window expansion, unit normalisation, bounds, `no_op` fallback |
| `app/optimizer.py` | HiGHS linear program and soft re-solve |
| `app/validator.py` | Independent replay of every rule |
| `frontend/src/` | React operator console |
| `examples/` | Public reference request and expected schedule |
| `scripts/run_public_cases.py`, `scripts/run_eval.py` | Public-case runner and paraphrase / latency benchmark |
| `tests/` | API, guardrails, optimizer, validator and fuzz tests |

## Request lifecycle

```mermaid
sequenceDiagram
    participant O as Operator
    participant A as API
    participant L as LLM
    participant G as Guardrails
    participant P as LP optimizer
    participant V as Validator
    O->>A: "Cloud cover leaves half the solar from 10 AM until noon"
    A->>L: interpret each note (no arithmetic)
    L-->>A: solar_reduction, 10–12, usable fraction 0.5
    A->>G: check hours and bounds
    G-->>A: hours [10, 11], factor 0.5
    A->>P: solve with solar_used ≤ 0.5 × forecast at 10 and 11
    P-->>A: hourly grid, charge, discharge, battery
    A->>V: replay every rule
    V-->>A: all checks pass
    A-->>O: schedule + directives + checks
```

## Directives and guardrails

| Directive | Effect on the optimizer |
|---|---|
| `solar_reduction` | Usable solar ≤ factor × forecast for the hours |
| `minimum_battery_reserve` | Battery energy ≥ reserve for the hours (percentages converted to kWh) |
| `no_charge_window` | Charging = 0 for the hours |
| `no_discharge_window` | Discharging = 0 for the hours |
| `max_grid_window` | Grid import ≤ cap for the hours |
| `no_op` | No effect: irrelevant notes, other days, or anything the model could not interpret |

Guardrails expand windows (including ones that cross midnight) into hours 0–23, clamp values into physical ranges, check note order and reject unsupported types. Overlapping solar reductions take the more restrictive factor; overlapping reserves and caps take the strictest limit.

## Optimization model

Minimise the day's grid cost, Σ tariff<sub>h</sub> × grid<sub>h</sub>, over hours 0–23:

| # | Constraint |
|---|---|
| 1 | Demand balance: grid + solar + discharge − charge = demand, every hour |
| 2 | Solar: used solar ≤ forecast × factor |
| 3 | Battery continuity: energy<sub>h</sub> = energy<sub>h−1</sub> + charge − discharge |
| 4 | Battery bounds: max(minimum, reserve) ≤ energy ≤ capacity |
| 5 | C-rates: charge ≤ max charge, discharge ≤ max discharge |
| 6 | End of day: final energy = initial energy |
| 7 | Grid caps where a directive sets one |

Solved with `scipy.optimize.linprog(method="highs")`; each hour is then collapsed to one battery state (charge, discharge or idle).

## Results

| Check | Command | Result |
|---|---|---|
| Offline tests (12 Dec 2026) | `pytest -q` | 99 passed, including 1,000 random fuzz scenarios |
| Public scenarios | `python scripts/run_public_cases.py --url …` | 10/10 passed, cost within 0.01 BDT |
| Paraphrase benchmark | `python scripts/run_eval.py` | 64/64 notes exact (applies, type, hours, values); median ~1.8 s, p95 ~2.8 s |
| Live readiness | `/health` after 17 minutes idle (keep-alive running) | 0.13 s |

The public-scenario and paraphrase results are the recorded runs from the original write-up.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add OPENAI_API_KEY or GROQ_API_KEY
uvicorn app.main:app --port 8000
pytest -q                     # offline: no network, no keys
```

API health at `http://localhost:8000/health`; the console is served at `/` once `frontend/dist` is built (`cd frontend && npm ci && npm run build`). Try the reference request:

```bash
curl -X POST http://localhost:8000/optimize-energy -H "Content-Type: application/json" -d @examples/sample-06.request.json
```

Or with Docker: `docker build -t gridwise . && docker run --rm -p 8000:8000 --env-file .env gridwise`.

## Deploy

| Part | Service | Notes |
|---|---|---|
| App | Render web service, Docker build of this repository | Health check `/health`; auto-deploys on push; binds `0.0.0.0:$PORT` |
| Image | GitHub Container Registry | Public image pinned by digest, as a fallback if the live URL is down |
| Keep-alive | cron-job.org | `GET /health` every 5 minutes, inside Render's 15-minute idle window |

The Dockerfile has two stages: Node 22 builds the console, then Python 3.12 runs FastAPI as a non-root user. Keys are Render environment variables, never in the repository or the image.

## Configuration

Settings come from `.env`; see `.env.example`.

| Var | Default | Meaning |
|---|---|---|
| `LLM_PROVIDER` | `openai` | Provider tried first; the other one (if its key is set) is the fallback |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | none, `gpt-4o-mini` | OpenAI |
| `GROQ_API_KEY`, `GROQ_MODELS` | none, `openai/gpt-oss-120b,openai/gpt-oss-20b,llama-3.3-70b-versatile` | Groq |
| `LLM_TIMEOUT_S`, `LLM_ATTEMPT_TIMEOUT_S`, `LLM_HEDGE_AFTER_S` | `20`, `12`, `2.5` | Overall deadline, per-attempt timeout, when to hedge to the second provider |
| `LLM_CACHE` | `1` | In-memory interpretation cache |
| `PORT` | `8000` | Listen port |
| `VITE_MOCK` (frontend) | `0` | `1` runs the console with fixture responses and no backend |

## Reliability

| Layer | What it does |
|---|---|
| Model | One overall 20 s deadline (judge limit 30 s); hedged second provider; LRU cache for repeated notes |
| Fallback | Any timeout, bad JSON or unexpected output turns that note into `no_op` with a clear explanation |
| Solver | Contradictory notes trigger a soft re-solve: directive limits become penalties, physical rules stay hard |
| Validation | Every plan is replayed against all rules before HTTP 200 |
| Errors | Bad input returns 400 with the exact field path; internal errors return a generic message |
| Tests | 99 offline tests, including 1,000 random scenarios from 0.001× to 1,000,000× magnitudes |

## Limitations

- Prices, loads and solar profiles are scenario inputs, not live campus meters.
- Extremely ambiguous phrasing may be classified as `no_op`.
- If every provider is unreachable, all notes become `no_op` and the plan uses only the physical constraints.
- The interpretation cache is per process and is not shared across replicas.

## Security and privacy

- API keys, system prompts and credentials never appear in error payloads, logs or the client bundle.
- Keys live in `.env` locally and in Render's environment in production; `.env` is git- and docker-ignored.
- Only the operator notes are sent to the model; scenario numbers stay in the solver.
- The container runs as a non-root user.

## Credits

- Built for the BUP CSE Fest 2026 Software & AI Hackathon. Upstream repository: [fairuz-anadi/gridWise](https://github.com/fairuz-anadi/gridWise).
- Open-source packages: FastAPI, Pydantic, Uvicorn, SciPy (HiGHS), React, Recharts, Vite, pytest.
- Original full write-up: [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md).
- License: none yet; see the upstream repository.

## Team

| Name | Role | GitHub |
|---|---|---|
| Fairuz Anadi | API, LP optimizer, deployment | [@fairuz-anadi](https://github.com/fairuz-anadi) |
| Tanmoy Chowdhury Turjo | LLM interpretation, prompts, guardrails | [@Turjo101365](https://github.com/Turjo101365) |
| Samprity Haque | Operator console, UI/UX, documentation | — |

---

<p align="center"><sub>Part of <a href="https://github.com/Turjo101365">Tanmoy Chowdhury Turjo</a>’s portfolio · <a href="https://turjo-portfolio.onrender.com">turjo-portfolio.onrender.com</a></sub></p>
