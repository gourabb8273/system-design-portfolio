# System Architecture (HLD) — Planning

**Status:** Planned  
**Requirements:** [`../README.md`](../README.md)  
**User flows:** [`user-journey.md`](./user-journey.md)  
**Draw.io diagrams:** [`diagrams/`](./diagrams/)

Two HLD diagrams — **conceptual first** (no Redis/PostgreSQL names), then **detailed** with draft technology choices.

## Architecture diagram

Detailed HLD (exported from [`diagrams/hld-02-detailed.drawio`](./diagrams/hld-02-detailed.drawio)):

![Multi-Tenant URL Shortening — Technology Architecture](./url-shortening-hld.drawio.png)

**Path A (green):** Tenant → Route 53 → API Gateway → ALB → URL Management Service → PostgreSQL Primary + Redis  
**Path B (blue):** Browser → Route 53 → CDN → ALB → URL Resolution Service → Redis → Read Replica · async clicks → Redis Streams → Analytics Worker → `click_events`

Editable source: [`diagrams/hld-02-detailed.drawio`](./diagrams/hld-02-detailed.drawio) · Conceptual variant: [`diagrams/hld-01-conceptual.drawio`](./diagrams/hld-01-conceptual.drawio)

---

## Design decisions

Each block answers one architecture question: what we chose, why, and what data it owns.

---

### Two application services instead of one?

**Decision:** **URL Management Service (UMS)** and **URL Resolution Service (URS)** — separate deployable services.

**URL Management Service** — create, delete, list links; tenant auth behind API Gateway.  
**URL Resolution Service** — decode short code only; return HTTP 302. No CRUD, no API key on click.

**Rationale:** Management and resolution are different problems. Tenants call a low-volume authenticated API; browsers fire high-volume anonymous GETs on a short domain. URS must scale to 5K–100K redirect RPS (NFR-1) while UMS stays small. They also enter through different paths — API Gateway for tenants, CDN + load balancer for public clicks — and a redirect spike should not take down link creation.

---

### Primary database — why PostgreSQL?

**Decision:** **PostgreSQL primary** as the source of truth for all link and tenant writes.

**Stores:** `links` (`short_code`, `long_url`, `tenant_id`, `expires_at`, …) and `tenants` (API keys, quotas, config).

**Rationale:** Link creation needs strong guarantees — unique codes per tenant (FR-4), expiry (FR-3), and reliable read-after-write (NFR-5). SQL handles constraints, transactions, and list/filter queries for the management API. NoSQL works for pure key lookup at extreme scale, but our hot redirect path is cached; the database mainly serves writes and occasional cache misses. → [`database-design.md`](./database-design.md)

---

### Read replica — why not read the primary on redirect?

**Decision:** **PostgreSQL read replica** — URS reads here only on cache miss. UMS always writes to primary.

**Stores:** Same `links` table as primary (async replicated copy).

**Rationale:** Redirects outnumber creates ~100:1. Even with caching, miss traffic would add read load on the primary and slow CRUD during spikes. The replica keeps resolution reads off the write path. Small replication lag is acceptable on misses; hot links live in cache anyway.

**Flow:** URS → Redis hit → 302 · miss → replica SELECT → warm Redis → 302

---

### Cache layer — why not hit the database every redirect?

**Decision:** **Distributed cache** in front of the database on the redirect path. UMS warms cache after every write.

**Stores:** `{tenant_id}:{short_code}` → `{ long_url, expires_at, http_status }` — link mappings only, not clicks.

**Rationale:** Redirect p99 target is ≤ 50 ms; a DB round-trip on every click is too slow at 5K–100K RPS. Traffic is power-law — a small share of links get most hits — so ~95%+ of redirects can be served from cache. Cache also shields the replica from becoming a bottleneck.

→ [`caching-strategy.md`](./caching-strategy.md)

---

### Redis — why this cache technology?

**Decision:** **Redis** as the shared cache (project scale). Also **Redis Streams** as the analytics queue to reduce moving parts.

**Stores:** Hot link mappings (see cache entry above). Queue holds transient click events, not long-term data.

**Rationale:** URS runs many instances; per-pod memory cache is cold on scale-out and inconsistent across pods. Redis gives sub-millisecond shared GETs, native TTL aligned with link expiry, and a simple key-value fit for `code → URL`. Memcached could cache links, but Redis also covers the message queue at portfolio scale; Kafka is the upgrade path at ideal tier.

---

### Message queue — why sit between redirect and analytics?

**Decision:** **Redis Streams** (project) → **Kafka** (ideal) between URS and the analytics store.

**Stores:** Buffered click events — `link_id`, `tenant_id`, `timestamp`, `referrer`, `user_agent`, `geo`. Transient only; workers persist to the analytics DB.

**Rationale:** Every redirect can emit a click event (~5K–100K/s). Writing synchronously to any database on the hot path would blow the latency budget and flood OLTP. The queue absorbs spikes, lets URS publish without waiting, and allows workers to retry failed writes without affecting redirects.

---

### Async click logging — why not write analytics synchronously?

**Decision:** **Fire-and-forget** from URS — return HTTP 302 first, enqueue the click event after.

**Rationale:** FR-5 needs click analytics; NFR-1 needs fast redirects. Both cannot run on the critical path. Users care about instant redirect; dashboards can tolerate seconds of lag. A background worker drains the queue into the analytics store.

