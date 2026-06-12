# Requirements Traceability Matrix: SimpleWineApp (wineapp)

**Version:** 1.0
**Date:** 2026-06-12
**Status:** Draft
**Derived from:** PRD-wineapp.md v1.0 · FRD-wineapp.md v1.0 · TechArch-wineapp.md v1.0 · UserStories-wineapp.md v1.0

---

## 1. Overview

This Requirements Traceability Matrix (RTM) provides bidirectional traceability between all SimpleWineApp specification documents. It links every PRD feature to its corresponding functional requirements in the FRD, to the architectural specifications in the TechArch, and to the user stories that validate the implementation. The RTM ensures that every requirement is implemented, every user story traces back to a stated business need, and no architectural decision exists without a functional requirement driving it.

SimpleWineApp replaces spreadsheets as the primary tool for a single wine collector to manage a personal cellar. The MVP encompasses seven features (F0–F6) spanning full CRUD, quantity management, storage locations, search and filtering, tasting notes with configurable ratings, drinking-window intelligence, and a real-time dashboard. All features are deployed as a Next.js 14 + PostgreSQL stack via Docker Compose with no authentication layer.

Traceability is maintained across four levels:

1. **Business Level (PRD):** Feature goals and priorities defined in PRD-wineapp.md, referenced by feature IDs F0–F6.
2. **Functional Level (FRD):** Precise behavioral requirements identified by FR-IDs in the pattern `F{n}-FR-{nn}` (e.g., `F0-FR-01`), plus non-functional requirements NFR-1 through NFR-10.
3. **Technical Level (TechArch):** Architectural components, API endpoints, data model specifications, and security controls defined in TechArch-wineapp.md.
4. **User Acceptance Level (UserStories):** Acceptance-criteria-backed stories in the pattern `US-{epic}.{seq}` (e.g., `US-0.1`) representing testable user journeys across 7 epics.

---

## 2. Requirements Summary

### PRD Features

- **F0 — Wine Inventory CRUD** (P0 Critical): Full lifecycle create/read/update/delete for wine records with 15 structured fields, inline validation, and cascade-delete behavior.
- **F1 — Quantity & Bottle Status** (P0 Critical): Increment/decrement controls, atomic bottle event recording (Consumed / Gifted / Opened), append-only event log, "Cellar Empty" state, and post-event tasting note prompt.
- **F2 — Storage Locations** (P0 Critical): User-defined named locations with create/rename/delete, non-destructive deletion via "Location Unknown" flag, required location assignment on every wine.
- **F3 — Search & Filter** (P1 High): Client-side full-text search with 200–300 ms debounce, multi-dimension filtering across 9 dimensions, dismissible filter chips, 7 sort options, and `sessionStorage` state persistence.
- **F4 — Tasting Notes & Ratings** (P1 High): Structured per-wine tasting journal with 9 note fields, configurable 5-star or 100-point rating scale, latest rating surfaced on wine cards, append-only.
- **F5 — Drinking Window** (P1 High): Automatic readiness badge (Drink Now / Hold / Approaching Peak / Past Window / No Window Set) computed from stored year values against current year on every page load.
- **F6 — Collection Dashboard** (P0 Critical): Default landing page at `/` with 5 summary stat cards, Drink Now shelf, 3 collection breakdowns, recently added/consumed lists, highest-rated list, and empty-state onboarding.

### Non-Functional Requirements

- **NFR-1:** Mobile responsiveness — fully functional at 375 px viewport, no horizontal scroll.
- **NFR-2:** Accessibility — WCAG 2.1 AA; all interactive elements keyboard-navigable; tap targets ≥ 44 × 44 px.
- **NFR-3:** Performance — initial dashboard load < 3 s on 4G mobile.
- **NFR-4:** iframe compatibility — no `X-Frame-Options: DENY` or `Content-Security-Policy: frame-ancestors` headers.
- **NFR-5:** Zero-manual-setup deployment — `docker compose up` produces a fully running, migrated app.
- **NFR-6:** Config file safety — `next.config.mjs` only; never `next.config.ts`.
- **NFR-7:** Database URL — `DATABASE_URL` host must be `db`, not `localhost`.
- **NFR-8:** Data integrity — quantity never negative; vintage constrained 1900–current+1; location deletion non-destructive.
- **NFR-9:** Brand compliance — Gold `#FBCA5C` accent ≤ 10%; Black `#0A0A0A` / Bone `#FAFAF7` canvas; Montserrat 900 / Open Sans / JetBrains Mono typography.
- **NFR-10:** No authentication — no login screen, no session management, no auth middleware.

### Functional Requirement Counts by Feature

| Feature | FR Count | Priority |
|---------|----------|----------|
| F0 — Wine Inventory CRUD | 15 (F0-FR-01 to F0-FR-15) | P0 |
| F1 — Quantity & Bottle Status | 13 (F1-FR-01 to F1-FR-13) | P0 |
| F2 — Storage Locations | 13 (F2-FR-01 to F2-FR-13) | P0 |
| F3 — Search & Filter | 14 (F3-FR-01 to F3-FR-14) | P1 |
| F4 — Tasting Notes & Ratings | 15 (F4-FR-01 to F4-FR-15) | P1 |
| F5 — Drinking Window | 11 (F5-FR-01 to F5-FR-11) | P1 |
| F6 — Collection Dashboard | 20 (F6-FR-01 to F6-FR-20) | P0 |
| **Total** | **101 FRs** | — |

---

## 3. Traceability Matrix

### 3.1 Feature-Level Traceability: PRD → FRD → TechArch → User Stories

