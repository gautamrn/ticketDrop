# TicketDrop

Personal event discovery and audited Resident Advisor onsale alerts.

[![CI](https://github.com/gautamrn/ticketDrop/actions/workflows/ci.yml/badge.svg)](https://github.com/gautamrn/ticketDrop/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

## What it does

- Discovers upcoming events by metro, exact RA genre, and optional price.
- Watches explicit artist, venue, or event follows through one shared source poll.
- Emails only classified presale, ticketed, resale, or listed-price changes.
- Keeps a durable transition and delivery audit in Postgres.

Discovery stays in-app. Email begins only after an explicit follow or exact-name
match, so broad preferences cannot create an alert storm.

<p>
  <img src="./docs/screenshots/landing.png" alt="TicketDrop landing page" width="49%">
  <img src="./docs/screenshots/discovery.png" alt="TicketDrop discovery feed" width="49%">
</p>
<p>
  <img src="./docs/screenshots/dashboard.png" alt="TicketDrop personal dashboard" width="49%">
  <img src="./docs/screenshots/events.png" alt="TicketDrop live event catalogue" width="49%">
</p>

## Why it is technically interesting

```text
RA GraphQL → Go fingerprint/diff → Postgres outbox → Redis Stream
                    │                                   │
                    └──── durable snapshots             ▼
                                               Python worker → Resend
                                                      │
                                                      ▼
                                              Postgres audit ← Next.js
```

- First sight is a silent baseline, preventing cold-start false alerts.
- Polling scales with unique events, not subscriber count.
- A transactional outbox commits each classified change with its snapshot, so a
  crash around the Redis publish repeats a stable drop ID instead of losing it.
- Redis is at-least-once; database constraints and stable provider keys suppress
  duplicate drops and intentional duplicate emails.
- Duplicate suppression is strong; delivery completion is not yet guaranteed.
  See [Known limitations](#known-limitations).
- TicketDrop never enters queues, solves CAPTCHAs, or automates checkout.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for ownership and failure semantics,
and [the executed load test](./docs/load-test.md) for raw results.

## Run the real local product

Prerequisites: Docker Desktop and a Resend API key.

```powershell
Copy-Item .env.example .env
# Fill LOCAL_USER_EMAIL, RA_USER_AGENT, RESEND_API_KEY, and generated secrets.
docker compose -f docker-compose.local.yml up -d --build
```

Open [localhost:3000](http://localhost:3000). The computer and Docker must remain
running; the first observation establishes a baseline and sends no email.

For deterministic development and CI, use the mock source:

```powershell
docker compose -f docker-compose.verify.yml up --build `
  --abort-on-container-exit --exit-code-from verify
```

## Verify

```powershell
cd ingest-service; go test ./...
cd ..\agent-harness; .\.venv\Scripts\pytest.exe -q
cd ..\admin-panel; npm test; npm run lint; npm run typecheck; npm run build
```

The suites contain 98 automated tests: 65 Go cases (24 table-driven test
functions), 28 Python tests, and 5 Vitest tests. GitHub Actions runs all three
suites, lint and format checks, production image builds, and a Docker Compose
smoke test against a mock RA that verifies scout subscription, silent baseline,
and one idempotent delivery for one classified change. The smoke test uses the
log email adapter, not Resend.

## Known limitations

- A worker crash or unhandled error after taking `drop:claim:<drop_id>` leaves
  the claim held for 900 seconds. Reclaim keeps raising the delivery count, so
  the entry is dead-lettered as `FAILED` when the claim expires, and
  subscribers not yet emailed are skipped.
- A delivery that exhausts its three in-process attempts stays `failed`; no
  sweeper retries `notification_deliveries.next_attempt_at`.
- Enumeration reads only the first listings page (`RA_ENUMERATE_PAGE_SIZE`,
  default 100) per metro.
- RA 429 and 403 responses are counted in metrics but do not trigger backoff.
- The poll baseline lives only in Redis; losing it silently re-baselines.
- Removing an artist or venue preference does not deactivate subscriptions the
  scout already created from it.
- Detection is limited to event-level fields RA returns to signed-out clients;
  it cannot see inventory or individual ticket tiers.

## Repository

```text
ingest-service/   Go catalogue, polling, classification, outbox
agent-harness/    Python subscriptions, stream worker, email delivery
admin-panel/      Next.js discovery, account, alert, and operator UI
db/               Postgres contract and migrations
deploy/           Caddy, backups, and single-VPS operations
```

Production is intentionally a low-cost single-host topology, not high
availability. Review [deployment](./deploy/README.md) and
[security](./SECURITY.md) before exposing it publicly.
