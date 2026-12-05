# Analytics Engine

Real-time event analytics: an API takes in events, Kafka fans them out to three consumers, and a React dashboard shows totals, live rate, error rate and alerts as they happen.

![The dashboard with 664 test events: 31 unique users, 11 sessions, a live rate of 472 events a minute, a 12.8% error rate, event volume and top event types](docs/dashboard.png)

## What it does

- **Ingest:** `POST /api/v1/events` takes one event, `POST /api/v1/events/batch` up to 500. Each is validated with Joi, rate-limited through Redis, and published to the `raw-events` Kafka topic, keyed by tenant.
- **Process:** three consumer groups read every event independently:
  - **persistence** writes it to PostgreSQL (TimescaleDB image);
  - **analytics** updates Redis (a 5-minute live window, a total and a count per event type), then pushes the new numbers to the tenant's dashboard over Socket.IO, at most every 2 seconds;
  - **alerts** checks the tenant's alert rules, such as error rate above a threshold, and pushes `alert:triggered` when one fires.
- **Read:** `/api/v1/analytics` serves the summary, time series, raw events and live rate. `/api/v1/alerts/rules` manages alert rules.
- **Accounts:** register and log in with JWT access and refresh tokens. Roles are `admin`, `viewer` (the default) and `api_client`. Each user is their own tenant.
- **Operations:** `GET /health` checks Postgres, Redis and Kafka; `GET /metrics` exposes Prometheus metrics.

## Tech stack

| Part | Built with |
|---|---|
| Client | React 19, Vite 8, React Router 7, Recharts, Socket.IO client, Axios |
| API | Node.js 20, Express 4, Joi, JWT, bcrypt, Helmet, pino, prom-client |
| Streaming | Apache Kafka (KRaft mode) through KafkaJS |
| Storage | PostgreSQL 16 (TimescaleDB image), Redis 7 |
| Local infra | Docker Compose, Kafka UI |

## Architecture

```mermaid
flowchart LR
  C[React dashboard] -- REST --> API[Express API]
  API -- "publish, key = tenant" --> K[("Kafka: raw-events, 3 partitions")]
  K --> P[persistence consumer] --> PG[(PostgreSQL)]
  K --> A[analytics consumer] --> R[(Redis)]
  K --> L[alert consumer]
  A -- metrics:live --> WS[Socket.IO]
  L -- alert:triggered --> WS
  WS --> C
  API -- reads --> PG
  API -- reads --> R
```

Each consumer commits its Kafka offset by hand, only after its own write succeeds.

## Run it locally

You need Docker with Compose, and Node.js 20.19 or later for the client. These steps were run on 5 December 2026 with Docker Engine 29 and Node 20.20.

```bash
git clone https://github.com/yug0973/analytics-engine.git
cd analytics-engine

# 1. Postgres, Redis, Kafka (topics are created for you), Kafka UI and the API.
#    The API runs with hot reload, and migrations run when it starts.
docker compose up -d
curl http://localhost:3001/health
# {"status":"ok","postgres":"ok","redis":"ok","kafka":"ok"}

# 2. The dashboard
cd client
npm install
npm run dev        # http://localhost:5173
```

There is no demo account and no sign-up page. Create a user through the API; the password needs at least 8 characters, with an uppercase letter, a lowercase letter and a digit.

```bash
curl -X POST http://localhost:3001/api/v1/auth/register \
  -H "content-type: application/json" \
  -d '{"email":"you@example.com","password":"ChangeMe123","name":"You"}'
```

Sign in at http://localhost:5173 with that email and password. To see data, log in through the API and send events with the token it returns:

```bash
TOKEN=$(curl -s -X POST http://localhost:3001/api/v1/auth/login \
  -H "content-type: application/json" \
  -d '{"email":"you@example.com","password":"ChangeMe123"}' | sed -E 's/.*"token":"([^"]+)".*/\1/')

curl -X POST http://localhost:3001/api/v1/events/batch \
  -H "content-type: application/json" -H "authorization: Bearer $TOKEN" \
  -d '{"events":[{"eventType":"page_view","sessionId":"s1"},{"eventType":"click","sessionId":"s1"},{"eventType":"error","sessionId":"s2"}]}'
```

Event types are snake_case, and `error` events feed the error rate. Kafka UI is at http://localhost:8081.

## A hard problem: correct numbers when Kafka delivers twice

Kafka promises that every event arrives at least once, not exactly once. After a crash or a consumer-group rebalance, a consumer can be handed an event it has already processed. With three consumers writing to two stores, each write has to survive that.

- Offsets are committed by hand, after the write, so a crash before the write means the event is delivered again rather than lost.
- The Postgres insert ends in `ON CONFLICT (id, created_at) DO NOTHING`, so a second delivery of the same event adds no row.
- The live window is a Redis sorted set keyed by event id (`ZADD`), so a repeat cannot inflate the live rate.
- All Redis updates for one event go in one pipeline, so the window, total and type counts move together.
- Dashboard pushes are debounced to one every 2 seconds per tenant, so a burst of events does not flood the browser.

## Known limitations

Found by running and reading the code; not fixed yet.

- **Tenant isolation:** the analytics endpoints take `tenantId` from the query string and do not check it against the signed-in user. Anyone signed in who knows another user's id can read that user's analytics. It should come from the token, as the events and alerts routes already do.
- **JWT secret fallback:** if `JWT_SECRET` is unset, the server starts with a default secret that is in this repository. It should refuse to start instead.
- **Failed events are skipped:** when a write fails, that offset is not committed, but the next successful event commits past it, so the failed event is never retried.
- **Counters on redelivery:** the Redis total and per-type counts use `INCR` and `HINCRBY`, which count a redelivered event twice. Only the live window is safe.
- **Error Rate chart:** the chart plots event volume against the error threshold. The error-rate figure on the card is correct.
- `server/src/validators/events.validators.js` is unused: the routes validate with the schemas in `services/events.service.js`.
