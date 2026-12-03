# Celestial — Dynamic Tour Planning, Operations & Traveler Safety Suite

This workspace contains four related projects built around personalized dynamic tour planning, live itinerary operations, and offline traveler safety.

The first three repositories—**`gapfill`**, **`trip-planner`**, and **`location-recogniser`** ([`location-recogniser-future/`](./location-recogniser-future), `main` branch)—were built as focused standalone components, and **`toure`** is the unified production application created by combining their architectures, algorithms, data models, and UI/UX system.

```mermaid
flowchart LR
  G["gapfill (TourCraft)<br/>Group ML fit, disruption recovery,<br/>digital twin, HITL payments & UI system"] --> T["toure<br/>Unified Next.js + FastAPI/LangGraph<br/>+ MongoDB platform"]
  TP["trip-planner<br/>MongoDB + LangGraph pipeline,<br/>live POI retrieval, dwell & 2-opt routing"] --> T
  LR["location-recogniser-future<br/>Offline/weak-GPS landmark localization,<br/>Twilio ConversationRelay & safe-exit routing"] -. "Separate safety server &<br/>User.lastKnownLocation schema" .-> T
```

---

## How the Four Projects Fit Together

| Directory | Role | Primary Stack | Database | Status / Relationship |
|---|---|---|---|---|
| [`gapfill/`](./gapfill) | End-to-end traveler, operator, and vendor prototype (**TourCraft**) | FastAPI, SQLAlchemy, scikit-learn, React 19, Tailwind v4, MapLibre GL | SQLite (`tourcraft.db`) / PostgreSQL | Source of group-aware ML models, disruption adaptation, digital twin, HITL payment gate, QR tickets, and UI design system |
| [`trip-planner/`](./trip-planner) | Headless AI itinerary generator and conversational editor | FastAPI, LangGraph (Python), Motor, React, TypeScript, Vite, Leaflet | MongoDB | Source of live place retrieval (Google Places / Geoapify), hotel centroid selection, dwell/distance/2-opt routing, and card-level editing concepts |
| [`location-recogniser-future/`](./location-recogniser-future) | Offline / stale-GPS tourist safety helpline & landmark locator (`main` branch) | Next.js 16, Twilio ConversationRelay WS relay (`scripts/relay-server.js`), LangGraph.js, Groq, Google Maps JS API, Turf.js | JSON seed data (`data/`) & file-backed `.session-store.json` | Standalone safety server for signal-loss recovery; its `lastKnownLocation` context is modeled in `toure`'s MongoDB `User` schema |
| [`toure/`](./toure) | Unified traveler platform combining the components above | Next.js 16 (TypeScript), Tailwind v4, Mongoose, MapLibre GL, ImageKit + FastAPI/LangGraph `agent-service` | MongoDB (Mongoose) | Combines `gapfill`'s UX, ML, disruptions, digital twin, and payment gate with `trip-planner`'s live planning pipeline and `location-recogniser`'s safety hooks |

---

## 1. `gapfill/` — TourCraft (Dynamic Planning, Operations & HITL Booking Prototype)

Built for **PS-7: Personalized Dynamic Tour Planning & Tour Operations Platform**, `gapfill` covers the full tour lifecycle (`Discover → Personalize → Plan → Price → Book → Prepare → Operate → Assist → Adapt → Complete → Review`) across three surfaces:

