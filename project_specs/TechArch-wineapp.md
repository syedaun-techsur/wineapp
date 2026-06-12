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
---

## 2. Component Architecture

### Backend Components

#### DB Connection Pool (`lib/db/pool.ts`)

Manages the PostgreSQL connection pool. Exported as a singleton so all Server Components and API routes share one pool across the Node.js process lifetime.

```
lib/
  db/
    pool.ts          ← singleton pg.Pool; reads DATABASE_URL
    queries/
      wines.ts       ← all wine-related SQL helpers
      locations.ts   ← storage location SQL helpers
      events.ts      ← bottle event SQL helpers
      notes.ts       ← tasting note SQL helpers
      dashboard.ts   ← aggregate query helpers
      settings.ts    ← app settings read/write
```

Responsibilities:
- Open connection pool on first import (`max: 10`)
- Expose `query(sql, params)` wrapper
- Expose `withTransaction(fn)` helper for atomic operations (decrement+event, delete location)

#### API Route Handlers (`app/api/`)

All API routes are Next.js 14 App Router route files (`route.ts`). They:
- Parse and validate the request body / path params
- Delegate to the query helpers in `lib/db/queries/`
- Return structured JSON responses with correct HTTP status codes
- Never emit frame-blocking headers (controlled globally in `next.config.mjs`)

#### Server Actions (`app/actions/`)

Used for form submissions from Client Components. Server Actions replace traditional form POST to API routes for create/update/delete operations initiated from forms. They run on the server, call the same `lib/db/queries/` helpers, and trigger redirects via `redirect()` from `next/navigation`.

#### Migration Runner (`scripts/migrate.js`)

Node.js script executed as `npm run migrate` before Next.js starts. Reads `.sql` files from `db/` in lexicographic order, executes each in a transaction, and exits with code 0 on success.

---

### Frontend Components

#### Layout & Navigation (`app/layout.tsx`)

Root layout providing:
- Google Fonts / self-hosted font loading (Montserrat 900, Open Sans 400/600, JetBrains Mono 400)
- Global CSS variables (brand colors, typography scale)
- Top navigation bar linking to: `/` (Dashboard), `/cellar` (Collection), `/locations` (Locations)
- Footer (optional)

Navigation links: ONLY to implemented routes — `/`, `/cellar`, `/locations`. No links to unimplemented routes.

#### Page Components (Server Components)

| File | Route | Data fetched |
|------|-------|-------------|
| `app/page.tsx` | `/` | Dashboard aggregate data |
| `app/cellar/page.tsx` | `/cellar` | All wines with location names + latest ratings |
| `app/wines/new/page.tsx` | `/wines/new` | Storage locations list |
| `app/wines/[id]/page.tsx` | `/wines/[id]` | Wine detail + events + notes |
| `app/wines/[id]/edit/page.tsx` | `/wines/[id]/edit` | Wine record + locations list |
| `app/wines/[id]/tasting-notes/new/page.tsx` | `/wines/[id]/tasting-notes/new` | Wine name/vintage + app_settings |
| `app/locations/page.tsx` | `/locations` | All locations with wine counts + app_settings |

#### Client Components

| Component | Purpose |
|-----------|---------|
| `WineForm` | Add/Edit wine form with client-side validation; calls Server Action |
| `CellarList` | Client Component receiving wines array; handles all F3 filter/sort/search state + sessionStorage persistence |
| `FilterPanel` | Filter controls (type, region, vintage, etc.) inside CellarList |
| `FilterChips` | Dismissible active filter chip badges |
| `QuantityControls` | +/− buttons on wine detail; PATCH/POST via fetch; shows modal for decrement |
| `Decrement Modal` | Event type selector + note textarea; triggered by − button |
| `TastingNotePrompt` | Post-consume/gift banner prompting tasting note creation |
| `LocationsManager` | Inline create/rename/delete for storage locations |
| `ReadinessBadge` | Pure display component for drinking window status |

#### Shared UI Components (`components/ui/`)

| Component | Description |
|-----------|-------------|
| `Button` | 2px-radius, uppercase, brand-compliant; variants: primary (gold), secondary (black), destructive |
| `Badge` | Readiness badge, Cellar Empty badge, Location Unknown badge |
| `Card` | Wine card used on cellar list, dashboard shelf, recently added/rated lists |
| `Modal` | Accessible dialog for delete confirmation, decrement event selection |
| `Input`, `Select`, `Textarea` | Form controls styled to USWDS + TechSur brand |
| `ErrorMessage` | Inline field validation error message |
| `EmptyState` | Empty collection / no-filter-match states |

---

### Data Flow: Add Wine

```
User fills /wines/new form
      │
      ▼
WineForm (Client Component)
  Client-side validation (required fields, vintage range, bottle size)
      │ on submit
      ▼
Server Action: createWine(formData)
  Server-side validation
      │
      ├─ fail → return field errors → WineForm shows inline messages
      │
      └─ pass → INSERT into wines
                    │
                    ▼
                redirect(303) → /wines/[new_id]
```

### Data Flow: Decrement + Bottle Event (Atomic)

```
User clicks − button on /wines/[id]
      │
      ▼
DecremantModal opens
  User selects event_type + optional note
      │ confirms
      ▼
POST /api/wines/[id]/bottle-events
      │
      ▼
API Route Handler
  BEGIN TRANSACTION
    CHECK quantity > 0           ← 409 if zero
    UPDATE wines SET quantity = quantity - 1 WHERE id = $1
    INSERT INTO bottle_events (wine_id, event_type, note, occurred_at)
  COMMIT
      │
      ├─ success → { quantity, event } → client updates display
      │
      └─ fail → ROLLBACK → 500 DB_ERROR
```

---
---

## 3. Data Model

### Entity-Relationship Diagram

