# Database Design — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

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
| 1 | Primary store | PostgreSQL, DynamoDB, Cassandra, MySQL + sharding | — |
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
