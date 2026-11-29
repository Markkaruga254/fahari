# Fahari architecture

This guide describes the current implementation, how data moves through it, and where the prototype stops.

## System boundaries

Fahari consists of two independently deployed applications:

- **Backend:** Python/FastAPI, PostgreSQL persistence, channel callbacks, enrichment, and priority calculation.
- **Frontend:** Next.js landing page and read-only planner dashboard.

Africa's Talking is the intended gateway for USSD, SMS, and voice callbacks. Callback handlers exist in the repository, but not every channel is enabled or verified against a live provider account.

```mermaid
flowchart LR
  R[Resident phone] --> AT[Africa's Talking]
  AT -->|USSD| API[FastAPI]
  AT -->|SMS receipt| API
  AT -->|Voice / DTMF| API
  API --> DB[(PostgreSQL)]
  API --> ENR[Keyword enrichment]
  ENR --> DB
  DB --> SCORE[Priority scoring]
  SCORE --> P[Protected priorities API]
  P --> PROXY[Next.js server proxy]
  PROXY --> UI[Planner dashboard]
```

## Backend lifecycle

The application is assembled in `backend/app/main.py`. Startup validates settings, optionally creates database tables, and registers health, USSD, SMS, voice, and priorities routers.

### USSD submission

1. Africa's Talking sends form-encoded data to `POST /ussd/{secret}`.
2. The handler validates the secret with constant-time comparison.
3. `ussd_state.parse_submission` replays the full asterisk-delimited input chain and returns the next `CON` prompt or terminal `END` response.
4. Invalid category choices and descriptions shorter than three characters are re-prompted without advancing the step.
5. A confirmed report is associated with a normalised, peppered phone hash.
6. A ten-minute replay check looks for the same reporter, ward, category, and description.
7. If it is not a replay, a `Submission` is committed.
8. Best-effort enrichment runs after commit. If a notifier is configured, a confirmation task can be queued.

The parser is intentionally separate from the HTTP handler so the session logic can be tested without a telecom provider.

### SMS callback

`POST /sms/{secret}` accepts provider-style `from`, `text`, `id`, and `date` fields. It stores an idempotent `SmsReceipt` containing a phone hash and body digest, not the raw sender or body.

This is receipt-only by design. A free-text SMS does not reliably provide a ward and category, so it is not fabricated into a structured development submission. Provider IDs are unique; if the ID is missing, the callback uses a ten-minute sender-hash/body-digest replay window.

The callback is implemented and tested, but is not currently wired to the live Africa's Talking callback configuration.

### Voice callback

`POST /voice/{secret}` returns XML for a basic welcome/menu and DTMF acknowledgement. It is an IVR scaffold only: it does not persist reports, collect a complete ward/category/description record, or run speech recognition. The `stt` package is an extension point, not a working transcription pipeline.

## Data model

SQLAlchemy models are in `backend/app/db/models.py`.

### `submissions`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `phone_hash` | Pepper-derived hash of normalised phone number |
| `ward` | Resident-supplied ward label |
| `category` | Selected need category |
| `description` | Resident-supplied description |
| `status` | Initial status, currently `received` |
| `created_at` | Database timestamp |

The model has no canonical ward ID, geospatial boundary, consent record, or complete moderation/audit history.

### `submission_enrichment`

One enrichment record per submission and extractor name, with an optional suggested category and matched keyword list. A uniqueness constraint prevents duplicate rows for the same submission/extractor pair.

### `sms_receipts`

Inbound SMS idempotency evidence: provider message ID (when present), phone hash, SHA-256 body digest, and receipt timestamp. Raw sender and message text are not persisted.

## Enrichment

The current extractor is `KeywordExtractor` in `backend/app/ai/extractor.py`. Despite the package name, this is deterministic rule-based text processing, not an LLM.

It tokenises lowercase alphabetic words, handles a simple trailing-`s` plural, and checks curated English/Swahili terms for water, roads, health, and education. It suggests a category only when one category has a unique highest keyword match. Ties and no-match cases produce no suggestion.