```
┌─────────────────────┐         ┌──────────────────────────────────────────┐
│   storage_locations │         │                  wines                    │
│─────────────────────│         │──────────────────────────────────────────│
│ id           UUID PK│◄──────┐ │ id                UUID PK                │
│ name         VARCHAR│  0..* │ │ name              VARCHAR(255) NOT NULL   │
│ created_at   TSTZ   │       └─┤ storage_location_id UUID FK → NULL       │
│ updated_at   TSTZ   │         │ producer          VARCHAR(255) NOT NULL   │
└─────────────────────┘         │ vintage_year      SMALLINT NOT NULL       │
                                 │ wine_type         VARCHAR(20) NOT NULL    │
                                 │ grape_varieties   VARCHAR(500)            │
                                 │ country           VARCHAR(100)            │
                                 │ region            VARCHAR(100)            │
                                 │ bottle_size_ml    SMALLINT NOT NULL       │
                                 │ quantity          INTEGER NOT NULL ≥ 0    │
                                 │ purchase_date     DATE                    │
                                 │ purchase_source   VARCHAR(255)            │
                                 │ purchase_price    NUMERIC(10,2)           │
                                 │ drink_window_start INTEGER               │
                                 │ drink_window_end   INTEGER               │
                                 │ notes             TEXT                    │
                                 │ created_at        TSTZ NOT NULL           │
                                 │ updated_at        TSTZ NOT NULL           │
                                 └──────────────┬───────────────────────────┘
                                                │ 1
                                    ┌───────────┴──────────────┐
                                    │ 0..*                0..* │
                        ┌───────────▼───────────┐ ┌───────────▼────────────┐
                        │    bottle_events       │ │     tasting_notes      │
                        │───────────────────────│ │────────────────────────│
                        │ id         UUID PK    │ │ id          UUID PK    │
                        │ wine_id    UUID FK    │ │ wine_id     UUID FK    │
                        │ event_type VARCHAR(20)│ │ date_tasted DATE NN    │
                        │ note       VARCHAR(1k)│ │ appearance  TEXT       │
                        │ occurred_at TSTZ NN   │ │ aroma       TEXT       │
                        │ created_at  TSTZ NN   │ │ flavor      TEXT       │
                        └───────────────────────┘ │ finish      TEXT       │
                                                   │ rating      SMALLINT   │
                                                   │ would_buy_again VARCHAR│
                        ┌──────────────────────┐  │ occasion    VARCHAR    │
                        │     app_settings     │  │ guest_feedback TEXT    │
                        │──────────────────────│  │ created_at  TSTZ NN   │
                        │ key   VARCHAR(100) PK│  └────────────────────────┘
                        │ value TEXT NOT NULL  │
                        │ updated_at TSTZ NN  │
                        └──────────────────────┘
```

### Referential Integrity

| Child Table | FK Column | Parent Table | On Delete |
|-------------|-----------|--------------|-----------|
| `wines` | `storage_location_id` | `storage_locations.id` | SET NULL |
| `bottle_events` | `wine_id` | `wines.id` | CASCADE |
| `tasting_notes` | `wine_id` | `wines.id` | CASCADE |

---

### Complete PostgreSQL 16 DDL

#### Migration file: `db/001_initial_schema.sql`

