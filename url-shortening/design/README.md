# Design Plan — Multi-Tenant URL Shortening Service

> **Requirements & decision map:** [`../README.md`](../README.md)  
> **Decisions (ADRs):** [`adr/`](./adr/)

This folder is where we **plan, brainstorm, and record** the system design before and during implementation. Each topic doc captures context, options, and open questions; finalized choices move into an **ADR** (Architecture Decision Record).

---

## Design Workflow

```
README.md (requirements)  →  design/*.md (explore & plan)  →  adr/NNN-*.md (decide)  →  solution/ (implement)
```

1. Read requirements and the decision map in [`../README.md`](../README.md).
2. Work through topic docs below — list options, trade-offs, sketches.
3. When a decision is made, write an ADR in `adr/` and link it from the topic doc and README decision tables.
4. Final diagrams, APIs, and load-test results land in `solution/` *(future)*.

---

## Topic Documents

| Document | What to decide | Status |
|----------|----------------|--------|
| [`database-design.md`](./database-design.md) | Store choice, schema, indexing, sharding, tenant isolation | Planned |
| [`caching-strategy.md`](./caching-strategy.md) | Cache layers, TTL, invalidation, hot-key handling | Planned |
| [`security-and-encryption.md`](./security-and-encryption.md) | TLS, secrets, encryption at rest, API auth | Planned |
| [`id-generation.md`](./id-generation.md) | Short-code algorithm, collision handling, custom aliases | Planned |
| [`analytics-pipeline.md`](./analytics-pipeline.md) | Click event capture, async processing, storage | Planned |
| [`api-design.md`](./api-design.md) | REST endpoints, redirect vs write path separation | Planned |

---

## Architecture Decision Records (ADRs)

| ID | Title | Status |
|----|-------|--------|
| — | *No decisions recorded yet* | — |

See [`adr/README.md`](./adr/README.md) for the ADR template and how to add a new record.

---

## High-Level Areas Still to Sketch

- [ ] System context diagram (actors, external systems)
- [ ] Component diagram (redirect service, API service, cache, DB, queue)
- [ ] Read path sequence (redirect flow)
- [ ] Write path sequence (create link flow)
- [ ] Data flow for analytics (async, non-blocking)
- [ ] Capacity estimate (storage, QPS, cache size) vs project & ideal targets
- [ ] Failure modes & degradation (cache miss storm, DB slow, queue backlog)

---

## Brainstorm Notes

Use this space or add dated files (e.g. `notes/2026-07-22-brainstorm.md`) for raw ideas before they become ADRs.

*Nothing captured yet.*
