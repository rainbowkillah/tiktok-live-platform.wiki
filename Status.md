# Project Status

> Last updated: 2026-02-23 &nbsp;|&nbsp; [Project Board](https://github.com/users/rainbowkillah/projects/15/views/2) &nbsp;|&nbsp; [Roadmap](https://github.com/users/rainbowkillah/projects/15/views/1) &nbsp;|&nbsp; [Table View](https://github.com/users/rainbowkillah/projects/15/views/3)

---

## Current Phase: 1 (Conditionally Certified) → 2 Transition

```
Phase 1 [██████████████████░░]  95%  Discovery & Planning   ⚠️ CONDITIONALLY CERTIFIED
Phase 2 [░░░░░░░░░░░░░░░░░░░░]   0%  Skeleton Stack         🔄 BLOCKED on Phase 1 corrections
Phase 3 [░░░░░░░░░░░░░░░░░░░░]   0%  Rule Engine & Forward  ⏳ PLANNED
Phase 4 [░░░░░░░░░░░░░░░░░░░░]   0%  Hardening & Deployment ⏳ PLANNED
```

> **Certification audit completed 2026-02-23.** See [Phase 1 Certification Report](Phase-1-Certification) for full findings. Two blocking governance deficiencies must be resolved before Phase 2 starts: [#27](https://github.com/rainbowkillah/tiktok-live-platform/issues/27) (peer review sign-off on test-plan.md and fixtures.md) and [#28](https://github.com/rainbowkillah/tiktok-live-platform/issues/28) (formal review verdicts on Issues #5, #6, #8, #9, #10).

---

## Phase 1 — Discovery & Planning ⚠️ Conditionally Certified

All Phase 1 artifacts are authored and technically sound. Governance corrections required -- see [Certification Report](Phase-1-Certification).

### Deliverables

| Deliverable | Owner | Status | Doc |
|-------------|-------|--------|-----|
| System architecture | Claude | ✅ Approved | [architecture.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/architecture.md) |
| UnifiedEvent v1 JSON Schema | Claude | ✅ Approved | [unified-event.v1.schema.json](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/contracts/unified-event.v1.schema.json) |
| UnifiedEvent TypeScript types | Claude | ✅ Approved | [unified-event.ts](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/src/types/unified-event.ts) |
| Storage model | Claude | ✅ Approved | [storage.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/storage.md) |
| Decision log | All agents | ✅ Living doc | [decision-log.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/decision-log.md) |
| Threat model | Gemini | ✅ Approved | [threat-model.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/threat-model.md) |
| UI flows | Gemini | ✅ Approved | [ui-flows.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/ui-flows.md) |
| Privacy policy | Gemini | ✅ Approved | [privacy-policy.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/privacy-policy.md) |
| Test plan | Copilot | ⚠️ Draft -- Pending Review ([#27](https://github.com/rainbowkillah/tiktok-live-platform/issues/27)) | [test-plan.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/test-plan.md) |
| Fixtures guide | Copilot | ⚠️ Draft -- Pending Review ([#27](https://github.com/rainbowkillah/tiktok-live-platform/issues/27)) | [fixtures.md](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/fixtures.md) |
| Event fixture files (13 types) | Copilot | ✅ Complete | [src/fixtures/](https://github.com/rainbowkillah/tiktok-live-platform/tree/master/src/fixtures) |
| Fixture validator (`validate-fixtures.js`) | Copilot | ✅ Complete | [validate-fixtures.js](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/src/validate-fixtures.js) |

### Phase 1 Gate Criteria — All Met

- [x] UnifiedEvent v1 covers all canonical event types (CHAT, GIFT, LIKE, FOLLOW, SHARE, JOIN, SUBSCRIBE, EMOTE, BATTLE, CONNECTED, DISCONNECTED, ERROR, RAW)
- [x] Placeholder strategy (`{username}`, `{giftName}`, `{coins}`, etc.) is explicit in schema and types
- [x] Trigger-type ID mapping (CHAT=1 … RAW=13) is defined and stable
- [x] Replayability is architecturally designed (session replay via `--replay-session` and `POST /sessions/:id/replay`)
- [x] Risks and privacy concerns are documented (11 risks in risk register, privacy policy drafted)
- [ ] All agents have reviewed and signed off -- **BLOCKED**: Issues #5, #6, #8, #9, #10 lack formal review verdicts ([#28](https://github.com/rainbowkillah/tiktok-live-platform/issues/28))

---

## Phase 2 — Skeleton Stack 🔄

**Target**: A working vertical slice — connect to TikTok LIVE (or mock), normalize events, store them, and display them in the Web UI.

### Targets

| Deliverable | Owner | Status | Notes |
|-------------|-------|--------|-------|
| `docker-compose.yml` | Copilot | ⏳ Not started | Postgres, Redis, all 5 services, UI |
| `docker-compose.test.yml` | Copilot | ⏳ Not started | Ephemeral Postgres/Redis, `INGEST_PROVIDER=mock` |
| Ingest service | Codex | ⏳ Not started | `direct` + `euler` providers, publishes to `ttlc:raw` |
| Normalizer service | Codex | ⏳ Not started | Consumer group on `ttlc:raw`, publishes UnifiedEvent to `ttlc:events` |
| Storage-writer service | Codex | ⏳ Not started | Appends to Postgres, deduplicates on `eventId` |
| API service (REST + SSE) | Codex | ⏳ Not started | `GET /streams/:id/events` SSE, `GET /health`, session replay |
| Web UI (EventFeed) | Codex/Gemini | 🔄 Scaffolded | React+Vite skeleton exists; needs real SSE wiring |
| Session replay | Codex | ⏳ Not started | `--replay-session <id>` CLI flag + `POST /sessions/:id/replay` |
| Integration tests | Copilot | ⏳ Not started | Full pipeline via `INGEST_PROVIDER=mock` |
| Postman collection | Copilot | ⏳ Not started | API contract tests |

### Phase 2 Gate

> **Demo scenario:** Connect to a live TikTok stream (or replay a fixture session), see events streaming in the Web UI in real-time, confirm events are persisted in Postgres, and export the session.

---

## Phase 3 — Rule Engine & Streamer Forwarder ⏳

**Target**: Moderators can create rules with template placeholders, test them, and see the resulting audit log. Events are forwarded to the Euler Stream API with retry.

### Planned Deliverables

| Deliverable | Owner | Notes |
|-------------|-------|-------|
| Rule engine | Codex | Match by `eventType` + `jsonLogic` conditions, render templates, dispatch actions |
| Rule actions | Codex | `announce`, `moderate`, `webhook`, `log` |
| `actions_log` table | Codex | Audit log for all rule executions |
| Streamer forwarder | Codex | Consumes `ttlc:events`, re-emits to Euler API, retry + DLQ |
| Rule editor UI | Gemini | Safe defaults, template preview, trigger testing |
| Rule engine test matrix | Copilot | All action types, template rendering edge cases |
| Failure injection tests | Copilot | Downstream API down, DLQ overflow, parse errors |
| Security review | Gemini | Allowlisted action types, webhook sandbox, auth gates |

### Phase 3 Gate

> Moderator creates a rule (e.g., "announce `{username}` sent `{giftCount}` × `{giftName}` worth `{coins}` coins"), triggers it via replay, and sees the action appear in the audit log.

---

## Phase 4 — Hardening & Deployment ⏳

**Target**: Production-ready. Clean CI, reproducible cloud deployment, complete runbooks.

### Planned Work

- API rate limiting and abuse detection on all endpoints
- Metrics dashboards (Redis consumer lag, Postgres write throughput, DLQ depth)
- GitHub Actions CI pipeline (contract validation → unit tests → integration tests → DLQ smoke test → health check)
- Cloudflare Workers / Vercel deployment for API and UI
- Neon / Supabase managed Postgres + Upstash Redis for production
- Fly.io or Railway for long-running ingest + normalizer services
- Complete runbooks: deploy, rollback, replay a session, rotate secrets
- TikTok connectivity caveats documentation

### Phase 4 Gate

> Clean CI runs on every PR. Reproducible deployment to cloud targets. All runbooks written and verified.

---

## Open Questions

| ID | Question | Owner | Priority |
|----|----------|-------|----------|
| Q-1 | Should the Euler WS API be the default `INGEST_PROVIDER` in production, or fallback-only? | Claude | Medium |
| Q-2 | Is Redis Streams sufficient long-term, or should we evaluate NATS now? | Claude | Low |
| Q-3 | Separate `ui` container (Nginx) or serve static assets from the API container? | Gemini | Medium |
| Q-4 | Should the platform publish its own TypeScript types package? | Claude | Low |

---

## Risk Register (Summary)

| ID | Risk | Likelihood | Impact | Status |
|----|------|-----------|--------|--------|
| R-01 | TikTok changes WebSocket protocol / proto schema | High | High | Mitigated: Euler WS API fallback |
| R-02 | TikTok rate-limits or CAPTCHAs the connector | Medium | High | Mitigated: exponential back-off |
| R-03 | `sessionId` / JWT secret leaked to repo | Low | Critical | Mitigated: `.gitignore` + secret scanning |
| R-04 | High event volume degrades UI (10k+ events/min) | Medium | Medium | Planned: virtualized list, SSE backpressure |
| R-05 | Proto schema drift between connector and platform | Medium | Medium | Mitigated: fixture contract tests in CI |
| R-06 | Redis Stream backlog grows unbounded | Low | Medium | Planned: `MAXLEN` config |
| R-07 | Postgres storage grows unbounded | Medium | Low | Planned: 90-day TTL pruning job |
| R-08 | Euler API outage | Low | High | Mitigated: `direct` provider fallback |
| R-09 | Rule engine executes unauthorized actions | Low | High | Planned: allowlist, sandbox, auth gates |
| R-10 | User PII stored indefinitely | Medium | Medium | Planned: 90-day retention, user deletion endpoint |
| R-11 | API endpoint abuse / DoS | Medium | High | Planned: rate limiting in Phase 4 |

Full details in [docs/architecture.md — Risk Register](https://github.com/rainbowkillah/tiktok-live-platform/blob/master/docs/architecture.md#7-risk-register).

---

*For live task tracking, see the [GitHub Project Board](https://github.com/users/rainbowkillah/projects/15/views/2).*