| PRD Feature | Core FRD Requirements | TechArch Components | User Stories |
|-------------|----------------------|---------------------|--------------|
| **F0: Wine Inventory CRUD** | F0-FR-01 to F0-FR-15 | `WineForm`, `app/wines/new`, `app/wines/[id]`, `app/wines/[id]/edit`, `POST /api/wines`, `GET /api/wines/[id]`, `PUT /api/wines/[id]`, `DELETE /api/wines/[id]`, `wines` table | US-0.1, US-0.2, US-0.3, US-0.4 |
| **F1: Quantity & Bottle Status** | F1-FR-01 to F1-FR-13 | `QuantityControls`, `DecrementModal`, `TastingNotePrompt`, `POST /api/wines/[id]/bottle-events`, `PATCH /api/wines/[id]/quantity`, `GET /api/wines/[id]/bottle-events`, `bottle_events` table | US-1.1, US-1.2, US-1.3 |
| **F2: Storage Locations** | F2-FR-01 to F2-FR-13 | `LocationsManager`, `app/locations`, `GET /api/locations`, `POST /api/locations`, `PUT /api/locations/[id]`, `DELETE /api/locations/[id]`, `storage_locations` table | US-2.1, US-2.2, US-2.3 |
| **F3: Search & Filter** | F3-FR-01 to F3-FR-14 | `CellarList`, `FilterPanel`, `FilterChips`, `app/cellar/page.tsx`, `sessionStorage` (`wineapp_cellar_filter_state`), `CellarFilterState` interface | US-3.1, US-3.2, US-3.3 |
| **F4: Tasting Notes & Ratings** | F4-FR-01 to F4-FR-15 | `TastingNoteForm`, `app/wines/[id]/tasting-notes/new`, `POST /api/wines/[id]/tasting-notes`, `GET /api/wines/[id]/tasting-notes`, `PUT /api/settings/rating-system`, `tasting_notes` table, `app_settings` table | US-4.1, US-4.2, US-4.3 |
| **F5: Drinking Window** | F5-FR-01 to F5-FR-11 | `ReadinessBadge`, `lib/utils/readiness.ts` (`getReadinessBadge()`), `drink_window_start`/`drink_window_end` columns on `wines` table, `ReadinessStatus` type | US-5.1, US-5.2 |
| **F6: Collection Dashboard** | F6-FR-01 to F6-FR-20 | `app/page.tsx`, `StatCards`, `DrinkNowShelf`, `BreakdownSection`, `GET /api/dashboard`, `lib/db/queries/dashboard.ts`, reads from all 4 tables | US-6.1, US-6.2, US-6.3 |

---

### 3.2 Detailed FRD Requirement Traceability

#### F0: Wine Inventory CRUD

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F0-FR-01 | "Add Wine" form at `/wines/new` with all fields | `app/wines/new/page.tsx`, `WineForm` | US-0.1 |
| F0-FR-02 | Client-side required-field validation with inline errors | `WineForm` (client validation), `ErrorMessage` component | US-0.1 |
| F0-FR-03 | Redirect to `/wines/[new_id]` on successful creation | Server Action `createWine()`, `redirect()` | US-0.1 |
| F0-FR-04 | "Edit Wine" form at `/wines/[id]/edit` pre-populated | `app/wines/[id]/edit/page.tsx`, `WineForm` | US-0.3 |
| F0-FR-05 | Redirect to `/wines/[id]` on successful edit | Server Action `updateWine()`, `redirect()` | US-0.3 |
| F0-FR-06 | "Delete Wine" action behind confirmation dialog | `Modal` component, `DELETE /api/wines/[id]` | US-0.4 |
| F0-FR-07 | Delete cascades to bottle_events and tasting_notes | `DELETE /api/wines/[id]` with FK CASCADE | US-0.4 |
| F0-FR-08 | Collection list at `/cellar` with wine cards | `app/cellar/page.tsx`, `WineCard`, `CellarList` | US-0.2 |
| F0-FR-09 | Vintage year must be integer in [1900, current+1] | `lib/validations/wine.ts`, DB CHECK constraint | US-0.1, US-0.3 |
| F0-FR-10 | Bottle size restricted to enumerated values | `Select` dropdown, server-side enum validation | US-0.1, US-0.3 |
| F0-FR-11 | Storage location required; dropdown from `storage_locations` | `WineForm` location dropdown, Server Component pre-fetch | US-0.1, US-0.3 |
| F0-FR-12 | Quantity must be non-negative integer (≥ 0) | `lib/validations/wine.ts`, DB `CHECK (quantity >= 0)` | US-0.1, US-0.3 |
| F0-FR-13 | Edit form must not allow quantity below 0 | `WineForm` client guard, server-side validation | US-0.3 |
| F0-FR-14 | All DB writes must use parameterized queries | `lib/db/pool.ts` `query(sql, params)` pattern | US-0.1 |
| F0-FR-15 | Wine detail page shows all fields + notes + events | `app/wines/[id]/page.tsx`, `GET /api/wines/[id]` (WineDetailResponse) | US-0.2 |

#### F1: Quantity & Bottle Status

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F1-FR-01 | Increment (+) and decrement (−) controls on wine detail | `QuantityControls` (client component) | US-1.1 |
| F1-FR-02 | Decrement button disabled when `quantity = 0` | `QuantityControls` (disabled state) | US-1.1 |
| F1-FR-03 | Increment increases quantity by 1, no bottle event | `PATCH /api/wines/[id]/quantity` `{ action: "increment" }` | US-1.1 |
| F1-FR-04 | Decrement opens modal for event type + optional note | `DecrementModal` (event type selector, note textarea) | US-1.1, US-1.2 |
| F1-FR-05 | Atomic: decrease quantity AND insert bottle_event in one transaction | `POST /api/wines/[id]/bottle-events`, `withTransaction()` in `lib/db/pool.ts` | US-1.1, US-1.2 |
| F1-FR-06 | Server rejects decrement if quantity already 0 (HTTP 409) | API route guard: `SELECT quantity FOR UPDATE`; 409 `QUANTITY_ZERO` | US-1.1 |
| F1-FR-07 | "Cellar Empty" badge displayed when `quantity = 0` | `Badge` component, `WineCard` | US-1.2 |
| F1-FR-08 | Wine retained in DB when `quantity = 0` | No DELETE on zero quantity; soft state only | US-1.2 |
| F1-FR-09 | Event log entries are append-only (no edit/delete) | Application-layer enforcement; no PUT/DELETE on `bottle_events` | US-1.2 |
| F1-FR-10 | Post-Consumed/Gifted event shows tasting note prompt | `TastingNotePrompt` banner component | US-1.3 |
| F1-FR-11 | "Add Note" navigates to `/wines/[id]/tasting-notes/new`; "Skip" dismisses | `TastingNotePrompt` navigation logic | US-1.3 |
| F1-FR-12 | Event log lists all events reverse-chronologically | `GET /api/wines/[id]/bottle-events`; `app/wines/[id]/page.tsx` | US-1.2 |
| F1-FR-13 | Wine cards show "Cellar Empty" badge when quantity = 0 | `WineCard` component; `Badge` | US-1.2 |