* **Traveler App (`/` in `gapfill/frontend`)**:
  * **Discover & Personalize**: Interest-ranked destinations and experiences (`46` curated experiences + `16` imported from Kaggle's *Top Indian Places to Visit* dataset), group composition by individual members (ages, per-member interests, step-free accessibility, afternoon-rest needs), budget, hotel tier, transport mode, and pace.
  * **Group-Fair ML Planning (`backend/app/planner.py`, `backend/app/insights.py`, `backend/app/ml/`)**:
    * Uses pre-trained `scikit-learn` models (`satisfaction.joblib`, `crowd.joblib`, `mood.joblib`) alongside hard safety vetoes (minimum age, stairs vs. step-free access, kid suitability).
    * Scores days with a fairness blend (`60%` weighted average + `40%` least-happy member), inserts rest blocks, creates **split tracks** when part of a group cannot attend an activity, and populates **"Considered, not added"** explanations with one-tap add/replace.
  * **Live Disruption & Replanning Engine (`backend/app/adapt.py`)**: Handles weather (`rain`), vendor closure/decline, transport delay/cancellation, hotel overbooking, traveler running late, and budget changes by analyzing downstream impact, generating 2–3 recovery options, applying policy-based cancellation fees/waivers, and emitting real-time updates over WebSockets (`/ws`).
  * **Human-in-the-Loop Booking Agent (`backend/app/agent.py`, `payflow.py`, `payproviders.py`, `safety.py`)**: Gemini function-calling agent (with deterministic rules fallback) restricted to an allowlist of 18 tools. Money-moving actions only create cart-hash-locked `PaymentIntent` approval cards; card numbers/CVV/PINs/OTPs are redacted before reaching the LLM or logs, payments execute only on Razorpay (test) or simulated checkout pages, and bookings issue HMAC-signed QR tickets (`/tickets`).
* **Operator Console (`/operator/*`) & Live Ops (`/ops`)**: Multi-tour KPIs, today's schedule, coordination task queue, vendor status, payment ledger, agent audit log, ML model inspection/retraining playground, and a **Digital Twin** (`backend/app/digital_twin.py`) that fetches Open-Meteo weather and simulates cascading storm/flood/heat risks with mock social signals.
* **Vendor Portal (`/vendor/:id`)**: Lets hotel, transport, and experience partners confirm/decline bookings or toggle availability—triggering instant traveler replanning on decline or closure.

---

## 2. `trip-planner/` — Live POI Retrieval & Route-Sequenced Itinerary Engine

While `gapfill` relies on a seeded destination catalog, `trip-planner` was built as a MongoDB + LangGraph itinerary engine that plans around **real-world places, travel times, and iterative plan edits**:

* **10-Node LangGraph Pipeline (`backend/app/graph.py`)**:
  `intake` → `profile_fusion` (user profile + past trip history) → `retrieve` → `enrich` → `hard_filter` → `score` → `select_hotel` (centroids top-scoring POIs and selects nearby lodging) → `sequence` → `narrate` → `validate` (retries up to 2 times if budget or POI constraints fail).
* **Live Retrieval & Media (`backend/app/tools/`)**: Searches Google Places (New) first (preserving `primaryType` and `photo_ref` for venue images via `GET /image`), falling back to Geoapify and MongoDB seed data, with Tavily for hotel search and Wikimedia as a photo fallback.
* **Realistic Day Scheduling (`dwell.py`, `geo.py`, `sequencing.py`)**: Estimates category-specific dwell times, computes haversine distances and walking/transit travel legs, runs nearest-neighbor + 2-opt route optimization anchored at the selected hotel, and schedules lunch/dinner blocks around meal windows.
* **Conversational Streaming & Versioned Edits (`agent.py`, `edits.py`, `main.py`)**:
  * Tool-calling concierge (`openai/gpt-oss-120b` via Groq or OpenAI) streaming `thought`/`tool_call`/`tool_result` events over SSE (`/chat_intake/stream`, `/chat_replan/stream`, `/plan/{id}/edit/chat/stream`).
  * Version-chained edits (`parent_plan_id`, `version`), `cascade_resolve()` to push unlocked events and prune stale transit blocks, `insert_event()`, and `/plan/{id}/history` + `/restore`.
* **Frontend (`frontend/src/`)**: React + TypeScript + Vite UI with a split intake chat (`IntakeScreen.tsx`), timeline/hotel/version-history view (`PlanView.tsx`), and an interactive Leaflet route map (`MapView.tsx`) synced to card selection.

---

## 3. `location-recogniser-future/` — Offline / Stale-GPS Voice Safety Helpline (`location-recogniser` `main`)

`location-recogniser-future` (the `main` branch of `location-recogniser`) is a standalone safety module designed for tourists who get lost or lose cellular data inside a geofenced complex (such as a temple courtyard or heritage fort) or along a tracked route. It runs separately from the main trip backend and follows one core design rule: **geometry narrows, language disambiguates**.

* **Stateful LangGraph.js Agent (`lib/agent/graph.js`)**:
  * **Context & Signal Extraction**: `gather_context` reads live session data (`lib/session/store.js`, backed by `.session-store.json`) and fallback geofence seed data (`data/fences.json`, `landmarks.json`, `proximity.json`); `interpret_description` extracts visual landmarks, discriminator answers, confirmations, corrections/disputes, distress, and emergency/human-escalation triggers via Groq (`openai/gpt-oss-120b`).
  * **Spatial Narrowing & Google Maps Integration (`lib/geo/`, `lib/tools/`, `lib/maps/googleMaps.js`)**: Filters landmarks within the geofence and search radius (Turf.js + haversine + precomputed bearing/proximity data, enriched with Google Places when configured). If GPS is stale and transport mode is unknown, `ask_transport_mode` adjusts the search radius before narrowing further; `find_discriminators` picks distinguishing questions between remaining candidates.
  * **Confirmation, Routing & Escalation**: Once narrowed to one landmark, `confirm_location` confirms with the caller before `route_to_safety` delivers spoken walking directions to the nearest safe exit/medical/transport gate (via Google Routes API with haversine/spoken-compass fallback). Stalled searches, emergencies, or explicit human requests escalate via `escalateNode` (`data/escalations.log`), while `post_resolution_chat` and `post_escalation_chat` handle follow-up questions and location disputes.
* **Twilio ConversationRelay Voice Pipeline & Map Harness (`app/api/twilio/`, `scripts/relay-server.js`, `app/components/FenceMap.js`)**:
  * `/api/twilio/twiml` validates HMAC-SHA1 `X-Twilio-Signature` headers (for both `GET` and `POST` webhooks) and returns TwiML `<Connect><ConversationRelay>` pointing Twilio to `TWILIO_RELAY_WS_URL` with `<Parameter name="callerPhone" />` and `callSid`; `/api/twilio/call` triggers outbound calls (with local simulation fallback).
  * `scripts/relay-server.js` hosts the standalone WebSocket relay on `RELAY_PORT` (default `8081`), handling Twilio ConversationRelay speech turns (`setup`, `prompt`, `interrupt`) on `/` and streaming live transcripts/state to `LiveCallsPanel.js` over `/monitor`.
  * The web UI pairs `SessionControlPanel.js` (`/api/sessions`, `/api/simulate-move`) and Google Maps (`FenceMap.js` with a 10 km geofence overlay) with the chat/voice panel and LangGraph debug inspector.
* **Evaluation Harness (`lib/eval/`)**: Replays scripted scenarios (`data/scenarios.json`) using an LLM user simulator (`userSimulator.js`) to measure resolution accuracy, wrong-answer rates, and escalation rates, alongside a 177-test Vitest suite.

---

## 4. `toure/` — The Unified Application

`toure` brings the prototypes together into a single deployable product configured in [`toure/vercel.json`](./toure/vercel.json) as two Vercel services sharing one project:

1. **Web Service (`toure/`, Next.js 16 App Router + TypeScript + Mongoose)** — handles authentication, MongoDB persistence, UI rendering, group collaboration, payments, and external place/weather/routing APIs.
2. **Agent Service (`toure/agent-service/`, Python FastAPI + LangGraph)** — runs on port `8010` locally (internal service binding in Vercel) and authenticates every request with short-lived 60s JWTs (`AGENT_SERVICE_SECRET`), calling back into Next.js `/api/agent/*` routes so database access and PII/secret redaction stay in TypeScript.

### How Components Merged into `toure`

* **From `gapfill`**:
  * The **TourCraft UI/UX design system** (`toure/UI_UX_DESIGN_SYSTEM.md`, `app/globals.css`, floating glass tab bar on mobile, desktop sticky header, 3D coverflow carousel, `DayTimeline`, MapLibre `RouteMap`).
  * **Group-aware ML & mood modeling** (`agent-service/app/ml/`, `planning/fit.py`, `planning/moodcheck.py`), extended with an optional NuGen domain-aligned LLM mood parser (`agent-service/app/nugen/`).
  * **Disruption recovery & Digital Twin** (`agent-service/app/planning/disruption.py`, `agent-service/app/digital_twin.py`, `/api/disruptions/*`).
  * **Human-in-the-loop `PaymentIntent` gate & signed QR tickets** (`lib/payments.ts`, `agent-service/app/booking_agent.py`, `app/pay/[id]/page.tsx`, `/api/payments/*`, `/api/tickets/verify`).
* **From `trip-planner`**:
  * **MongoDB-backed user/trip/plan models** expanded into 12 Mongoose collections (`User`, `Trip`, `PlanDocument`, `PaymentIntent`, `Ticket`, `ChangeEvent`, `ChatSession`, `ChatMemory`, `AgentAudit`, `Area`, `Hotel`, `POI`).
  * **Live destination & place discovery (`Browse` & `PlaceDetail`)** using Geoapify, Open-Meteo, and Wikipedia (`lib/places/`).
  * **Deterministic planning & routing pipeline** (`agent-service/app/planning/`: `generator.py`, `catalog.py`, `scoring.py`, `dwell.py`, `geo.py`, `sequencing.py`) supporting both structured form generation (`POST /plan/generate`) and conversational intake (`POST /plan/intake`).
* **From `location-recogniser`**:
  * `UserModel` (`lib/models/user.model.ts`) stores `lastKnownLocation` (`lat`, `lng`, `accuracyM`, `recordedAt`, `source`) alongside user contact info, and `toure`'s landing page/architecture reserves offline signal-loss recovery for the standalone `location-recogniser` helpline server.
* **New in `toure`**:
  * **Auth & Personalization**: Email/password (`bcryptjs`) + Google OAuth (`jose` session cookies), plus persistent `ChatSession` + `ChatMemory` (`remember_fact`) on the `/ask` tab.
  * **Collaborative Group Trips (`/join`, `components/group/group-panel.tsx`)**: Invite codes, trip admin vs. member roles, member place suggestions, and voting on suggestions and left-out places.
  * **Near-Miss Swaps (`components/plan/swap-picker.tsx`, `components/plan/left-out.tsx`)**: Swap planned stops in-place with near-miss alternates evaluated by the planner.

> **Current integration notes** (from [`toure/docs/plan-browse-tabs-progress.md`](./toure/docs/plan-browse-tabs-progress.md)): `trip-planner`'s plan version history/restore UI, diff view, per-card AI editing, and SSE tool-event streaming are not yet ported into `toure`, and `location-recogniser` continues to run as a separate server.

---

## Running Each Project Locally

### `toure` (Unified App)
```bash
# Terminal 1 — Next.js web app (port 3000)
cd toure
npm install
npm run dev

# Terminal 2 — Python agent-service (port 8010)
cd toure/agent-service
python -m venv .venv
.venv\Scripts\activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8010
```

### `gapfill` (TourCraft Prototype)
```bash
# Terminal 1 — FastAPI backend (port 8000, SQLite)
cd gapfill/backend
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m app.seed
.venv\Scripts\uvicorn app.main:app --reload --port 8000

# Terminal 2 — React frontend (port 5173)
cd gapfill/frontend
npm install
npm run dev
```

### `trip-planner` (Headless Engine + Prototype UI)
```bash
# Terminal 1 — FastAPI backend (port 8000, MongoDB)
cd trip-planner/backend
docker-compose up -d
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\uvicorn app.main:app --reload

# Terminal 2 — React + Vite frontend
cd trip-planner/frontend
npm install
npm run dev
```

### `location-recogniser-future` (Standalone Safety Helpline & Relay Server)
```bash
cd location-recogniser-future
npm install
npm run dev     # starts Next.js app (default http://localhost:3000)
npm run relay   # starts Twilio ConversationRelay WS server (default port 8081)
```
