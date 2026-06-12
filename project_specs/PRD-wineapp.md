# PRD: SimpleWineApp
**Project Acronym:** wineapp
**Version:** 1.0
**Date:** 2026-06-12
**Status:** Draft

---

## 1. Executive Summary

SimpleWineApp is a personal, single-user, mobile-first web application that replaces spreadsheets as the tool of choice for managing a private wine collection. It answers three questions immediately: *What wine do I have? Where is it stored? What should I drink next?* Built on Next.js 14 + PostgreSQL and deployed via Docker Compose, it delivers a fast, structured, searchable digital cellar with full CRUD, drinking-window intelligence, tasting notes, and a real-time dashboard — all without login friction.

---

## 2. Problem Statement

Wine collectors who maintain their cellars in spreadsheets face a growing set of friction points as their collections grow:

- **No at-a-glance readiness intelligence.** Spreadsheets cannot automatically flag bottles that are in their drinking window versus those that still need time.
- **Quantity tracking is error-prone.** Incrementing a cell manually and recording consumption events are two separate manual steps; most people skip the event log entirely.
- **Storage location management is informal.** Rack positions and locations are tracked inconsistently or not at all, making retrieval slow.
- **Tasting notes are scattered.** Notes live in a notes column, a separate document, or a third-party app — never co-located with the wine record.
- **No fast search or filter.** Finding all Burgundy bottles from a given decade means scrolling or building formulas, not typing in a search box.
- **Mobile access is poor.** Spreadsheets on a phone are not designed for glancing at a wine rack with one hand.

SimpleWineApp solves all of these problems in a single, purpose-built interface that loads fast, works at 375 px, and needs zero setup after `docker compose up`.

---

## 3. Product Vision

> *A single wine enthusiast can open the app in their cellar, find the right bottle in under 10 seconds, record a consumption event with a tasting note in under 60 seconds, and leave knowing their data is safe and structured — all from their phone.*

**Strategic Goals:**

- Replace the spreadsheet as the default cellar management tool for a single collector
- Deliver a zero-friction mobile experience: 375 px minimum, WCAG 2.1 AA, tap targets ≥ 44 px
- Surface drinking-window intelligence automatically on every page load — no manual recalculation
- Make tasting notes a first-class feature co-located with the wine record
- Ship a working MVP with no deferred critical paths: every nav link resolves, every form saves, every migration runs automatically on container start

---

## 4. Technical Architecture

| Layer | Choice | Notes |
|---|---|---|
| Framework | Next.js 14 (App Router) | Server Components + Client Components; `next.config.mjs` only — `.ts` config hard-errors in Next 14 |
| Database | PostgreSQL 16 | Hosted as `db` service in Docker Compose; named volume for persistence |
| ORM / Query | Raw SQL or lightweight query builder | Migrations in `db/` or `lib/migrations/`; auto-run via `npm run migrate` on container start |
| Container | Docker Compose | Two services: `db` (postgres:16, healthcheck) + `app` (port 3000, `depends_on: db: condition: service_healthy`) |
| Database URL | `DATABASE_URL=postgres://…@db:5432/…` | Host MUST be `db`, not `localhost` |
| Styling | USWDS + TechSur brand overlay | Gold `#FBCA5C` accent (≤ 10% of any view), Black `#0A0A0A`, Bone `#FAFAF7` canvas |
| Typography | Montserrat 900 (display), Open Sans (body), JetBrains Mono (labels) | Uppercase labels, 2 px radius buttons |
| Responsive | Mobile-first, 375 px minimum | WCAG 2.1 AA; tap targets ≥ 44 px |
| Auth | None | Single-user personal app; no login screen |
| iframe | No frame-blocking headers | Must NOT emit `X-Frame-Options: DENY` or CSP `frame-ancestors`; app renders in Pivota preview iframe |

---

## 5. Feature Requirements

### F0: Wine Inventory CRUD

**Description:** The foundational feature — create, read, update, and delete individual wine records. Each record holds the full structured metadata a collector needs to describe, locate, and evaluate a bottle. All fields are presented in a clean mobile-first form; required fields are validated before submission.