#### F2: Storage Locations

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F2-FR-01 | Storage Locations management page at `/locations` | `app/locations/page.tsx` | US-2.1 |
| F2-FR-02 | Locations page lists all locations with name and wine count | `GET /api/locations` → `LocationListResponse` | US-2.1 |
| F2-FR-03 | Create new location with unique, non-empty name (1–100 chars) | `POST /api/locations`, `lib/validations/location.ts` | US-2.1 |
| F2-FR-04 | Inline rename of existing location | `LocationsManager`, `PUT /api/locations/[id]` | US-2.1 |
| F2-FR-05 | Location names unique case-insensitively; duplicates rejected | `idx_storage_locations_name_lower` unique index; 409 `DUPLICATE_LOCATION_NAME` | US-2.1 |
| F2-FR-06 | Delete any location regardless of wine count | `DELETE /api/locations/[id]` | US-2.1 |
| F2-FR-07 | Delete sets `storage_location_id = NULL` on affected wines atomically | `withTransaction()`: UPDATE wines → DELETE location | US-2.1 |
| F2-FR-08 | Deleted location permanently removed from `storage_locations` | Permanent DELETE, no soft-delete | US-2.1 |
| F2-FR-09 | "Location Unknown" badge on wines with `storage_location_id = NULL` | `Badge` component; `WineCard`; `app/wines/[id]/page.tsx` | US-2.3 |
| F2-FR-10 | Dashboard shows warning banner when any Location Unknown wines exist | `app/page.tsx` Location Unknown warning; link to `/locations` | US-2.3 |
| F2-FR-11 | Wine add/edit forms include required location dropdown | `WineForm` location `Select`; populated from `GET /api/locations` | US-2.2 |
| F2-FR-12 | Location Unknown wines show "Location Unknown" in edit form dropdown | `WineForm` null-location handling | US-2.3 |
| F2-FR-13 | Empty locations page shows onboarding message | `EmptyState` component on `/locations` | US-2.1 |

#### F3: Search & Filter

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F3-FR-01 | All wine data loaded once server-side; all filtering client-side | `app/cellar/page.tsx` (Server Component) → `CellarList` (Client Component) | US-3.1 |
| F3-FR-02 | Search matches name, producer, grape_varieties, notes (case-insensitive substring) | `CellarList` search logic | US-3.1 |
| F3-FR-03 | Search debounced 200–300 ms | `CellarList` debounce implementation | US-3.1 |
| F3-FR-04 | Filter dimensions: type, producer, country, region, vintage, grape, location, readiness, rating | `FilterPanel`, `CellarFilterState` interface | US-3.1 |
| F3-FR-05 | Multiple values within one dimension combined with OR logic | `CellarList` filter logic | US-3.1 |
| F3-FR-06 | Different dimensions combined with AND logic | `CellarList` filter logic | US-3.1 |
| F3-FR-07 | Active filters shown as dismissible chip badges | `FilterChips` component | US-3.2 |
| F3-FR-08 | "Clear all filters" resets all filters and search | `FilterChips` clear-all action; `CellarList` state reset | US-3.2 |
| F3-FR-09 | Sort options: newest, oldest, vintage asc/desc, producer A–Z, rating high–low, readiness | `CellarFilterState.sortBy` enum; `CellarList` sort logic | US-3.2 |
| F3-FR-10 | Result count "Showing N of M wines" updates reactively | `CellarList` count display | US-3.1 |
| F3-FR-11 | Filter state serialized to `sessionStorage` on every change | `SESSION_STORAGE_KEY = 'wineapp_cellar_filter_state'`; `CellarList` persistence | US-3.3 |
| F3-FR-12 | Empty results shows "No wines match your filters." with clear button | `EmptyState` component | US-3.1 |
| F3-FR-13 | Readiness filter uses same badge logic as F5, computed client-side | `lib/utils/readiness.ts` `getReadinessBadge()` used in `CellarList` | US-3.1, US-5.2 |
| F3-FR-14 | Vintage filter supports exact year and decade (e.g., "1990s" = 1990–1999) | `CellarFilterState.filterVintages` (number | string)[] | US-3.1 |

#### F4: Tasting Notes & Ratings

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F4-FR-01 | "Add Tasting Note" form at `/wines/[id]/tasting-notes/new` | `app/wines/[id]/tasting-notes/new/page.tsx`, `TastingNoteForm` | US-4.1 |
| F4-FR-02 | `date_tasted` required; all other fields optional | `lib/validations/note.ts`; server-side 422 | US-4.1 |
| F4-FR-03 | Multiple tasting notes per wine, no upper limit | `tasting_notes` table (one-to-many); `POST /api/wines/[id]/tasting-notes` | US-4.2 |
| F4-FR-04 | Notes on wine detail page in reverse-chronological order by `date_tasted` | `app/wines/[id]/page.tsx`; `GET /api/wines/[id]/tasting-notes` | US-4.2 |
| F4-FR-05 | Rating field uses scale from `app_settings.rating_system` | `TastingNoteForm` reads rating scale from Server Component; `app_settings` | US-4.1, US-4.3 |
| F4-FR-06 | 5-star: 1–5 star selector, stored as integer 1–5 | `TastingNoteForm` star selector; DB `SMALLINT` | US-4.1 |
| F4-FR-07 | 100pt: numeric input 1–100, stored as integer 1–100 | `TastingNoteForm` numeric input; DB `SMALLINT` | US-4.1 |
| F4-FR-08 | Rating scale read from `app_settings` on every form render | `app/wines/[id]/tasting-notes/new/page.tsx` Server Component + `app_settings` | US-4.3 |
| F4-FR-09 | "Latest rating" = rating from most recent `date_tasted` note | `idx_tasting_notes_wine_date` index; `WineCard` `latest_rating` field | US-4.2 |
| F4-FR-10 | No rating displayed on card if wine has no tasting notes | `WineCard` conditional rating display | US-4.2 |
| F4-FR-11 | Rating scale changeable via settings UI | `PUT /api/settings/rating-system`; settings section on `/locations` or dedicated UI | US-4.3 |
| F4-FR-12 | Scale change does NOT convert stored ratings | Application-layer display only; stored integers unchanged | US-4.3 |
| F4-FR-13 | On success, redirect to `/wines/[id]` | Server Action redirect; `redirect()` | US-4.1 |
| F4-FR-14 | Tasting notes are append-only (no edit/delete) | No PUT/DELETE on `tasting_notes`; application enforcement | US-4.1 |
| F4-FR-15 | Tasting note form reachable from Consumed/Gifted prompt (F1) | `TastingNotePrompt` → `/wines/[id]/tasting-notes/new` navigation | US-1.3, US-4.1 |

