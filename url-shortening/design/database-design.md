# Database Design — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Read-heavy — does that mean NoSQL?

**Redirect is read-heavy (~100:1)**, but the **database is not the main read path** — **Redis** is. DB only serves cache misses and CRUD.

```
Resolution request → Redis (hot) → miss? → DB read replica
Management request → DB primary (write)
```

So “read-heavy” here means **optimize reads with cache + replicas**, not automatically “pick NoSQL.”

---

## SQL vs NoSQL for URL shortening

| | SQL (PostgreSQL) | NoSQL (DynamoDB, Cassandra, MongoDB) |
|---|------------------|----------------------------------------|
| **Lookup pattern** | Indexed `SELECT` by `(tenant_id, short_code)` | Natural key-value / partition key — very fast at huge scale |
| **Read-heavy redirects** | Good **with Redis in front**; replica for miss path | Strong if DB **is** the read path (millions QPS, no cache) |
| **Writes (CRUD)** | Strong — transactions, `UNIQUE`, updates | Weaker — conditional writes, no easy multi-row transactions |
| **Multi-tenant** | Row-level `tenant_id` + constraints (FR-4) | Partition key design must encode tenant |
| **Link list, expiry, analytics queries** | Easy — SQL, indexes, aggregations | Harder — denormalize or separate store |
| **Read-after-write (NFR-5)** | Primary write → warm Redis | Eventually consistent unless careful |
| **Scale reads** | Read replicas + connection pooling | Built-in horizontal partition / shard |
| **Ideal 100K redirect/s** | Needs Redis + replicas (maybe shard later) | DynamoDB/Cassandra fits pure lookup at edge |

### Who wins what?

| Workload | Best fit | Why |
|----------|----------|-----|
| **Hot redirect lookup** | **Redis** (cache) | Sub-ms; absorbs 95%+ of reads — not SQL vs NoSQL debate |
| **Cache miss lookup** | SQL or NoSQL both OK | Single-key read; indexed SQL is fast enough at project scale |
| **Create / update / delete URL** | **SQL** | FR-1, FR-3, FR-4 — uniqueness, TTL, tenant isolation |
| **List tenant links, analytics API** | **SQL** (or separate OLAP) | Range queries, aggregates |
| **Billions of click events** | **Neither as primary OLTP** | Queue → ClickHouse / S3 / separate analytics DB (FR-5) |

### Draft pick: PostgreSQL (SQL) + Redis

| Layer | Tech | Role |
|-------|------|------|
| Cache | Redis | **Read-heavy redirect path** — primary for Resolution Service |
| OLTP | PostgreSQL primary | Writes — URL Management Service |
| Read | PostgreSQL replica | Resolution on cache miss only |
| Analytics | Queue + separate store | Click events — not main `links` table |

**Why not NoSQL-only for links?** Possible at ideal scale (DynamoDB keyed by `tenant_id + short_code`), but we also need CRUD, constraints, and tenant queries — SQL fits one store for **links + tenants**. NoSQL shines if we split: SQL for management, DynamoDB read model for resolution (more complexity — consider at ideal tier only).

---

## What We Need the Database For

| Data | Access pattern | Volume (project → ideal) |
|------|----------------|---------------------------|
| Short links (code → long URL, tenant, TTL, metadata) | Write on create/update; read on redirect (if cache miss) | 1M+ → 100M+ rows |
| Tenants & config | Low read/write | 100+ → 10K+ rows |
| Users / API keys | Auth lookups | Small |
| Click events (raw) | Append-only write; aggregated read for dashboards | High write; large over time |

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Primary store | **PostgreSQL (draft)** — see SQL vs NoSQL above; DynamoDB at ideal scale | — |
| 2 | Tenant isolation model | Row-level `tenant_id`, schema-per-tenant, DB-per-tenant | — |
| 3 | Short-code uniqueness | Composite unique `(tenant_id, short_code)` | — |
| 4 | Sharding / partitioning key | `tenant_id`, `short_code` hash, time-based | — |
| 5 | Analytics storage | Same DB, separate OLAP (ClickHouse), time-series, S3 + batch | — |
| 6 | Read replica strategy | Primary + N replicas for redirect lookups | — |

---

## Draft Schema *(sketch — not final)*

```
tenants
  id, name, config_json, created_at

links
  id, tenant_id, short_code, long_url, expires_at, created_at, updated_at
  UNIQUE (tenant_id, short_code)

click_events  (or separate analytics store)
  id, link_id, tenant_id, ts, referrer, user_agent, geo
```

---

## Indexing Considerations

- Redirect lookup: `(tenant_id, short_code)` — must be fast; this is the fallback when cache misses.
- Tenant link list: `(tenant_id, created_at DESC)`.
- Expired link cleanup: `(expires_at)` for batch job or TTL index.

---

## Open Questions

1. Store long URLs inline or deduplicate by hash across a tenant?
2. Soft delete vs hard delete for links?
3. How to migrate / expand shards as link count grows?

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
