# API Design — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Service Boundaries *(draft)*

| Path | Purpose | Scale profile |
|------|---------|---------------|
| Redirect service | `GET /{short_code}` → 302 | Read-heavy, ultra-low latency |
| Admin / API service | CRUD links, analytics, tenant config | Write + query, auth required |

May be separate deployables or same app with different route groups — **decide in ADR**.

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Split redirect vs API | Monolith vs two services | — |
| 2 | API style | REST, gRPC (internal), GraphQL (unlikely here) | — |
| 3 | Tenant routing | Subdomain (`tenant.short.io`), path prefix, header `X-Tenant-ID` | — |
| 4 | Redirect status code | 301 permanent vs 302 temporary | — |
| 5 | Rate limiting | Per-tenant quotas on create and resolve | — |
| 6 | Versioning | `/v1/links` prefix | — |

---

## Draft Endpoints *(sketch)*

```
POST   /v1/links              Create short URL
GET    /v1/links              List tenant links
GET    /v1/links/{code}       Get link metadata
PATCH  /v1/links/{code}       Update (long URL, expiry)
DELETE /v1/links/{code}       Delete link
GET    /v1/analytics/links/{code}   Click stats

GET    /{short_code}          Public redirect (no auth)
```

---

## Open Questions

1. Custom domain routing — how does redirect service resolve tenant from host?
2. Bulk create API needed?
3. OpenAPI spec location — `solution/openapi.yaml`?

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