#### F5: Drinking Window

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F5-FR-01 | Wine add/edit forms include `drink_window_start` and `drink_window_end` inputs | `WineForm` optional integer inputs | US-5.1 |
| F5-FR-02 | If both set, `start ≤ end`; start-only or end-only accepted with warning | `lib/validations/wine.ts`; 422 `INVALID_DRINK_WINDOW` | US-5.1 |
| F5-FR-03 | Readiness badge computed on every page render per badge logic table | `lib/utils/readiness.ts` `getReadinessBadge()` | US-5.1 |
| F5-FR-04 | Readiness badge on every wine card in `/cellar` | `WineCard` includes `ReadinessBadge` | US-5.1 |
| F5-FR-05 | Readiness badge prominently on wine detail page | `app/wines/[id]/page.tsx` with `ReadinessBadge` | US-5.1 |
| F5-FR-06 | "Drink Now" shelf contains wines where `start ≤ CURRENT_YEAR ≤ end` | Dashboard SQL: `drink_window_start <= EXTRACT(YEAR FROM NOW())` | US-6.2 |
| F5-FR-07 | Drink Now shelf sorted by `drink_window_end` ascending | Dashboard SQL `ORDER BY w.drink_window_end ASC` | US-6.2 |
| F5-FR-08 | "Approaching Peak" when `CURRENT_YEAR = start − 1` | `getReadinessBadge()` priority logic | US-5.1 |
| F5-FR-09 | "No Window Set" badge when neither field is set | `getReadinessBadge()` null check: `status: 'no_window'` | US-5.1 |
| F5-FR-10 | No manual refresh needed; recomputed from stored values each render | Stateless pure function; no cache required | US-5.1 |
| F5-FR-11 | Readiness status available as filter value in F3 | `CellarFilterState.filterReadiness: ReadinessStatus[]` | US-5.2 |

#### F6: Collection Dashboard

| FR-ID | FRD Requirement Summary | TechArch Component / API | User Story |
|-------|------------------------|--------------------------|------------|
| F6-FR-01 | Dashboard at `/`; default landing page | `app/page.tsx` | US-6.1 |
| F6-FR-02 | All data fetched server-side; Server Component | `app/page.tsx` as Server Component; `lib/db/queries/dashboard.ts` | US-6.1 |
| F6-FR-03 | 5 summary stats: Total Bottles, Unique Wines, Drink Now, Approaching Peak, Location Unknown | `StatCards` component; `DashboardResponse.stats` | US-6.1 |
| F6-FR-04 | Total Bottles = `SUM(quantity)` | Dashboard SQL aggregate | US-6.1 |
| F6-FR-05 | Unique Wine Titles = `COUNT(*)` from wines | Dashboard SQL aggregate | US-6.1 |
| F6-FR-06 | Drink Now Count = wines where `start ≤ CURRENT_YEAR ≤ end` | Dashboard SQL filter by drink window | US-6.1, US-6.2 |
| F6-FR-07 | Approaching Peak Count = wines where `start − 1 = CURRENT_YEAR` | Dashboard SQL filter | US-6.1 |
| F6-FR-08 | Location Unknown Count shown only when > 0 | Dashboard SQL `COUNT(*) FILTER (WHERE storage_location_id IS NULL)` | US-6.1 |
| F6-FR-09 | Drink Now shelf: all Drink Now wines sorted by `drink_window_end` ASC | `DrinkNowShelf`; dashboard SQL | US-6.2 |
| F6-FR-10 | Drink Now cards show name, producer, vintage, badge, latest rating | `WineCard` in `DrinkNowShelf` | US-6.2 |
| F6-FR-11 | By Type breakdown: each type with bottle count (0-count types omitted) | `BreakdownSection`; `GET /api/dashboard` `byType` | US-6.3 |
| F6-FR-12 | By Region breakdown: top 10 regions by bottle count DESC | `BreakdownSection`; dashboard SQL `LIMIT 10` | US-6.3 |
| F6-FR-13 | By Decade breakdown: vintage decade histogram | `BreakdownSection`; dashboard SQL `FLOOR(vintage_year/10)*10` | US-6.3 |
| F6-FR-14 | Recently Added: last 5 wines by `created_at` DESC | Dashboard SQL `ORDER BY created_at DESC LIMIT 5` | US-6.3 |
| F6-FR-15 | Recently Consumed: last 5 events type consumed OR gifted, with wine name | Dashboard SQL JOIN bottle_events; both event types included | US-6.3 |
| F6-FR-16 | Highest Rated: top 5 by most recent tasting note rating DESC | Dashboard SQL LATERAL join on tasting_notes | US-6.3 |
| F6-FR-17 | Every card/stat/row links to `/cellar` with pre-applied filter | All dashboard components link to `/cellar?{filter}` | US-6.1, US-6.3 |
| F6-FR-18 | Location Unknown warning banner when count > 0, with link to `/locations` | `app/page.tsx` conditional banner | US-6.1 |
| F6-FR-19 | Empty state when collection has 0 wines (onboarding + "Add Your First Wine" link) | `EmptyState` component in `app/page.tsx` | US-6.1 |
| F6-FR-20 | Drink Now shelf empty state when count = 0 (and collection non-empty) | `DrinkNowShelf` empty state | US-6.2 |

---

## 4. Requirements Detail

### F0: Wine Inventory CRUD

**PRD Reference:** PRD §5 F0 | **Priority:** P0 — Critical

**Key FRD Requirements:**
- F0-FR-01: Add Wine form at `/wines/new` with all 15 structured fields
- F0-FR-02: Client-side validation with inline errors (no page reload)
- F0-FR-03/05: Redirect to wine detail on success
- F0-FR-06/07: Delete with confirmation dialog; cascade to events and notes
- F0-FR-08: Collection list at `/cellar` with wine cards including readiness badge and latest rating
- F0-FR-09: Vintage year validation 1900 to current+1 (both client and server)
- F0-FR-10/11/12: Bottle size, storage location, and quantity enforced as required constraints
- F0-FR-14: Parameterized queries mandatory for all DB writes
- F0-FR-15: Wine detail page aggregates wine fields + tasting notes + bottle events

**Implemented Via:**
- Routes: `/wines/new`, `/wines/[id]`, `/wines/[id]/edit`, `/cellar`
- APIs: `GET/POST /api/wines`, `GET/PUT/DELETE /api/wines/[id]`
- Components: `WineForm`, `WineCard`, `CellarList`, `Modal`, `ErrorMessage`
- DB: `wines` table with FK to `storage_locations`; CASCADE delete to `bottle_events` and `tasting_notes`

---

### F1: Quantity & Bottle Status

**PRD Reference:** PRD §5 F1 | **Priority:** P0 — Critical

**Key FRD Requirements:**
- F1-FR-01/02: +/− controls visible on wine detail; − disabled at quantity 0
- F1-FR-03: Increment via `PATCH /api/wines/[id]/quantity`; no event logged
- F1-FR-04/05: Decrement opens `DecrementModal`; atomic transaction: UPDATE quantity + INSERT bottle_event
- F1-FR-06: Server-side quantity guard returns HTTP 409 on race condition
- F1-FR-07/08: "Cellar Empty" badge at quantity 0; wine record retained
- F1-FR-09: Event log append-only (no edit/delete at application layer)
- F1-FR-10/11: Post-Consumed/Gifted prompt for tasting note creation
- F1-FR-12: Event log displayed reverse-chronologically on wine detail page

