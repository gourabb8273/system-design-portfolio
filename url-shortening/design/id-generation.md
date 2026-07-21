# ID / Short-Code Generation — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Requirements

- Unique `(tenant_id, short_code)` pair
- Short, URL-safe codes (6–8 chars, Base62 typical)
- Support **custom aliases** chosen by user (no generation)
- No collisions under concurrent creates at project write RPS (100+ req/s)

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Generation strategy | Counter + Base62, Snowflake-style ID, random + retry, pre-allocated pools | — |
| 2 | Coordination | Single DB sequence, Redis INCR, distributed ID service | — |
| 3 | Custom alias handling | Same `links` table; validate reserved words | — |
| 4 | Code length | Fixed 7 vs variable 6–8 vs grow on exhaustion | — |
| 5 | Case sensitivity | Lowercase only vs mixed Base62 | — |

---

## Option Sketches

**Counter + Base62** — monotonic counter per tenant or global; encode to fixed-width string. Predictable length; need distributed counter.

**Hash (URL + salt) + truncate** — risk of collision; need retry loop.

**Random Base62 + DB unique constraint** — simple; retries on conflict; fine at moderate write rates.

---

## Open Questions

1. Global vs per-tenant counter namespaces?
2. Reserve short codes (e.g. `/api`, `/admin`)?
3. How to handle tenant exhaustion of 7-char space?

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
