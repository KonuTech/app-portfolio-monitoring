# Engineering Case Study — A Multi-Tenant Investment-Portfolio Monitoring Platform

> A full-stack, multi-currency platform for monitoring a personal investment portfolio — built TypeScript end-to-end, run as a 16-service containerized stack, and delivered through disciplined, phase-by-phase engineering. Currently in private development; public release targeted for **late 2026**.

| | |
|---|---|
| **Type** | Multi-tenant financial-data web platform |
| **Stack** | TypeScript end-to-end · React 19 · PostgreSQL 17 · Redis · Docker |
| **Footprint** | 16 containerized services · full metrics/logs/dashboards observability plane |
| **Delivery** | 25 shipped milestone releases across ~213 planned-and-verified phases |
| **Status** | Private development · public release late 2026 |

This document is an anonymized engineering overview. It describes *what* was built and the *rigor* behind it, deliberately leaving the proprietary internals abstract.

---

## 1. The problem space

The platform answers a deceptively simple question for an individual investor — *"what is my portfolio actually worth right now, and is the data behind that number trustworthy?"* — and it answers it across multiple instruments, multiple currencies, and a continuously growing window of history.

Two properties make this genuinely hard rather than a CRUD app:

- **Money figures must be trustworthy and consistent.** The same metric — total value, cost basis, gain, daily change — has to reconcile to the penny across every surface that displays it. There is one canonical source of truth and every view derives from it; no surface is allowed to compute its own slightly-different answer.
- **Market data must be fresh without manual effort.** Prices, dividend events, and foreign-exchange rates have to flow in automatically, survive flaky upstream providers, and never silently go stale.

The product is built around a deliberate design constraint: **deliver value immediately, and let history accumulate organically as the platform is used** — rather than demanding a large historical backfill before the app is useful. That constraint shaped the ingestion model, the read-model strategy, and the data lifecycle throughout.

---

## 2. Architecture at a glance

The system is a layered pipeline. Reference and market data flow in through a scheduled, queue-backed ingestion layer; land in a relational core split into logical schemas; are projected into an analytics/read-model layer; and are served through a typed REST API to a single-page application — with a full observability plane running alongside everything.

```mermaid
flowchart TB
    subgraph ingest["Ingestion & Scheduling"]
        SCHED["Scheduled refresh<br/>(cron windows)"]
        QUEUE["Persistent job queue<br/>(retries · backoff · priorities)"]
        PROV["Multi-provider<br/>data adapters"]
        SCHED --> QUEUE --> PROV
    end

    subgraph core["Relational Core (PostgreSQL)"]
        REF["Reference schema"]
        MKT["Market / time-series schema"]
        ANA["Analytics schema"]
    end

    subgraph api["Application Layer"]
        SVC["Typed REST API<br/>routes → controllers → services → repositories"]
        READ["Materialized read models"]
    end

    SPA["Single-Page App<br/>(React 19 · server-state cache)"]

    subgraph obs["Observability Plane"]
        MET["Metrics + exporters"]
        LOG["Structured logs"]
        DASH["Dashboards + alerts"]
    end

    PROV --> MKT
    PROV --> REF
    MKT --> ANA
    ANA --> READ
    REF --> SVC
    READ --> SVC
    SVC --> SPA

    core -.emits.-> obs
    api -.emits.-> obs
    ingest -.emits.-> obs
```

Each box is a real boundary in the system with its own ownership and access rules; the diagram shows the boundaries, not the proprietary logic that lives inside them.

---

## 3. Backend engineering

The backend is a strictly layered TypeScript service. Every request flows through a predictable pipeline — **routes → controllers → services → repositories → pooled database** — where each layer has one job: routing, validation and response shaping, business logic and transactions, query/mapping, and connection management respectively. Input and output are schema-validated, with the same validation schemas shared across the client/server boundary so the two can never drift.

**Queue-backed ingestion.** Market data is never fetched on demand inside a user request. Instead, a Redis-backed, persistent job queue drives all ingestion with bounded concurrency, automatic retries with exponential backoff, rate limiting, and a multi-tier priority scheme so newly-added and actively-traded instruments are serviced ahead of cold history. Jobs survive restarts.

**Resilience by design.** Data acquisition runs through a *self-healing, multi-provider chain*: when a primary upstream source degrades, the system fails over automatically to fallbacks and recovers on its own, with all writes made idempotent so retries and overlapping fetches can never duplicate or corrupt stored data. The specific failover and recovery strategy is one of the platform's harder-won pieces and is intentionally not detailed here.

**Multi-tenancy enforced at the database, not just the app.** Tenant isolation is a security boundary, so it is enforced where it can't be bypassed:

- **Row-Level Security** — every request runs in a transaction bound to its authenticated tenant, so the database itself refuses to return another tenant's rows even if application code has a bug.
- **Least-privilege pool topology** — the interactive API path and the background-worker path connect as *different* database roles with different grants, so a compromised or buggy worker can't reach into the API's privilege set.
- **Privilege-boundary wrappers** — the rare operations that legitimately need to cross tenants (system-wide maintenance jobs) go exclusively through audited, narrowly-scoped database-owned functions rather than broad grants.

Authoritative authorization is resolved per request against the database — never cached into a token — so access changes take effect immediately.

---

