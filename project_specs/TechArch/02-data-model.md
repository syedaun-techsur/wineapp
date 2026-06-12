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
