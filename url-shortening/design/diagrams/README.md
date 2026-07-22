# Architecture Diagrams (draw.io)

Open in [diagrams.net](https://app.diagrams.net) — **File → Open**.

**Layout:** two-path design — Path A and Path B, shared data plane at bottom. **DNS drawn twice** (same label & color, `(same)`) — one per path, no cross-path arrows. Gateway → LB sequential on Path A only.

| Diagram | File | Purpose |
|---------|------|---------|
| **HLD 1 — Conceptual** | [`hld-01-conceptual.drawio`](./hld-01-conceptual.drawio) | Generic labels — Cache, Database, Message Queue |
| **HLD 2 — Detailed** | [`hld-02-detailed.drawio`](./hld-02-detailed.drawio) | PostgreSQL, Redis, Redis Streams, ClickHouse |

## Adding icons in draw.io

1. Open the diagram in diagrams.net  
2. **More shapes** (bottom left) → enable **AWS**, **GCP**, **Azure**, or **Kubernetes** libraries  
3. Replace generic boxes with icons (e.g. RDS, ElastiCache, SQS/Kafka)  
4. Or use **Insert → Image** for official logos  

Suggested icon mapping (HLD 2):

| Component | draw.io / cloud icon |
|-----------|----------------------|
| PostgreSQL Primary | Database / RDS / PostgreSQL logo |
| Read Replica | RDS read replica |
| Redis | ElastiCache / Memorystore / Redis logo |
| Message Queue | Redis Streams / SQS / Kafka |
| Analytics Store | PostgreSQL table / ClickHouse / BigQuery |

## Export

For README or slides: **File → Export as → PNG / SVG / PDF**
