---

## Y0: Database Schema (DDL)

**Database:** PostgreSQL 16  
**Migration location:** `db/` or `lib/migrations/`  
**Execution:** `npm run migrate` (auto-run on container start)

---

### Overview of Tables

| Table | Description |
|-------|------------|
| `storage_locations` | Named physical locations where bottles are stored |
| `wines` | Core wine inventory records |
| `bottle_events` | Immutable log of bottle removal events |
| `tasting_notes` | Structured per-wine tasting evaluations |
| `app_settings` | Key-value application configuration (e.g., rating scale) |

---

### Enable UUID Extension

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

---

### Table: storage_locations

```sql
CREATE TABLE storage_locations (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_storage_locations_name UNIQUE (name)
);

-- Case-insensitive uniqueness index
CREATE UNIQUE INDEX idx_storage_locations_name_lower
    ON storage_locations (LOWER(name));

COMMENT ON TABLE storage_locations IS 'User-defined named storage locations for wine bottles.';
```

---

### Table: wines

```sql
CREATE TABLE wines (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    name                 VARCHAR(255)  NOT NULL,
    producer             VARCHAR(255)  NOT NULL,
    vintage_year         SMALLINT      NOT NULL
                             CHECK (vintage_year >= 1900 AND vintage_year <= 2200),
    wine_type            VARCHAR(20)   NOT NULL
                             CHECK (wine_type IN ('Red','White','Rosé','Sparkling','Dessert','Fortified')),
    grape_varieties      VARCHAR(500)  NULL,
    country              VARCHAR(100)  NULL,
    region               VARCHAR(100)  NULL,
    bottle_size_ml       SMALLINT      NOT NULL
                             CHECK (bottle_size_ml IN (375, 750, 1000, 1500, 3000, 6000)),
    quantity             INTEGER       NOT NULL DEFAULT 0
                             CHECK (quantity >= 0),
    storage_location_id  UUID          NULL
                             REFERENCES storage_locations(id)
                             ON DELETE SET NULL,
    purchase_date        DATE          NULL,
    purchase_source      VARCHAR(255)  NULL,
    purchase_price       NUMERIC(10,2) NULL
                             CHECK (purchase_price >= 0),
    drink_window_start   INTEGER       NULL
                             CHECK (drink_window_start IS NULL OR (drink_window_start >= 1900 AND drink_window_start <= 2200)),
    drink_window_end     INTEGER       NULL
                             CHECK (drink_window_end IS NULL OR (drink_window_end >= 1900 AND drink_window_end <= 2200)),
    notes                TEXT          NULL,
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_drink_window_order
        CHECK (drink_window_start IS NULL OR drink_window_end IS NULL OR drink_window_start <= drink_window_end)
);

-- Performance indexes
CREATE INDEX idx_wines_storage_location ON wines (storage_location_id);
CREATE INDEX idx_wines_wine_type        ON wines (wine_type);
CREATE INDEX idx_wines_vintage_year     ON wines (vintage_year);
CREATE INDEX idx_wines_country          ON wines (country);
CREATE INDEX idx_wines_created_at       ON wines (created_at DESC);

-- Location Unknown: wines where storage_location_id IS NULL
-- (No separate column needed; NULL FK = Location Unknown state)

COMMENT ON TABLE wines IS 'Core wine inventory records. storage_location_id = NULL means Location Unknown.';
COMMENT ON COLUMN wines.quantity IS 'Number of bottles in cellar. Never negative. 0 = Cellar Empty state.';
COMMENT ON COLUMN wines.storage_location_id IS 'NULL when the assigned location was deleted (Location Unknown state).';
```

---

### Table: bottle_events

```sql
CREATE TABLE bottle_events (
    id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    wine_id      UUID         NOT NULL
                     REFERENCES wines(id) ON DELETE CASCADE,
    event_type   VARCHAR(20)  NOT NULL
                     CHECK (event_type IN ('consumed', 'gifted', 'opened')),
    note         VARCHAR(1000) NULL,
    occurred_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Bottle events are append-only; no UPDATE or DELETE allowed
-- Enforced at the application layer (no DB trigger required for MVP)

CREATE INDEX idx_bottle_events_wine_id     ON bottle_events (wine_id);
CREATE INDEX idx_bottle_events_occurred_at ON bottle_events (occurred_at DESC);
CREATE INDEX idx_bottle_events_event_type  ON bottle_events (event_type);

COMMENT ON TABLE bottle_events IS 'Immutable log of bottles leaving the cellar. Append-only; no edits or deletes.';
```

---

### Table: tasting_notes

```sql
CREATE TABLE tasting_notes (
    id               UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    wine_id          UUID          NOT NULL
                         REFERENCES wines(id) ON DELETE CASCADE,
    date_tasted      DATE          NOT NULL,
    appearance       TEXT          NULL,
    aroma            TEXT          NULL,
    flavor           TEXT          NULL,
    finish           TEXT          NULL,
    rating           SMALLINT      NULL,
    -- rating valid range enforced at app layer based on app_settings.rating_system
    -- 1-5 for 5star, 1-100 for 100pt
    would_buy_again  VARCHAR(5)    NULL
                         CHECK (would_buy_again IS NULL OR would_buy_again IN ('yes', 'no', 'maybe')),
    occasion         VARCHAR(255)  NULL,
    guest_feedback   TEXT          NULL,
    created_at       TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- Tasting notes are append-only; no UPDATE or DELETE allowed
-- Enforced at the application layer

CREATE INDEX idx_tasting_notes_wine_id    ON tasting_notes (wine_id);
CREATE INDEX idx_tasting_notes_date_tasted ON tasting_notes (date_tasted DESC);
CREATE INDEX idx_tasting_notes_rating      ON tasting_notes (rating DESC NULLS LAST);

COMMENT ON TABLE tasting_notes IS 'Structured per-wine tasting evaluations. Append-only. Rating range depends on app_settings.rating_system.';
```

---

### Table: app_settings

```sql
CREATE TABLE app_settings (
    key        VARCHAR(100) PRIMARY KEY,
    value      TEXT         NOT NULL,
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Seed the default rating system preference
INSERT INTO app_settings (key, value) VALUES ('rating_system', '5star')
    ON CONFLICT (key) DO NOTHING;

COMMENT ON TABLE app_settings IS 'Key-value application configuration. rating_system: 5star | 100pt.';
```

---

### Referential Integrity Summary

| Child Table | FK Column | Parent Table | On Delete |
|-------------|-----------|--------------|-----------|
| `wines` | `storage_location_id` | `storage_locations.id` | SET NULL |
| `bottle_events` | `wine_id` | `wines.id` | CASCADE |
| `tasting_notes` | `wine_id` | `wines.id` | CASCADE |

---

### Migration File Convention

All SQL above SHOULD be placed in a single migration file or sequential numbered migration files:

```
db/
  001_initial_schema.sql   ← all CREATE TABLE + indexes + seed INSERT
```

The `npm run migrate` script MUST execute all `.sql` files in `db/` in lexicographic order, wrapped in a transaction per file where possible, using a `CREATE TABLE IF NOT EXISTS` guard or a proper migration tracking table.

---