**Implemented Via:**
- Routes: `/wines/[id]`
- APIs: `PATCH /api/wines/[id]/quantity`, `POST/GET /api/wines/[id]/bottle-events`
- Components: `QuantityControls`, `DecrementModal`, `TastingNotePrompt`, `Badge`
- DB: `bottle_events` table; atomic `withTransaction()` for decrement+event

---

### F2: Storage Locations

**PRD Reference:** PRD §5 F2 | **Priority:** P0 — Critical

**Key FRD Requirements:**
- F2-FR-01/02: Locations management page at `/locations` with name and wine count per location
- F2-FR-03/04: Create new and inline-rename existing locations
- F2-FR-05: Case-insensitive unique name constraint enforced by DB index + 409 error
- F2-FR-06/07/08: Non-destructive delete: UPDATE wines SET storage_location_id = NULL then DELETE location in one transaction
- F2-FR-09: "Location Unknown" badge on wines with NULL location
- F2-FR-10: Dashboard warning banner when any Location Unknown wines exist
- F2-FR-11/12: Required location dropdown on add/edit wine forms; null-location handling

**Implemented Via:**
- Routes: `/locations`, `/wines/new`, `/wines/[id]/edit`
- APIs: `GET/POST /api/locations`, `PUT/DELETE /api/locations/[id]`
- Components: `LocationsManager`, `WineForm` (location dropdown), `Badge`
- DB: `storage_locations` table; `wines.storage_location_id` FK with `ON DELETE SET NULL`; `idx_storage_locations_name_lower`

---

### F3: Search & Filter

**PRD Reference:** PRD §5 F3 | **Priority:** P1 — High

**Key FRD Requirements:**
- F3-FR-01: All data loaded once server-side; all filtering client-side
- F3-FR-02/03: Full-text search (name/producer/grape/notes) with 200–300 ms debounce
- F3-FR-04: 9 filter dimensions (type, producer, country, region, vintage, grape, location, readiness, rating)
- F3-FR-05/06: OR within dimension, AND across dimensions
- F3-FR-07/08: Dismissible filter chips; "Clear all filters"
- F3-FR-09: 7 sort options
- F3-FR-11: Filter state persisted in `sessionStorage` key `wineapp_cellar_filter_state`
- F3-FR-13: Readiness filter uses same `getReadinessBadge()` pure function as F5

**Implemented Via:**
- Routes: `/cellar`
- APIs: `GET /api/wines` (initial load only)
- Components: `CellarList`, `FilterPanel`, `FilterChips`, `EmptyState`
- Client State: `CellarFilterState` interface; `sessionStorage`
- Library: `lib/utils/readiness.ts` (shared with F5)

---

### F4: Tasting Notes & Ratings

**PRD Reference:** PRD §5 F4 | **Priority:** P1 — High

**Key FRD Requirements:**
- F4-FR-01/02: Add Tasting Note form at `/wines/[id]/tasting-notes/new`; `date_tasted` required
- F4-FR-03/04: Multiple notes per wine; displayed reverse-chronologically on wine detail
- F4-FR-05/06/07: Configurable rating scale: 5-star selector OR 100-point numeric input
- F4-FR-08: Rating scale read from `app_settings` on every form render
- F4-FR-09/10: Latest rating on wine cards; no rating shown if no notes
- F4-FR-11/12: Rating scale changeable via settings UI without retroactive conversion
- F4-FR-14/15: Append-only notes; form reachable from bottle event prompt

**Implemented Via:**
- Routes: `/wines/[id]/tasting-notes/new`, `/wines/[id]`
- APIs: `GET/POST /api/wines/[id]/tasting-notes`, `GET /api/settings`, `PUT /api/settings/rating-system`
- Components: `TastingNoteForm`, `WineCard` (latest_rating display)
- DB: `tasting_notes` table; `app_settings` table (key: `rating_system`)

---

### F5: Drinking Window

**PRD Reference:** PRD §5 F5 | **Priority:** P1 — High

**Key FRD Requirements:**
- F5-FR-01/02: `drink_window_start` and `drink_window_end` on wine add/edit forms; start ≤ end
- F5-FR-03: Badge logic: No Window Set / Hold / Approaching Peak / Drink Now / Past Window
- F5-FR-04/05: Badge on every wine card and wine detail page
- F5-FR-06/07: Dashboard Drink Now shelf filters and sorts by window
- F5-FR-08: "Approaching Peak" prioritized when `CURRENT_YEAR = start − 1`
- F5-FR-09/10: "No Window Set" for null fields; stateless computation on every render
- F5-FR-11: Readiness available as F3 filter dimension

**Implemented Via:**
- Columns: `wines.drink_window_start`, `wines.drink_window_end` (INTEGER NULL)
- Library: `lib/utils/readiness.ts` — `getReadinessBadge(startYear, endYear, currentYear)` pure function
- Components: `ReadinessBadge`
- Shared with: F3 (`CellarList` readiness filter), F6 (Dashboard Drink Now shelf)

---

### F6: Collection Dashboard

**PRD Reference:** PRD §5 F6 | **Priority:** P0 — Critical

**Key FRD Requirements:**
- F6-FR-01/02: Default landing page at `/`; fully server-rendered
- F6-FR-03 to F6-FR-08: 5 summary stat cards calculated server-side
- F6-FR-09/10: Drink Now shelf with wine cards sorted by `drink_window_end` ASC
- F6-FR-11/12/13: Breakdowns by type, region, and decade
- F6-FR-14/15/16: Recently Added (5), Recently Consumed/Gifted (5), Highest Rated (5)
- F6-FR-17: All cards/rows link to `/cellar` with pre-applied filters
- F6-FR-18: Location Unknown warning banner
- F6-FR-19/20: Empty states for zero collection and zero Drink Now wines

**Implemented Via:**
- Routes: `/` (`app/page.tsx`)
- APIs: `GET /api/dashboard` (testing convenience endpoint)
- Components: `StatCards`, `DrinkNowShelf`, `BreakdownSection`
- DB Queries: `lib/db/queries/dashboard.ts` — parallel aggregate queries on `wines`, `bottle_events`, `tasting_notes`, `storage_locations`

---

## 5. Test Case Coverage Matrix

This matrix maps each user story to its primary test scenarios and the functional requirements covered. Test IDs follow the pattern `TEST-{story_id}-{seq}`.