```sql
-- ============================================================
-- SimpleWineApp — Initial Schema
-- PostgreSQL 16
-- Migration: 001_initial_schema.sql
-- Run via: npm run migrate (auto-executed on container start)
-- ============================================================

-- Enable UUID generation
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================
-- Table: storage_locations
-- ============================================================
CREATE TABLE IF NOT EXISTS storage_locations (
    id          UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_storage_locations_name UNIQUE (name)
);

-- Case-insensitive uniqueness: prevents "Basement" and "basement" coexisting
CREATE UNIQUE INDEX IF NOT EXISTS idx_storage_locations_name_lower
    ON storage_locations (LOWER(name));

COMMENT ON TABLE storage_locations
    IS 'User-defined named storage locations for wine bottles.';
COMMENT ON COLUMN storage_locations.name
    IS 'Display name of the storage location. Unique case-insensitively.';

-- ============================================================
-- Table: wines
-- ============================================================
CREATE TABLE IF NOT EXISTS wines (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    name                 VARCHAR(255)  NOT NULL,
    producer             VARCHAR(255)  NOT NULL,
    vintage_year         SMALLINT      NOT NULL
                             CONSTRAINT chk_wines_vintage_range
                             CHECK (vintage_year >= 1900 AND vintage_year <= 2200),
    wine_type            VARCHAR(20)   NOT NULL
                             CONSTRAINT chk_wines_type
                             CHECK (wine_type IN ('Red','White','Rosé','Sparkling','Dessert','Fortified')),
    grape_varieties      VARCHAR(500)  NULL,
    country              VARCHAR(100)  NULL,
    region               VARCHAR(100)  NULL,
    bottle_size_ml       SMALLINT      NOT NULL
                             CONSTRAINT chk_wines_bottle_size
                             CHECK (bottle_size_ml IN (375, 750, 1000, 1500, 3000, 6000)),
    quantity             INTEGER       NOT NULL DEFAULT 0
                             CONSTRAINT chk_wines_quantity_nonneg
                             CHECK (quantity >= 0),
    storage_location_id  UUID          NULL
                             REFERENCES storage_locations(id)
                             ON DELETE SET NULL,
    purchase_date        DATE          NULL,
    purchase_source      VARCHAR(255)  NULL,
    purchase_price       NUMERIC(10,2) NULL
                             CONSTRAINT chk_wines_price_nonneg
                             CHECK (purchase_price IS NULL OR purchase_price >= 0),
    drink_window_start   INTEGER       NULL
                             CONSTRAINT chk_wines_dw_start_range
                             CHECK (drink_window_start IS NULL
                                    OR (drink_window_start >= 1900
                                        AND drink_window_start <= 2200)),
    drink_window_end     INTEGER       NULL
                             CONSTRAINT chk_wines_dw_end_range
                             CHECK (drink_window_end IS NULL
                                    OR (drink_window_end >= 1900
                                        AND drink_window_end <= 2200)),
    notes                TEXT          NULL,
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_wines_drink_window_order
        CHECK (drink_window_start IS NULL
               OR drink_window_end IS NULL
               OR drink_window_start <= drink_window_end)
);

-- Indexes for filtering, sorting, and JOIN performance
CREATE INDEX IF NOT EXISTS idx_wines_storage_location
    ON wines (storage_location_id);
CREATE INDEX IF NOT EXISTS idx_wines_wine_type
    ON wines (wine_type);
CREATE INDEX IF NOT EXISTS idx_wines_vintage_year
    ON wines (vintage_year);
CREATE INDEX IF NOT EXISTS idx_wines_country
    ON wines (country);
CREATE INDEX IF NOT EXISTS idx_wines_created_at
    ON wines (created_at DESC);
-- Partial index for "Location Unknown" count queries
CREATE INDEX IF NOT EXISTS idx_wines_location_unknown
    ON wines (id)
    WHERE storage_location_id IS NULL;
-- Drinking window range queries (dashboard drink_now_count, approaching_peak_count)
CREATE INDEX IF NOT EXISTS idx_wines_drink_window
    ON wines (drink_window_start, drink_window_end);

COMMENT ON TABLE wines
    IS 'Core wine inventory records. storage_location_id = NULL means Location Unknown.';
COMMENT ON COLUMN wines.quantity
    IS 'Number of bottles currently in cellar. Never negative. 0 = Cellar Empty state.';
COMMENT ON COLUMN wines.storage_location_id
    IS 'NULL when the assigned location was deleted (Location Unknown state).';
COMMENT ON COLUMN wines.drink_window_start
    IS 'Year the wine enters its drinking window (inclusive). NULL = no window set.';
COMMENT ON COLUMN wines.drink_window_end
    IS 'Year the wine exits its drinking window (inclusive). NULL = no window set.';

-- ============================================================
-- Table: bottle_events
-- ============================================================
CREATE TABLE IF NOT EXISTS bottle_events (
    id           UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    wine_id      UUID          NOT NULL
                     REFERENCES wines(id) ON DELETE CASCADE,
    event_type   VARCHAR(20)   NOT NULL
                     CONSTRAINT chk_bottle_events_type
                     CHECK (event_type IN ('consumed', 'gifted', 'opened')),
    note         VARCHAR(1000) NULL,
    occurred_at  TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- Append-only: no UPDATE or DELETE at application layer
CREATE INDEX IF NOT EXISTS idx_bottle_events_wine_id
    ON bottle_events (wine_id);
CREATE INDEX IF NOT EXISTS idx_bottle_events_occurred_at
    ON bottle_events (occurred_at DESC);
CREATE INDEX IF NOT EXISTS idx_bottle_events_event_type
    ON bottle_events (event_type);
-- Composite for dashboard "recently consumed" query
CREATE INDEX IF NOT EXISTS idx_bottle_events_consumed_at
    ON bottle_events (occurred_at DESC)
    WHERE event_type = 'consumed';

COMMENT ON TABLE bottle_events
    IS 'Immutable log of bottles leaving the cellar. Append-only: no edits or deletes permitted.';

-- ============================================================
-- Table: tasting_notes
-- ============================================================
CREATE TABLE IF NOT EXISTS tasting_notes (
    id               UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    wine_id          UUID         NOT NULL
                         REFERENCES wines(id) ON DELETE CASCADE,
    date_tasted      DATE         NOT NULL,
    appearance       TEXT         NULL,
    aroma            TEXT         NULL,
    flavor           TEXT         NULL,
    finish           TEXT         NULL,
    rating           SMALLINT     NULL,
    -- Rating valid range enforced at application layer based on app_settings.rating_system:
    --   5star: 1–5   |   100pt: 1–100
    would_buy_again  VARCHAR(5)   NULL
                         CONSTRAINT chk_tasting_notes_wba
                         CHECK (would_buy_again IS NULL
                                OR would_buy_again IN ('yes', 'no', 'maybe')),
    occasion         VARCHAR(255) NULL,
    guest_feedback   TEXT         NULL,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Append-only: no UPDATE or DELETE at application layer
CREATE INDEX IF NOT EXISTS idx_tasting_notes_wine_id
    ON tasting_notes (wine_id);
CREATE INDEX IF NOT EXISTS idx_tasting_notes_date_tasted
    ON tasting_notes (date_tasted DESC);
CREATE INDEX IF NOT EXISTS idx_tasting_notes_rating
    ON tasting_notes (rating DESC NULLS LAST);
-- Composite for "latest rating per wine" subquery (dashboard highest rated)
CREATE INDEX IF NOT EXISTS idx_tasting_notes_wine_date
    ON tasting_notes (wine_id, date_tasted DESC);

COMMENT ON TABLE tasting_notes
    IS 'Structured per-wine tasting evaluations. Append-only. Rating range depends on app_settings.rating_system.';
COMMENT ON COLUMN tasting_notes.rating
    IS '1–5 when rating_system=5star; 1–100 when rating_system=100pt. Enforced at app layer.';

-- ============================================================
-- Table: app_settings
-- ============================================================
CREATE TABLE IF NOT EXISTS app_settings (
    key        VARCHAR(100) PRIMARY KEY,
    value      TEXT         NOT NULL,
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Seed default rating system preference (idempotent)
INSERT INTO app_settings (key, value)
VALUES ('rating_system', '5star')
ON CONFLICT (key) DO NOTHING;

COMMENT ON TABLE app_settings
    IS 'Key-value application configuration. Known keys: rating_system (5star | 100pt).';
```

---

### Index Summary

| Table | Index | Columns | Purpose |
|-------|-------|---------|---------|
| `storage_locations` | `idx_storage_locations_name_lower` | `LOWER(name)` | Case-insensitive unique name enforcement |
| `wines` | `idx_wines_storage_location` | `storage_location_id` | FK join performance; location filter |
| `wines` | `idx_wines_wine_type` | `wine_type` | Type filter |
| `wines` | `idx_wines_vintage_year` | `vintage_year` | Vintage sort/filter |
| `wines` | `idx_wines_country` | `country` | Country/region filter |
| `wines` | `idx_wines_created_at` | `created_at DESC` | Recently added sort |
| `wines` | `idx_wines_location_unknown` | `id WHERE storage_location_id IS NULL` | Location Unknown count |
| `wines` | `idx_wines_drink_window` | `drink_window_start, drink_window_end` | Drinking window range queries |
| `bottle_events` | `idx_bottle_events_wine_id` | `wine_id` | FK join performance |
| `bottle_events` | `idx_bottle_events_occurred_at` | `occurred_at DESC` | Recent event sort |
| `bottle_events` | `idx_bottle_events_event_type` | `event_type` | Event type filter |
| `bottle_events` | `idx_bottle_events_consumed_at` | `occurred_at DESC WHERE event_type='consumed'` | Dashboard recently consumed |
| `tasting_notes` | `idx_tasting_notes_wine_id` | `wine_id` | FK join performance |
| `tasting_notes` | `idx_tasting_notes_date_tasted` | `date_tasted DESC` | Chronological sort |
| `tasting_notes` | `idx_tasting_notes_rating` | `rating DESC NULLS LAST` | Highest rated filter |
| `tasting_notes` | `idx_tasting_notes_wine_date` | `wine_id, date_tasted DESC` | Latest rating per wine |

