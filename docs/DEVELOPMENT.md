# Developer guide

A practical guide to setting up Fahari, locating the relevant code, and contributing safely.

## Prerequisites

- Git
- Python 3.12+
- Node.js 22
- Docker Engine and Docker Compose plugin
- PostgreSQL 16+ when running the backend outside Docker

## First-time setup

```bash
git clone https://github.com/Markkaruga254/fahari.git
cd fahari
cp .env.example .env
```

Set local values for `WEBHOOK_SECRET`, `PHONE_HASH_PEPPER`, and `DASHBOARD_API_KEY`. Do not reuse production credentials.

## Recommended: Docker Compose

```bash
docker compose up -d --build
docker compose exec api python -m app.services.demo_seed --reset
```

- API: `http://localhost:8000`
- Dashboard: `http://localhost:3000`
- Health: `http://localhost:8000/health`
- Readiness: `http://localhost:8000/ready`

The Compose stack starts PostgreSQL and wires the API and frontend to it.

## Run services separately

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL=postgresql+psycopg://pp:pp@localhost:5432/pp
export WEBHOOK_SECRET=local-webhook-secret
export PHONE_HASH_PEPPER=local-phone-pepper
export DASHBOARD_API_KEY=local-dashboard-key
export AUTO_CREATE_DB=true
uvicorn app.main:app --reload
```

Create the local PostgreSQL database before starting the API.

### Frontend

In another terminal:

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Set `BACKEND_URL=http://localhost:8000` and the same `DASHBOARD_API_KEY` as the backend.

## Tests and checks

Backend:

```bash
cd backend
pytest -q
```

Frontend:

```bash
cd frontend
npm test
npm run typecheck
npm run lint
npm run build
```

GitHub Actions runs backend tests with PostgreSQL and frontend tests/build/typechecking. The repository currently has no committed frontend package lockfile, so use `npm install`, not `npm ci`.

## Where to make changes

| Concern | Primary location |
|---|---|
| USSD prompts/parser | `backend/app/channels/ussd_state.py` |
| USSD callback and replay guard | `backend/app/channels/ussd.py` |
| SMS receipt handling | `backend/app/channels/sms.py` |
| Voice XML/DTMF callback | `backend/app/channels/voice.py` |
| Phone normalisation and hashing | `backend/app/security.py` |
| Database schema | `backend/app/db/models.py` |
| Enrichment rules | `backend/app/ai/extractor.py` |
| Enrichment persistence | `backend/app/services/enrichment.py` |
| Priority algorithm | `backend/app/services/priority.py` |
| Priorities API/auth | `backend/app/api/priorities.py` |
| Dashboard API client/proxy | `frontend/lib/api.ts`, `frontend/app/api/priorities/route.ts` |
| Dashboard UI | `frontend/components/dashboard/DashboardLive.tsx` |
| Landing page | `frontend/components/landing/` |
| Local orchestration | `docker-compose.yml` |
| Render backend service | `render.yaml` |

## Engineering conventions

- Keep business logic testable outside HTTP handlers.
- Add regression tests for retries, malformed input, privacy, and scoring edge cases.
- Preserve the distinction between resident reports, enrichment suggestions, and aggregate priorities.
- Enrichment failures must not discard a successfully stored report.
- Never log raw phone numbers, resident text, or secret values.
- Never expose backend credentials with a `NEXT_PUBLIC_` variable.
- Keep synthetic data clearly identified in storage, API output, dashboard, and demos.
- Do not present illustrative landing-page content as live backend functionality.
- Update API and architecture docs when contracts, models, or scoring change.

## Pull request checklist

- [ ] Change is focused and its purpose is explained.
- [ ] Tests cover changed behaviour.
- [ ] Backend tests pass.
- [ ] Frontend tests, typecheck, lint, and build pass when applicable.
- [ ] No secrets or personal data are committed.
- [ ] New environment variables are documented.
- [ ] API/data-model changes are reflected in the docs.
- [ ] Demo claims distinguish implemented, simulated, and planned functionality.