Enrichment is best-effort and happens after the original submission commits. A failure does not discard the report. Logs contain a submission UUID and exception type, not resident text.

The AI/Anthropic environment settings are not evidence of a live LLM workflow. Any future model integration should be isolated behind the extractor interface, validated, evaluated on representative multilingual data, and subject to human review.

## Priority scoring

Source: `backend/app/services/priority.py`. The service is a pure function with no database or network I/O. Its input rows contain ward, category, reporter token, and local reporting day. Its output is a ranked list of ward/category pairs.

Ward names are compared after whitespace normalisation and case folding. For each ward/category pair:

- (n): distinct reporter hashes for that pair.
- (d): distinct reporting days for that pair.
- (r_w): distinct reporters in the ward across categories.
- (W_c): represented wards reporting category (c).
- (W): total represented wards.

All components are in ([0,1]):

| Component | Equation | Weight |
|---|---|---:|
| Voice | (n/(n+3)) | 0.35 |
| Ward share | (n/(r_w+2)) | 0.30 |
| Persistence | (d/(d+2)) | 0.20 |
| Spread | (W_c/W) | 0.15 |

`score = 100 × (0.35 × voice + 0.30 × ward_share + 0.20 × persistence + 0.15 × spread)`

The response exposes the component values, weights, parameters, and supporting counts. Results sort by descending score with deterministic ward/category tie-breakers.

### Interpretation and caveats

- Repeated reports from one reporter do not increase distinct-reporter count for a ward/category pair, though raw report count remains visible.
- This is a heuristic decision-support score, not a population-wide statistical estimate or proof of need.
- The spread denominator includes only wards represented in the selected time window.
- Phone hashes are not verified identities. Shared phones, number changes, or multiple SIMs can affect distinct-reporter counts.
- Ward labels are free text; spelling variants may become separate wards.
- Ranks are computed before the optional ward filter, so filtered items retain constituency-wide ranks.
- Scores must be read alongside counts and data-quality checks.

## Priorities API and frontend trust boundary

`GET /priorities` requires `X-API-Key` and returns aggregate data, not phone hashes or descriptions.

The Next.js route `frontend/app/api/priorities/route.ts` reads `BACKEND_URL` and `DASHBOARD_API_KEY` from server environment variables, forwards allowed filters, adds the API key, and returns aggregate JSON. The key must never be put in a `NEXT_PUBLIC_*` variable.

This is a shared-key internal/demo pattern, not planner authentication. There are no individual accounts, roles, or audit records.

## Synthetic demo data

`backend/app/services/demo_seed.py` creates synthetic Mombasa-area submissions. Synthetic reporter hashes are tagged and detected by `backend/app/synthetic.py`. The API returns `synthetic_reports` and `contains_synthetic_data`; the dashboard displays the synthetic count.

Never mix fabricated examples into real-world impact claims.

## Operations

- Render hosts the frontend and API separately.
- The API is containerised with `backend/Dockerfile`.
- `render.yaml` defines the backend service; the frontend is configured separately.
- Docker Compose runs PostgreSQL, API, and frontend locally.
- `/health` checks process health; `/ready` checks database connectivity.
- GitHub Actions runs backend tests with PostgreSQL and frontend tests/build/typechecking.

`AUTO_CREATE_DB` can create tables at startup. A mature deployment should use explicit schema migrations.

## Design principles

1. Inclusive intake through channels that work on basic phones.
2. Data minimisation and avoidance of raw phone-number storage.
3. Replay resistance so telecom retries do not become extra voices.
4. Explainability through visible score components and weights.
5. Human accountability: rankings inform planning, they do not make allocation decisions.
6. Honest product boundaries between implemented, simulated, and planned features.

## Next architectural steps

Canonical ward IDs; schema migrations; planner authentication and audit trails; provider-verified end-to-end tests; voice capture and transcription; evaluated multilingual classification; traceable report clustering; ward mapping; project/budget tracking; retention controls; monitoring, backups, and incident procedures.