---
---

## 4. API Design

**Base path:** `/api/`  
**Format:** `application/json` (all requests and responses)  
**Auth:** None (single-user app)  
**Framework:** Next.js 14 App Router route files (`app/api/.../route.ts`)

### Error Envelope (all error responses)

```json
{ "error": { "code": "ERROR_CODE", "message": "Human-readable message" } }
```

Validation errors (multiple fields):
```json
{ "errors": { "field_name": "error message", "other_field": "error message" } }
```

---

### TypeScript Interfaces

```typescript
// ── Core domain types ────────────────────────────────────────────

type WineType = 'Red' | 'White' | 'Rosé' | 'Sparkling' | 'Dessert' | 'Fortified';
type BottleSizeMl = 375 | 750 | 1000 | 1500 | 3000 | 6000;
type EventType = 'consumed' | 'gifted' | 'opened';
type WouldBuyAgain = 'yes' | 'no' | 'maybe';
type RatingSystem = '5star' | '100pt';
type ReadinessStatus = 'drink_now' | 'approaching_peak' | 'hold' | 'past_window' | 'no_window';

// ── Database row shapes ──────────────────────────────────────────

interface StorageLocation {
  id: string;
  name: string;
  created_at: string;    // ISO 8601 datetime
  updated_at: string;
}

interface StorageLocationWithCount extends StorageLocation {
  wine_count: number;
}

interface Wine {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: WineType;
  grape_varieties: string | null;
  country: string | null;
  region: string | null;
  bottle_size_ml: BottleSizeMl;
  quantity: number;
  storage_location_id: string | null;
  purchase_date: string | null;       // YYYY-MM-DD
  purchase_source: string | null;
  purchase_price: string | null;      // NUMERIC returned as string from pg
  drink_window_start: number | null;
  drink_window_end: number | null;
  notes: string | null;
  created_at: string;
  updated_at: string;
}

interface WineWithMeta extends Wine {
  storage_location_name: string | null;
  latest_rating: number | null;
}

interface BottleEvent {
  id: string;
  wine_id: string;
  event_type: EventType;
  note: string | null;
  occurred_at: string;    // ISO 8601 datetime
  created_at: string;
}

interface TastingNote {
  id: string;
  wine_id: string;
  date_tasted: string;    // YYYY-MM-DD
  appearance: string | null;
  aroma: string | null;
  flavor: string | null;
  finish: string | null;
  rating: number | null;
  would_buy_again: WouldBuyAgain | null;
  occasion: string | null;
  guest_feedback: string | null;
  created_at: string;
}

interface AppSetting {
  key: string;
  value: string;
  updated_at: string;
}

// ── API Request bodies ────────────────────────────────────────────

interface CreateWineBody {
  name: string;                         // required
  producer: string;                     // required
  vintage_year: number;                 // required; 1900–currentYear+1
  wine_type: WineType;                  // required
  grape_varieties?: string;
  country?: string;
  region?: string;
  bottle_size_ml: BottleSizeMl;         // required
  quantity: number;                     // required; ≥ 0
  storage_location_id: string;          // required; valid UUID
  purchase_date?: string;               // YYYY-MM-DD
  purchase_source?: string;
  purchase_price?: number;
  drink_window_start?: number;
  drink_window_end?: number;
  notes?: string;
}

type UpdateWineBody = CreateWineBody;

interface CreateBottleEventBody {
  event_type: EventType;                // required
  note?: string;                        // max 1000 chars
  occurred_at?: string;                 // ISO 8601 datetime; defaults to NOW()
}

interface IncrementQuantityBody {
  action: 'increment';
}

interface CreateTastingNoteBody {
  date_tasted: string;                  // required; YYYY-MM-DD; not future
  appearance?: string;
  aroma?: string;
  flavor?: string;
  finish?: string;
  rating?: number;                      // 1–5 (5star) or 1–100 (100pt)
  would_buy_again?: WouldBuyAgain;
  occasion?: string;
  guest_feedback?: string;
}

interface CreateLocationBody {
  name: string;                         // required; 1–100 chars; unique
}

type UpdateLocationBody = CreateLocationBody;

interface UpdateRatingSystemBody {
  value: RatingSystem;                  // required; '5star' | '100pt'
}

// ── API Response shapes ───────────────────────────────────────────

interface WineListResponse {
  wines: WineWithMeta[];
}

interface WineDetailResponse {
  wine: WineWithMeta;
  tasting_notes: TastingNote[];
  bottle_events: BottleEvent[];
}

interface BottleEventCreatedResponse {
  quantity: number;
  event: BottleEvent;
}

interface QuantityResponse {
  quantity: number;
}

interface BottleEventListResponse {
  events: BottleEvent[];
}

interface TastingNoteListResponse {
  notes: TastingNote[];
}

interface LocationListResponse {
  locations: StorageLocationWithCount[];
}

interface DeleteLocationResponse {
  deleted_id: string;
  affected_wines: number;
}

interface SettingsResponse {
  settings: {
    rating_system: RatingSystem;
  };
}

interface WineCard {
  id: string;
  name: string;
  producer: string;
  vintage_year: number;
  wine_type: WineType;
  quantity: number;
  storage_location_name: string | null;
  drink_window_start: number | null;
  drink_window_end: number | null;
  latest_rating: number | null;
}

interface DashboardResponse {
  stats: {
    totalBottles: number;
    uniqueWines: number;
    drinkNowCount: number;
    approachingPeakCount: number;
    locationUnknownCount: number;
  };
  drinkNowShelf: WineCard[];
  byType: { type: string; count: number }[];
  byRegion: { region: string; count: number }[];
  byDecade: { decade: string; count: number }[];
  recentlyAdded: WineCard[];
  recentlyConsumed: { wine_name: string; occurred_at: string }[];
  highestRated: WineCard[];
}

// ── Drinking Window (pure function) ──────────────────────────────

interface ReadinessBadge {
  status: ReadinessStatus;
  label: string;
  colorToken: string;
}

function getReadinessBadge(
  startYear: number | null,
  endYear: number | null,
  currentYear: number = new Date().getFullYear()
): ReadinessBadge {
  if (startYear === null && endYear === null) {
    return { status: 'no_window', label: 'No Window Set', colorToken: '--badge-neutral' };
  }
  if (endYear !== null && currentYear > endYear) {
    return { status: 'past_window', label: 'Past Window', colorToken: '--badge-past' };
  }
  if (startYear !== null && endYear !== null
      && currentYear >= startYear && currentYear <= endYear) {
    return { status: 'drink_now', label: 'Drink Now', colorToken: '--badge-drink-now' };
  }
  if (startYear !== null && currentYear === startYear - 1) {
    return { status: 'approaching_peak', label: 'Approaching Peak', colorToken: '--badge-approaching' };
  }
  return { status: 'hold', label: 'Hold', colorToken: '--badge-hold' };
}
```