## 4. The data model — dimensional complexity

The data model is where most of the engineering depth lives. It is split into multiple **logical schemas** that cleanly separate concerns: reference data (the catalog of instruments and their metadata), market/time-series data (prices, dividend events, FX rates), and analytics (derived valuations and snapshots). Reference data holds *no* price history; time-series lives in its own append-friendly schema; current values are served from materialized read models so common reads never trigger a full scan.

What makes the model genuinely multi-dimensional:

- **Multi-currency throughout** — positions, cash, and valuations are tracked natively per currency, with foreign-exchange conversion as a first-class, time-aware concern rather than an afterthought.
- **Time-series freshness** — every data point carries provenance and recency, so the system can reason about *how stale* any figure is and surface that to the user.
- **Per-tenant isolation** — row-level policies apply across user-scoped tables, woven through the entire schema.
- **Corporate actions** — dividends and related events are modeled as shared reference data that is fetched once and reused, never re-fetched per user.

A **canonical, penny-exact valuation engine** sits on top of this model: every money figure the platform displays derives from a single shared definition with explicit consistency invariants, and reconciliation is driven to exactly zero. The valuation method itself is part of the platform's value and is kept abstract here.

The schema evolves under a strict **twin-write discipline**: every change ships *both* a fresh-database bootstrap path and an in-place upgrade path, each accompanied by a verification step that fails loudly if the post-change invariant doesn't hold. In numbers, the schema is currently expressed as **21 bootstrap scripts plus 61 versioned migrations**, alongside PL/pgSQL aggregation functions, materialized-view read models, and per-tenant row-level policies.

---

## 5. The frontend — complexity that mirrors the data

A data model this dimensional demands a frontend that can present it without lying or flickering. The client is **React 19 + Vite**, with **TanStack Query** for server-state, **Radix UI + Tailwind** for accessible composition, **React Hook Form + Zod** for forms (sharing the backend's schemas), and **React Router v7**.

The UI is organized into **13 feature modules**, each owning its own screens, components, data hooks, and state:

`admin` · `analytics` · `auth` · `chat` · `dividends` · `freshness` · `portfolios` · `positions` · `screener` · `settings` · `tasks` · `transactions` · `watchlist`

The interesting engineering is in the server-state choreography, not the markup:

- **Strict cache-isolation on identity change** — switching or ending a session atomically resets all client caches so no tenant's data can ever bleed into another's view.
- **Hydration-gated query keys** — queries that depend on user settings are gated until those settings resolve, eliminating a class of duplicate-fetch and cache-mismatch bugs that come from rendering against stale defaults.
- **Refetch choreography for async data** — because prices arrive asynchronously after an action, the UI orchestrates immediate-plus-staggered refetches so freshly-added instruments populate smoothly instead of appearing empty.

Rounding it out: full keyboard/ARIA accessibility via Radix, dark mode, drag-and-drop reordering, charting, and a streaming AI-assisted surface.

---

## 6. Observability & operations

The platform is instrumented as if it were already in production. The observability plane spans all three pillars:

- **Metrics** — a Prometheus stack with **6 exporters** (application, system, database, cache, and container level) plus recording and alerting rules.
- **Dashboards** — **5 purpose-built Grafana dashboards** covering job health, FX/data-freshness, connection-pool capacity, ingestion provenance, and overall system health.
- **Logs** — centralized aggregation with structured, request-scoped logging: every log line carries a request and tenant correlation id via request-context propagation, under a strict PII policy that keeps sensitive fields out of logs and out of high-cardinality label sets.

Operationally, everything runs behind a reverse proxy with IP-allowlisted admin surfaces, separated least-privilege database roles, and secrets supplied entirely through environment configuration — never committed to source.

---

## 7. Engineering process & quality bar

The way this was built is itself part of the story. The whole system runs as a **16-service Docker stack** with dev/prod parity, and changes land through **4 CI pipelines** (backend, database, end-to-end, and deployment).

Testing is layered to match the architecture:

- **Unit & integration** across the backend, including API-level tests.
- **End-to-end** browser tests for real user flows.
- **Frontend** component/unit tests.
- **Performance profiling** for the hot paths.
- A **dedicated cross-tenant isolation regression suite** that treats data isolation as an invariant and fails the build if any endpoint could ever leak one tenant's data to another.

All of it was delivered through a consistent, **phase-based workflow**: **25 shipped milestone releases** across roughly **213 individually planned, executed, and verified phases**, each leaving behind a plan and a verification record. The headline isn't any single feature — it's the *consistency and discipline* of shipping a system this broad, incrementally and verifiably, without letting quality drift.

---

## 8. Status & what's next

The platform is in **active private development**, with a public release targeted for **late 2026**. The forward roadmap continues along the same themes that shaped it: deeper portfolio analytics, broader instrument and market coverage, and steadily richer historical insight as data accumulates — true to the "value now, history later" principle it was designed around.

---

## A note on this document

This is a deliberately high-level overview written to convey scope and engineering rigor without disclosing the platform's name or its reusable internals — the valuation methodology, the data-deduplication and provider-resilience mechanisms, and the proprietary schema details are described only by the class of problem they solve.

It represents a solo, full-spectrum engineering effort spanning backend, data modeling, frontend, and operations. Happy to walk through any layer in depth in conversation.
