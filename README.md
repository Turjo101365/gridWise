<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/brand/banner-dark.svg">
  <img alt="GridWise: Plain-English directives, provably optimal schedules." src="docs/brand/banner-light.svg" width="100%">
</picture>

**Smart campus microgrid scheduling, built for the BUP CSE Fest 2026 Software & AI Hackathon.** An LLM turns an operator’s plain-English instructions into structured overrides, deterministic guardrails validate them, and an exact linear program (SciPy HiGHS) produces the cheapest safe 24-hour plan for solar, battery and grid.

![BUP CSE Fest 2026: Finalist](https://img.shields.io/badge/BUP%20CSE%20Fest%202026-Finalist-F59E0B) ![Python: 3.12](https://img.shields.io/badge/Python-3.12-1F1214?logo=python) ![FastAPI: API](https://img.shields.io/badge/FastAPI-API-1F1214?logo=fastapi) ![SciPy: HiGHS LP](https://img.shields.io/badge/SciPy-HiGHS%20LP-1F1214?logo=scipy)

|  |  |
| --- | --- |
| **Live console** | <https://gridwise-hampton.onrender.com> |
| **Upstream** | [fairuz-anadi/gridWise](https://github.com/fairuz-anadi/gridWise) |
| **Repository** | https://github.com/Turjo101365/gridwise |

<p align="center">
  <img src="docs/screens/overview.webp" width="1200" alt="GridWise console: battery, expected demand, plan status and today’s energy chart">
</p>

**Contents:** [In 30 seconds](#in-30-seconds) · [How it works](#how-it-works) · [What's inside](#whats-inside) · [Screenshots](#screenshots) · [Tech stack](#tech-stack) · [Quick start](#quick-start) · [Project structure](#project-structure) · [Limitations](#limitations) · [Team](#team) · [Full documentation](docs/DOCUMENTATION.md)

## In 30 seconds

- **The problem.** Energy directives come in words (“keep the library cool, the panels are dusty”); optimizers need numbers.
- **What we built.** A FastAPI service and React operator console that bridge the two.
- **How we use AI.** The LLM only interprets language. Guardrails check every override, and the LP — not the model — computes the schedule.
- **Where it stands.** Live; finalist at BUP CSE Fest 2026.

## How it works

```mermaid
flowchart LR
  O["Operator directive<br/>plain English"] --> L["LLM interpreter<br/>OpenAI / Groq"]
  L --> G["Deterministic guardrails"]
  G --> P["Linear program<br/>SciPy HiGHS"]
  P --> S["24-hour schedule<br/>solar · battery · grid"]
```

## What's inside

| For | What they get |
| --- | --- |
| Operators | A console to type plain-English notes (“keep 40 % battery overnight”), see the interpreted directives and the 24-hour plan on a chart |
| Judges / integrators | One JSON API, `POST /optimize-energy`, returning a schedule plus every rule check from an independent replay validator |
| Engineers | Guardrails that turn bad model output into a visible `no_op`, a soft re-solve for contradictory notes, and paraphrase / latency benchmarks |

## Screenshots

Every page, one picture each. Captured from the live site.

<table>
<tr><td width="50%" valign="top"><img src="docs/screens/pages/overview.webp" alt="Overview"><br><sub><b>Overview</b></sub></td><td width="50%" valign="top"><img src="docs/screens/pages/scenario.webp" alt="Scenario"><br><sub><b>Scenario</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="docs/screens/pages/schedule.webp" alt="Generated 24-hour schedule"><br><sub><b>Generated 24-hour schedule</b></sub></td></tr>
</table>

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic, Uvicorn |
| Optimisation | Linear program solved by HiGHS (`scipy.optimize.linprog`), 96 variables, soft re-solve on infeasibility |
| LLM | OpenAI gpt-4o-mini, with Groq as hedge and fallback; structured JSON output |
| Frontend | React 19, TypeScript, Recharts, Vite |
| Hosting | Docker on Render (health check `/health`), public image on GitHub Container Registry |

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add OPENAI_API_KEY or GROQ_API_KEY
uvicorn app.main:app --port 8000
```

API health: `http://localhost:8000/health`; console at `/` once `frontend/dist` is built. Or with Docker: `docker build -t gridwise . && docker run --rm -p 8000:8000 --env-file .env gridwise`. Tests: `pytest`.

## Project structure

```text
app/
├── main.py          FastAPI app, routes, static console
├── schemas.py       request / response / directive contracts
├── directives.py    guardrails and normalisation
├── optimizer.py     HiGHS linear program
├── validator.py     independent replay validator
└── llm/             interpreter: prompts, JSON schema, OpenAI / Groq client
frontend/            React operator console
examples/            public reference requests and expected schedules
scripts/             evaluation and public-case runners
tests/               pytest suite: API, guardrails, optimizer, validator
```

## Limitations

- Prices, loads and solar profiles are scenario inputs, not live campus meters.

## Team

| Name | Role | GitHub |
| --- | --- | --- |
| Fairuz Anadi | API, LP optimizer, deployment | [@fairuz-anadi](https://github.com/fairuz-anadi) |
| Tanmoy Chowdhury Turjo | LLM interpretation, prompts, guardrails | [@Turjo101365](https://github.com/Turjo101365) |
| Samprity Haque | Operator console, UI/UX, documentation | — |

## Licence

No licence file has been added yet; all rights reserved by the authors until one is.

## Acknowledgements

Built for the BUP CSE Fest 2026 Software & AI Hackathon. Upstream repository: [fairuz-anadi/gridWise](https://github.com/fairuz-anadi/gridWise).

---

<p align="center"><sub>Part of <a href="https://github.com/Turjo101365">Tanmoy Chowdhury Turjo</a>’s portfolio · <a href="https://turjo-portfolio.onrender.com">turjo-portfolio.onrender.com</a></sub></p>