---

### API Endpoint Catalog

#### Wines

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `GET` | `/api/wines` | List all wines with location name + latest rating | None | 200 `WineListResponse` |
| `POST` | `/api/wines` | Create a new wine | None | 201 `WineWithMeta` \| 422 |
| `GET` | `/api/wines/[id]` | Fetch wine detail with notes and events | None | 200 `WineDetailResponse` \| 404 |
| `PUT` | `/api/wines/[id]` | Update a wine | None | 200 `WineWithMeta` \| 404 \| 422 |
| `DELETE` | `/api/wines/[id]` | Delete wine + cascade | None | 200 `{deleted_id}` \| 404 |

**GET /api/wines** — SQL shape:
```sql
SELECT
  w.*,
  sl.name  AS storage_location_name,
  (SELECT rating FROM tasting_notes
   WHERE wine_id = w.id
   ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
FROM wines w
LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
ORDER BY w.created_at DESC;
```

---

#### Bottle Events

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `POST` | `/api/wines/[id]/bottle-events` | Record removal event; decrement quantity (atomic) | None | 201 `BottleEventCreatedResponse` \| 404 \| 409 \| 422 |
| `PATCH` | `/api/wines/[id]/quantity` | Increment quantity by 1 | None | 200 `QuantityResponse` \| 404 |
| `GET` | `/api/wines/[id]/bottle-events` | List all events for a wine (reverse-chronological) | None | 200 `BottleEventListResponse` \| 404 |

**POST /api/wines/[id]/bottle-events** — atomic transaction:
```sql
-- Step 1: guard
SELECT quantity FROM wines WHERE id = $1 FOR UPDATE;
-- → 409 QUANTITY_ZERO if quantity = 0

-- Step 2: decrement
UPDATE wines SET quantity = quantity - 1, updated_at = NOW()
WHERE id = $1 RETURNING quantity;

-- Step 3: insert event
INSERT INTO bottle_events (wine_id, event_type, note, occurred_at)
VALUES ($1, $2, $3, COALESCE($4, NOW()))
RETURNING *;
```

---

#### Tasting Notes

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `POST` | `/api/wines/[id]/tasting-notes` | Create a tasting note | None | 201 `TastingNote` \| 404 \| 422 |
| `GET` | `/api/wines/[id]/tasting-notes` | List notes (reverse-chronological) | None | 200 `TastingNoteListResponse` \| 404 |

---

#### Storage Locations

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `GET` | `/api/locations` | List all locations with wine counts | None | 200 `LocationListResponse` |
| `POST` | `/api/locations` | Create a location | None | 201 `StorageLocationWithCount` \| 409 \| 422 |
| `PUT` | `/api/locations/[id]` | Rename a location | None | 200 `StorageLocation` \| 404 \| 409 |
| `DELETE` | `/api/locations/[id]` | Delete location; null-out affected wines | None | 200 `DeleteLocationResponse` \| 404 |

**GET /api/locations** — SQL:
```sql
SELECT sl.*, COUNT(w.id)::int AS wine_count
FROM storage_locations sl
LEFT JOIN wines w ON w.storage_location_id = sl.id
GROUP BY sl.id
ORDER BY sl.name;
```

**DELETE /api/locations/[id]** — atomic transaction:
```sql
-- Step 1: null out affected wines
UPDATE wines SET storage_location_id = NULL, updated_at = NOW()
WHERE storage_location_id = $1;

-- Step 2: delete location
DELETE FROM storage_locations WHERE id = $1;
```

---

#### Settings

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `GET` | `/api/settings` | Fetch all app settings | None | 200 `SettingsResponse` |
| `PUT` | `/api/settings/rating-system` | Update rating scale | None | 200 `{key, value}` \| 422 |

---

#### Dashboard

| Method | Path | Description | Auth | Response |
|--------|------|-------------|------|----------|
| `GET` | `/api/dashboard` | Aggregated dashboard stats (for testing; page uses SSR) | None | 200 `DashboardResponse` |

**Dashboard SQL queries (run in parallel):**
```sql
-- Stats
SELECT
  COALESCE(SUM(quantity), 0)::int    AS total_bottles,
  COUNT(*)::int                      AS unique_wines,
  COUNT(*) FILTER (
    WHERE drink_window_start <= EXTRACT(YEAR FROM NOW())
      AND drink_window_end   >= EXTRACT(YEAR FROM NOW())
  )::int                             AS drink_now_count,
  COUNT(*) FILTER (
    WHERE drink_window_start - 1 = EXTRACT(YEAR FROM NOW())
  )::int                             AS approaching_peak_count,
  COUNT(*) FILTER (
    WHERE storage_location_id IS NULL
  )::int                             AS location_unknown_count
FROM wines;

-- Drink Now shelf
SELECT w.*, sl.name AS storage_location_name,
  (SELECT rating FROM tasting_notes
   WHERE wine_id = w.id ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
FROM wines w
LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
WHERE w.drink_window_start <= EXTRACT(YEAR FROM NOW())
  AND w.drink_window_end   >= EXTRACT(YEAR FROM NOW())
ORDER BY w.drink_window_end ASC;

-- By type
SELECT wine_type AS type, SUM(quantity)::int AS count
FROM wines GROUP BY wine_type ORDER BY count DESC;

-- By region (top 10)
SELECT COALESCE(region, 'Unknown') AS region, SUM(quantity)::int AS count
FROM wines WHERE region IS NOT NULL
GROUP BY region ORDER BY count DESC LIMIT 10;

-- By decade
SELECT CONCAT(FLOOR(vintage_year / 10) * 10, 's') AS decade,
       SUM(quantity)::int AS count
FROM wines GROUP BY decade ORDER BY decade;

-- Recently added (last 5)
SELECT w.*, sl.name AS storage_location_name,
  (SELECT rating FROM tasting_notes WHERE wine_id = w.id
   ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
FROM wines w
LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
ORDER BY w.created_at DESC LIMIT 5;

-- Recently consumed (last 5)
SELECT w.name AS wine_name, be.occurred_at
FROM bottle_events be
JOIN wines w ON be.wine_id = w.id
WHERE be.event_type = 'consumed'
ORDER BY be.occurred_at DESC LIMIT 5;

-- Highest rated (top 5)
SELECT w.*, sl.name AS storage_location_name, latest.rating AS latest_rating
FROM wines w
LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
JOIN LATERAL (
  SELECT rating, date_tasted
  FROM tasting_notes
  WHERE wine_id = w.id AND rating IS NOT NULL
  ORDER BY date_tasted DESC LIMIT 1
) latest ON true
ORDER BY latest.rating DESC, latest.date_tasted DESC
LIMIT 5;
```

