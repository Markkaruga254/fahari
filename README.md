# Fahari — People's Priorities

**AI-assisted, community-led constituency development planning.**

Fahari gives residents a practical way to report local development needs and gives planners a transparent way to understand those reports. Residents can submit reports through an Africa's Talking-compatible USSD flow. The backend validates and stores submissions, applies deterministic English/Swahili keyword enrichment, and calculates explainable ward-level priorities. A Next.js site introduces the project and provides a read-only planner dashboard.

> **People provide the signal. Software organises it. People make the decisions.**

- **Repository:** [Markkaruga254/fahari](https://github.com/Markkaruga254/fahari)
- **Live landing page/dashboard:** [fahari-dashboard.onrender.com](https://fahari-dashboard.onrender.com)
- **Planner dashboard:** [Open dashboard](https://fahari-dashboard.onrender.com/dashboard)
- **Backend API:** [peoples-priorities-api-gsvz.onrender.com](https://peoples-priorities-api-gsvz.onrender.com)

> **Data integrity:** All seeded constituency and ward records are synthetic demonstration data. They do not represent real residents, verified complaints, government plans, or measured development outcomes. The dashboard identifies synthetic records.

## The problem

Development planning can be disconnected from residents' day-to-day experiences. At the same time, digital participation can exclude people without smartphones, reliable mobile data, or the confidence to use a web application.

Fahari explores an inclusive intake and decision-support workflow: accept reports through basic mobile channels, structure the information, reduce duplicate influence, compare needs using a documented scoring model, and show planners the evidence behind each ranking.

Fahari is a prototype decision-support system—not an automated budgeting or project-allocation authority.

## How it works

1. **Resident intake:** A resident starts a USSD session, enters a ward, selects a category, describes the need, and confirms.
2. **Validation and persistence:** FastAPI validates the callback and input, normalises the phone number, derives a peppered hash, checks for a recent duplicate, and stores the report in PostgreSQL.
3. **Enrichment:** A deterministic keyword extractor checks English and Swahili terms and records matched keywords plus an optional suggested category.
4. **Prioritisation:** The scoring service groups records by ward/category and calculates four explainable components.
5. **Planner dashboard:** Next.js displays ranked priorities, filters, counts, and score evidence through a server-side API proxy.

Current USSD categories: Water, Roads, Health, Education, and Other.

## What is implemented today

| Capability | Status |
|---|---|
| USSD report flow, validation, re-prompts and cancellation | Implemented and tested |
| PostgreSQL persistence and SQLAlchemy models | Implemented and tested |
| Normalised, peppered phone hashing | Implemented and tested |
| USSD callback replay protection | Implemented and tested |
| English/Swahili deterministic keyword enrichment | Implemented and tested |
| Explainable priority scoring | Implemented and tested |
| API-key-protected priorities endpoint | Implemented and tested |
| Next.js landing page and read-only dashboard | Deployed |
| Outbound SMS confirmation adapter | Implemented; fake notifier tested; disabled by default |
| Inbound SMS callback | Implemented and tested as receipt-only; not wired to live AT callback |
| Voice callback | Basic IVR/DTMF scaffold; does not create reports |
| Speech-to-text, voice-to-report, LLM enrichment, semantic clustering | Not implemented |
| Resident report tracking, project/budget tracking, ward map | Not implemented |

**Honest product boundary:** Some landing-page illustrations describe the intended future workflow. Visual stages such as urgency scoring, semantic AI classification, merging many reports into clusters, and project dispatch are not implemented backend capabilities.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic Settings |
| Persistence | PostgreSQL, SQLAlchemy 2, Psycopg 3 |
| Channels | Africa's Talking-compatible USSD, SMS and voice callbacks |
| Enrichment | Python deterministic keyword extractor |
| Frontend | Next.js 15, React 19, TypeScript |
| UI | Tailwind CSS 3, Lucide React |
| Tests | Pytest, HTTPX, SQLite fixtures, PostgreSQL integration tests, Node test runner |
| Delivery | GitHub Actions, Docker, Docker Compose, Render |

## Priority-scoring model

Each ranked item is one **ward/category pair**. Components are normalised to [0, 1]:

| Component | Weight | Meaning |
|---|---:|---|
| Voice | 35% | Distinct residents reporting the need, with diminishing returns |
| Ward share | 30% | Share of distinct reporters in that ward who raised the category |
| Persistence | 20% | Distinct reporting days, with diminishing returns |
| Spread | 15% | Proportion of represented wards reporting the category |

`score = 100 × (0.35 × voice + 0.30 × ward_share + 0.20 × persistence + 0.15 × spread)`

The API returns the component values, weights, parameters, and supporting counts. Repeated submissions by the same reporter do not increase the distinct-reporter count for a ward/category pair.

This is a transparent heuristic, not a statistical estimate of population-wide need. Phone hashes are not verified identities, ward labels are free text, and the spread denominator includes wards represented in the reporting window. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#priority-scoring).

## Architecture at a glance

```mermaid
flowchart TD
  R[Resident on mobile phone] --> AT[Africa's Talking gateway]
  AT -->|USSD callback| API[FastAPI backend]
  AT -->|SMS callback - receipt only| API
  AT -->|Voice callback - basic IVR| API
  API --> DB[(PostgreSQL)]
  API --> ENR[Keyword enrichment]
  ENR --> DB
  DB --> SCORE[Priority scoring]
  SCORE --> P[Protected GET /priorities]
  DASH[Next.js dashboard] --> PROXY[Server-side API proxy]
  PROXY -->|X-API-Key| P
```

The frontend and backend are independently deployed Render services. The Next.js proxy keeps the shared dashboard key on the server; it must never be exposed through a `NEXT_PUBLIC_` variable.

## Repository map

```text
backend/
  app/
    ai/          deterministic keyword extraction
    api/         health/readiness and priorities endpoints
    channels/    USSD, SMS and voice callbacks
    db/          SQLAlchemy models and sessions
    notify/      notifier interface and SMS adapters
    services/    enrichment, confirmation, seed data and scoring
    stt/         reserved for future speech-to-text work
  tests/         backend unit and integration tests
frontend/
  app/           Next.js routes and server-side API proxy
  components/
    dashboard/   planner dashboard
    landing/     landing-page sections
  hooks/         UI interaction hooks
  lib/           API client, configuration, translations and journey data
  tests/         frontend tests
docs/            architecture, API, development, demo and deployment guides
scripts/         local demo and smoke-test scripts
docker-compose.yml
render.yaml
```

## Run locally

### Prerequisites

Git, Docker Engine and Docker Compose. For a host-run setup, use Python 3.12+, Node.js 22+, and PostgreSQL 16+.

### Start the complete stack

```bash
git clone https://github.com/Markkaruga254/fahari.git
cd fahari
cp .env.example .env
```

Set local values for `WEBHOOK_SECRET`, `PHONE_HASH_PEPPER`, and `DASHBOARD_API_KEY` in `.env`. Never reuse production secrets.

```bash
docker compose up -d --build
docker compose exec api python -m app.services.demo_seed --reset
```

- API: `http://localhost:8000`
- Health: `http://localhost:8000/health`
- Readiness: `http://localhost:8000/ready`
- Landing page/dashboard: `http://localhost:3000`

Run the local simulated USSD flow:

```bash
./scripts/demo_ussd.sh
```

Or start and seed the stack with `./scripts/demo_stack.sh`. The scripts simulate provider callback requests locally; they do not verify a live telecom integration.

Stop services with `docker compose down`. To remove the local database volume as well, use `docker compose down -v`.

## Tests and quality checks

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

Frontend:

```bash
cd frontend
npm install
npm test
npm run typecheck
npm run lint
npm run build
```

GitHub Actions runs backend tests against PostgreSQL and frontend tests/build/typechecking. The repository currently has no committed `frontend/package-lock.json`; use `npm install`, not `npm ci`.

## API overview

| Method | Route | Purpose |
|---|---|---|
| GET | `/health` | Process health |
| GET | `/ready` | Database readiness |
| POST | `/ussd/{secret}` | USSD callback |
| POST | `/sms/{secret}` | Inbound SMS receipt callback |
| POST | `/voice/{secret}` | Basic voice/DTMF callback |
| GET | `/priorities` | Ranked ward/category priorities; requires `X-API-Key` |

Full request/response documentation: [docs/API.md](docs/API.md).

## Privacy and security

- Callback routes validate secret path tokens using constant-time comparison.
- Production-like configuration fails fast for missing/weak required secrets and unsafe demo settings.
- Phone numbers are normalised and pepper-hashed before storage; raw numbers are not stored in submissions.
- The priorities API returns aggregates, not phone hashes or report descriptions.
- The frontend calls the backend through a server-side proxy.
- Inputs and query parameters are bounded; SQL access uses SQLAlchemy.
- Synthetic records are tagged and surfaced in API/dashboard metadata.

The current dashboard is still a controlled-demo/internal interface: it uses one shared API key and has no planner accounts, roles, or audit trail. These safeguards do not by themselves make the prototype ready for unrestricted public deployment.

## Deployment

Frontend and backend are separate Render services, auto-deploying from `main`.

- Frontend: [fahari-dashboard.onrender.com](https://fahari-dashboard.onrender.com)
- Backend: [peoples-priorities-api-gsvz.onrender.com](https://peoples-priorities-api-gsvz.onrender.com)

See [docs/DEPLOY.md](docs/DEPLOY.md) before changing service configuration. Keep secrets in environment settings and never commit them.

## Documentation

- [Architecture and data flow](docs/ARCHITECTURE.md)
- [API reference](docs/API.md)
- [Developer setup and contribution guide](docs/DEVELOPMENT.md)
- [Five-minute demo walkthrough](docs/DEMO.md)
- [Production deployment notes](docs/DEPLOY.md)

## Roadmap

The next meaningful engineering steps include canonical ward identifiers, schema migrations, planner authentication and audit trails, provider-verified end-to-end channel tests, speech-to-text, evaluated multilingual classification, traceable report clustering, ward mapping, project/budget tracking, data-retention controls, monitoring, backups, and incident procedures.

Priorities should remain advisory. Human review, explainability, and the ability to correct or challenge data are core requirements.

## Contributing

Open an issue for substantial changes, keep pull requests focused, add tests, and update documentation when API/data contracts change. Never commit secrets or real resident personal data. Clearly label functionality as implemented, simulated, or planned. See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## License

No license file is currently present. Until one is added, assume the repository is not explicitly licensed for reuse.
