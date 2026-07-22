# Multi-Tenant URL Shortening Service

> **Folder:** [`url-shortening/`](./)  
> **Design plan & ADRs:** [`design/`](./design/) · [`design/adr/`](./design/adr/)

---

## Context

Build a SaaS URL shortening platform used by multiple organizations (tenants). Each tenant manages their own branded short links, tracks click analytics, and configures link behavior — all without visibility into other tenants' data.

The platform must support millions of short links across thousands of tenants while serving redirect traffic that is **10–100× heavier** than write traffic.

---

## Functional Requirements

### FR-1: Short URL Creation
- A tenant user submits a long URL and receives a shortened URL.
- The system generates a unique short code (e.g., `https://short.io/abc12X`) scoped to the tenant.
- Support optional **custom aliases** (e.g., `https://short.io/my-promo`) when the alias is available within the tenant's namespace.

### FR-2: URL Redirection
- When a user visits a short URL, the system resolves it and returns an **HTTP 301/302 redirect** to the original long URL.
- Redirect must work for both system-generated codes and custom aliases.

### FR-3: Link Management
- Tenants can **list, update, and delete** their short links.
- Tenants can set an **expiration date/TTL** on a link; expired links return a configurable response (404 or custom landing page).

### FR-4: Multi-Tenancy & Isolation
- Each tenant has a unique identifier and isolated link namespace.
- A short code is unique **within a tenant**, not globally (unless using a shared/custom domain model).
- Tenants cannot read, modify, or redirect through another tenant's links.
- Per-tenant configuration: default TTL, custom domain (optional), rate limits, branding.

### FR-5: Click Analytics
- Record each redirect event: timestamp, referrer, user-agent, geo (approximate), link ID.
- Tenants can query aggregated analytics (clicks over time, top links, referrers).
- Analytics collection must **not block or slow down** the redirect path.

### FR-6: Authentication & Authorization
- Tenant users authenticate via API key or OAuth.
- Role-based access within a tenant (admin vs. member) for link CRUD operations.

---

## Non-Functional Requirements

### NFR-1: Scalability

Scale targets are split into two tiers: **project** (what we build and validate) and **ideal** (production north star the design should not block).

| Dimension | Project Target *(build & prove)* | Ideal Target *(design toward)* |
|-----------|----------------------------------|--------------------------------|
| Tenants | **100+** | **10,000+** |
| Active short links | **1M+** | **100M+** |
| Redirect throughput (peak) | **5,000+ req/s** | **100,000+ req/s** |
| Link creation throughput (peak) | **100+ req/s** | **1,000+ req/s** |

- Horizontal scaling must be a first-class design constraint — scale out, not up.
- Project targets must be **validated with load and performance tests** (k6, Locust, Gatling); the design should explain how the same architecture reaches ideal targets with more instances, shards, and cache capacity.

### NFR-2: Read Throughput & Latency
- Redirect is the hot path — optimize aggressively.
- **p99 redirect latency ≤ 50 ms** (ideal); **≤ 100 ms** under project-target load without CDN.
- **p99 link creation latency ≤ 200 ms** (ideal); **≤ 300 ms** for project-target write RPS.

### NFR-3: Availability & Durability
- **99.99% uptime** (ideal) for redirect; **99.9%** minimum under project-target load during perf tests.
- No data loss for created links; graceful degradation with cache during partial outages.

### NFR-4: Tenant Isolation
- Strict data isolation at storage and API layers.
- No cross-tenant leakage in queries, caches, or logs.
- Per-tenant rate limiting and quota enforcement.

### NFR-5: Consistency
- Short URL **immediately resolvable** after create (read-after-write on redirect path).
- Eventual consistency OK for analytics aggregation.

### NFR-6: Security
- Validate and sanitize long URLs; optional blocklist for malicious domains.
- HTTPS everywhere; custom domains with TLS termination.
- Prevent short-code enumeration where feasible.

### NFR-7: Observability
- Per-tenant and global metrics: redirect QPS, error rates, latency percentiles, cache hit ratio.
- Distributed tracing on the redirect path.

### NFR-8: Load & Performance Testing
- Prove project scale targets (NFR-1) with **load** and **performance** tests before design is complete.
- Primary tool: **k6**; alternatives: Locust, Gatling, JMeter.
- Minimum scenarios: redirect soak, write burst, mixed 100:1 workload, spike/stress, hot-key skew.
- Document: RPS, p50/p95/p99, error rate, cache hit ratio, CPU/memory at peak.
- Store scripts and results in `solution/load-tests/` *(future)*.

---

## Assumptions

- Average long URL length: ~500 characters.
- Short code length: 6–8 alphanumeric characters (Base62 or similar).
- Read-to-write ratio: **100:1** (redirects : creations).
- 80% of redirect traffic hits **20% of links** (power-law / hot-key distribution).
- Analytics dashboards: up to **5-minute** processing delay is acceptable.

---

## Out of Scope (initial design)

- Link preview / metadata scraping (title, favicon)
- A/B testing or conditional redirects
- QR code generation
- Billing and subscription management

---

## Required Design Decisions

Start with **[`design/system-architecture.md`](./design/system-architecture.md)** (HLD) to choose the overall stack — DB, cache, queue, service layout — then drill into topic docs for detail.

Each requirement and open question maps to a **design topic doc** (explore options) and eventually an **ADR** (record the decision).

### System architecture (HLD)

| Topic | Design doc | ADR |
|-------|------------|-----|
| Overall HLD — draw.io diagrams (conceptual + detailed stack) | [`design/diagrams/`](./design/diagrams/) · [`design/system-architecture.md`](./design/system-architecture.md) | — |
| User journeys — tenant path & public redirect path | [`design/user-journey.md`](./design/user-journey.md) | — |

