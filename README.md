# System Design Portfolio

A structured collection of system design problems, requirements, brainstorm notes, and solution designs. Each problem lives in its own folder with a clear problem statement, non-functional requirements, and space for design artifacts as they are developed.

---

## Problems Index

| # | Problem | Folder | Status |
|---|---------|--------|--------|
| 1 | Multi-Tenant URL Shortening Service | [`url-shortening/`](./url-shortening/) | Problem statement + design plan |

---

## Folder Map

```
system-design-portfolio/
├── README.md                          ← You are here — portfolio index
│
└── url-shortening/                    ← Problem 1: URL Shortening
    ├── README.md                      ← Problem statement + design decision map
    └── design/                        ← Topic docs & ADRs (linked from README)
```

---

## How to Use This Portfolio

1. **Start at the root README** to find the problem you want to explore.
2. **Open [`design/system-architecture.md`](./url-shortening/design/system-architecture.md)** — HLD and stack choices (DB, cache, queue).
3. **Follow links in the decision map** to other `design/` topic docs and ADRs.
4. **Add solution artifacts** (API specs, diagrams, k6 scripts) in `solution/` as implementation progresses.

---

## Adding a New Problem

When adding a new system design problem:

1. Create a new folder under the root (e.g., `notification-service/`).
2. Add a `README.md` with the full problem statement, NFRs, and a design-decision map linking to `design/` docs.
3. Add a `design/` folder with topic planning docs and an `adr/` subfolder for decisions.
4. Update this root README with a new row in the Problems Index and an entry in the Folder Map.