### Epic 0: Wine Inventory CRUD

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-0.1 | TEST-0.1-01 | Render Add Wine form at `/wines/new` with all required fields | F0-FR-01 |
| US-0.1 | TEST-0.1-02 | Submit without required fields — inline errors visible, no page reload | F0-FR-02 |
| US-0.1 | TEST-0.1-03 | Submit vintage outside 1900–current+1 — validation error | F0-FR-09 |
| US-0.1 | TEST-0.1-04 | Bottle size free-text rejected; only dropdown values accepted | F0-FR-10 |
| US-0.1 | TEST-0.1-05 | Storage location dropdown populated from database | F0-FR-11 |
| US-0.1 | TEST-0.1-06 | Quantity < 0 rejected | F0-FR-12 |
| US-0.1 | TEST-0.1-07 | Drink window start > end rejected | F0-FR-02 |
| US-0.1 | TEST-0.1-08 | Successful submit → redirect to `/wines/[new_id]` | F0-FR-03 |
| US-0.2 | TEST-0.2-01 | Wine detail page renders all fields at `/wines/[id]` | F0-FR-15 |
| US-0.2 | TEST-0.2-02 | Tasting notes shown in reverse-chronological order | F0-FR-15 |
| US-0.2 | TEST-0.2-03 | Bottle events listed reverse-chronologically | F0-FR-15 |
| US-0.2 | TEST-0.2-04 | Non-existent wine ID returns 404 page | F0-FR-15 |
| US-0.2 | TEST-0.2-05 | "Location Unknown" badge shown when `storage_location_id = NULL` | F2-FR-09 |
| US-0.3 | TEST-0.3-01 | Edit form pre-populated with all existing field values | F0-FR-04 |
| US-0.3 | TEST-0.3-02 | All validation rules from US-0.1 apply on edit form | F0-FR-09, F0-FR-10, F0-FR-12, F0-FR-13 |
| US-0.3 | TEST-0.3-03 | Successful edit → redirect to `/wines/[id]` | F0-FR-05 |
| US-0.4 | TEST-0.4-01 | "Delete Wine" action accessible from wine detail page | F0-FR-06 |
| US-0.4 | TEST-0.4-02 | Confirmation dialog shows correct warning text | F0-FR-06 |
| US-0.4 | TEST-0.4-03 | Confirm deletion → wine, events, and notes removed | F0-FR-07 |
| US-0.4 | TEST-0.4-04 | After deletion → redirect to `/cellar` | F0-FR-07 |
| US-0.4 | TEST-0.4-05 | Cancel dialog → no data change | F0-FR-06 |

### Epic 1: Quantity & Bottle Status

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-1.1 | TEST-1.1-01 | Increment (+) button increases quantity by 1 without page reload | F1-FR-01, F1-FR-03 |
| US-1.1 | TEST-1.1-02 | Decrement (−) button disabled when quantity = 0 | F1-FR-02 |
| US-1.1 | TEST-1.1-03 | Clicking (−) opens modal with event type selector | F1-FR-04 |
| US-1.1 | TEST-1.1-04 | Confirming decrement atomically decrements quantity and logs event | F1-FR-05 |
| US-1.1 | TEST-1.1-05 | Server returns 409 on decrement when quantity already 0 | F1-FR-06 |
| US-1.2 | TEST-1.2-01 | Modal offers Consumed / Gifted / Opened event types | F1-FR-04 |
| US-1.2 | TEST-1.2-02 | Event log shows type, date, and optional note in reverse order | F1-FR-12 |
| US-1.2 | TEST-1.2-03 | Event log entries cannot be edited or deleted | F1-FR-09 |
| US-1.2 | TEST-1.2-04 | "Cellar Empty" badge displayed when quantity reaches 0 | F1-FR-07 |
| US-1.2 | TEST-1.2-05 | Wine record retained in database at quantity 0 | F1-FR-08 |
| US-1.3 | TEST-1.3-01 | Post-Consumed event shows tasting note prompt banner | F1-FR-10 |
| US-1.3 | TEST-1.3-02 | Post-Gifted event shows tasting note prompt banner | F1-FR-10 |
| US-1.3 | TEST-1.3-03 | "Add Note" navigates to tasting note form | F1-FR-11 |
| US-1.3 | TEST-1.3-04 | "Skip" dismisses banner; no navigation | F1-FR-11 |
| US-1.3 | TEST-1.3-05 | Opened/Decanting event does NOT show prompt | F1-FR-10 |

### Epic 2: Storage Locations

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-2.1 | TEST-2.1-01 | `/locations` renders all locations with name and wine count | F2-FR-01, F2-FR-02 |
| US-2.1 | TEST-2.1-02 | Create location with valid name succeeds | F2-FR-03 |
| US-2.1 | TEST-2.1-03 | Create with duplicate name (case-insensitive) shows inline error | F2-FR-05 |
| US-2.1 | TEST-2.1-04 | Inline rename updates location name | F2-FR-04 |
| US-2.1 | TEST-2.1-05 | Delete shows confirmation dialog with affected wine warning | F2-FR-06 |
| US-2.1 | TEST-2.1-06 | Confirm deletion removes location; affected wines get NULL FK | F2-FR-07, F2-FR-08 |
| US-2.1 | TEST-2.1-07 | After deletion: banner shows count of newly Location Unknown wines | F2-FR-07 |
| US-2.1 | TEST-2.1-08 | Empty locations page shows onboarding message | F2-FR-13 |
| US-2.2 | TEST-2.2-01 | Add Wine and Edit Wine forms include required location dropdown | F2-FR-11 |
| US-2.2 | TEST-2.2-02 | Submitting without location selection shows validation error | F2-FR-11 |
| US-2.2 | TEST-2.2-03 | Location name displayed on wine cards and detail page | F2-FR-11 |
| US-2.3 | TEST-2.3-01 | Wines with NULL location show "Location Unknown" badge on card | F2-FR-09 |
| US-2.3 | TEST-2.3-02 | Dashboard shows warning banner when Location Unknown count > 0 | F2-FR-10 |
| US-2.3 | TEST-2.3-03 | Edit Wine for Location Unknown wine requires selecting valid location | F2-FR-12 |
| US-2.3 | TEST-2.3-04 | Location Unknown wines remain accessible in cellar list | F2-FR-09 |

