# TikTok LIVE Platform

> Production-ready event platform for ingesting, normalizing, storing, and acting on TikTok LIVE stream events.

**Status:** Phase 1 conditionally certified — Phase 2 blocked on governance corrections ([Certification Report](Phase-1-Certification)) &nbsp;|&nbsp; [Project Board](https://github.com/users/rainbowkillah/projects/15/views/2) &nbsp;|&nbsp; [Issues](https://github.com/rainbowkillah/tiktok-live-platform/issues) &nbsp;|&nbsp; [Roadmap](https://github.com/users/rainbowkillah/projects/15/views/1)

---

## What Is This?

The TikTok LIVE Platform wraps [`tiktok-live-connector`](https://www.npmjs.com/package/tiktok-live-connector) as its ingestion layer and adds a full production-grade pipeline:

| Layer | What it does |
|-------|-------------|
| **Ingest** | Connects to TikTok LIVE via WebSocket (direct or Euler WS API), reconnects with exponential back-off |
| **Normalize** | Maps every raw TikTok proto frame to a stable `UnifiedEvent v1` schema |
| **Store** | Appends canonical events to PostgreSQL; every session is replayable |
| **Broadcast** | Fans out via Redis Streams to the API, rule engine, and forwarder |
| **Act** | Rule engine matches events, renders templates, executes actions (announce, moderate, webhook) |
| **Forward** | Re-emits normalized events to the Euler Stream API with retry and a dead-letter queue |
| **UI** | React web app for streamers (live feed, rule editor, analytics, replay) and moderators |

---

## Architecture at a Glance

```
TikTok LIVE (WebSocket / Euler WS API)
          │ raw proto frames
          ▼
   [1] Ingest Service  ──────────────► ttlc:raw (Redis Stream)
                                              │
                                              ▼
                                 [2] Normalizer Service  ──► ttlc:dlq (dead-letter)
                                              │
                                     ttlc:events (Redis Stream)
                           ┌──────────┬───────┴──────────┬──────────────┐
                           ▼          ▼                   ▼              ▼
                  [3] Storage    [4] API Service     Rule Engine   [5] Forwarder
                    Writer       REST + SSE/WS       (embedded)    → Euler API
                  (Postgres)         │
                                     ▼
                               [UI] React App
                          Streamer & Moderator Views
```

**Canonical event types:** `CHAT` · `GIFT` · `LIKE` · `FOLLOW` · `SHARE` · `JOIN` · `SUBSCRIBE` · `EMOTE` · `BATTLE` · `CONNECTED` · `DISCONNECTED` · `ERROR` · `RAW`

---

## Quick Navigation

### Architecture & Design
| Document | Owner | Description |
|----------|-------|-------------|
| [Architecture](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/architecture.md) | Claude | Services, data flow, Redis stream contracts, deployment topology |
| [Storage Model](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/storage.md) | Claude | PostgreSQL schema, append-only design, replay mechanics |
| [Decision Log](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/decision-log.md) | All | Architectural decisions, alternatives considered, rationale |
| [UnifiedEvent v1 Schema](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/contracts/unified-event.v1.schema.json) | Claude | JSON Schema — canonical event contract |
| [UnifiedEvent TypeScript Types](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/src/types/unified-event.ts) | Claude | Typed envelopes, trigger ID map, payload interfaces |

### Quality & Testing
| Document | Owner | Description |
|----------|-------|-------------|
| [Test Plan](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/test-plan.md) | Copilot | Unit, integration, and E2E strategy; CI pipeline |
| [Fixtures Guide](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/fixtures.md) | Copilot | Fixture event files, validation, `INGEST_PROVIDER=mock` |

### UX & Security
| Document | Owner | Description |
|----------|-------|-------------|
| [UI Flows](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/ui-flows.md) | Gemini | Streamer & moderator views, information architecture |
| [Threat Model](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/threat-model.md) | Gemini | Risk register, auth strategy, rate-limiting, secret handling |
| [Privacy Policy](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/privacy-policy.md) | Gemini | Data retention, PII handling, GDPR considerations |

### Agent Reviews
| Document | Reviewer |
|----------|----------|
| [Claude Review](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/reviews.claude.md) | Claude |
| [Codex Review](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/reviews.codex.md) | Codex |
| [Copilot Review](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/reviews.copilot.md) | Copilot |
| [Gemini Review](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/reviews.gemini.md) | Gemini |

---

## Roadmap

| Phase | Name | Status | Gate |
|-------|------|--------|------|
| **1** | Discovery & Planning | ⚠️ Conditionally Certified | Governance corrections required ([#27](https://github.com/rainbowkillah/tiktok-live-platform/issues/27), [#28](https://github.com/rainbowkillah/tiktok-live-platform/issues/28)) |
| **2** | Skeleton Stack | 🔄 Next | Demo: connect → normalize → store → UI live feed |
| **3** | Rule Engine & Forwarder | ⏳ Planned | Moderator creates a rule, triggers it, sees audit log |
| **4** | Hardening & Deployment | ⏳ Planned | Clean CI, reproducible deploy, runbooks done |

### Phase 1 Deliverables (all complete)

- [x] `docs/architecture.md` — services, contracts, risk register
- [x] `docs/contracts/unified-event.v1.schema.json` — canonical event schema
- [x] `src/types/unified-event.ts` — TypeScript types aligned to schema
- [x] `docs/storage.md` — PostgreSQL schema, replayability design
- [x] `docs/threat-model.md` — threat modeling, abuse prevention
- [x] `docs/ui-flows.md` — information architecture, moderator workflow
- [x] `docs/test-plan.md` — test strategy, integration hooks, CI pipeline
- [x] `docs/fixtures.md` — fixture format, validation, mock provider
- [x] `docs/decision-log.md` — all architectural decisions recorded
- [x] `src/fixtures/` — 13 canonical event fixture files (one per event type)
- [x] `src/validate-fixtures.js` — AJV-based schema contract validator

### Phase 2 Targets

- [ ] `docker-compose.yml` — full local stack (Postgres, Redis, ingest, normalizer, storage-writer, api, ui)
- [ ] `services/ingest/` — TikTokLiveConnection + Euler WS provider, publishes to `ttlc:raw`
- [ ] `services/normalizer/` — consumer group on `ttlc:raw`, publishes `UnifiedEvent` to `ttlc:events`
- [ ] `services/storage-writer/` — appends to Postgres, deduplicates on `eventId`
- [ ] `services/api/` — REST + SSE/WS, serves UI, session replay endpoint
- [ ] `ui/` — live EventFeed component wired to real SSE stream
- [ ] Integration tests + Postman collection

---

## Multi-Agent Team

This project is built by a team of AI agents with clear ownership boundaries:

| Agent | Role | Owns |
|-------|------|------|
| **Claude** | Program Lead & Systems Architect | Architecture, contracts, storage model, decision log, risk register |
| **Codex** | Backend & Pipeline Lead | Ingest, normalizer, storage-writer, API, Docker stack |
| **Copilot** | QA, CI/CD & DevEx Lead | Test strategy, fixtures, CI pipeline, Postman collection |
| **Gemini** | UX, Product & Security Lead | UI flows, threat model, rule-editor UX, security review |

**Cross-review matrix:** Codex builds → Copilot tests. Gemini validates UX. Claude arbitrates. No lone-wolf merges.

---

## Key Design Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| **Event bus** | Redis Streams | Already required; supports consumer groups, persistence, bounded `MAXLEN` |
| **Storage** | PostgreSQL append-only | ACID guarantees, rich queries, replay injection, 90-day TTL pruning |
| **Schema** | UnifiedEvent v1 (JSON Schema + TypeScript) | Stable versioned contract decouples services from TikTok proto churn |
| **Ingest provider** | `direct` (dev) / `euler` (prod) | Euler WS API is more stable; direct connector for local dev |
| **Deployment** | Docker Compose first, then Cloudflare/Vercel | Local-first non-negotiable before any cloud deployment |
| **Dedupe** | SHA-256 of `streamId:sessionId:seqNo:rawType` | Idempotent inserts, safe replay |

---

## Non-Negotiables

1. **Local-first** — Docker Compose must work before any cloud deployment
2. **Schema-first** — contracts approved before implementation begins
3. **Replayability** — every session replayable via `--replay-session <id>` or `POST /sessions/:id/replay`
4. **Observability** — structured JSON logging + Redis/Postgres metrics by end of Phase 2
5. **No lone-wolf merges** — all deliverables require cross-agent review

---

## Environment Variables (Quick Reference)

| Variable | Default | Description |
|----------|---------|-------------|
| `INGEST_PROVIDER` | `direct` | `direct`, `euler`, or `mock` |
| `TIKTOK_UNIQUE_ID` | — | TikTok username to connect to |
| `EULER_API_KEY` | — | Euler Stream API key (**secret**) |
| `SESSION_ID` | — | TikTok session cookie (**secret**) |
| `REDIS_URL` | `redis://localhost:6379` | Redis connection string |
| `DATABASE_URL` | — | Postgres connection string (**secret**) |
| `API_PORT` | `3000` | API listen port |
| `LOG_LEVEL` | `info` | `debug` · `info` · `warn` · `error` |

> **Security:** `SESSION_ID`, `DATABASE_URL`, and `EULER_API_KEY` are radioactive. Never commit them. Use `.env` locally and secret management in CI.

---

## Getting Started (Phase 2 — coming soon)

```bash
# Clone
git clone https://github.com/rainbowkillah/tiktok-live-platform.git
cd tiktok-live-platform

# Validate event contracts
npm run validate-fixtures

# Local stack (Phase 2)
cp .env.example .env  # fill in secrets
docker compose up
```

---

*This wiki is maintained collaboratively by the multi-agent team. For questions or issues, open a [GitHub Issue](https://github.com/rainbowkillah/tiktok-live-platform/issues).*
