---
phase: implement-simplewineapp-a-personal-singl
plan: 01
type: execute
wave: 1
depends_on: []
files_modified:
  - db/001_initial_schema.sql
  - scripts/migrate.js
  - package.json
autonomous: true

features:
  implements: ["F0", "F1", "F2", "F4", "F5", "F6"]
  depends_on: []
  enables: ["F0", "F1", "F2", "F3", "F4", "F5", "F6"]

must_haves:
  truths:
    - "npm run migrate executes without error against a running PostgreSQL 16 instance"
    - "All 5 tables exist after migration: storage_locations, wines, bottle_events, tasting_notes, app_settings"
    - "All CHECK constraints are enforced (quantity >= 0, wine_type enum, bottle_size enum, vintage range, event_type enum, would_buy_again enum)"
    - "Foreign keys enforce referential integrity: wines→storage_locations ON DELETE SET NULL, bottle_events→wines CASCADE, tasting_notes→wines CASCADE"
    - "app_settings table contains seed row: key='rating_system', value='5star'"
    - "All indexes from TechArch Index Summary exist"
    - "Migration is idempotent: running npm run migrate twice does not error"
  artifacts:
    - path: "db/001_initial_schema.sql"
      provides: "Complete PostgreSQL 16 DDL for all 5 tables, indexes, constraints, and seed data"
      contains: "CREATE TABLE IF NOT EXISTS storage_locations"
    - path: "scripts/migrate.js"
      provides: "Node.js migration runner that reads SQL files from db/ lexicographically and executes each in a transaction"
      exports: []
    - path: "package.json"
      provides: "npm run migrate script pointing to scripts/migrate.js"
      contains: "migrate"
  key_links:
    - from: "scripts/migrate.js"
      to: "db/001_initial_schema.sql"
      via: "fs.readdirSync + lexicographic sort + pg client execute"
      pattern: "readdirSync.*db"
    - from: "Dockerfile (wave 4)"
      to: "scripts/migrate.js"
      via: "npm run migrate in entrypoint before npm start"
      pattern: "npm run migrate"

integration_contracts:
  requires: []
  provides:
    - artifact: "db/001_initial_schema.sql"
      exports:
        - "storage_locations table"
        - "wines table"
        - "bottle_events table"
        - "tasting_notes table"
        - "app_settings table"
      shape: |
        storage_locations: id UUID PK, name VARCHAR(100) NOT NULL UNIQUE, created_at TIMESTAMPTZ, updated_at TIMESTAMPTZ
        wines: id UUID PK, name VARCHAR(255) NOT NULL, producer VARCHAR(255) NOT NULL, vintage_year SMALLINT NOT NULL, wine_type VARCHAR(20) NOT NULL, grape_varieties VARCHAR(500), country VARCHAR(100), region VARCHAR(100), bottle_size_ml SMALLINT NOT NULL, quantity INTEGER NOT NULL DEFAULT 0, storage_location_id UUID FK→storage_locations ON DELETE SET NULL, purchase_date DATE, purchase_source VARCHAR(255), purchase_price NUMERIC(10,2), drink_window_start INTEGER, drink_window_end INTEGER, notes TEXT, created_at TIMESTAMPTZ NOT NULL, updated_at TIMESTAMPTZ NOT NULL
        bottle_events: id UUID PK, wine_id UUID NOT NULL FK→wines CASCADE, event_type VARCHAR(20) NOT NULL, note VARCHAR(1000), occurred_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
        tasting_notes: id UUID PK, wine_id UUID NOT NULL FK→wines CASCADE, date_tasted DATE NOT NULL, appearance TEXT, aroma TEXT, flavor TEXT, finish TEXT, rating SMALLINT, would_buy_again VARCHAR(5), occasion VARCHAR(255), guest_feedback TEXT, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
        app_settings: key VARCHAR(100) PK, value TEXT NOT NULL, updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
      verify: "grep -n 'CREATE TABLE IF NOT EXISTS storage_locations' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS bottle_events' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS tasting_notes' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS app_settings' db/001_initial_schema.sql && echo CONTRACT_OK"
    - artifact: "scripts/migrate.js"
      exports: ["migrate runner (node scripts/migrate.js)"]
      shape: "Reads all .sql files from db/ directory in lexicographic order, executes each within a transaction using pg client, exits 0 on success"
      verify: "node -e \"require('./scripts/migrate.js')\" 2>/dev/null || grep -n 'readdirSync\\|readFileSync' scripts/migrate.js && echo CONTRACT_OK"
    - artifact: "package.json (migrate script)"
      exports: ["npm run migrate"]
      shape: "{ scripts: { migrate: 'node scripts/migrate.js' } }"
      verify: "node -e \"const p=require('./package.json'); if(!p.scripts||!p.scripts.migrate) process.exit(1)\" && echo CONTRACT_OK"