### Epic 3: Search & Filter

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-3.1 | TEST-3.1-01 | `/cellar` loads all wines server-side; no additional API calls on filter | F3-FR-01 |
| US-3.1 | TEST-3.1-02 | Search by wine name matches substring (case-insensitive) | F3-FR-02 |
| US-3.1 | TEST-3.1-03 | Search result updates after 200–300 ms debounce | F3-FR-03 |
| US-3.1 | TEST-3.1-04 | Filter by wine type shows only matching wines | F3-FR-04 |
| US-3.1 | TEST-3.1-05 | Multi-value type filter combines with OR logic | F3-FR-05 |
| US-3.1 | TEST-3.1-06 | Cross-dimension filters combine with AND logic | F3-FR-06 |
| US-3.1 | TEST-3.1-07 | Result count label "Showing N of M wines" updates reactively | F3-FR-10 |
| US-3.1 | TEST-3.1-08 | No-match state shows "No wines match your filters." message | F3-FR-12 |
| US-3.2 | TEST-3.2-01 | Active filter values show as chip badges above results | F3-FR-07 |
| US-3.2 | TEST-3.2-02 | Clicking × on chip removes that filter; list updates immediately | F3-FR-07 |
| US-3.2 | TEST-3.2-03 | "Clear all filters" resets all dimensions and search | F3-FR-08 |
| US-3.2 | TEST-3.2-04 | Sort by "Vintage ascending" produces correct ordering | F3-FR-09 |
| US-3.3 | TEST-3.3-01 | Filter state persisted to `sessionStorage` on change | F3-FR-11 |
| US-3.3 | TEST-3.3-02 | Returning to `/cellar` within session restores filter state | F3-FR-11 |
| US-3.3 | TEST-3.3-03 | Malformed `sessionStorage` data resets to default silently | F3-FR-11 |

### Epic 4: Tasting Notes & Ratings

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-4.1 | TEST-4.1-01 | Tasting note form at `/wines/[id]/tasting-notes/new` renders wine header | F4-FR-01 |
| US-4.1 | TEST-4.1-02 | Submit without `date_tasted` shows inline validation error | F4-FR-02 |
| US-4.1 | TEST-4.1-03 | Future `date_tasted` rejected | F4-FR-02 |
| US-4.1 | TEST-4.1-04 | Rating input is 1–5 star selector when scale = `5star` | F4-FR-06 |
| US-4.1 | TEST-4.1-05 | Rating input is 1–100 numeric when scale = `100pt` | F4-FR-07 |
| US-4.1 | TEST-4.1-06 | Successful note submission redirects to `/wines/[id]` | F4-FR-13 |
| US-4.2 | TEST-4.2-01 | Wine detail shows all tasting notes in reverse-chronological order | F4-FR-04 |
| US-4.2 | TEST-4.2-02 | Latest rating shown on wine card in cellar list | F4-FR-09 |
| US-4.2 | TEST-4.2-03 | No rating shown on card when wine has no notes | F4-FR-10 |
| US-4.2 | TEST-4.2-04 | Empty state with "Add Tasting Note" link when no notes exist | F4-FR-04 |
| US-4.3 | TEST-4.3-01 | Rating scale setting toggles between 5-star and 100-pt | F4-FR-11 |
| US-4.3 | TEST-4.3-02 | Changing scale updates form input type immediately | F4-FR-05, F4-FR-08 |
| US-4.3 | TEST-4.3-03 | Existing stored ratings unchanged after scale switch | F4-FR-12 |

### Epic 5: Drinking Window

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-5.1 | TEST-5.1-01 | Wine card shows "No Window Set" badge when no window configured | F5-FR-09 |
| US-5.1 | TEST-5.1-02 | Wine card shows "Hold" badge when current year < start year | F5-FR-03 |
| US-5.1 | TEST-5.1-03 | Wine card shows "Approaching Peak" when current year = start − 1 | F5-FR-08 |
| US-5.1 | TEST-5.1-04 | Wine card shows "Drink Now" when start ≤ current ≤ end | F5-FR-03 |
| US-5.1 | TEST-5.1-05 | Wine card shows "Past Window" when current year > end | F5-FR-03 |
| US-5.1 | TEST-5.1-06 | Readiness badge displayed prominently on wine detail page | F5-FR-05 |
| US-5.1 | TEST-5.1-07 | Badges recalculated on each page load without manual refresh | F5-FR-10 |
| US-5.2 | TEST-5.2-01 | Readiness filter dimension available in F3 filter panel | F5-FR-11 |
| US-5.2 | TEST-5.2-02 | Filtering by "Drink Now" shows only wines in window | F5-FR-11, F3-FR-13 |
| US-5.2 | TEST-5.2-03 | Multiple readiness statuses can be selected (OR logic) | F3-FR-05 |

### Epic 6: Collection Dashboard

| User Story | Test ID | Test Scenario | FR Coverage |
|------------|---------|---------------|-------------|
| US-6.1 | TEST-6.1-01 | Route `/` is default landing page (HTTP 200) | F6-FR-01 |
| US-6.1 | TEST-6.1-02 | Five stat cards rendered with correct values | F6-FR-03, F6-FR-04, F6-FR-05, F6-FR-06, F6-FR-07 |
| US-6.1 | TEST-6.1-03 | Stats are server-side calculated (no client API calls on load) | F6-FR-02 |
| US-6.1 | TEST-6.1-04 | Each stat card links to `/cellar` with pre-applied filter | F6-FR-17 |
| US-6.1 | TEST-6.1-05 | Location Unknown banner appears when count > 0 | F6-FR-18 |
| US-6.1 | TEST-6.1-06 | Empty state + "Add Your First Wine" button when 0 wines | F6-FR-19 |
| US-6.2 | TEST-6.2-01 | Drink Now shelf shows only wines within current window | F6-FR-09, F5-FR-06 |
| US-6.2 | TEST-6.2-02 | Shelf sorted by `drink_window_end` ascending | F6-FR-09, F5-FR-07 |
| US-6.2 | TEST-6.2-03 | Shelf is horizontally scrollable on 375 px viewport | F6-FR-09, NFR-1 |
| US-6.2 | TEST-6.2-04 | Each shelf card links to wine detail page | F6-FR-10 |
| US-6.2 | TEST-6.2-05 | Empty state when no Drink Now wines | F6-FR-20 |
| US-6.3 | TEST-6.3-01 | "By Type" breakdown shows bottle count per wine type | F6-FR-11 |
| US-6.3 | TEST-6.3-02 | "By Region" breakdown shows top 10 regions | F6-FR-12 |
| US-6.3 | TEST-6.3-03 | "By Decade" breakdown groups by vintage decade | F6-FR-13 |
| US-6.3 | TEST-6.3-04 | "Recently Added" shows last 5 wines | F6-FR-14 |
| US-6.3 | TEST-6.3-05 | "Recently Consumed" shows last 5 consumed AND gifted events | F6-FR-15 |
| US-6.3 | TEST-6.3-06 | "Highest Rated" shows top 5 by latest note rating | F6-FR-16 |
| US-6.3 | TEST-6.3-07 | All breakdown rows link to `/cellar` with pre-applied filter | F6-FR-17 |

