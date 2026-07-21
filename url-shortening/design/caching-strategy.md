# Caching Strategy — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Why Caching Matters Here

Redirect is the hot path (~100:1 read vs write). Target: serve most redirects from cache with **p99 ≤ 50 ms** (ideal) under load. Power-law traffic means ~20% of links see ~80% of hits — cache effectiveness is critical.

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Cache technology | Redis (cluster), Memcached, in-process (Caffeine/Go cache), CDN edge | — |
| 2 | Cache key design | `{tenant_id}:{short_code}` → long URL + metadata | — |
| 3 | TTL policy | Fixed TTL, link `expires_at` aware, sliding TTL on hit | — |
| 4 | Invalidation | On update/delete: explicit delete; lazy expiry | — |
| 5 | Cache-aside vs read-through | Who loads on miss — app vs cache layer | — |
| 6 | Hot-key mitigation | Local L1 + Redis L2, replica reads, pre-warm viral links | — |
| 7 | CDN usage | CloudFront/Fastly in front for ideal scale; optional for project | — |

---

## Proposed Cache Layers *(draft)*

```
Client → [CDN edge] → [App L1 cache] → [Redis cluster] → [Database]
              ↑              ↑                ↑
         optional       per-instance      shared, tenant-aware keys
         for ideal      hot keys
```

---

## Cache Entry Shape *(sketch)*

```json
{
  "long_url": "https://...",
  "expires_at": "2026-12-31T00:00:00Z",
  "http_status": 302
}
```

---

## Open Questions

1. Cache negative results (404 for unknown code) to prevent DB hammering?
2. How long to cache expired-link responses after TTL fires?
3. Target cache hit ratio for project load test — 90%? 95%?
4. Eviction policy under memory pressure — LRU vs LFU?

---

## Load-Test Tie-In

Document cache hit ratio in k6/Locust runs (see NFR-8 in [`../README.md`](../README.md)). Compare redirect latency with warm vs cold cache.

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