**Fields:**
- Name (required)
- Producer / Winery (required)
- Vintage year (required; 1900 – current year + 1)
- Wine type (Red / White / Rosé / Sparkling / Dessert / Fortified)
- Grape variety / varieties
- Country and region
- Bottle size (375 ml / 750 ml / 1 L / 1.5 L / 3 L / 6 L)
- Quantity in cellar (integer ≥ 0)
- Storage location (required; linked to F2)
- Purchase date, source / merchant, and price paid
- Drinking window start year and end year (linked to F5)
- Personal notes (free text)

**Capabilities:**
- Add wine form at `/wines/new`
- Edit wine form at `/wines/[id]/edit`
- Wine detail view at `/wines/[id]`
- Delete wine with confirmation dialog
- Required-field validation with inline error messages
- Vintage range validation (1900 – current + 1)
- Bottle size presented as dropdown with standard sizes

**Priority:** P0 — Critical; MVP blocker

---

### F1: Quantity & Bottle Status

**Description:** Tracks how many bottles of each wine remain in the cellar and maintains an immutable event log each time a bottle leaves. Consumers record *why* a bottle was removed (consumed, gifted, or opened/decanted), which feeds the activity feed on the dashboard and preserves tasting context. When quantity reaches zero, the wine enters a "Cellar Empty" state — still visible in history but no longer counted in active inventory.

**Capabilities:**
- Increment and decrement quantity controls on the wine detail page and wine cards
- Bottle event types: **Consumed**, **Gifted**, **Opened/Decanting**
- Per-wine event log showing date, event type, and optional note
- On Consumed or Gifted, prompt user to optionally create a tasting note (links to F4)
- "Cellar Empty" badge when quantity = 0; bottle still retained in database for history
- Quantity never goes below 0 (decrement button disabled at 0)
- Event log entries are timestamped and append-only (no edit/delete of past events)

**Priority:** P0 — Critical; MVP blocker

---

### F2: Storage Locations

**Description:** Lets the user define named storage locations (e.g., "Basement Rack A", "Kitchen Fridge", "Off-site Storage") and assign every wine to exactly one location. Locations can be renamed or deleted; deletion is non-destructive — affected wines are flagged "Location Unknown" and remain fully accessible so the user can reassign them.

**Capabilities:**
- Storage locations management page at `/locations`
- Create a new named location
- Rename an existing location inline
- Delete a location — affected wines receive "Location Unknown" flag rather than being deleted or broken
- "Location Unknown" wines surface in the dashboard and cellar list with a visual warning
- Location is a required field on the wine add/edit form (F0)
- Location name displayed on wine cards and detail pages

**Priority:** P0 — Critical; MVP blocker

---

### F3: Search & Filter

**Description:** Lets the user narrow the collection list without leaving the page. All filtering and sorting runs client-side — no server round-trips — so results appear instantly as the user types or selects. Active filters are shown as dismissible chips and the full filter state persists for the browser session so returning to the list shows the same view.

**Filter Dimensions:**
- Full-text search (name, producer, grape, notes)
- Wine type
- Producer
- Country / Region
- Vintage year or decade
- Grape variety
- Storage location
- Readiness / drinking-window status (from F5)
- Rating (from F4)

**Capabilities:**
- Search input with debounced client-side full-text matching
- Multi-select filter panel or sidebar for each filter dimension
- Active filters displayed as dismissible chip badges above results
- "Clear all filters" action
- Sort options: Newest added, Oldest added, Vintage (asc/desc), Producer (A–Z), Rating (high–low), Drinking window readiness
- Filter + sort state persisted in `sessionStorage` so navigating away and back restores the view
- Result count shown ("Showing 12 of 47 wines")

**Priority:** P1 — High; must ship in MVP

---

### F4: Tasting Notes & Ratings

**Description:** Provides a structured per-wine tasting journal. Each note is dated and covers the four classic evaluation dimensions. Ratings use one of two scales — 5-star or 100-point — selected once in app settings and applied consistently across all notes and wine cards. The most recent rating is surfaced on the collection list card for quick scanning.

**Note Fields:**
- Date tasted (required)
- Appearance (free text)
- Aroma / nose (free text)
- Flavor / palate (free text)
- Finish (free text)
- Rating (5-star or 100-pt scale, per user setting)
- Would buy again (yes / no / maybe)
- Occasion (free text or tag)
- Guest feedback (free text)

**Capabilities:**
- Add tasting note form at `/wines/[id]/tasting-notes/new`
- Multiple notes per wine, displayed in reverse-chronological order on the wine detail page
- User-configurable rating scale (5-star vs 100-pt) stored as an app-level setting
- Latest rating shown on wine cards in collection list
- Tasting note creation optionally triggered from a Consumed / Gifted bottle event (F1)
- Notes filterable and sortable on the wine detail page
- Rating used as a filter dimension in F3

