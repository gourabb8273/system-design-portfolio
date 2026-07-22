# User Journey — Two Paths

**Status:** Planned  
**Infrastructure (layers):** [`system-architecture.md`](./system-architecture.md)  
**Requirements:** [`../README.md`](../README.md)

Two flows — **URL Management** (tenant CRUD) and **URL Resolution** (public fetch + 302).

---

## Path 1 — Tenant: long URL → short URL

Tenant submits a long URL; **URL Management Service** returns a short URL.

```mermaid
sequenceDiagram
  participant C as Client
  participant DNS as DNS
  participant GW as API Gateway
  participant LB as Load Balancer
  participant UMS as URL Management Service
  participant DB as PostgreSQL Primary
  participant R as Redis

  C->>DNS: resolve short.io
  C->>GW: POST /v1/links { long_url }
  GW->>GW: auth + rate limit
  GW->>LB: forward
  LB->>UMS: route
  UMS->>UMS: generate short_code
  UMS->>DB: INSERT link
  DB-->>UMS: OK
  UMS->>R: warm cache
  UMS-->>C: 201 { short_url }
```

**Service:** URL Management Service · **DB:** primary (write)

---

## Path 2 — Public: short URL → long URL

Anyone clicks a short URL; **URL Resolution Service** fetches the long URL and returns 302.

```mermaid
sequenceDiagram
  participant C as Client
  participant DNS as DNS
  participant CDN as CDN
  participant LB as Load Balancer
  participant URS as URL Resolution Service
  participant R as Redis
  participant REP as Read Replica
  participant Q as Message Queue

  C->>DNS: resolve short.io/abc12X
  C->>CDN: GET /abc12X
  CDN->>LB: cache miss
  LB->>URS: route
  URS->>R: GET tenant:code
  alt cache hit
    R-->>URS: long_url
  else cache miss
    URS->>REP: SELECT only
    REP-->>URS: long_url
    URS->>R: SET warm cache
  end
  URS-->>C: 302 → long URL
  URS->>Q: click event (async)
```

**Service:** URL Resolution Service · **Read path:** Redis first → **Read Replica** on miss (never Primary)

---

## Side by side

| | Path 1 — Management | Path 2 — Resolution |
|---|---------------------|---------------------|
| **Service** | URL Management Service | URL Resolution Service |
| **Job** | Create / manage links | Fetch short code → long URL |
| **Who** | Tenant (authenticated) | Anyone (public) |
| **Auth** | Yes | No |
| **Traffic** | Low (writes) | High (reads) |
| **DB** | **Primary** (writes) | **Read Replica** (SELECT on cache miss) |
| **Redis** | Warm on write | Read first on fetch |

---

## Why two services

- **Different names, different jobs** — CRUD vs fetch/lookup
- **Different volume** — 100:1 read:write (NFR-1)
- **Same database** — one `links` table; split services, not split data
