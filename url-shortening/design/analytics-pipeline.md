# Analytics Pipeline — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## What goes in the Analytics Store?

**Not** short URL mappings — those stay in Primary / `links` table.

**Click events** — one row (or event) per redirect:

| Field | Example |
|-------|---------|
| `link_id` / `short_code` | which link was clicked |
| `tenant_id` | who owns the link |
| `timestamp` | when |
| `referrer` | where user came from |
| `user_agent` | browser / device |
| `geo` | country / region (approx) |

Plus **aggregates** for dashboards (optional, pre-computed):

- clicks per link per day  
- clicks per tenant per hour  
- top referrers  

---

## Why not Primary or Read Replica?

| Store | Used for | Problem if we put clicks there |
|-------|----------|--------------------------------|
| **Primary** | Link CRUD — small, critical writes | Every click = INSERT at 5K–100K/s → floods DB, slows create/update URL, risks redirect path (FR-5) |
| **Read Replica** | SELECT `short_code` → `long_url` on cache miss | Replicas are for **link lookups**, not append-only click firehose; heavy analytics queries steal I/O from Resolution |
| **Analytics Store** | Append-only click data + aggregates | Built for **high write volume** and **range/aggregate queries** — different job |

**Volume comparison:**

| Data | How often | Project scale |
|------|-----------|---------------|
| Links (Primary) | ~100 creates/s | ~1M rows total |
| Clicks (Analytics) | **every redirect** ~5K/s | **432M+ events/day** |

Same PostgreSQL *can* hold a `click_events` table for **portfolio / small scale** — but it’s a separate table and fed **async via queue**, never on the redirect hot path. At ideal scale → dedicated store (ClickHouse, TimescaleDB, S3 + batch).

```
URL Resolution → 302 immediately
              → drop event in Queue (async)
              → consumer writes Analytics Store

Primary / Replica → only links + tenants (OLTP)
```

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Event capture | Async fire-and-forget, message queue, log stream | — |
| 2 | Queue / stream tech | Kafka, Redis Streams, SQS, RabbitMQ | — |
| 3 | Raw event storage | Same OLTP DB, column store, S3 + Parquet | — |
| 4 | Aggregation | Real-time rollups in Redis, batch jobs, materialized views | — |
| 5 | Redirect path overhead | Target: < 1 ms added latency for event publish | — |

---

## Draft Flow *(sketch)*

```
Redirect handler → return 302 immediately
                 → publish event { link_id, tenant_id, ts, referrer, ua, geo }
                 → consumer → raw store → rollup job → query API
```

---

## Open Questions

1. Sample clicks under extreme load vs drop events?
2. Per-tenant analytics API pagination and date-range limits?
3. Retention policy for raw events (30d, 1y)?

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