---

## 6. Coverage Summary

### Story Coverage by Feature

| Feature | Priority | User Stories | Test Cases | FR Coverage |
|---------|----------|-------------|------------|-------------|
| F0: Wine Inventory CRUD | P0 | US-0.1, US-0.2, US-0.3, US-0.4 (4 stories) | TEST-0.1-01 to TEST-0.4-05 (21 tests) | F0-FR-01 to F0-FR-15 (15/15) |
| F1: Quantity & Bottle Status | P0 | US-1.1, US-1.2, US-1.3 (3 stories) | TEST-1.1-01 to TEST-1.3-05 (15 tests) | F1-FR-01 to F1-FR-13 (13/13) |
| F2: Storage Locations | P0 | US-2.1, US-2.2, US-2.3 (3 stories) | TEST-2.1-01 to TEST-2.3-04 (15 tests) | F2-FR-01 to F2-FR-13 (13/13) |
| F3: Search & Filter | P1 | US-3.1, US-3.2, US-3.3 (3 stories) | TEST-3.1-01 to TEST-3.3-03 (15 tests) | F3-FR-01 to F3-FR-14 (14/14) |
| F4: Tasting Notes & Ratings | P1 | US-4.1, US-4.2, US-4.3 (3 stories) | TEST-4.1-01 to TEST-4.3-03 (13 tests) | F4-FR-01 to F4-FR-15 (15/15) |
| F5: Drinking Window | P1 | US-5.1, US-5.2 (2 stories) | TEST-5.1-01 to TEST-5.2-03 (10 tests) | F5-FR-01 to F5-FR-11 (11/11) |
| F6: Collection Dashboard | P0 | US-6.1, US-6.2, US-6.3 (3 stories) | TEST-6.1-01 to TEST-6.3-07 (19 tests) | F6-FR-01 to F6-FR-20 (20/20) |
| **Totals** | — | **21 stories** | **108 test cases** | **101/101 FRs (100%)** |

### Non-Functional Requirement Coverage

| NFR | Requirement | Verified By |
|-----|-------------|-------------|
| NFR-1 | Mobile responsiveness at 375 px | TEST-6.2-03; all route smoke tests at 375 px |
| NFR-2 | WCAG 2.1 AA; tap targets ≥ 44 px | Accessibility audit; keyboard navigation tests |
| NFR-3 | Dashboard load < 3 s on 4G | US-6.1 performance acceptance; TEST-6.1-01 |
| NFR-4 | No frame-blocking headers | Header inspection test; `next.config.mjs` review |
| NFR-5 | `docker compose up` zero-manual-setup | Container integration test; migration smoke test |
| NFR-6 | `next.config.mjs` only (no `.ts`) | Repository lint check; pre-commit hook |
| NFR-7 | `DATABASE_URL` host = `db` | `.env.example` review; container startup test |
| NFR-8 | Data integrity (quantity, vintage, location) | TEST-0.1-03, TEST-0.1-06, TEST-1.1-05, TEST-2.1-06 |
| NFR-9 | Brand compliance | Visual regression / UI review |
| NFR-10 | No authentication | Architecture review; no auth routes present |

### Route Coverage

| Route | HTTP | Feature(s) | Story Coverage |
|-------|------|-----------|----------------|
| `/` | GET 200 | F6 | US-6.1, US-6.2, US-6.3 |
| `/cellar` | GET 200 | F0, F3, F5 | US-0.2, US-3.1, US-3.2, US-3.3, US-5.1, US-5.2 |
| `/wines/new` | GET 200 | F0, F2 | US-0.1, US-2.2 |
| `/wines/[id]` | GET 200 | F0, F1, F4, F5 | US-0.2, US-1.1, US-1.2, US-1.3, US-4.2, US-5.1 |
| `/wines/[id]/edit` | GET 200 | F0, F2, F5 | US-0.3, US-2.3, US-5.1 |
| `/wines/[id]/tasting-notes/new` | GET 200 | F4 | US-4.1 |
| `/locations` | GET 200 | F2 | US-2.1, US-2.2, US-2.3 |

---

## 7. Change Management

### Change Log

| Version | Date | Author | Change Description | Impact |
|---------|------|--------|--------------------|--------|
| 1.0 | 2026-06-12 | Spec Generator | Initial RTM creation from PRD v1.0, FRD v1.0, TechArch v1.0, UserStories v1.0 | Baseline |

### Pending Change Requests

None at baseline.

### Change Control Process

Future changes to any spec document (PRD, FRD, TechArch, UserStories) must be reflected in this RTM within the same version bump. The RTM version must be incremented whenever:

1. A new PRD feature is added or an existing feature is modified in scope.
2. A new FRD requirement is added, modified, or removed.
3. A new user story is added, its acceptance criteria are changed, or its feature reference is updated.
4. A TechArch component or API endpoint is added or renamed.

---

## 8. Traceability Validation Checklist

The following self-validation checks confirm RTM completeness:

- [x] All 7 PRD features (F0–F6) have entries in the traceability matrix
- [x] All 101 FRD functional requirements (F0-FR-01 to F6-FR-20) are mapped to at least one user story and one TechArch component
- [x] All 21 user stories (US-0.1 to US-6.3) trace back to a PRD feature and FRD requirement
- [x] All 10 non-functional requirements (NFR-1 to NFR-10) are listed in Section 2 and covered in Section 6
- [x] All 7 application routes are listed in the route coverage table
- [x] Every user story has at least one test case
- [x] All FR-IDs follow the convention `F{n}-FR-{nn}`
- [x] All user story IDs follow the convention `US-{epic}.{seq}`
- [x] All test IDs follow the convention `TEST-{story_id}-{seq}`
- [x] No PRD feature lacks FRD requirement coverage
- [x] No orphaned TechArch component (all map to at least one FR)

---

## 9. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | — | __________________________ | __________ |
| Technical Lead | — | __________________________ | __________ |
| QA Lead | — | __________________________ | __________ |
| Project Manager | — | __________________________ | __________ |

**Document Status:** Draft — awaiting stakeholder review and sign-off before implementation begins.

---

*Referenced documents: PRD-wineapp.md v1.0 · FRD-wineapp.md v1.0 · TechArch-wineapp.md v1.0 · UserStories-wineapp.md v1.0 · .planning/PROJECT.md*
*Downstream consumers: Implementation phase agents, QA test plans, Definition of Done checklists*