```
URS → lookup → 302 to browser     (sync, <50 ms)
    → publish click event         (async, best-effort)
         → Worker → Analytics DB
```

---

### Analytics database — why separate from primary and replica?

**Decision:** **Dedicated analytics store** — PostgreSQL `click_events` (project) → **ClickHouse** (ideal). Never write clicks to primary or read replica.

**Stores:**
- **Raw events** — one row per redirect (link, tenant, time, referrer, device, geo)
- **Aggregates** (optional) — clicks per link/day, per tenant/hour, top referrers

**Rationale:** Volume and shape differ completely. Links: ~100 creates/s, ~1M rows. Clicks: every redirect, ~432M events/day at 5K/s. Clicks are append-only with aggregate queries — not point lookups. Putting them on primary would slow link CRUD; putting them on the read replica would steal I/O from cache-miss resolution.

→ [`analytics-pipeline.md`](./analytics-pipeline.md)

---

### API Gateway on management path only?

**Decision:** API Gateway on **Path A (UMS)** only. Path B (URS) goes DNS → CDN → load balancer — no gateway.

**Rationale:** Tenants need API keys, rate limits, and TLS on `api.domain.com`. Public browsers open `go.domain.com/abc12` anonymously — no API key, no auth. Gateway on the redirect path would add latency and cost with no benefit.

---

### Summary

```
Tenant API  →  UMS  →  Primary DB (links, tenants)
                  └──→  Redis (warm mapping)

Browser     →  URS  →  Redis (read) → miss? → Read Replica
                  └──→  Queue → Worker → Analytics DB (clicks)
```

| Component | Role | Data it holds |
|-----------|------|---------------|
| URL Management Service | Create, delete, list links | Stateless |
| URL Resolution Service | Decode code → 302 | Stateless |
| Primary DB | Source of truth, writes | Links, tenants |
| Read Replica | Resolution on cache miss | Links (replicated) |
| Redis | Hot redirect path | `code → URL` mappings |
| Message queue | Decouple clicks from redirect | Click events (buffer) |
| Analytics DB | Dashboards, analytics API | Clicks + aggregates |

**Deep dives:** [`database-design.md`](./database-design.md) · [`caching-strategy.md`](./caching-strategy.md) · [`analytics-pipeline.md`](./analytics-pipeline.md)

---

## HLD 1 — Conceptual (high level)

**File:** [`diagrams/hld-01-conceptual.drawio`](./diagrams/hld-01-conceptual.drawio)

Generic labels only — open in [diagrams.net](https://app.diagrams.net).

| Layer | Components (no vendor names) |
|-------|------------------------------|
| Client | Tenant apps, public browsers |
| DNS / Edge | DNS, CDN (optional) |
| Gateway | API Gateway → Load Balancer (sequential, management path) |
| Application | URL Management Service, URL Resolution Service |
| Cache | Distributed Cache |
| Database | Primary Database, Read Replica |
| Async | Message Queue, Analytics Store |

| Path | Flow |
|------|------|
| **Management** | Tenant → DNS → **API Gateway → Load Balancer** → UMS → Primary (write) + Cache (warm) |
| **Resolution** | Browser → DNS → CDN → Load Balancer → URS → Cache → Read Replica (miss) |
| **Analytics** | URS → Queue → Analytics Store (click events only) |

API Gateway is **sequential before** Load Balancer on Path A only — not parallel with CDN.

---

## HLD 2 — Detailed (technology)

**Source:** [`diagrams/hld-02-detailed.drawio`](./diagrams/hld-02-detailed.drawio) · **Export:** [`url-shortening-hld.drawio.png`](./url-shortening-hld.drawio.png) (shown above)

Draft stack — swap generic boxes for cloud icons in draw.io (see [`diagrams/README.md`](./diagrams/README.md)).

| Layer | Draft technology |
|-------|------------------|
| DNS / Edge | Route 53 / Cloud DNS · CloudFront (optional) |
| Gateway | API Gateway → ALB (mgmt path) · CDN → ALB (resolution path) |
| Application | URL Management Service · URL Resolution Service (Go/Java) |
| Cache | **Redis** |
| Database | **PostgreSQL** Primary + **Read Replica** (`links`, `tenants`) |
| Message queue | **Redis Streams** (project) → **Kafka** (ideal) |
| Analytics | **PostgreSQL** `click_events` (project) → **ClickHouse** (ideal) |
| Load testing | **k6** |

Record final picks in ADRs when decided.

---

## Diagrams & references

| Topic | Doc |
|-------|-----|
| User flows | [`user-journey.md`](./user-journey.md) |
| SQL vs NoSQL | [`database-design.md`](./database-design.md) |
| Cache policy | [`caching-strategy.md`](./caching-strategy.md) |
| Click pipeline | [`analytics-pipeline.md`](./analytics-pipeline.md) |
| ADRs | [`adr/`](./adr/) |

### FR / NFR → architecture

| Req | Influence |
|-----|-----------|
| FR-2 | Resolution + cache + read replica |
| FR-4 | `tenant_id` in DB and cache keys |
| FR-5 | Queue → analytics store, async |
| FR-6 | API Gateway → management path only |
| NFR-1 | Resolution service scales most |
| NFR-2 | Cache layer, optional CDN |
| NFR-5 | Write primary → warm cache |