---

<objective>
Create the complete PostgreSQL 16 database schema and the Node.js migration runner that auto-executes on container start.

Purpose: All subsequent waves (backend API routes, frontend pages) depend on the schema being in place. The schema defines every table, constraint, index, and seed row that the entire application reads and writes. The migration runner ensures `docker compose up` produces a fully migrated database with zero manual steps (NFR-5).

Output:
- `db/001_initial_schema.sql` — verbatim DDL from TechArch §3 covering all 5 tables with exact column names, types, constraints, CHECK clauses, foreign keys, and indexes
- `scripts/migrate.js` — Node.js runner reading SQL from `db/` lexicographically; idempotent; exits 0 on success
- `package.json` updated with `"migrate": "node scripts/migrate.js"` script
</objective>

<feature_dependencies>
Implements: F0 (wines table — all 15 fields), F1 (bottle_events table — atomic decrement support), F2 (storage_locations table — FK with ON DELETE SET NULL), F4 (tasting_notes table + app_settings rating_system seed), F5 (drink_window_start/drink_window_end columns on wines), F6 (all aggregate query tables present)
Depends on: None
Enables: F0, F1, F2, F3, F4, F5, F6 — all waves 2–4 depend on these tables existing
</feature_dependencies>

<execution_context>
@.planning/express/implement-simplewineapp-a-personal-singl/WAVE-SCHEDULE.md
</execution_context>

<context>
@.planning/PROJECT.md
@project_specs/TechArch-wineapp.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: Create SQL migration file with verbatim TechArch DDL</name>
  <files>db/001_initial_schema.sql</files>
  <action>
Create directory `db/` and write `db/001_initial_schema.sql` with the EXACT DDL from TechArch-wineapp.md §3 "Complete PostgreSQL 16 DDL". Copy verbatim — do NOT abstract, rename columns, or omit constraints. The file must contain all of the following in order:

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

No deviations from the above. Column names, types, constraint names, index names must match exactly. The `Rosé` wine_type value must use the accented é character, not a plain e.
  </action>
  <verify>
```bash
grep -n 'CREATE TABLE IF NOT EXISTS storage_locations' db/001_initial_schema.sql && echo "storage_locations OK"
grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && echo "wines OK"
grep -n 'CREATE TABLE IF NOT EXISTS bottle_events' db/001_initial_schema.sql && echo "bottle_events OK"
grep -n 'CREATE TABLE IF NOT EXISTS tasting_notes' db/001_initial_schema.sql && echo "tasting_notes OK"
grep -n 'CREATE TABLE IF NOT EXISTS app_settings' db/001_initial_schema.sql && echo "app_settings OK"
grep -n "wine_type IN ('Red','White','Rosé','Sparkling','Dessert','Fortified')" db/001_initial_schema.sql && echo "wine_type CHECK OK"
grep -n "event_type IN ('consumed', 'gifted', 'opened')" db/001_initial_schema.sql && echo "event_type CHECK OK"
grep -n "bottle_size_ml IN (375, 750, 1000, 1500, 3000, 6000)" db/001_initial_schema.sql && echo "bottle_size CHECK OK"
grep -n "CHECK (quantity >= 0)" db/001_initial_schema.sql && echo "quantity CHECK OK"
grep -n "ON DELETE SET NULL" db/001_initial_schema.sql && echo "FK SET NULL OK"
grep -n "ON DELETE CASCADE" db/001_initial_schema.sql && echo "FK CASCADE OK"
grep -n "ON CONFLICT (key) DO NOTHING" db/001_initial_schema.sql && echo "seed idempotent OK"
grep -n "idx_storage_locations_name_lower" db/001_initial_schema.sql && echo "name_lower index OK"
grep -n "idx_wines_drink_window" db/001_initial_schema.sql && echo "drink_window index OK"
grep -n "idx_bottle_events_consumed_at" db/001_initial_schema.sql && echo "consumed_at partial index OK"
grep -n "idx_tasting_notes_wine_date" db/001_initial_schema.sql && echo "wine_date composite index OK"
```
  </verify>
  <done>
`db/001_initial_schema.sql` exists and contains all 5 `CREATE TABLE IF NOT EXISTS` blocks, all CHECK constraints with exact enum values (including accented Rosé), all FK definitions (SET NULL on wines, CASCADE on bottle_events and tasting_notes), all 15 indexes from TechArch Index Summary, and the idempotent `app_settings` seed row. Every grep above exits 0.
  </done>
</task>