### Requirements → Design docs

| Req | Topic | Design doc | ADR |
|-----|-------|------------|-----|
| FR-1 | Short-code generation, custom aliases | [`design/id-generation.md`](./design/id-generation.md) | — |
| FR-2 | Redirect path, HTTP status, low latency | [`design/api-design.md`](./design/api-design.md) · [`design/caching-strategy.md`](./design/caching-strategy.md) | — |
| FR-3 | Link CRUD, expiration, schema | [`design/database-design.md`](./design/database-design.md) · [`design/api-design.md`](./design/api-design.md) | — |
| FR-4 | Tenant isolation, namespace, config | [`design/database-design.md`](./design/database-design.md) · [`design/security-and-encryption.md`](./design/security-and-encryption.md) | — |
| FR-5 | Async click capture, rollups, storage | [`design/analytics-pipeline.md`](./design/analytics-pipeline.md) | — |
| FR-6 | API keys, OAuth, RBAC | [`design/security-and-encryption.md`](./design/security-and-encryption.md) · [`design/api-design.md`](./design/api-design.md) | — |
| NFR-1 | Store choice, sharding, horizontal scale | [`design/system-architecture.md`](./design/system-architecture.md) · [`design/database-design.md`](./design/database-design.md) · [`design/caching-strategy.md`](./design/caching-strategy.md) | — |
| NFR-2 | Cache layers, CDN, redirect hot path | [`design/caching-strategy.md`](./design/caching-strategy.md) | — |
| NFR-3 | Cache fallback, replica strategy | [`design/caching-strategy.md`](./design/caching-strategy.md) · [`design/database-design.md`](./design/database-design.md) | — |
| NFR-4 | Row-level isolation, cache key scoping | [`design/database-design.md`](./design/database-design.md) · [`design/security-and-encryption.md`](./design/security-and-encryption.md) | — |
| NFR-5 | Read-after-write, cache invalidation | [`design/caching-strategy.md`](./design/caching-strategy.md) · [`design/database-design.md`](./design/database-design.md) | — |
| NFR-6 | TLS, encryption at rest, API key hashing | [`design/security-and-encryption.md`](./design/security-and-encryption.md) | — |
| NFR-7 | Metrics, tracing on redirect path | [`design/api-design.md`](./design/api-design.md) · [`design/analytics-pipeline.md`](./design/analytics-pipeline.md) | — |
| NFR-8 | k6 profiles, load-test scenarios | [`design/caching-strategy.md`](./design/caching-strategy.md) · `solution/load-tests/` *(future)* | — |

### Key questions → Design docs

| # | Question | Design doc | ADR |
|---|----------|------------|-----|
| 1 | How to generate short codes — hash, counter + Base62, or pre-allocated pools? | [`design/id-generation.md`](./design/id-generation.md) | — |
| 2 | Where to cache hot redirects — CDN, in-process, Redis? | [`design/caching-strategy.md`](./design/caching-strategy.md) | — |
| 3 | How to enforce tenant isolation — row-level ID, schema-per-tenant, separate keyspaces? | [`design/database-design.md`](./design/database-design.md) · [`design/security-and-encryption.md`](./design/security-and-encryption.md) | — |
| 4 | How to handle hot keys (viral links) without overloading one cache shard? | [`design/caching-strategy.md`](./design/caching-strategy.md) | — |
| 5 | How to collect analytics without slowing redirects — queue, fire-and-forget? | [`design/analytics-pipeline.md`](./design/analytics-pipeline.md) | — |
| 6 | What k6/Locust profile simulates 100:1 read:write and hot-key skew? | [`design/caching-strategy.md`](./design/caching-strategy.md) · `solution/load-tests/` | — |
| 7 | At what RPS does redirect path saturate — cache, DB, or app first? | [`design/caching-strategy.md`](./design/caching-strategy.md) · [`design/database-design.md`](./design/database-design.md) | — |
| 8 | What encryption at rest — API keys only, or long URLs too? | [`design/security-and-encryption.md`](./design/security-and-encryption.md) | — |
| 9 | Monolith vs separate URL Management & URL Resolution services? | [`design/system-architecture.md`](./design/system-architecture.md) · [`design/api-design.md`](./design/api-design.md) | — |

When a decision is made, add an ADR in [`design/adr/`](./design/adr/) using [`000-adr-template.md`](./design/adr/000-adr-template.md) and update the **ADR** column above.

---

## Folder Map

```
url-shortening/
├── README.md                          ← You are here — problem statement + decision map
├── design/
│   ├── README.md                      ← Design workflow & topic index
│   ├── system-architecture.md         ← HLD index (conceptual + detailed)
│   ├── diagrams/                      ← draw.io diagrams (open in diagrams.net)
│   │   ├── hld-01-conceptual.drawio
│   │   └── hld-02-detailed.drawio
│   ├── user-journey.md                ← Two paths (tenant · public)
│   ├── database-design.md
│   ├── caching-strategy.md
│   ├── security-and-encryption.md
│   ├── id-generation.md
│   ├── analytics-pipeline.md
│   ├── api-design.md
│   └── adr/
│       ├── README.md                  ← ADR index
│       └── 000-adr-template.md
└── solution/                          ← Future: final design, APIs, k6 scripts
```

---

## Design Workflow

```
README (requirements)  →  design/system-architecture.md (HLD)  →  design/*.md (detail)  →  design/adr/ (decide)  →  solution/ (build & test)
```

1. Start here for full requirements and the decision map.
2. Open **`design/system-architecture.md`** — pick DB, cache, queue, and service layout.
3. Drill into linked topic docs for each layer.
4. Record final choices as ADRs; link them back in the tables above.
5. Implement and load-test; store artifacts under `solution/`.
