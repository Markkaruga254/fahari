# API reference

This document describes the routes registered by the current FastAPI application.

**Production API:** `https://peoples-priorities-api-gsvz.onrender.com`

**Local API:** `http://localhost:8000`

Interactive OpenAPI documentation is available at `/docs` when enabled by the deployment.

## Authentication

- Callback routes use a secret path segment: `/{channel}/{WEBHOOK_SECRET}`.
- The priorities endpoint requires the `X-API-Key` header.
- Health and readiness endpoints are public.
- Never include real secret values in documentation, logs, screenshots, or issues.

## GET /health

Process health check.

```json
{"status":"ok"}
```

This does not prove PostgreSQL is reachable.

## GET /ready

Database readiness check.

```json
{"status":"ready","db":"up"}
```

Returns 503 if the database cannot be reached.

## POST /ussd/{secret}

Africa's Talking-compatible, form-encoded USSD callback.

| Field | Required | Maximum | Meaning |
|---|---|---:|---|
| `sessionId` | No | 128 | Provider session ID |
| `serviceCode` | No | 32 | Dialled service code |
| `phoneNumber` | No | 32 | Caller number; hashed after report completion |
| `text` | No | 200 | Asterisk-delimited response chain |
| `networkCode` | No | 32 | Network identifier |

The route returns plain text:
- `CON ...` keeps the session open.
- `END ...` closes the session.

### Session flow

1. Empty `text`: welcome menu.
2. `1`: report a need; `2`: placeholder message that community priorities will be available soon.
3. Enter ward.
4. Select category: 1 water, 2 roads, 3 health, 4 education, 5 other.
5. Enter a description of at least three characters.
6. Confirm with 1 or cancel with 2.

The provider resends the entire response chain on each callback, so the parser replays it from the beginning. Invalid category or short description inputs are re-prompted without advancing.

### Local example

```bash
curl -X POST "http://localhost:8000/ussd/$WEBHOOK_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "sessionId=demo-session" \
  --data-urlencode "serviceCode=*384*XXXX#" \
  --data-urlencode "phoneNumber=0712345678" \
  --data-urlencode "text=1*Kongowea*1*The borehole has been dry for two weeks*1"
```

A completed submission is persisted after confirmation and replay checks.

Wrong/missing configured secret returns 404. Oversized fields are rejected by request validation. Missing phone-hash configuration prevents completed submissions from being accepted.

## POST /sms/{secret}

Inbound SMS callback accepting Africa's Talking-style fields:

| Form field | Description |
|---|---|
| `from` | Sender number |
| `text` | Message body |
| `id` | Provider message ID |
| `date` | Provider timestamp (accepted; server clock is authoritative) |

This endpoint records an idempotent **receipt only**. A free-text SMS does not reliably contain a ward and structured category, so it is not converted into a development submission.

The sender is normalised and pepper-hashed; the body is represented by a SHA-256 digest. Raw sender and message body are not stored. Provider IDs are unique when supplied. Without an ID, a ten-minute sender-hash/body-digest replay window is used.

The endpoint returns an empty plain-text response. Missing sender, empty text, and unprocessable sender values are ignored. Wrong secret returns 404.

The route is implemented and tested but is not currently wired to the live Africa's Talking callback configuration.

## POST /voice/{secret}

Basic voice/DTMF callback returning XML. It can play a welcome/menu and acknowledge keypad digits. If `PUBLIC_BASE_URL` is configured, the response includes a `GetDigits` callback URL.

This is an IVR scaffold. It does **not** create submissions, collect a complete ward/category/description record, or run speech-to-text. Wrong secret returns 404.

## GET /priorities

Returns ranked ward/category pairs for a reporting window.

**Required header**

```http
X-API-Key: <DASHBOARD_API_KEY>
```

| Query | Default | Bounds | Meaning |
|---|---:|---:|---|
| `days` | 90 | 1–365 | Trailing reporting window |
| `ward` | none | 120 chars | Optional case-insensitive ward filter |
| `limit` | 50 | 1–100 | Maximum ranked items |

Ranks are computed before applying the optional ward filter; filtered results retain constituency-wide rank values.

### Example request

```bash
curl "http://localhost:8000/priorities?days=90&ward=Kongowea&limit=50" \
  -H "X-API-Key: $DASHBOARD_API_KEY"
```

### Response shape

```json
{
  "generated_at": "2026-11-29T00:00:00+00:00",
  "window_days": 90,
  "reports_considered": 120,
  "synthetic_reports": 120,
  "contains_synthetic_data": true,
  "method": {
    "weights": {
      "voice": 0.35,
      "ward_share": 0.3,
      "persistence": 0.2,
      "spread": 0.15
    },
    "voice_half_credit": 3.0,
    "persistence_half_credit": 2.0,
    "share_smoothing": 2.0
  },
  "items": [
    {
      "rank": 1,
      "ward": "Kongowea",
      "category": "water",
      "score": 68.4,
      "reporters": 12,
      "reports": 15,
      "active_days": 5,
      "ward_reporters": 20,
      "wards_with_category": 4,
      "total_wards": 6,
      "components": {
        "voice": 0.8,
        "ward_share": 0.545,
        "persistence": 0.714,
        "spread": 0.667
      }
    }
  ]
}
```

The values above illustrate the response schema; they are not a claim about current production records. The endpoint returns aggregate counts and score evidence, not phone hashes or descriptions.

| Status | Meaning |
|---|---|
| 200 | Priorities returned |
| 401 | Missing or invalid API key |
| 422 | Query validation failed |
| 503 | Dashboard API key is not configured |

## Frontend proxy: GET /api/priorities

The Next.js application exposes a same-origin route. The browser calls this route; the server reads `BACKEND_URL` and `DASHBOARD_API_KEY`, forwards supported filters, and authenticates to the backend.

The proxy fixes `limit=50`, forwards `days` and `ward`, and returns an `{ ok, data }` or `{ ok, message }` envelope. The backend key is not exposed to browser code.

## Integration notes

- Use HTTPS for externally reachable callback URLs.
- Configure callback paths and secret values consistently in provider settings and backend environment.
- A passing local unit test does not prove that a provider integration is live.
- Use sandbox/controlled test numbers before enabling outbound SMS.
- Treat provider delivery as retryable; callbacks should remain idempotent.
- Keep provider credentials and dashboard keys in server environment variables.