<task type="auto">
  <name>Task 2: Create migration runner and wire npm run migrate</name>
  <files>scripts/migrate.js, package.json</files>
  <action>
**Step A — Create `scripts/migrate.js`:**

Create directory `scripts/` and write `scripts/migrate.js`. This is a plain Node.js CommonJS script (no TypeScript, no build step — it runs directly via `node scripts/migrate.js` during container startup before Next.js compiles anything).

The script must:
1. Read `DATABASE_URL` from `process.env`; throw immediately if missing
2. Connect using `pg` (`const { Client } = require('pg')`)
3. Read all `.sql` files from the `db/` directory using `fs.readdirSync` sorted lexicographically (so `001_` always runs before `002_`)
4. For each file, read its contents and execute it as a single SQL string via `client.query(sql)` — each file runs in its own transaction: `BEGIN` … `COMMIT`, `ROLLBACK` on error
5. Log progress: `Migrating: 001_initial_schema.sql` and `Done: 001_initial_schema.sql`
6. Call `client.end()` and exit `process.exit(0)` on full success
7. On any error: log the error, `client.end()`, `process.exit(1)`

Important implementation notes:
- Use `path.join(__dirname, '..', 'db')` to locate the `db/` directory relative to `scripts/`
- Filter for files ending in `.sql` before sorting
- The script must be idempotent — since the SQL uses `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING`, re-running is safe
- Do NOT use top-level await; use async/await inside an immediately-invoked async function
- Do NOT use ESM import syntax; use CommonJS `require()`

Example structure:
```javascript
'use strict';
const fs = require('fs');
const path = require('path');
const { Client } = require('pg');

async function migrate() {
  const connectionString = process.env.DATABASE_URL;
  if (!connectionString) {
    console.error('ERROR: DATABASE_URL environment variable is not set');
    process.exit(1);
  }

  const client = new Client({ connectionString });
  await client.connect();

  const dbDir = path.join(__dirname, '..', 'db');
  const files = fs.readdirSync(dbDir)
    .filter(f => f.endsWith('.sql'))
    .sort();

  for (const file of files) {
    console.log(`Migrating: ${file}`);
    const sql = fs.readFileSync(path.join(dbDir, file), 'utf8');
    try {
      await client.query('BEGIN');
      await client.query(sql);
      await client.query('COMMIT');
      console.log(`Done: ${file}`);
    } catch (err) {
      await client.query('ROLLBACK');
      console.error(`Failed: ${file}`, err.message);
      await client.end();
      process.exit(1);
    }
  }

  await client.end();
  console.log('All migrations complete.');
  process.exit(0);
}

migrate();
```

**Step B — Update `package.json`:**

Add `"migrate": "node scripts/migrate.js"` to the `scripts` section of `package.json`.

If `package.json` does not exist yet, create a minimal one:
```json
{
  "name": "wineapp",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "migrate": "node scripts/migrate.js"
  },
  "dependencies": {
    "next": "14.2.29",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "pg": "^8.13.3"
  },
  "devDependencies": {
    "@types/node": "^20.17.50",
    "@types/pg": "^8.11.14",
    "@types/react": "^18.3.23",
    "@types/react-dom": "^18.3.7",
    "typescript": "^5.8.3"
  }
}
```

If `package.json` already exists, read it first and add only the `migrate` script — do NOT remove or change existing scripts, dependencies, or devDependencies.

**Step C — Create `.env.example`:**

Create `.env.example` at the project root with:
```
DATABASE_URL=postgres://wineapp:wineapp@db:5432/wineapp
NODE_ENV=production
```

Note the host is `db` (Docker Compose service name), never `localhost`. This satisfies NFR-7.
  </action>
  <verify>
```bash
# Verify scripts/migrate.js exists and has required patterns
test -f scripts/migrate.js && echo "migrate.js exists"
grep -n "readdirSync" scripts/migrate.js && echo "readdirSync OK"
grep -n "readFileSync" scripts/migrate.js && echo "readFileSync OK"
grep -n "\.filter.*\.sql" scripts/migrate.js && echo "sql filter OK"
grep -n "\.sort()" scripts/migrate.js && echo "sort OK"
grep -n "BEGIN" scripts/migrate.js && echo "transaction BEGIN OK"
grep -n "COMMIT" scripts/migrate.js && echo "transaction COMMIT OK"
grep -n "ROLLBACK" scripts/migrate.js && echo "transaction ROLLBACK OK"
grep -n "process.exit" scripts/migrate.js && echo "exit OK"
grep -n "DATABASE_URL" scripts/migrate.js && echo "DATABASE_URL check OK"

# Verify package.json has migrate script
node -e "const p=require('./package.json'); if(!p.scripts||!p.scripts.migrate) { console.error('MISSING migrate script'); process.exit(1); } console.log('migrate script:', p.scripts.migrate)"

# Verify .env.example exists with correct host
test -f .env.example && echo ".env.example exists"
grep -n "host=db\|@db:" .env.example && echo "host=db OK"
grep -n "localhost" .env.example && echo "WARNING: localhost found in .env.example" || echo "No localhost in .env.example - correct"
```
  </verify>
  <done>
