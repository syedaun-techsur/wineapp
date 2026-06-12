# TechArch: SimpleWineApp (wineapp)

**Version:** 1.0  
**Date:** 2026-06-12  
**Derived from:** PRD-wineapp.md v1.0, FRD-wineapp.md v1.0  
**Status:** Draft

---

## 1. Architectural Overview

### Pattern: Monolithic Next.js 14 App Router with PostgreSQL

SimpleWineApp uses a **server-rendered monolith** pattern. A single Next.js 14 App Router application handles both the UI (React Server Components + Client Components) and the API layer (App Router API routes under `app/api/`). There is no separate backend service — the database is accessed directly from Server Components and API route handlers using raw SQL via the `pg` Node.js driver.

This pattern is chosen because:
- The app is single-user; horizontal scaling is not required
- Next.js 14 App Router enables server-side rendering with direct DB access, eliminating a separate BFF layer
- Docker Compose provides a simple, reproducible two-service stack
- Operational complexity is minimized: one build artifact, one config surface

### Rendering Strategy

| Page | Strategy | Reason |
|------|----------|--------|
| `/` (Dashboard) | Server Component | Aggregate queries; server-side only |
| `/cellar` | Server Component + Client Component | Initial fetch server-side; filtering client-side |
| `/wines/[id]` | Server Component | Read-only detail render |
| `/wines/new` | Server Component shell + Client Component form | Location dropdown populated server-side |
| `/wines/[id]/edit` | Server Component shell + Client Component form | Pre-populated from server |
| `/wines/[id]/tasting-notes/new` | Server Component shell + Client Component form | Wine context from server |
| `/locations` | Server Component + Client Component | Inline rename interactions |

---

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     Docker Compose Network                       │
│                                                                 │
│  ┌──────────────────────────────────────┐                       │
│  │          app (Node.js / Next.js 14)  │◄── :3000 ─── Browser │
│  │                                      │                       │
│  │  ┌────────────────────────────────┐  │                       │
│  │  │       App Router (app/)        │  │                       │
│  │  │                                │  │                       │
│  │  │  Pages (Server Components)     │  │                       │
│  │  │  ┌──────────┐ ┌─────────────┐ │  │                       │
│  │  │  │Dashboard │ │ Cellar List │ │  │                       │
│  │  │  │  /       │ │  /cellar    │ │  │                       │
│  │  │  └──────────┘ └─────────────┘ │  │                       │
│  │  │  ┌──────────┐ ┌─────────────┐ │  │                       │
│  │  │  │Wine CRUD │ │  Locations  │ │  │                       │
│  │  │  │/wines/.. │ │ /locations  │ │  │                       │
│  │  │  └──────────┘ └─────────────┘ │  │                       │
│  │  │                                │  │                       │
│  │  │  API Routes (app/api/)         │  │                       │
│  │  │  ┌──────────────────────────┐ │  │                       │
│  │  │  │ /api/wines               │ │  │                       │
│  │  │  │ /api/wines/[id]          │ │  │                       │
│  │  │  │ /api/wines/[id]/bottle-  │ │  │                       │
│  │  │  │   events                 │ │  │                       │
│  │  │  │ /api/wines/[id]/quantity │ │  │                       │
│  │  │  │ /api/wines/[id]/tasting- │ │  │                       │
│  │  │  │   notes                  │ │  │                       │
│  │  │  │ /api/locations           │ │  │                       │
│  │  │  │ /api/locations/[id]      │ │  │                       │
│  │  │  │ /api/settings            │ │  │                       │
│  │  │  │ /api/dashboard           │ │  │                       │
│  │  │  └──────────────────────────┘ │  │                       │
│  │  │                                │  │                       │
│  │  │  DB Layer (lib/db/)            │  │                       │
│  │  │  ┌──────────────────────────┐ │  │                       │
│  │  │  │  pg Pool (max: 10)        │ │  │                       │
│  │  │  │  Parameterized queries    │ │  │                       │
│  │  │  └──────────────────────────┘ │  │                       │
│  │  └────────────────────────────────┘  │                       │
│  └──────────────────────────────────────┘                       │
│                        │ DATABASE_URL=                           │
│                        │ postgres://wineapp:wineapp@db:5432/..   │
│  ┌─────────────────────▼────────────────┐                       │
│  │       db (postgres:16)               │                       │
│  │                                      │                       │
│  │  Tables:                             │                       │
│  │  • storage_locations                 │                       │
│  │  • wines                             │                       │
│  │  • bottle_events                     │                       │
│  │  • tasting_notes                     │                       │
│  │  • app_settings                      │                       │
│  │                                      │                       │
│  │  Volume: postgres_data               │                       │
│  └──────────────────────────────────────┘                       │
└─────────────────────────────────────────────────────────────────┘
```

---

### Deployment Topology

```
Host Machine
└── docker compose up
    ├── db  (postgres:16)
    │   ├── Internal port: 5432 (not exposed to host)
    │   ├── Volume: postgres_data → /var/lib/postgresql/data
    │   └── Healthcheck: pg_isready -U wineapp
    │
    └── app  (Dockerfile → node:20-alpine)
        ├── Exposed port: 3000 → host:3000
        ├── Entrypoint: npm run migrate && npm start
        ├── depends_on: db (condition: service_healthy)
        └── Env: DATABASE_URL=postgres://wineapp:wineapp@db:5432/wineapp
```

### Key Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | Next.js 14 App Router | Required by spec; Server Components provide direct DB access |
| Config file | `next.config.mjs` | Next 14 hard-errors on `next.config.ts`; `.mjs` is required |
| Database driver | `pg` (node-postgres) with connection pool | Lightweight; raw SQL is transparent; no ORM overhead |
| Migration strategy | Plain SQL files in `db/`; Node.js runner in `scripts/migrate.js` | Simple, transparent, idempotent; no migration framework dependency |
| Auth | None | Single-user personal app; no login required |
| Frame headers | Omitted | App embeds in Pivota iframe; X-Frame-Options DENY / CSP frame-ancestors must NOT be emitted |
| Client-side filtering | All F3 filter/sort on client | Instant UX; 200-wine collection fits in memory; no API round-trips for filtering |
| Quantity atomicity | Single DB transaction (UPDATE + INSERT) | Prevents quantity/event log divergence under any failure mode |

---
