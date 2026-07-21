# Analytics Pipeline — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Requirements

- Record click events on every redirect without blocking the redirect response
- Tenants query aggregates: clicks over time, top links, referrers
- Eventual consistency OK — up to ~5 minute delay for dashboards (per assumptions)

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
