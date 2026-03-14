# PaySentinel AI

**Autonomous Merchant Payment Intelligence Agent**

> "Agent detected CARD failure at 42%. Rerouted to UPI. ₹1,24,500 revenue protected in 58 seconds."

---

## What It Does

PaySentinel monitors live Pine Labs payment streams, detects rail failures within 2 seconds, and autonomously reroutes transactions to the healthiest available rail — without any merchant intervention.

| Without PaySentinel | With PaySentinel |
|---|---|
| Failure detected after 3–5 min | Failure detected in < 2 seconds |
| Manual ops team scrambles | AI agent reasons and reroutes autonomously |
| Customer sees error, abandons cart | Transaction completes silently |
| ₹80L+ daily revenue at risk | ₹1.2L+/min revenue protected per incident |
| No audit trail | Full decision log with LLM reasoning |

---

## Project Status

### Done

| File | What it does |
|---|---|
| `backend/main.py` | FastAPI app — WebSocket hub, scheduler, recovery loop, all REST endpoints |
| `backend/database.py` | Supabase (PostgreSQL) connection via SQLAlchemy |
| `backend/models.py` | ORM models: `payment_events`, `rail_metrics`, `agent_decisions` |
| `backend/webhook_listener.py` | HMAC-SHA256 validated Pine Labs webhook ingestion |
| `backend/monitoring_agent.py` | Rolling failure metrics per rail (APScheduler, every 3s) + anomaly detector |
| `backend/recovery_agent.py` | AWS Bedrock / Claude 3 Sonnet AI agent + rule-based fallback |
| `backend/routing_controller.py` | Pine Labs `POST /api/v1/orders` with preferred rail injection |
| `backend/circuit_breaker.py` | Max 3 reroutes per 10-minute rolling window |
| `backend/simulator.py` | 2 tx/sec realistic event generator with failure injection at T+45s |
| `db/schema.sql` | Supabase SQL — 3 tables + seed data |
| `dashboard/src/App.jsx` | React 18 app — WebSocket client, demo controls, 3-panel grid |
| `dashboard/src/components/TransactionStream.jsx` | Live scrolling event feed |
| `dashboard/src/components/RailHealth.jsx` | Failure rate gauges + Recharts bar chart |
| `dashboard/src/components/AgentReasoning.jsx` | AI decision display + live revenue counter |
| `docker/docker-compose.yml` | One-command startup (backend + dashboard) |
| `test_pinelabs_auth.py` | Standalone UAT credential tester — run this tonight |

### Still To Do Before Demo

- [ ] Create Supabase project and paste `DATABASE_URL` into `.env`
- [ ] Get Pine Labs UAT `client_id` + `client_secret` → paste into `.env`
- [ ] Run `python test_pinelabs_auth.py` to verify credentials
- [ ] Set up AWS Bedrock access (or it falls back to rule-based scoring automatically)
- [ ] Run the DB schema in Supabase SQL Editor (`db/schema.sql`)
- [ ] `npm install` in `dashboard/`
- [ ] Start backend + simulator, open dashboard, rehearse demo scenario

---

## Architecture

```
Pine Labs Webhooks
       ↓  HMAC-SHA256
  Webhook Listener  (FastAPI)
       ↓  persist
   Supabase (PostgreSQL)
       ↓  read every 3s
  Metrics Engine  (APScheduler)
       ↓  failure_rate > 25%
 Anomaly Detector
       ↓  structured context
 AI Recovery Agent  (AWS Bedrock / Claude 3 Sonnet)
       ↓  route_to + confidence
Routing Controller  (Pine Labs /api/v1/orders)
       ↓  outcome
  Decision Logger  (Supabase)
       ↓  WebSocket push
 Merchant Dashboard  (React 18)
```

---

## Setup

### 1. Supabase

1. Go to [supabase.com](https://supabase.com) → New project
2. Dashboard → SQL Editor → paste contents of `db/schema.sql` → Run
3. Dashboard → Project Settings → Database → Connection string → URI (Session mode, port 5432)
4. Copy the URI into `.env` as `DATABASE_URL`

### 2. Environment

```bash
cp .env.example .env
# Fill in: PINELABS_CLIENT_ID, PINELABS_CLIENT_SECRET, DATABASE_URL, AWS keys
```

### 3. Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### 4. Simulator (separate terminal)

```bash
cd backend
python simulator.py
# Emits 2 tx/sec. CARD spikes to 42% at T+45s automatically.
```

### 5. Dashboard

```bash
cd dashboard
npm install
npm start
# Opens at http://localhost:3000
```

### 6. Verify Pine Labs credentials (do this tonight)

```bash
python test_pinelabs_auth.py
```

### 7. Docker (alternative to steps 3–5)

```bash
cp .env.example .env   # fill in values first
docker-compose -f docker/docker-compose.yml up --build
```

---

## Key API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | DB status, circuit breaker state, live metrics |
| `GET` | `/api/metrics` | Current rail failure rates |
| `GET` | `/api/transactions` | Last 50 payment events |
| `GET` | `/api/decisions` | Last 20 agent decisions |
| `POST` | `/webhook/pinelabs` | Pine Labs webhook receiver |
| `POST` | `/api/simulate/inject-failure?rail=CARD&rate=0.42` | Spike a rail's failure (demo button) |
| `POST` | `/api/simulate/reset-failure?rail=CARD` | Restore baseline |
| `WS` | `/ws` | Real-time push to dashboard |

---

## Demo Script (The Winning Moment)

```
T+0s    Simulator starts — all rails healthy, transactions flowing
T+45s   CARD failure spikes to 42%
T+47s   Anomaly detected — AI agent fires
T+50s   Bedrock returns: { "route_to": "UPI", "confidence": 0.91 }
T+51s   Pine Labs order created with preferred_rail = UPI
T+52s   Dashboard: Panel 3 shows reasoning, revenue counter starts
T+110s  Revenue Protected: ₹1,24,500
```

---

## Revenue Protected Formula

```
revenue_at_risk  = failure_rate × txn_rate × avg_order_value × 60s
                 = 0.42 × 2 tx/s × ₹2,500 × 60
                 = ₹1,26,000 / min

revenue_protected accumulates every second after rerouting fires
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, FastAPI, SQLAlchemy, APScheduler |
| Database | Supabase (PostgreSQL 15) |
| AI | AWS Bedrock — Claude 3 Sonnet |
| Payment | Pine Labs UAT API |
| Dashboard | React 18, Recharts, WebSocket |
| Infra | Docker, docker-compose |