`scripts/migrate.js` exists, uses CommonJS `require()`, reads `.sql` files from `db/` sorted lexicographically, wraps each file in a `BEGIN`/`COMMIT` transaction, exits 0 on success and 1 on failure, and checks `DATABASE_URL` before connecting. `package.json` contains `"migrate": "node scripts/migrate.js"` in its scripts section. `.env.example` contains `DATABASE_URL` with host `db` (not localhost).
  </done>
</task>

</tasks>

<verification>
After both tasks complete, verify the full wave 1 deliverable:

```bash
# 1. All 5 tables present in DDL
for table in storage_locations wines bottle_events tasting_notes app_settings; do
  grep -q "CREATE TABLE IF NOT EXISTS $table" db/001_initial_schema.sql && echo "✓ $table" || echo "✗ MISSING: $table"
done

# 2. All 15 indexes from TechArch Index Summary
for idx in idx_storage_locations_name_lower idx_wines_storage_location idx_wines_wine_type idx_wines_vintage_year idx_wines_country idx_wines_created_at idx_wines_location_unknown idx_wines_drink_window idx_bottle_events_wine_id idx_bottle_events_occurred_at idx_bottle_events_event_type idx_bottle_events_consumed_at idx_tasting_notes_wine_id idx_tasting_notes_date_tasted idx_tasting_notes_rating idx_tasting_notes_wine_date; do
  grep -q "$idx" db/001_initial_schema.sql && echo "✓ $idx" || echo "✗ MISSING: $idx"
done

# 3. Migration runner integrity
node -e "
  const fs = require('fs');
  const src = fs.readFileSync('scripts/migrate.js', 'utf8');
  const checks = [
    ['DATABASE_URL', /DATABASE_URL/],
    ['readdirSync', /readdirSync/],
    ['readFileSync', /readFileSync/],
    ['.sql filter', /\.sql/],
    ['sort', /\.sort\(\)/],
    ['BEGIN', /BEGIN/],
    ['COMMIT', /COMMIT/],
    ['ROLLBACK', /ROLLBACK/],
    ['process.exit(0)', /process\.exit\(0\)/],
    ['process.exit(1)', /process\.exit\(1\)/],
  ];
  let ok = true;
  for (const [name, re] of checks) {
    if (re.test(src)) console.log('✓', name);
    else { console.error('✗ MISSING:', name); ok = false; }
  }
  if (!ok) process.exit(1);
"

# 4. package.json has migrate script
node -e "const p=require('./package.json'); console.log(p.scripts.migrate ? '✓ migrate script: ' + p.scripts.migrate : '✗ MISSING migrate script')"

# 5. .env.example has correct DATABASE_URL with host=db
grep "@db:" .env.example && echo "✓ DATABASE_URL host=db" || echo "✗ MISSING @db: in .env.example"
```
</verification>

<success_criteria>
Wave 1 is complete when:
- `db/001_initial_schema.sql` contains verbatim DDL matching TechArch §3 exactly (all column names, types, constraint names, index names identical)
- All 5 tables declared with `CREATE TABLE IF NOT EXISTS` (idempotent)
- All 16 indexes declared with `CREATE UNIQUE INDEX IF NOT EXISTS` or `CREATE INDEX IF NOT EXISTS` (idempotent)
- Referential integrity: `wines.storage_location_id` → `storage_locations(id) ON DELETE SET NULL`; `bottle_events.wine_id` → `wines(id) ON DELETE CASCADE`; `tasting_notes.wine_id` → `wines(id) ON DELETE CASCADE`
- `app_settings` seeded with `('rating_system', '5star')` using `ON CONFLICT (key) DO NOTHING`
- `scripts/migrate.js` is a CommonJS Node.js script with transaction-wrapped execution, lexicographic file ordering, `DATABASE_URL` guard, and proper exit codes
- `package.json` includes `"migrate": "node scripts/migrate.js"` in `scripts`
- `.env.example` shows `DATABASE_URL` with host `db` (not localhost)
- Wave 2 (backend) can proceed: all tables, columns, constraints, and indexes that API route handlers and query helpers depend on are defined
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/01-SUMMARY.md` with:
- Files created/modified
- Key decisions made
- Any deviations from TechArch (should be none)
- Confirmation that npm run migrate script is wired and idempotent
</output>