**Priority:** P1 — High; must ship in MVP

---

### F5: Drinking Window

**Description:** Converts the start and end year fields on a wine record into an actionable readiness badge that is recalculated on every page load against the current year. Badges are color-coded for fast scanning and are used throughout the app — on wine cards, the detail page, and the dashboard shelf — as the primary signal for what to drink next.

**Badge Logic (evaluated each load):**

| Condition | Badge | Color |
|---|---|---|
| No start/end year set | No Window Set | Neutral grey |
| Current year < start year | Hold | Cool blue |
| Current year = start year − 1 | Approaching Peak | Amber |
| start year ≤ current year ≤ end year | Drink Now | Green |
| Current year > end year | Past Window | Muted red |

**Capabilities:**
- Drinking window start and end year inputs on add/edit wine form (F0)
- Badge displayed on wine cards (collection list) and wine detail page
- "Drink Now" shelf on the dashboard (F6) populated from this status
- Readiness status available as a filter dimension in F3
- Badge recalculated from the current year on every page load — no manual refresh required
- Clear empty state when no window is set ("No Window Set" badge)

**Priority:** P1 — High; must ship in MVP

---

### F6: Collection Dashboard

**Description:** The default landing page at `/`. Provides an at-a-glance command center for the entire cellar. Summary statistics give the collector a quick health check; the "Drink Now" shelf surfaces the most actionable bottles; breakdown charts or lists by type, region, and decade reveal collection shape; and recent activity keeps the view dynamic. Every card and breakdown links to a pre-filtered view in the cellar list.

**Summary Stats (top of page):**
- Total bottles in cellar
- Unique wine titles
- Drink Now count (from F5)
- Approaching Peak count (from F5)
- Wines with "Location Unknown" flag (from F2), if any

**Sections:**
- **Drink Now Shelf** — horizontal scroll card row of wines in drinking window; sorted by end-year ascending (drink soonest first)
- **By Type** — breakdown of collection by wine type (Red, White, Rosé, etc.) with bottle counts
- **By Region** — top regions by bottle count
- **By Decade** — vintage decade histogram
- **Recently Added** — last 5 wines added to the collection
- **Recently Consumed** — last 5 bottle-removal events (Consumed or Gifted) from F1; both event types are included so gifted bottles surface in recent activity
- **Highest Rated** — top 5 wines by latest tasting note rating (from F4)

**Capabilities:**
- All stat counts and shelf contents calculated server-side on each load
- Every card, count, and breakdown section links to `/cellar` with the appropriate pre-applied filter
- "Location Unknown" warning banner with link to `/locations` when any wines are unassigned
- Empty state with onboarding prompt when collection has 0 wines

**Priority:** P0 — Critical; default landing page; MVP blocker

---

## 6. Non-Functional Requirements

| # | Requirement | Target |
|---|---|---|
| NFR-1 | Mobile responsiveness | Fully functional at 375 px viewport width; no horizontal scroll |
| NFR-2 | Accessibility | WCAG 2.1 AA compliance; all interactive elements keyboard-navigable; tap targets ≥ 44 × 44 px |
| NFR-3 | Performance | Initial page load (dashboard) < 3 s on a 4G mobile connection |
| NFR-4 | iframe compatibility | App must render correctly inside Pivota's preview iframe; `X-Frame-Options: DENY` and CSP `frame-ancestors` headers MUST NOT be emitted |
| NFR-5 | Zero-manual-setup deployment | `docker compose up` produces a fully running app with migrated database; no manual SQL or env steps beyond copying `.env.example` |
| NFR-6 | Config file safety | `next.config.mjs` (not `.ts`); Next 14 hard-errors on `.ts` config files |
| NFR-7 | Database URL | `DATABASE_URL` host must be `db` (Docker Compose service name), not `localhost` |
| NFR-8 | Data integrity | Quantity never negative; vintage constrained 1900–current+1; location deletion is non-destructive |
| NFR-9 | Brand compliance | Gold `#FBCA5C` accent ≤ 10% of any view; Black `#0A0A0A` / Bone `#FAFAF7` canvas; Montserrat 900 display; Open Sans body; JetBrains Mono uppercase labels |
| NFR-10 | No authentication | No login screen, no session management, no auth middleware — single-user personal app |