---

### F3 Client-Side Filter State (sessionStorage)

```typescript
interface CellarFilterState {
  searchQuery: string;
  filterTypes: WineType[];
  filterProducers: string[];
  filterCountries: string[];
  filterRegions: string[];
  filterVintages: (number | string)[];  // number = exact year; string = "1990s" decade
  filterGrapes: string[];
  filterLocations: string[];
  filterReadiness: ReadinessStatus[];
  filterRatingMin: number | null;
  sortBy: 'newest_added' | 'oldest_added' | 'vintage_asc' | 'vintage_desc'
        | 'producer_az' | 'rating_high_low' | 'readiness';
}

const SESSION_STORAGE_KEY = 'wineapp_cellar_filter_state';
```

---
---

## 5. Security Architecture

### Authentication & Authorization

**No authentication.** SimpleWineApp is a single-user personal application. There is no login screen, no session management, no authentication middleware, and no authorization checks. All routes and API endpoints are openly accessible.

This is an explicit product decision documented in PRD §4 and FRD Critical Technical Constraints. It is acceptable because:
- The app is deployed locally via Docker Compose, not exposed to the internet
- It serves a single known user (the person who runs `docker compose up`)
- Adding auth would introduce friction that conflicts with the product's core value proposition

### Frame Embedding (iframe Compatibility)

The app MUST render correctly inside Pivota's preview iframe. The following headers MUST NOT be emitted:

| Header | Prohibited Value | Risk if Emitted |
|--------|-----------------|-----------------|
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Browser refuses to load page in iframe |
| `Content-Security-Policy` | `frame-ancestors 'none'` or `frame-ancestors 'self'` | Same browser refusal |

**Implementation in `next.config.mjs`:**

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          // SAFE headers — do not block iframe embedding
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
          // X-Frame-Options: DELIBERATELY OMITTED — app must render in iframe
          // Content-Security-Policy: DELIBERATELY OMITTED — no frame-ancestors directive
        ],
      },
    ];
  },
};

export default nextConfig;
```

Next.js 14 by default does NOT emit `X-Frame-Options`. The explicit omission above documents this intent and prevents a future developer from accidentally adding it.

### SQL Injection Prevention

All database interactions MUST use parameterized queries via the `pg` driver's placeholder syntax (`$1`, `$2`, …). String interpolation into SQL is forbidden.

```typescript
// CORRECT — parameterized
const result = await pool.query(
  'SELECT * FROM wines WHERE id = $1',
  [wineId]
);

