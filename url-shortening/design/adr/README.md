# Architecture Decision Records (ADRs)

ADRs capture **important design decisions** — what we chose, why, and what we rejected. One decision per file, numbered sequentially.

---

## When to Write an ADR

Write an ADR when the choice:

- Is hard to reverse (database, cache tech, ID scheme)
- Has meaningful trade-offs (latency vs consistency, cost vs scale)
- Needs to be understood by future you or reviewers

Skip ADRs for trivial or easily changed choices (e.g. a specific log format).

---

## ADR Index

| ID | Title | Status | Date |
|----|-------|--------|------|
| — | *No ADRs yet — use template below* | — | — |

---

## How to Add an ADR

1. Copy [`000-adr-template.md`](./000-adr-template.md) to `NNN-short-title.md` (next number, kebab-case title).
2. Fill in context, decision, and consequences.
3. Add a row to the index table above.
4. Link the ADR from the relevant topic doc in `design/` (e.g. `database-design.md`).

**Status values:** `Proposed` · `Accepted` · `Deprecated` · `Superseded by ADR-NNN`