---

## 7. Application Routes

Every primary navigation item MUST resolve to one of these implemented routes. No nav link may point to a route that does not exist.

| Route | Page | Feature(s) |
|---|---|---|
| `/` | Collection Dashboard | F6 |
| `/cellar` | Collection / Cellar List | F0, F3, F5 |
| `/wines/new` | Add Wine Form | F0, F2 |
| `/wines/[id]` | Wine Detail | F0, F1, F4, F5 |
| `/wines/[id]/edit` | Edit Wine Form | F0, F2, F5 |
| `/wines/[id]/tasting-notes/new` | Add Tasting Note Form | F4 |
| `/locations` | Storage Locations Management | F2 |

---

## 8. Success Metrics

**Core Usage Indicators:**
- User can add a new wine in under 2 minutes on first use with no instructions
- Collection list with 200 wines filters and sorts with < 100 ms perceived latency (client-side)
- Drinking window badges are correct for every wine on every page load
- Zero 404s from any primary navigation link in the implemented app

**Functional Completeness (Definition of Done):**
- All 7 routes respond with HTTP 200 and render correct content
- All CRUD operations persist correctly to PostgreSQL and survive container restart
- `docker compose up` from a clean state produces a running, migrated app within 60 seconds
- All form validations (required fields, vintage range) produce visible, accessible error messages
- App renders correctly inside an iframe without frame-blocking header errors

**Quality Gates:**
- WCAG 2.1 AA: no critical or serious accessibility violations on any page
- All pages render without console errors at 375 px viewport
- No `next.config.ts` file present in the repository (would break Next 14 build)

---

## 9. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| `next.config.ts` accidentally created | Medium | High — breaks build entirely | Lint rule or pre-commit hook checking for `.ts` config; document in onboarding and AGENTS.md |
| `DATABASE_URL` set to `localhost` | Medium | High — app cannot reach DB in Docker | `.env.example` ships with `@db:5432`; checked in migration script startup |
| Nav links point to unimplemented routes | High (prior failure) | High — 404s in every demo | Route checklist in Definition of Done; E2E smoke test traverses all nav links |
| Frame-blocking header emitted | Medium | High — breaks Pivota iframe preview | Security header middleware explicitly omits `X-Frame-Options` and `frame-ancestors`; verified in CI |
| Migration not running on container start | Medium | High — app boots against empty schema | Dockerfile entrypoint: `npm run migrate && npm start`; healthcheck on `db` before `app` starts |
| Quantity goes negative | Low | Medium — data corruption | Decrement button disabled at 0; server-side guard rejects quantity < 0 |
| Location deletion orphans wines silently | Low | Medium — wines disappear from filtered views | Cascade to "Location Unknown" flag is transactional; tested explicitly |
| Client-side filter state lost on refresh | Low | Low — minor UX friction | `sessionStorage` persistence for filter state; acceptable to lose on tab close |

---

## 10. Feature Index

| ID | Feature | Priority | Status | Key Routes |
|---|---|---|---|---|
| F0 | Wine Inventory CRUD | P0 — Critical | Planned | `/wines/new`, `/wines/[id]`, `/wines/[id]/edit` |
| F1 | Quantity & Bottle Status | P0 — Critical | Planned | `/wines/[id]` |
| F2 | Storage Locations | P0 — Critical | Planned | `/locations`, `/wines/new`, `/wines/[id]/edit` |
| F3 | Search & Filter | P1 — High | Planned | `/cellar` |
| F4 | Tasting Notes & Ratings | P1 — High | Planned | `/wines/[id]`, `/wines/[id]/tasting-notes/new` |
| F5 | Drinking Window | P1 — High | Planned | `/wines/[id]`, `/cellar`, `/` |
| F6 | Collection Dashboard | P0 — Critical | Planned | `/` |

**Priority Summary:**
- **P0 (Critical — MVP blockers):** F0, F1, F2, F6 — 4 features
- **P1 (High — must ship in MVP):** F3, F4, F5 — 3 features
- **P2 / P3 (Deferred):** None in current scope; all out-of-scope items listed in §2 are excluded from MVP entirely

---

*Referenced documents: `.planning/PROJECT.md` · Downstream: FRD-wineapp.md, TechArch-wineapp.md, UserStories-wineapp.md*
