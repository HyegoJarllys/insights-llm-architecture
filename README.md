# insights-llm · Agentic WhatsApp Analytics Assistant — Architecture Case Study

> A production system-design write-up of an **event-driven, multi-agent LLM assistant**
> that lets a business owner ask questions in natural language over WhatsApp
> (*"how much did I sell today?"*) and get grounded answers from a live point-of-sale
> system — built with **FastAPI + LangChain + Google Gemini**, integrated read-only into
> an existing **.NET** PDV (point-of-sale) over JWT.

This repository documents the **architecture, security model and reliability patterns** of
a system I designed and shipped in production. The application code is proprietary
(client work), so what is shared here is the **system design**: the diagrams, the
trade-offs, and the engineering decisions behind them.

---

## TL;DR — what makes this interesting

- **Three bounded contexts, zero coupling at the data layer.** The new AI layer never
  writes to the PDV database — it reads through a versioned, read-only JWT API. The
  existing system stays *intact*.
- **Sub-second webhook.** The Meta/WhatsApp webhook validates HMAC and `ACK 200 < 1s`
  *before* doing any LLM work — processing is handed off to an async task so Meta never
  times out and never retries by mistake.
- **Authorization in three independent levels** (transport, service, user) — each one
  closes a different attack surface.
- **Every failure mode is mapped to a named defense** — HMAC, outbox + exponential retry,
  circuit breaker, dedup unique index, rate limiting, `max_iterations`. Reliability is
  designed, not hoped for.

---

## 1. End-to-end pipeline

A message travels through four stages — secure ingestion, three-level authorization,
cognition (the agent), and async persistence + delivery.

![End-to-end pipeline](docs/diagrams/01-pipeline-end-to-end.jpeg)

| Stage | Responsibility | Key mechanisms |
| --- | --- | --- |
| **1 · Secure ingestion** | Accept the webhook safely | HMAC `compare_digest` (constant-time) · `ACK 200 < 1s` · `asyncio.create_task` so processing never blocks the response |
| **2 · Authorization (3 levels)** | Decide *if* this message may be processed | dedup (unique index on `meta_message_id`) · active-contact check · `verify-permission` against the PDV (JWT → `store_ids`) |
| **3 · Cognition + domain** | Turn language into a grounded answer | LangChain agent · Gemini `tool_call` (e.g. `revenue_today()`) · tools hit the .NET PDV read-only · Gemini formats the reply in natural PT-BR |
| **4 · Persistence + async delivery** | Record and deliver reliably | persist interaction (audit + idempotent dedup) · enqueue `OutboxEvent` · Outbox Worker (poll 5s, atomic claim) sends to Meta and marks `SENT` |

---

## 2. Three worlds (bounded contexts)

The design deliberately separates the system into three contexts so the AI layer can
evolve independently without ever putting the revenue-critical PDV at risk.

![Three worlds](docs/diagrams/02-three-worlds.jpeg)

- **World 1 · Edge (public):** the business owner's WhatsApp client → Meta WhatsApp Cloud
  API → Nginx (TLS + routing).
- **World 2 · Agent Layer (`insights-llm`, new):** FastAPI webhook, orchestration
  pipeline, LangChain agent (function calling, 4 tools), Outbox Worker, and `mongo-insights`
  as the agent's own state store. Calls Google Gemini 2.5 Flash as the only external model.
- **World 3 · PDV (.NET, intact):** the pre-existing point-of-sale. The AI layer talks to
  it through **HTTP + JWT, read-only** — four new endpoints, no changes to the existing
  worker or schema.

> The boundary between World 2 and World 3 is **read-only** by construction. The AI cannot
> mutate sales data; the worst-case blast radius of an LLM mistake is a wrong *answer*,
> never a wrong *write*.

---

## 3. Layered architecture

Within the agent layer, responsibilities are split into six layers (L1–L5 vertical,
L6 cross-cutting).

![Layered architecture](docs/diagrams/03-layered-architecture.jpeg)

| Layer | Role |
| --- | --- |
| **L1 · Edge** | FastAPI webhook · HMAC · ack < 1s |
| **L2 · Orchestration** | `pipeline.py` · 10 deterministic steps |
| **L3 · Cognition** | LangChain + Gemini (function calling) |
| **L4 · Domain** | 4 tools + `pdv/queries` · HTTP to the PDV |
| **L5 · Persistence** | storage repositories |
| **L6 · Cross-cutting** | auth (JWT) · audit · metrics · config · logging — traverses L1–L5 |