// FORBIDDEN — string interpolation (SQL injection risk)
const result = await pool.query(
  `SELECT * FROM wines WHERE id = '${wineId}'`  // ← NEVER DO THIS
);
```

### Input Validation

All write operations (POST, PUT, PATCH) validate inputs at two layers:

1. **Client-side** (Client Components): Immediate inline feedback on blur/submit. Prevents trivially invalid submissions but MUST NOT be trusted as the only guard.

2. **Server-side** (API routes / Server Actions): Authoritative validation before any DB write. Returns 422 with field-level error messages on failure.

Validation rules enforced server-side:
- `name`, `producer`: trim whitespace; reject empty after trim; max length
- `vintage_year`: integer; 1900 ≤ value ≤ `new Date().getFullYear() + 1`
- `wine_type`: must be one of the six enum values
- `bottle_size_ml`: must be one of [375, 750, 1000, 1500, 3000, 6000]
- `quantity`: non-negative integer; NEVER go below 0
- `storage_location_id`: valid UUID; existence verified via DB lookup
- `drink_window_start`/`drink_window_end`: integers in [1900, 2200]; start ≤ end
- `event_type`: must be `consumed`, `gifted`, or `opened`
- `date_tasted`/`occurred_at`: valid ISO 8601; not in the future
- `rating`: integer within configured scale range
- `would_buy_again`: must be `yes`, `no`, or `maybe`

### Database Constraints as Safety Net

PostgreSQL CHECK constraints enforce critical business rules at the database level, independent of application-layer validation:

```sql
CHECK (quantity >= 0)
CHECK (vintage_year >= 1900 AND vintage_year <= 2200)
CHECK (wine_type IN ('Red','White','Rosé','Sparkling','Dessert','Fortified'))
CHECK (bottle_size_ml IN (375, 750, 1000, 1500, 3000, 6000))
CHECK (purchase_price IS NULL OR purchase_price >= 0)
CHECK (drink_window_start <= drink_window_end)   -- when both non-null
CHECK (event_type IN ('consumed', 'gifted', 'opened'))
CHECK (would_buy_again IN ('yes', 'no', 'maybe'))
```

If application validation is bypassed, the DB layer prevents data corruption.

### Transaction Integrity

Two operations require atomic multi-step execution:

| Operation | Transaction Steps |
|-----------|------------------|
| Decrement quantity + bottle event | SELECT quantity (lock) → UPDATE quantity → INSERT event |
| Delete location | UPDATE wines SET storage_location_id = NULL → DELETE location |

Both MUST be wrapped in `BEGIN … COMMIT` (with `ROLLBACK` on any error). The `withTransaction()` helper in `lib/db/pool.ts` provides this pattern.

### Data Protection

- **No PII collected.** The app stores wine data only. No user profile, no email, no passwords.
- **Local deployment.** Data never leaves the Docker Compose stack. No cloud sync, no analytics, no external API calls.
- **Named volume persistence.** `postgres_data` volume persists data across container restarts. Data is lost only if the volume is explicitly deleted (`docker volume rm`).

### Environment Variable Handling

- `DATABASE_URL` is the only sensitive value. It contains the PostgreSQL credentials.
- Provide `.env.example` with placeholder values. Do NOT commit a `.env` file with real credentials to the repository.
- The DATABASE_URL host MUST be `db` (Docker Compose service name), never `localhost`.

```
# .env.example
DATABASE_URL=postgres://wineapp:wineapp@db:5432/wineapp
NODE_ENV=production
```

---
---

## 6. Technology Stack

### Framework & Runtime

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Runtime | Node.js | 20 LTS | JavaScript runtime (Alpine-based Docker image) |
| Framework | Next.js | 14.x | App Router; Server Components; API routes; Server Actions |
| Language | TypeScript | 5.x | Type-safe application code |
| React | React | 18.x | UI component library (bundled with Next.js 14) |

### Database

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Database | PostgreSQL | 16 | Primary data store; named volume persistence |
| DB Driver | `pg` (node-postgres) | 8.x | Raw SQL queries; connection pooling |
| UUID generation | `pgcrypto` extension | — | `gen_random_uuid()` for primary keys |

### Styling

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| CSS Foundation | USWDS | 3.x | U.S. Web Design System base; accessible components |
| Brand Overlay | Custom CSS variables | — | TechSur brand: Gold #FBCA5C, Black #0A0A0A, Bone #FAFAF7 |
| Typography | Montserrat | 900 | Display headings, wine names |
| Typography | Open Sans | 400, 600 | Body text, form labels |
| Typography | JetBrains Mono | 400 | Uppercase labels, badges, metadata |
| Font loading | `next/font/google` | — | Automatic font optimization (or self-hosted fallback) |

### Container & Infrastructure

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Containerization | Docker | Latest stable | App container build |
| Orchestration | Docker Compose | v2 | Two-service local stack (`db` + `app`) |
| Base image | `node:20-alpine` | 20-alpine | Minimal app container |
| DB image | `postgres:16` | 16 | PostgreSQL service |

### Key Dependencies (`package.json`)

| Package | Version | Purpose |
|---------|---------|---------|
| `next` | `14.x` | Framework |
| `react` | `18.x` | UI library |
| `react-dom` | `18.x` | DOM rendering |
| `pg` | `^8.11` | PostgreSQL driver |
| `@types/pg` | `^8.11` | TypeScript types for pg |
| `typescript` | `^5` | TypeScript compiler |
| `@types/node` | `^20` | Node.js types |
| `@types/react` | `^18` | React types |
| `@types/react-dom` | `^18` | React DOM types |

No ORM, no migration framework, no authentication library, no external API SDKs.

### Config File Constraint

**`next.config.mjs` ONLY.** Next.js 14 hard-errors if it finds `next.config.ts` in the repository root. The config file MUST use `.mjs` (ESM) or `.js` (CommonJS) extension. This constraint is enforced by a pre-commit check and documented in `AGENTS.md`.

---
---

## 7. Integration Points

### 1. PostgreSQL 16 (Docker Compose `db` service)

The only external system dependency. Self-hosted inside the Docker Compose stack.

| Attribute | Value |
|-----------|-------|
| Service name | `db` |
| Image | `postgres:16` |
| Internal port | `5432` (not exposed to host; Docker internal network only) |
| `DATABASE_URL` host | `db` — MUST NOT be `localhost` |
| Named volume | `postgres_data` → `/var/lib/postgresql/data` |
| Healthcheck | `pg_isready -U wineapp` |
| Max pool connections | 10 (single-user workload) |

Connection string:
```
postgres://wineapp:wineapp@db:5432/wineapp
```

The `app` service declares `depends_on: db: condition: service_healthy` so migrations only run after PostgreSQL is accepting connections.

---

### 2. Database Migrations

Migrations are plain SQL files in `db/`, executed by a Node.js runner script at container start.

| Attribute | Value |
|-----------|-------|
| Migration files | `db/*.sql` — lexicographic execution order |
| Runner script | `scripts/migrate.js` |
| npm script | `npm run migrate` |
| Container entrypoint | `npm run migrate && npm start` |
| Idempotency | `CREATE TABLE IF NOT EXISTS`; `ON CONFLICT DO NOTHING` for seed data |

#### Migration Runner: `scripts/migrate.js`

```javascript
// scripts/migrate.js
const { Pool } = require('pg');
const fs = require('fs');
const path = require('path');

async function migrate() {
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });

  try {
    const migrationDir = path.join(process.cwd(), 'db');
    const files = fs.readdirSync(migrationDir)
      .filter(f => f.endsWith('.sql'))
      .sort(); // lexicographic order

    console.log(`Running ${files.length} migration file(s)...`);

    for (const file of files) {
      const filePath = path.join(migrationDir, file);
      const sql = fs.readFileSync(filePath, 'utf8');

      console.log(`  → ${file}`);
      const client = await pool.connect();
      try {
        await client.query('BEGIN');
        await client.query(sql);
        await client.query('COMMIT');
        console.log(`  ✓ ${file} applied`);
      } catch (err) {
        await client.query('ROLLBACK');
        console.error(`  ✗ ${file} failed:`, err.message);
        throw err; // exits with non-zero via catch below
      } finally {
        client.release();
      }
    }

    console.log('Migrations complete.');
  } finally {
    await pool.end();
  }
}

migrate().catch(err => {
  console.error('Migration failed:', err);
  process.exit(1);
});
```

---

### 3. Next.js 14 App Router

| Attribute | Value |
|-----------|-------|
| Config file | `next.config.mjs` ONLY — never `.ts` |
| Server Components | Data-read pages (Dashboard, Wine Detail, etc.) |
| Client Components | Interactive UI (WineForm, CellarList, QuantityControls, LocationsManager) |
| API routes | `app/api/.../route.ts` |
| Server Actions | Form submissions (`'use server'` directive) |
| Port | 3000 |

---

### 4. Docker Compose Stack

#### `docker-compose.yml`

```yaml
version: '3.9'

services:
  db:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_USER: wineapp
      POSTGRES_PASSWORD: wineapp
      POSTGRES_DB: wineapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wineapp"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: postgres://wineapp:wineapp@db:5432/wineapp
      NODE_ENV: production

volumes:
  postgres_data:
```

---

### 5. Dockerfile

```dockerfile
# Dockerfile
# Multi-stage build for minimal production image

# ── Stage 1: deps ────────────────────────────────────────────────
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --only=production --ignore-scripts

# ── Stage 2: builder ─────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

# ── Stage 3: runner ──────────────────────────────────────────────
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Create non-root user
RUN addgroup --system --gid 1001 nodejs \
 && adduser  --system --uid 1001 nextjs

# Copy built assets
COPY --from=builder /app/public         ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static     ./.next/static

# Copy migration files and runner script
COPY --from=builder /app/db             ./db
COPY --from=builder /app/scripts        ./scripts
COPY --from=builder /app/node_modules   ./node_modules
COPY --from=builder /app/package.json   ./package.json

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# Auto-migrate then start
CMD ["sh", "-c", "npm run migrate && node server.js"]
```

> **Note:** Requires `output: 'standalone'` in `next.config.mjs` for the standalone build output. If not using standalone mode, replace `node server.js` with `npx next start`.

---

### 6. Fonts (Google Fonts / Self-Hosted)

| Font | Weights | Usage | Loading |
|------|---------|-------|---------|
| Montserrat | 900 | Display headings, wine names | `next/font/google` or `public/fonts/` |
| Open Sans | 400, 600 | Body text, labels | `next/font/google` or `public/fonts/` |
| JetBrains Mono | 400 | Uppercase labels, badges | `next/font/google` or `public/fonts/` |

Self-hosting (no external CDN calls):
```
public/
  fonts/
    Montserrat-Black.woff2
    OpenSans-Regular.woff2
    OpenSans-SemiBold.woff2
    JetBrainsMono-Regular.woff2
```

---

### 7. No External Services

The MVP has zero third-party service integrations beyond the Docker Compose stack.

| Category | Status | Note |
|----------|--------|------|
| Authentication providers | ❌ None | Single-user; no login needed |
| Wine databases / APIs | ❌ None | No Vivino, Wine Searcher, etc. |
| Email / notifications | ❌ None | No notifications needed |
| Analytics | ❌ None | No tracking |
| Object storage | ❌ None | No image uploads |
| CDN | ❌ None | Served directly from Docker |
| Google Fonts CDN | Optional | Can self-host font files instead |

---

## 8. Directory Structure

```
wineapp/
├── app/                          # Next.js 14 App Router
│   ├── layout.tsx                # Root layout: fonts, nav, global styles
│   ├── page.tsx                  # / — Dashboard (Server Component)
│   ├── cellar/
│   │   └── page.tsx              # /cellar — Collection list
│   ├── wines/
│   │   ├── new/
│   │   │   └── page.tsx          # /wines/new — Add wine form
│   │   └── [id]/
│   │       ├── page.tsx          # /wines/[id] — Wine detail
│   │       ├── edit/
│   │       │   └── page.tsx      # /wines/[id]/edit — Edit wine form
│   │       └── tasting-notes/
│   │           └── new/
│   │               └── page.tsx  # /wines/[id]/tasting-notes/new
│   ├── locations/
│   │   └── page.tsx              # /locations — Storage locations
│   └── api/
│       ├── wines/
│       │   ├── route.ts          # GET /api/wines, POST /api/wines
│       │   └── [id]/
│       │       ├── route.ts      # GET/PUT/DELETE /api/wines/[id]
│       │       ├── bottle-events/
│       │       │   └── route.ts  # GET/POST /api/wines/[id]/bottle-events
│       │       ├── quantity/
│       │       │   └── route.ts  # PATCH /api/wines/[id]/quantity
│       │       └── tasting-notes/
│       │           └── route.ts  # GET/POST /api/wines/[id]/tasting-notes
│       ├── locations/
│       │   ├── route.ts          # GET /api/locations, POST /api/locations
│       │   └── [id]/
│       │       └── route.ts      # PUT/DELETE /api/locations/[id]
│       ├── settings/
│       │   ├── route.ts          # GET /api/settings
│       │   └── rating-system/
│       │       └── route.ts      # PUT /api/settings/rating-system
│       └── dashboard/
│           └── route.ts          # GET /api/dashboard
├── components/
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   ├── Modal.tsx
│   │   ├── Input.tsx
│   │   ├── Select.tsx
│   │   ├── Textarea.tsx
│   │   ├── ErrorMessage.tsx
│   │   └── EmptyState.tsx
│   ├── wines/
│   │   ├── WineForm.tsx          # 'use client' — Add/Edit form
│   │   ├── WineCard.tsx          # Wine card for list/shelf views
│   │   └── ReadinessBadge.tsx
│   ├── cellar/
│   │   ├── CellarList.tsx        # 'use client' — filter/sort state
│   │   ├── FilterPanel.tsx
│   │   └── FilterChips.tsx
│   ├── bottle-events/
│   │   ├── QuantityControls.tsx  # 'use client'
│   │   └── DecrementModal.tsx
│   ├── tasting-notes/
│   │   └── TastingNoteForm.tsx   # 'use client'
│   ├── locations/
│   │   └── LocationsManager.tsx  # 'use client'
│   └── dashboard/
│       ├── StatCards.tsx
│       ├── DrinkNowShelf.tsx
│       └── BreakdownSection.tsx
├── lib/
│   ├── db/
│   │   ├── pool.ts               # Singleton pg.Pool
│   │   └── queries/
│   │       ├── wines.ts
│   │       ├── locations.ts
│   │       ├── events.ts
│   │       ├── notes.ts
│   │       ├── dashboard.ts
│   │       └── settings.ts
│   ├── validations/
│   │   ├── wine.ts
│   │   ├── location.ts
│   │   ├── event.ts
│   │   └── note.ts
│   └── utils/
│       └── readiness.ts          # getReadinessBadge() pure function
├── db/
│   └── 001_initial_schema.sql    # Full DDL + seed data
├── scripts/
│   └── migrate.js                # Migration runner (Node.js)
├── public/
│   └── fonts/                    # Self-hosted font files (optional)
├── styles/
│   └── globals.css               # CSS variables, USWDS overrides, brand tokens
├── Dockerfile
├── docker-compose.yml
├── next.config.mjs               # NEVER next.config.ts
├── tsconfig.json
├── package.json
└── .env.example
```

---
