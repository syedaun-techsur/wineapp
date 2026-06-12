# SimpleWineApp

## What This Is

SimpleWineApp is a personal, single-user, mobile-first wine-collection web app that replaces spreadsheets with a structured, searchable digital cellar. It answers three questions fast: What wine do I have? Where is it stored? What should I drink next? MVP only — no multi-tenant, no AI features.

## Core Value

A single user can add, find, and manage their wine collection — including storage locations, drinking windows, and tasting notes — through a fast, mobile-friendly interface backed by a real PostgreSQL database.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **F0 Wine Inventory CRUD** — Add/view/edit/delete wines with all required fields (name, producer, vintage, type, grape, country/region, bottle size, quantity, storage location, purchase date/source/price, drinking window, notes). Validation: required fields, vintage 1900–current+1.
- [ ] **F1 Quantity & Bottle Status** — Per-wine quantity management with increment/decrement; bottle events (Consumed/Gifted/Opened) with per-wine event log; "Cellar Empty" state at quantity 0; consume/gift can prompt tasting note entry.
- [ ] **F2 Storage Locations** — User-defined named locations (create/rename/delete); one required location per wine; deleting a location flags affected wines as "Location Unknown" rather than breaking them.
- [ ] **F3 Search & Filter** — Client-side full-text search; filter by type/producer/country-region/vintage/grape/location/readiness/rating; dismissible filter chips; multiple sort options; session-persistent filter state.
- [ ] **F4 Tasting Notes & Ratings** — Multiple dated notes per wine covering appearance/aroma/flavor/finish; 5-star or 100-pt rating (user-configurable); would-buy-again flag; occasion and guest feedback fields; latest rating shown on wine cards; filterable by rating.
- [ ] **F5 Drinking Window** — Start/end year → automatic readiness status badges (Drink Now / Hold / Approaching Peak / Past Window / No Window Set); color-coded; filterable; recalculated each page load.
- [ ] **F6 Collection Dashboard** — Default landing page; summary stats (total bottles, unique wines, drink-now count, approaching-peak count); "Drink Now" shelf; breakdowns by type/region/decade; recently added/consumed; highest rated; all cards link to filtered list views.

### Out of Scope

- Multi-tenant / multi-user — MVP is single-user only; adds significant auth/data-isolation complexity
- AI/ML recommendations — deferred; no AI in MVP
- Mobile native app — web-first with mobile-first responsive design; native app is future work
- OAuth/social login — single user, no need for social auth in MVP
- Export/import (CSV/PDF) — deferred to future milestone
- Wine marketplace / e-commerce — out of scope entirely

## Context

- **Target user:** Single wine enthusiast replacing a spreadsheet with a proper app
- **Routes required:** Dashboard (`/`), Collection/Cellar list (`/cellar`), Wine detail (`/wines/[id]`), Add wine (`/wines/new`), Edit wine (`/wines/[id]/edit`), Tasting note form (`/wines/[id]/tasting-notes/new`), Storage locations (`/locations`)
- **Critical acceptance:** Every primary nav item must resolve to a real route — no dead links or 404s
- **Prior build failure to avoid:** A previous build shipped nav links to `/wines` and `/settings` which did not exist; nav must only link to implemented routes

## Constraints

- **Tech Stack**: Next.js 14 (App Router) + PostgreSQL — Next 14 cannot read `next.config.ts`, so config file MUST be `next.config.mjs` or `next.config.js`; NEVER `next.config.ts`
- **Container**: Full docker-compose stack required — `db` service (postgres:16 with healthcheck + named volume) and `app` service (built from Dockerfile, port 3000, depends_on db healthy); DATABASE_URL must use `db` as host (not `localhost`)
- **Auto-migration**: App container entrypoint runs `npm run migrate` before starting Next.js; SQL migrations in `db/` or `lib/migrations/`; zero manual steps after `docker compose up`
- **iframe compatibility**: Must NOT emit `X-Frame-Options: DENY` or CSP `frame-ancestors 'none'/'self'` — app must render in Pivota's preview iframe; omit frame-blocking headers entirely
- **UI/Brand**: USWDS foundation + TechSur brand overlay — Gold `#FBCA5C` accent (≤10% of any view), Black `#0A0A0A` / Bone `#FAFAF7` canvas, Montserrat 900 display font, Open Sans body, JetBrains Mono uppercase labels, 2px-radius uppercase buttons; mobile-first at 375px; WCAG 2.1 AA
- **Single user**: No authentication layer needed — personal app, no login flow

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Next.js 14 App Router | Specified in tech constraints | — Pending |
| PostgreSQL via docker-compose | Required for local dev; named volumes for persistence | — Pending |
| No authentication | Single-user personal app — no login screen needed | — Pending |
| `next.config.mjs` (not `.ts`) | Next 14 hard-errors on `.ts` config | — Pending |
| Auto-run migrations on container start | Zero-manual-steps requirement | — Pending |
| Client-side search/filter (F3) | Simpler, no server round-trips for filtering | — Pending |
| Rating system user-configurable (5-star vs 100-pt) | User preference stored in app settings | — Pending |

---
*Last updated: 2026-06-12 after initialization*