The split keeps the **non-deterministic part (L3)** small and well-bounded: everything
around it — ingestion, authorization, persistence, delivery — is deterministic and
testable.

---

## 4. Security model — authorization in three levels

Each level answers a different question and protects against a different threat. They are
independent: defeating one does not bypass the others.

![Authorization levels](docs/diagrams/04-authorization-levels.jpeg)

| Level | Question | Mechanism | Protects against |
| --- | --- | --- | --- |
| **1 · External → Edge** | Who sent this webhook? | `HMAC-SHA256(body)` | forged payloads, replay (does **not** cover volumetric DDoS — handled upstream) |
| **2 · Inter-service** | May this service talk to the PDV? | `JWT HS256 (purpose=read)` | authorization bypass between services |
| **3 · User → Admin** | Is this user authorized? | `JWT user-level + OIDC` | unauthenticated user access |

### Authorization decision flow

Before the agent runs, every inbound message passes three gates. Failing any gate returns
a specific, auditable reason instead of silently proceeding.

![Authorization flow](docs/diagrams/05-authorization-flow.jpeg)

1. **Contact verified?** `WhatsAppContact` must be `ACTIVE` → else `não autorizado`.
2. **Has `ai.insights.read`?** checked via `/verify-permission` → else `sem permissão`.
3. **Store access?** `user_store_access` scope → else `sem lojas`.

Only a message authorized at all three levels reaches the agent.

---

## 5. Data ownership — separate stores per context

Each context owns its own database. The agent never reads PDV collections directly; it
goes through the read-only API. This keeps ownership clear and migrations independent.

![Bounded contexts](docs/diagrams/06-bounded-contexts.jpeg)

- **`mongo PDV` (.NET writes):** `sales`, `users`, `roles`, `role_permissions`,
  `user_store_access`.
- **`mongo-insights` (agent writes):** `whatsapp_contacts`, `insight_interactions`,
  `outbox_events`, `audit_events`, `rate_limit_counters`.

---

## 6. Reliability — every failure mode has a named defense

The core reliability principle: enumerate how the system can fail, then attach a concrete,
named mechanism to each one. Nothing is left to "it probably won't happen".

![Failure-to-defense map](docs/diagrams/07-failure-defense-map.jpeg)

| Failure vector | Named defense |
| --- | --- |
| Forged webhook | HMAC validation |
| Meta is down | Outbox + exponential retry |
| Gemini slow / down | Timeout 8s + fallback |
| PDV down | Circuit breaker + fallback |
| Duplicate webhook | Dedup (unique index) |
| Spam / abuse | Rate limit 30/h per contact |
| `mongo-insights` down | Fail-fast on boot + log |
| PDV query error | Tool error → LLM verbalizes gracefully |
| Infinite agent loop | `max_iterations = 3` |

---

## Tech stack

**Agent layer:** Python · FastAPI · LangChain · Google Gemini 2.5 Flash · MongoDB ·
asyncio · Outbox pattern
**Integration:** Meta WhatsApp Cloud API · HMAC-SHA256 · JWT (HS256) · OIDC
**Existing system:** .NET (PDV) · MongoDB · Nginx (TLS)
**Patterns:** event-driven architecture · bounded contexts · outbox/idempotency ·
circuit breaker · function-calling agents

---

## Design principles I optimized for

1. **Protect the system of record.** The AI layer is read-only over a versioned API; an
   LLM mistake can never corrupt sales data.
2. **Fast, dumb edge — smart, slow core.** Acknowledge in < 1s, do the thinking
   asynchronously.
3. **Determinism around non-determinism.** Keep the LLM step small; make everything around
   it deterministic, idempotent and testable.
4. **Name your failure modes.** A reliability story is only credible if each failure has a
   specific defense.

---

## Scope & confidentiality

This is an **architecture case study**, not a runnable repository. The implementation is
proprietary (built at Estúdio Oggi); these diagrams and notes are an abstracted,
sanitized view containing no credentials, real endpoints, customer data or business logic.
Shared for portfolio and discussion purposes.

---

*Author: **Hyego Maia** — Junior AI / Data Engineer.*
*[GitHub](https://github.com/HyegoJarllys) · [LinkedIn](https://www.linkedin.com/in/hyego-maia-640ba0343)*
