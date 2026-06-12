---
phase: implement-simplewineapp-a-personal-singl
plan: 02
type: execute
wave: 2
depends_on: [1]
files_modified:
  - lib/db/pool.ts
  - lib/db/queries/wines.ts
  - lib/db/queries/locations.ts
  - lib/db/queries/events.ts
  - lib/db/queries/notes.ts
  - lib/db/queries/dashboard.ts
  - lib/db/queries/settings.ts
  - lib/utils/readiness.ts
  - app/api/wines/route.ts
  - app/api/wines/[id]/route.ts
  - app/api/wines/[id]/quantity/route.ts
  - app/api/wines/[id]/bottle-events/route.ts
  - app/api/wines/[id]/tasting-notes/route.ts
  - app/api/locations/route.ts
  - app/api/locations/[id]/route.ts
  - app/api/settings/route.ts
  - app/api/settings/rating-system/route.ts
  - app/api/dashboard/route.ts
  - tsconfig.json
autonomous: true

features:
  implements: ["F0", "F1", "F2", "F4", "F5", "F6"]
  depends_on: ["F0", "F1", "F2", "F4", "F5", "F6"]
  enables: ["F0", "F1", "F2", "F3", "F4", "F5", "F6"]

must_haves:
  truths:
    - "GET /api/wines returns WineListResponse with location name and latest rating"
    - "POST /api/wines creates a wine; returns 422 on validation failure with field-level errors"
    - "PUT /api/wines/[id] updates a wine; DELETE /api/wines/[id] cascades and returns 200"
    - "POST /api/wines/[id]/bottle-events atomically decrements quantity and inserts event in one transaction; returns 409 when quantity=0"
    - "PATCH /api/wines/[id]/quantity increments quantity by 1 without recording a bottle event"
    - "POST /api/locations creates a location; DELETE /api/locations/[id] nulls out affected wines in one transaction"
    - "POST /api/wines/[id]/tasting-notes creates a note; returns 422 when date_tasted missing"
    - "GET /api/settings returns current rating_system; PUT /api/settings/rating-system updates it"
    - "GET /api/dashboard returns DashboardResponse with all stat/shelf/breakdown/list fields"
    - "getReadinessBadge() returns correct status for all 5 badge conditions including Approaching Peak priority"
    - "No X-Frame-Options DENY header emitted by any API route"
    - "All DB writes use parameterized queries ($1, $2, ...) — no string interpolation into SQL"
  artifacts:
    - path: "lib/db/pool.ts"
      provides: "Singleton pg.Pool (max 10) + query() wrapper + withTransaction() helper"
      exports: ["pool", "query", "withTransaction"]
    - path: "lib/utils/readiness.ts"
      provides: "Pure getReadinessBadge() function implementing F5 badge logic"
      exports: ["getReadinessBadge", "ReadinessBadge", "ReadinessStatus"]
    - path: "app/api/wines/route.ts"
      provides: "GET /api/wines, POST /api/wines"
      exports: ["GET", "POST"]
    - path: "app/api/wines/[id]/route.ts"
      provides: "GET /api/wines/[id], PUT /api/wines/[id], DELETE /api/wines/[id]"
      exports: ["GET", "PUT", "DELETE"]
    - path: "app/api/wines/[id]/quantity/route.ts"
      provides: "PATCH /api/wines/[id]/quantity (increment)"
      exports: ["PATCH"]
    - path: "app/api/wines/[id]/bottle-events/route.ts"
      provides: "GET /api/wines/[id]/bottle-events, POST /api/wines/[id]/bottle-events"
      exports: ["GET", "POST"]
    - path: "app/api/wines/[id]/tasting-notes/route.ts"
      provides: "GET /api/wines/[id]/tasting-notes, POST /api/wines/[id]/tasting-notes"
      exports: ["GET", "POST"]
    - path: "app/api/locations/route.ts"
      provides: "GET /api/locations, POST /api/locations"
      exports: ["GET", "POST"]
    - path: "app/api/locations/[id]/route.ts"
      provides: "PUT /api/locations/[id], DELETE /api/locations/[id]"
      exports: ["PUT", "DELETE"]
    - path: "app/api/settings/route.ts"
      provides: "GET /api/settings"
      exports: ["GET"]
    - path: "app/api/settings/rating-system/route.ts"
      provides: "PUT /api/settings/rating-system"
      exports: ["PUT"]
    - path: "app/api/dashboard/route.ts"
      provides: "GET /api/dashboard"
      exports: ["GET"]
  key_links:
    - from: "app/api/wines/[id]/bottle-events/route.ts"
      to: "lib/db/pool.ts"
      via: "withTransaction() for atomic decrement+event"
      pattern: "withTransaction"
    - from: "app/api/locations/[id]/route.ts"
      to: "lib/db/pool.ts"
      via: "withTransaction() for atomic null-out+delete"
      pattern: "withTransaction"
    - from: "app/api/wines/route.ts"
      to: "lib/db/queries/wines.ts"
      via: "listWines() SQL with LEFT JOIN and subquery for latest_rating"
      pattern: "listWines|LEFT JOIN storage_locations"
    - from: "lib/utils/readiness.ts"
      to: "app/api/dashboard/route.ts"
      via: "getReadinessBadge exported for frontend wave 3 consumption"
      pattern: "getReadinessBadge"

integration_contracts:
  requires:
    - from_plan: "01"
      artifact: "db/001_initial_schema.sql"
      exports: ["storage_locations table", "wines table", "bottle_events table", "tasting_notes table", "app_settings table"]
      verify: "grep -n 'CREATE TABLE IF NOT EXISTS storage_locations' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS bottle_events' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS tasting_notes' db/001_initial_schema.sql && grep -n 'CREATE TABLE IF NOT EXISTS app_settings' db/001_initial_schema.sql && echo CONTRACT_OK"
    - from_plan: "01"
      artifact: "package.json (migrate script)"
      exports: ["npm run migrate"]
      verify: "node -e \"const p=require('./package.json'); if(!p.scripts||!p.scripts.migrate) process.exit(1)\" && echo CONTRACT_OK"
  provides:
    - artifact: "lib/db/pool.ts"
      exports: ["pool", "query", "withTransaction"]
      shape: |
        export const pool: pg.Pool  // max: 10, connectionString: DATABASE_URL
        export async function query<T>(sql: string, params?: unknown[]): Promise<pg.QueryResult<T>>
        export async function withTransaction<T>(fn: (client: pg.PoolClient) => Promise<T>): Promise<T>
      verify: "grep -n 'export.*pool\\|export.*function query\\|export.*function withTransaction\\|export async function' lib/db/pool.ts && echo CONTRACT_OK"
    - artifact: "lib/utils/readiness.ts"
      exports: ["getReadinessBadge", "ReadinessBadge", "ReadinessStatus"]
      shape: |
        export type ReadinessStatus = 'drink_now' | 'approaching_peak' | 'hold' | 'past_window' | 'no_window';
        export interface ReadinessBadge { status: ReadinessStatus; label: string; colorToken: string; }
        export function getReadinessBadge(startYear: number | null, endYear: number | null, currentYear?: number): ReadinessBadge
      verify: "grep -n 'getReadinessBadge' lib/utils/readiness.ts && echo CONTRACT_OK"
    - artifact: "app/api/wines/route.ts"
      exports: ["GET", "POST"]
      shape: "GET → 200 { wines: WineWithMeta[] }; POST → 201 WineWithMeta | 422 { errors: {...} }"
      verify: "grep -n 'export.*GET\\|export.*POST\\|export async function GET\\|export async function POST' app/api/wines/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/wines/[id]/route.ts"
      exports: ["GET", "PUT", "DELETE"]
      shape: "GET → 200 WineDetailResponse | 404; PUT → 200 WineWithMeta | 404 | 422; DELETE → 200 {deleted_id} | 404"
      verify: "grep -n 'export.*GET\\|export.*PUT\\|export.*DELETE' app/api/wines/[id]/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/wines/[id]/quantity/route.ts"
      exports: ["PATCH"]
      shape: "PATCH { action: 'increment' } → 200 { quantity: number } | 404"
      verify: "grep -n 'export.*PATCH\\|export async function PATCH' app/api/wines/[id]/quantity/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/wines/[id]/bottle-events/route.ts"
      exports: ["GET", "POST"]
      shape: "GET → 200 { events: BottleEvent[] } | 404; POST → 201 { quantity, event } | 404 | 409 | 422"
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/wines/[id]/bottle-events/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/wines/[id]/tasting-notes/route.ts"
      exports: ["GET", "POST"]
      shape: "GET → 200 { notes: TastingNote[] } | 404; POST → 201 TastingNote | 404 | 422"
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/wines/[id]/tasting-notes/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/locations/route.ts"
      exports: ["GET", "POST"]
      shape: "GET → 200 { locations: StorageLocationWithCount[] }; POST → 201 StorageLocationWithCount | 409 | 422"
      verify: "grep -n 'export.*GET\\|export.*POST' app/api/locations/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/locations/[id]/route.ts"
      exports: ["PUT", "DELETE"]
      shape: "PUT → 200 StorageLocation | 404 | 409; DELETE → 200 { deleted_id, affected_wines } | 404"
      verify: "grep -n 'export.*PUT\\|export.*DELETE' app/api/locations/[id]/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/settings/route.ts"
      exports: ["GET"]
      shape: "GET → 200 { settings: { rating_system: '5star' | '100pt' } }"
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/settings/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/settings/rating-system/route.ts"
      exports: ["PUT"]
      shape: "PUT { value: '5star' | '100pt' } → 200 { key, value } | 422"
      verify: "grep -n 'export.*PUT\\|export async function PUT' app/api/settings/rating-system/route.ts && echo CONTRACT_OK"
    - artifact: "app/api/dashboard/route.ts"
      exports: ["GET"]
      shape: "GET → 200 DashboardResponse (stats, drinkNowShelf, byType, byRegion, byDecade, recentlyAdded, recentlyConsumed, highestRated)"
      verify: "grep -n 'export.*GET\\|export async function GET' app/api/dashboard/route.ts && echo CONTRACT_OK"
---

<objective>
Implement the complete API backend layer: shared DB pool + transaction helpers, SQL query helpers for all 5 tables, the pure `getReadinessBadge()` utility (F5), and all Next.js 14 App Router API route handlers.

Purpose: Wave 3 (frontend Server Components and Client Components) consumes these API routes and shared utilities. Without this layer, no page can read or write data. The DB pool and `withTransaction()` helper enforce atomicity for the two operations that require it (bottle event decrement, location deletion).

Output:
- `lib/db/pool.ts` — singleton pg.Pool + `query()` wrapper + `withTransaction()` helper
- `lib/db/queries/*.ts` — SQL helpers for wines, locations, events, notes, dashboard, settings
- `lib/utils/readiness.ts` — pure `getReadinessBadge()` implementing F5 badge logic (shared with frontend)
- `app/api/**` — 12 route files covering all endpoints from TechArch §4 API Catalog
- `tsconfig.json` — TypeScript config for Next.js 14 App Router
</objective>

<feature_dependencies>
Implements: F0 (GET/POST/PUT/DELETE /api/wines, wine validation), F1 (POST /api/wines/[id]/bottle-events atomic decrement, PATCH /api/wines/[id]/quantity increment), F2 (GET/POST /api/locations, PUT/DELETE /api/locations/[id] with non-destructive delete), F4 (GET/POST /api/wines/[id]/tasting-notes, GET/PUT /api/settings/rating-system), F5 (getReadinessBadge() pure function exported from lib/utils/readiness.ts), F6 (GET /api/dashboard with all aggregate queries)
Depends on: F0/F1/F2/F4/F5/F6 schema from wave 1 (db/001_initial_schema.sql — all 5 tables must exist)
Enables: F0, F1, F2, F3, F4, F5, F6 — wave 3 frontend routes consume every API endpoint and the readiness utility
</feature_dependencies>

<execution_context>
@.planning/express/implement-simplewineapp-a-personal-singl/WAVE-SCHEDULE.md
@.planning/express/implement-simplewineapp-a-personal-singl/01-PLAN.md
</execution_context>

<context>
@.planning/PROJECT.md
@project_specs/TechArch-wineapp.md
@project_specs/FRD-wineapp.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: DB pool, query helpers, readiness utility, and TypeScript config</name>
  <files>
    lib/db/pool.ts
    lib/db/queries/wines.ts
    lib/db/queries/locations.ts
    lib/db/queries/events.ts
    lib/db/queries/notes.ts
    lib/db/queries/dashboard.ts
    lib/db/queries/settings.ts
    lib/utils/readiness.ts
    tsconfig.json
  </files>
  <action>
Create the shared backend infrastructure. All files are TypeScript modules.

---

### A. `tsconfig.json` (project root)

Create if not present. This is the standard Next.js 14 App Router TypeScript config:

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

### B. `lib/db/pool.ts`

Singleton pg.Pool exposed as `pool`, plus `query()` wrapper and `withTransaction()` helper. Two operations MUST use `withTransaction()`: bottle event decrement (F1) and location deletion (F2).

```typescript
import { Pool, PoolClient, QueryResult } from 'pg';

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
});

export { pool };

export async function query<T = Record<string, unknown>>(
  sql: string,
  params?: unknown[]
): Promise<QueryResult<T>> {
  return pool.query<T>(sql, params);
}

export async function withTransaction<T>(
  fn: (client: PoolClient) => Promise<T>
): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const result = await fn(client);
    await client.query('COMMIT');
    return result;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

---

### C. `lib/db/queries/wines.ts`

All SQL uses parameterized `$N` placeholders — NEVER string interpolation.

```typescript
import { query, withTransaction } from '../pool';
import type { PoolClient } from 'pg';

// Exact SQL from TechArch §4 GET /api/wines
export async function listWines() {
  const result = await query(`
    SELECT
      w.*,
      sl.name  AS storage_location_name,
      (SELECT rating FROM tasting_notes
       WHERE wine_id = w.id
       ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
    FROM wines w
    LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
    ORDER BY w.created_at DESC
  `);
  return result.rows;
}

export async function getWineById(id: string) {
  const wineResult = await query(
    `SELECT w.*, sl.name AS storage_location_name,
       (SELECT rating FROM tasting_notes WHERE wine_id = w.id ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
     FROM wines w
     LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
     WHERE w.id = $1`,
    [id]
  );
  if (wineResult.rows.length === 0) return null;

  const notesResult = await query(
    `SELECT * FROM tasting_notes WHERE wine_id = $1 ORDER BY date_tasted DESC`,
    [id]
  );
  const eventsResult = await query(
    `SELECT * FROM bottle_events WHERE wine_id = $1 ORDER BY occurred_at DESC`,
    [id]
  );
  return {
    wine: wineResult.rows[0],
    tasting_notes: notesResult.rows,
    bottle_events: eventsResult.rows,
  };
}

export async function createWine(data: Record<string, unknown>) {
  const result = await query(
    `INSERT INTO wines (name, producer, vintage_year, wine_type, grape_varieties, country, region,
       bottle_size_ml, quantity, storage_location_id, purchase_date, purchase_source,
       purchase_price, drink_window_start, drink_window_end, notes)
     VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16)
     RETURNING *`,
    [
      data.name, data.producer, data.vintage_year, data.wine_type,
      data.grape_varieties ?? null, data.country ?? null, data.region ?? null,
      data.bottle_size_ml, data.quantity, data.storage_location_id,
      data.purchase_date ?? null, data.purchase_source ?? null,
      data.purchase_price ?? null, data.drink_window_start ?? null,
      data.drink_window_end ?? null, data.notes ?? null,
    ]
  );
  // Fetch with meta (location name + latest rating)
  return getWineById(result.rows[0].id).then(r => r?.wine);
}

export async function updateWine(id: string, data: Record<string, unknown>) {
  const result = await query(
    `UPDATE wines SET
       name=$1, producer=$2, vintage_year=$3, wine_type=$4, grape_varieties=$5,
       country=$6, region=$7, bottle_size_ml=$8, quantity=$9, storage_location_id=$10,
       purchase_date=$11, purchase_source=$12, purchase_price=$13,
       drink_window_start=$14, drink_window_end=$15, notes=$16, updated_at=NOW()
     WHERE id=$17 RETURNING *`,
    [
      data.name, data.producer, data.vintage_year, data.wine_type,
      data.grape_varieties ?? null, data.country ?? null, data.region ?? null,
      data.bottle_size_ml, data.quantity, data.storage_location_id,
      data.purchase_date ?? null, data.purchase_source ?? null,
      data.purchase_price ?? null, data.drink_window_start ?? null,
      data.drink_window_end ?? null, data.notes ?? null,
      id,
    ]
  );
  if (result.rows.length === 0) return null;
  return getWineById(id).then(r => r?.wine);
}

export async function deleteWine(id: string) {
  const result = await query(
    `DELETE FROM wines WHERE id = $1 RETURNING id`,
    [id]
  );
  return result.rows[0] ?? null;
}

export async function verifyLocationExists(locationId: string): Promise<boolean> {
  const result = await query(
    `SELECT id FROM storage_locations WHERE id = $1`,
    [locationId]
  );
  return result.rows.length > 0;
}

export async function incrementQuantity(id: string) {
  const result = await query(
    `UPDATE wines SET quantity = quantity + 1, updated_at = NOW() WHERE id = $1 RETURNING quantity`,
    [id]
  );
  return result.rows[0] ?? null;
}
```

---

### D. `lib/db/queries/locations.ts`

```typescript
import { query, withTransaction } from '../pool';
import type { PoolClient } from 'pg';

// Exact SQL from TechArch §4 GET /api/locations
export async function listLocations() {
  const result = await query(`
    SELECT sl.*, COUNT(w.id)::int AS wine_count
    FROM storage_locations sl
    LEFT JOIN wines w ON w.storage_location_id = sl.id
    GROUP BY sl.id
    ORDER BY sl.name
  `);
  return result.rows;
}

export async function createLocation(name: string) {
  const result = await query(
    `INSERT INTO storage_locations (name) VALUES ($1) RETURNING *`,
    [name.trim()]
  );
  const loc = result.rows[0];
  return { ...loc, wine_count: 0 };
}

export async function getLocationById(id: string) {
  const result = await query(
    `SELECT sl.*, COUNT(w.id)::int AS wine_count
     FROM storage_locations sl
     LEFT JOIN wines w ON w.storage_location_id = sl.id
     WHERE sl.id = $1
     GROUP BY sl.id`,
    [id]
  );
  return result.rows[0] ?? null;
}

export async function renameLocation(id: string, name: string) {
  const result = await query(
    `UPDATE storage_locations SET name = $1, updated_at = NOW() WHERE id = $2 RETURNING *`,
    [name.trim(), id]
  );
  return result.rows[0] ?? null;
}

// Exact transaction pattern from TechArch §4 DELETE /api/locations/[id]
export async function deleteLocation(id: string) {
  return withTransaction(async (client: PoolClient) => {
    // Step 1: null out affected wines
    const affectedResult = await client.query(
      `UPDATE wines SET storage_location_id = NULL, updated_at = NOW()
       WHERE storage_location_id = $1
       RETURNING id`,
      [id]
    );
    // Step 2: delete location
    await client.query(
      `DELETE FROM storage_locations WHERE id = $1`,
      [id]
    );
    return { affected_wines: affectedResult.rows.length };
  });
}

export async function checkDuplicateLocationName(name: string, excludeId?: string): Promise<boolean> {
  const normalized = name.trim().toLowerCase();
  if (excludeId) {
    const result = await query(
      `SELECT id FROM storage_locations WHERE LOWER(name) = $1 AND id != $2`,
      [normalized, excludeId]
    );
    return result.rows.length > 0;
  }
  const result = await query(
    `SELECT id FROM storage_locations WHERE LOWER(name) = $1`,
    [normalized]
  );
  return result.rows.length > 0;
}
```

---

### E. `lib/db/queries/events.ts`

```typescript
import { query, withTransaction } from '../pool';
import type { PoolClient } from 'pg';

export async function listBottleEvents(wineId: string) {
  const result = await query(
    `SELECT * FROM bottle_events WHERE wine_id = $1 ORDER BY occurred_at DESC`,
    [wineId]
  );
  return result.rows;
}

// Exact atomic transaction from TechArch §4 POST /api/wines/[id]/bottle-events
export async function createBottleEvent(
  wineId: string,
  eventType: string,
  note: string | null,
  occurredAt: string | null
) {
  return withTransaction(async (client: PoolClient) => {
    // Step 1: guard — SELECT FOR UPDATE prevents race condition
    const guardResult = await client.query(
      `SELECT quantity FROM wines WHERE id = $1 FOR UPDATE`,
      [wineId]
    );
    if (guardResult.rows.length === 0) {
      throw Object.assign(new Error('Wine not found'), { code: 'WINE_NOT_FOUND', status: 404 });
    }
    if (guardResult.rows[0].quantity === 0) {
      throw Object.assign(new Error('Cannot decrement: quantity is already 0'), { code: 'QUANTITY_ZERO', status: 409 });
    }

    // Step 2: decrement
    const quantityResult = await client.query(
      `UPDATE wines SET quantity = quantity - 1, updated_at = NOW() WHERE id = $1 RETURNING quantity`,
      [wineId]
    );

    // Step 3: insert event
    const eventResult = await client.query(
      `INSERT INTO bottle_events (wine_id, event_type, note, occurred_at)
       VALUES ($1, $2, $3, COALESCE($4::timestamptz, NOW()))
       RETURNING *`,
      [wineId, eventType, note, occurredAt]
    );

    return {
      quantity: quantityResult.rows[0].quantity,
      event: eventResult.rows[0],
    };
  });
}
```

---

### F. `lib/db/queries/notes.ts`

```typescript
import { query } from '../pool';

export async function listTastingNotes(wineId: string) {
  const result = await query(
    `SELECT * FROM tasting_notes WHERE wine_id = $1 ORDER BY date_tasted DESC`,
    [wineId]
  );
  return result.rows;
}

export async function createTastingNote(wineId: string, data: Record<string, unknown>) {
  const result = await query(
    `INSERT INTO tasting_notes
       (wine_id, date_tasted, appearance, aroma, flavor, finish, rating, would_buy_again, occasion, guest_feedback)
     VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10)
     RETURNING *`,
    [
      wineId,
      data.date_tasted,
      data.appearance ?? null,
      data.aroma ?? null,
      data.flavor ?? null,
      data.finish ?? null,
      data.rating ?? null,
      data.would_buy_again ?? null,
      data.occasion ?? null,
      data.guest_feedback ?? null,
    ]
  );
  return result.rows[0];
}
```

---

### G. `lib/db/queries/settings.ts`

```typescript
import { query } from '../pool';

export async function getSettings() {
  const result = await query(`SELECT key, value FROM app_settings`);
  const settings: Record<string, string> = {};
  for (const row of result.rows) {
    settings[row.key] = row.value;
  }
  return settings;
}

export async function upsertRatingSystem(value: string) {
  const result = await query(
    `INSERT INTO app_settings (key, value, updated_at)
     VALUES ('rating_system', $1, NOW())
     ON CONFLICT (key) DO UPDATE SET value = $1, updated_at = NOW()
     RETURNING key, value`,
    [value]
  );
  return result.rows[0];
}
```

---

### H. `lib/db/queries/dashboard.ts`

All SQL from TechArch §4 Dashboard SQL queries. Run in parallel using Promise.all.

```typescript
import { query } from '../pool';

export async function getDashboardData() {
  const currentYear = new Date().getFullYear();

  const [
    statsResult,
    drinkNowResult,
    byTypeResult,
    byRegionResult,
    byDecadeResult,
    recentlyAddedResult,
    recentlyConsumedResult,
    highestRatedResult,
  ] = await Promise.all([
    // Stats — exact SQL from TechArch §4
    query(`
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
      FROM wines
    `),

    // Drink Now shelf — exact SQL from TechArch §4
    query(`
      SELECT w.*, sl.name AS storage_location_name,
        (SELECT rating FROM tasting_notes
         WHERE wine_id = w.id ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
      FROM wines w
      LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
      WHERE w.drink_window_start <= EXTRACT(YEAR FROM NOW())
        AND w.drink_window_end   >= EXTRACT(YEAR FROM NOW())
      ORDER BY w.drink_window_end ASC
    `),

    // By type
    query(`
      SELECT wine_type AS type, SUM(quantity)::int AS count
      FROM wines GROUP BY wine_type ORDER BY count DESC
    `),

    // By region (top 10)
    query(`
      SELECT COALESCE(region, 'Unknown') AS region, SUM(quantity)::int AS count
      FROM wines WHERE region IS NOT NULL
      GROUP BY region ORDER BY count DESC LIMIT 10
    `),

    // By decade
    query(`
      SELECT CONCAT(FLOOR(vintage_year / 10) * 10, 's') AS decade,
             SUM(quantity)::int AS count
      FROM wines GROUP BY decade ORDER BY decade
    `),

    // Recently added (last 5)
    query(`
      SELECT w.*, sl.name AS storage_location_name,
        (SELECT rating FROM tasting_notes WHERE wine_id = w.id
         ORDER BY date_tasted DESC LIMIT 1) AS latest_rating
      FROM wines w
      LEFT JOIN storage_locations sl ON w.storage_location_id = sl.id
      ORDER BY w.created_at DESC LIMIT 5
    `),

    // Recently consumed (last 5) — F6-FR-15: includes both consumed AND gifted events
    query(`
      SELECT w.name AS wine_name, be.occurred_at
      FROM bottle_events be
      JOIN wines w ON be.wine_id = w.id
      WHERE be.event_type IN ('consumed', 'gifted')
      ORDER BY be.occurred_at DESC LIMIT 5
    `),

    // Highest rated (top 5)
    query(`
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
      LIMIT 5
    `),
  ]);

  const statsRow = statsResult.rows[0] ?? {
    total_bottles: 0, unique_wines: 0, drink_now_count: 0,
    approaching_peak_count: 0, location_unknown_count: 0,
  };

  return {
    stats: {
      totalBottles: statsRow.total_bottles,
      uniqueWines: statsRow.unique_wines,
      drinkNowCount: statsRow.drink_now_count,
      approachingPeakCount: statsRow.approaching_peak_count,
      locationUnknownCount: statsRow.location_unknown_count,
    },
    drinkNowShelf: drinkNowResult.rows,
    byType: byTypeResult.rows,
    byRegion: byRegionResult.rows,
    byDecade: byDecadeResult.rows,
    recentlyAdded: recentlyAddedResult.rows,
    recentlyConsumed: recentlyConsumedResult.rows,
    highestRated: highestRatedResult.rows,
  };
}
```

---

### I. `lib/utils/readiness.ts`

Pure function — exact implementation from TechArch §4 TypeScript Interfaces. Exported for use by both API routes (dashboard) and frontend Client Components (F3 filter, F5 badges).

```typescript
export type ReadinessStatus = 'drink_now' | 'approaching_peak' | 'hold' | 'past_window' | 'no_window';

export interface ReadinessBadge {
  status: ReadinessStatus;
  label: string;
  colorToken: string;
}

/**
 * Pure F5 badge logic from TechArch §4 — called on every render, stateless.
 * Approaching Peak takes priority over Hold when currentYear === startYear - 1.
 */
export function getReadinessBadge(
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
  if (
    startYear !== null &&
    endYear !== null &&
    currentYear >= startYear &&
    currentYear <= endYear
  ) {
    return { status: 'drink_now', label: 'Drink Now', colorToken: '--badge-drink-now' };
  }
  if (startYear !== null && currentYear === startYear - 1) {
    return { status: 'approaching_peak', label: 'Approaching Peak', colorToken: '--badge-approaching' };
  }
  return { status: 'hold', label: 'Hold', colorToken: '--badge-hold' };
}
```

  </action>
  <verify>
```bash
# DB pool exports
grep -n 'export.*pool\|export async function query\|export async function withTransaction' lib/db/pool.ts && echo "pool.ts exports OK"

# Readiness utility
grep -n 'getReadinessBadge' lib/utils/readiness.ts && grep -n 'approaching_peak\|no_window\|drink_now\|past_window\|hold' lib/utils/readiness.ts && echo "readiness.ts OK"

# No string interpolation into SQL (critical security check)
grep -rn 'query(`.*\${' lib/db/queries/ && echo "WARNING: string interpolation found in SQL" || echo "No SQL string interpolation - OK"

# withTransaction used for atomic operations
grep -n 'withTransaction' lib/db/queries/events.ts && echo "events uses withTransaction OK"
grep -n 'withTransaction' lib/db/queries/locations.ts && echo "locations uses withTransaction OK"

# Dashboard query file exists with Promise.all
grep -n 'Promise.all' lib/db/queries/dashboard.ts && echo "dashboard uses Promise.all OK"

# tsconfig exists
test -f tsconfig.json && echo "tsconfig.json OK"
```
  </verify>
  <done>
All files in `lib/db/` and `lib/utils/` created. `pool.ts` exports `pool`, `query`, and `withTransaction`. `lib/db/queries/events.ts` and `lib/db/queries/locations.ts` use `withTransaction()` for their atomic operations. `lib/utils/readiness.ts` exports `getReadinessBadge()` with all 5 badge conditions. No string interpolation in SQL. `tsconfig.json` present.
  </done>
</task>

<task type="auto">
  <name>Task 2: All API route handlers (12 route files)</name>
  <files>
    app/api/wines/route.ts
    app/api/wines/[id]/route.ts
    app/api/wines/[id]/quantity/route.ts
    app/api/wines/[id]/bottle-events/route.ts
    app/api/wines/[id]/tasting-notes/route.ts
    app/api/locations/route.ts
    app/api/locations/[id]/route.ts
    app/api/settings/route.ts
    app/api/settings/rating-system/route.ts
    app/api/dashboard/route.ts
  </files>
  <action>
Create all Next.js 14 App Router API route files. Each exports named async functions matching HTTP methods. Error responses use the standard envelope from TechArch §4: `{ "error": { "code": "...", "message": "..." } }` for single errors, `{ "errors": { "field": "message" } }` for validation failures.

**CRITICAL: Do NOT add `X-Frame-Options` header anywhere. Do NOT add CSP `frame-ancestors` directive.**

Use `NextResponse` from `next/server` for all responses.

---

### Validation helpers (inline in each route file as needed)

```typescript
const VALID_WINE_TYPES = ['Red', 'White', 'Rosé', 'Sparkling', 'Dessert', 'Fortified'] as const;
const VALID_BOTTLE_SIZES = [375, 750, 1000, 1500, 3000, 6000] as const;
const VALID_EVENT_TYPES = ['consumed', 'gifted', 'opened'] as const;
const VALID_WBA = ['yes', 'no', 'maybe'] as const;
const VALID_RATING_SYSTEMS = ['5star', '100pt'] as const;

function validateWineBody(body: Record<string, unknown>): Record<string, string> {
  const errors: Record<string, string> = {};
  const currentYear = new Date().getFullYear();

  if (!body.name || typeof body.name !== 'string' || body.name.trim() === '') {
    errors.name = 'Name is required';
  }
  if (!body.producer || typeof body.producer !== 'string' || body.producer.trim() === '') {
    errors.producer = 'Producer is required';
  }
  const vintage = Number(body.vintage_year);
  if (!Number.isInteger(vintage) || vintage < 1900 || vintage > currentYear + 1) {
    errors.vintage_year = `Vintage must be between 1900 and ${currentYear + 1}`;
  }
  if (!VALID_WINE_TYPES.includes(body.wine_type as any)) {
    errors.wine_type = 'Wine type must be one of: Red, White, Rosé, Sparkling, Dessert, Fortified';
  }
  if (!VALID_BOTTLE_SIZES.includes(Number(body.bottle_size_ml) as any)) {
    errors.bottle_size_ml = 'Bottle size must be one of the standard sizes';
  }
  const qty = Number(body.quantity);
  if (!Number.isInteger(qty) || qty < 0) {
    errors.quantity = 'Quantity cannot be less than 0';
  }
  if (!body.storage_location_id || typeof body.storage_location_id !== 'string') {
    errors.storage_location_id = 'Storage location is required';
  }
  const dws = body.drink_window_start != null ? Number(body.drink_window_start) : null;
  const dwe = body.drink_window_end != null ? Number(body.drink_window_end) : null;
  if (dws !== null && (dws < 1900 || dws > 2200)) {
    errors.drink_window_start = 'Drinking window years must be between 1900 and 2200';
  }
  if (dwe !== null && (dwe < 1900 || dwe > 2200)) {
    errors.drink_window_end = 'Drinking window years must be between 1900 and 2200';
  }
  if (dws !== null && dwe !== null && dws > dwe) {
    errors.drink_window_start = 'Drinking window start must be before or equal to end';
  }
  if (body.purchase_price != null && Number(body.purchase_price) < 0) {
    errors.purchase_price = 'Purchase price cannot be negative';
  }
  return errors;
}
```

---

### `app/api/wines/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { listWines, createWine, verifyLocationExists } from '@/lib/db/queries/wines';

const VALID_WINE_TYPES = ['Red', 'White', 'Rosé', 'Sparkling', 'Dessert', 'Fortified'];
const VALID_BOTTLE_SIZES = [375, 750, 1000, 1500, 3000, 6000];

function validateWineBody(body: Record<string, unknown>): Record<string, string> {
  const errors: Record<string, string> = {};
  const currentYear = new Date().getFullYear();
  if (!body.name || String(body.name).trim() === '') errors.name = 'Name is required';
  if (!body.producer || String(body.producer).trim() === '') errors.producer = 'Producer is required';
  const vintage = Number(body.vintage_year);
  if (!Number.isInteger(vintage) || vintage < 1900 || vintage > currentYear + 1)
    errors.vintage_year = `Vintage must be between 1900 and ${currentYear + 1}`;
  if (!VALID_WINE_TYPES.includes(body.wine_type as string))
    errors.wine_type = 'Wine type must be one of: Red, White, Rosé, Sparkling, Dessert, Fortified';
  if (!VALID_BOTTLE_SIZES.includes(Number(body.bottle_size_ml)))
    errors.bottle_size_ml = 'Bottle size must be one of the standard sizes';
  const qty = Number(body.quantity);
  if (!Number.isInteger(qty) || qty < 0) errors.quantity = 'Quantity cannot be less than 0';
  if (!body.storage_location_id) errors.storage_location_id = 'Storage location is required';
  const dws = body.drink_window_start != null ? Number(body.drink_window_start) : null;
  const dwe = body.drink_window_end != null ? Number(body.drink_window_end) : null;
  if (dws !== null && (dws < 1900 || dws > 2200)) errors.drink_window_start = 'Drinking window years must be between 1900 and 2200';
  if (dwe !== null && (dwe < 1900 || dwe > 2200)) errors.drink_window_end = 'Drinking window years must be between 1900 and 2200';
  if (dws !== null && dwe !== null && dws > dwe) errors.drink_window_start = 'Drinking window start must be before or equal to end';
  return errors;
}

export async function GET() {
  try {
    const wines = await listWines();
    return NextResponse.json({ wines });
  } catch (err) {
    console.error('GET /api/wines error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function POST(req: NextRequest) {
  try {
    const body = await req.json();
    const errors = validateWineBody(body);
    if (Object.keys(errors).length > 0) {
      return NextResponse.json({ errors }, { status: 422 });
    }
    // Verify location exists
    const locationValid = await verifyLocationExists(body.storage_location_id as string);
    if (!locationValid) {
      return NextResponse.json({ errors: { storage_location_id: 'Storage location does not exist' } }, { status: 422 });
    }
    const wine = await createWine(body);
    return NextResponse.json(wine, { status: 201 });
  } catch (err) {
    console.error('POST /api/wines error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/wines/[id]/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { getWineById, updateWine, deleteWine, verifyLocationExists } from '@/lib/db/queries/wines';

const VALID_WINE_TYPES = ['Red', 'White', 'Rosé', 'Sparkling', 'Dessert', 'Fortified'];
const VALID_BOTTLE_SIZES = [375, 750, 1000, 1500, 3000, 6000];

function validateWineBody(body: Record<string, unknown>): Record<string, string> {
  const errors: Record<string, string> = {};
  const currentYear = new Date().getFullYear();
  if (!body.name || String(body.name).trim() === '') errors.name = 'Name is required';
  if (!body.producer || String(body.producer).trim() === '') errors.producer = 'Producer is required';
  const vintage = Number(body.vintage_year);
  if (!Number.isInteger(vintage) || vintage < 1900 || vintage > currentYear + 1)
    errors.vintage_year = `Vintage must be between 1900 and ${currentYear + 1}`;
  if (!VALID_WINE_TYPES.includes(body.wine_type as string))
    errors.wine_type = 'Wine type must be one of: Red, White, Rosé, Sparkling, Dessert, Fortified';
  if (!VALID_BOTTLE_SIZES.includes(Number(body.bottle_size_ml)))
    errors.bottle_size_ml = 'Bottle size must be one of the standard sizes';
  const qty = Number(body.quantity);
  if (!Number.isInteger(qty) || qty < 0) errors.quantity = 'Quantity cannot be less than 0';
  if (!body.storage_location_id) errors.storage_location_id = 'Storage location is required';
  const dws = body.drink_window_start != null ? Number(body.drink_window_start) : null;
  const dwe = body.drink_window_end != null ? Number(body.drink_window_end) : null;
  if (dws !== null && (dws < 1900 || dws > 2200)) errors.drink_window_start = 'Drinking window years must be between 1900 and 2200';
  if (dwe !== null && (dwe < 1900 || dwe > 2200)) errors.drink_window_end = 'Drinking window years must be between 1900 and 2200';
  if (dws !== null && dwe !== null && dws > dwe) errors.drink_window_start = 'Drinking window start must be before or equal to end';
  return errors;
}

export async function GET(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const detail = await getWineById(params.id);
    if (!detail) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    return NextResponse.json(detail);
  } catch (err) {
    console.error('GET /api/wines/[id] error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function PUT(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const body = await req.json();
    const errors = validateWineBody(body);
    if (Object.keys(errors).length > 0) {
      return NextResponse.json({ errors }, { status: 422 });
    }
    const locationValid = await verifyLocationExists(body.storage_location_id as string);
    if (!locationValid) {
      return NextResponse.json({ errors: { storage_location_id: 'Storage location does not exist' } }, { status: 422 });
    }
    const wine = await updateWine(params.id, body);
    if (!wine) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    return NextResponse.json(wine);
  } catch (err) {
    console.error('PUT /api/wines/[id] error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function DELETE(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const deleted = await deleteWine(params.id);
    if (!deleted) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    return NextResponse.json({ deleted_id: deleted.id });
  } catch (err) {
    console.error('DELETE /api/wines/[id] error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/wines/[id]/quantity/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { incrementQuantity, getWineById } from '@/lib/db/queries/wines';

export async function PATCH(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const body = await req.json();
    if (body.action !== 'increment') {
      return NextResponse.json({ error: { code: 'VALIDATION_ERROR', message: 'action must be "increment"' } }, { status: 422 });
    }
    // Verify wine exists
    const wine = await getWineById(params.id);
    if (!wine) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    const result = await incrementQuantity(params.id);
    return NextResponse.json({ quantity: result.quantity });
  } catch (err) {
    console.error('PATCH /api/wines/[id]/quantity error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/wines/[id]/bottle-events/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { listBottleEvents, createBottleEvent } from '@/lib/db/queries/events';
import { getWineById } from '@/lib/db/queries/wines';

const VALID_EVENT_TYPES = ['consumed', 'gifted', 'opened'];

export async function GET(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const wine = await getWineById(params.id);
    if (!wine) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    const events = await listBottleEvents(params.id);
    return NextResponse.json({ events });
  } catch (err) {
    console.error('GET /api/wines/[id]/bottle-events error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function POST(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const body = await req.json();

    // Validate event_type
    const eventType = typeof body.event_type === 'string' ? body.event_type.toLowerCase() : '';
    if (!VALID_EVENT_TYPES.includes(eventType)) {
      return NextResponse.json({
        errors: { event_type: 'Event type must be one of: consumed, gifted, opened' }
      }, { status: 422 });
    }

    // Validate note length
    if (body.note && String(body.note).length > 1000) {
      return NextResponse.json({
        errors: { note: 'Note must be 1000 characters or fewer' }
      }, { status: 422 });
    }

    // Validate occurred_at if provided
    if (body.occurred_at) {
      const dt = new Date(body.occurred_at);
      if (isNaN(dt.getTime()) || dt > new Date()) {
        return NextResponse.json({
          errors: { occurred_at: 'Event date cannot be in the future' }
        }, { status: 422 });
      }
    }

    const result = await createBottleEvent(
      params.id,
      eventType,
      body.note ? String(body.note).trim() : null,
      body.occurred_at ?? null
    );
    return NextResponse.json(result, { status: 201 });
  } catch (err: any) {
    if (err.code === 'WINE_NOT_FOUND') {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    if (err.code === 'QUANTITY_ZERO') {
      return NextResponse.json({ error: { code: 'QUANTITY_ZERO', message: 'Cannot decrement: quantity is already 0' } }, { status: 409 });
    }
    console.error('POST /api/wines/[id]/bottle-events error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/wines/[id]/tasting-notes/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { listTastingNotes, createTastingNote } from '@/lib/db/queries/notes';
import { getWineById } from '@/lib/db/queries/wines';
import { getSettings } from '@/lib/db/queries/settings';

const VALID_WBA = ['yes', 'no', 'maybe'];

export async function GET(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const wine = await getWineById(params.id);
    if (!wine) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }
    const notes = await listTastingNotes(params.id);
    return NextResponse.json({ notes });
  } catch (err) {
    console.error('GET /api/wines/[id]/tasting-notes error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function POST(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const body = await req.json();
    const errors: Record<string, string> = {};

    // date_tasted is required (F4-FR-02)
    if (!body.date_tasted) {
      errors.date_tasted = 'Date tasted is required';
    } else {
      const dt = new Date(body.date_tasted);
      const tomorrow = new Date();
      tomorrow.setDate(tomorrow.getDate() + 1);
      if (isNaN(dt.getTime()) || dt > tomorrow) {
        errors.date_tasted = 'Tasting date cannot be in the future';
      }
    }

    // Validate rating against current scale
    if (body.rating != null) {
      const settings = await getSettings();
      const scale = settings.rating_system ?? '5star';
      const rating = Number(body.rating);
      if (scale === '5star' && (rating < 1 || rating > 5 || !Number.isInteger(rating))) {
        errors.rating = 'Rating must be between 1 and 5';
      } else if (scale === '100pt' && (rating < 1 || rating > 100 || !Number.isInteger(rating))) {
        errors.rating = 'Rating must be between 1 and 100';
      }
    }

    // Validate would_buy_again
    if (body.would_buy_again != null && !VALID_WBA.includes(String(body.would_buy_again).toLowerCase())) {
      errors.would_buy_again = 'Would buy again must be yes, no, or maybe';
    }

    if (Object.keys(errors).length > 0) {
      return NextResponse.json({ errors }, { status: 422 });
    }

    const wine = await getWineById(params.id);
    if (!wine) {
      return NextResponse.json({ error: { code: 'WINE_NOT_FOUND', message: 'Wine not found' } }, { status: 404 });
    }

    const note = await createTastingNote(params.id, body);
    return NextResponse.json(note, { status: 201 });
  } catch (err) {
    console.error('POST /api/wines/[id]/tasting-notes error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/locations/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { listLocations, createLocation, checkDuplicateLocationName } from '@/lib/db/queries/locations';

export async function GET() {
  try {
    const locations = await listLocations();
    return NextResponse.json({ locations });
  } catch (err) {
    console.error('GET /api/locations error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function POST(req: NextRequest) {
  try {
    const body = await req.json();
    const name = typeof body.name === 'string' ? body.name.trim() : '';

    if (!name) {
      return NextResponse.json({ errors: { name: 'Location name is required' } }, { status: 422 });
    }
    if (name.length > 100) {
      return NextResponse.json({ errors: { name: 'Location name must be 100 characters or fewer' } }, { status: 422 });
    }

    const isDuplicate = await checkDuplicateLocationName(name);
    if (isDuplicate) {
      return NextResponse.json({ error: { code: 'DUPLICATE_LOCATION_NAME', message: 'A location with that name already exists' } }, { status: 409 });
    }

    const location = await createLocation(name);
    return NextResponse.json(location, { status: 201 });
  } catch (err: any) {
    // Catch DB unique constraint violation as fallback
    if (err.code === '23505') {
      return NextResponse.json({ error: { code: 'DUPLICATE_LOCATION_NAME', message: 'A location with that name already exists' } }, { status: 409 });
    }
    console.error('POST /api/locations error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/locations/[id]/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { getLocationById, renameLocation, deleteLocation, checkDuplicateLocationName } from '@/lib/db/queries/locations';

export async function PUT(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const body = await req.json();
    const name = typeof body.name === 'string' ? body.name.trim() : '';

    if (!name) {
      return NextResponse.json({ errors: { name: 'Location name is required' } }, { status: 422 });
    }
    if (name.length > 100) {
      return NextResponse.json({ errors: { name: 'Location name must be 100 characters or fewer' } }, { status: 422 });
    }

    const existing = await getLocationById(params.id);
    if (!existing) {
      return NextResponse.json({ error: { code: 'LOCATION_NOT_FOUND', message: 'Storage location not found' } }, { status: 404 });
    }

    const isDuplicate = await checkDuplicateLocationName(name, params.id);
    if (isDuplicate) {
      return NextResponse.json({ error: { code: 'DUPLICATE_LOCATION_NAME', message: 'A location with that name already exists' } }, { status: 409 });
    }

    const updated = await renameLocation(params.id, name);
    return NextResponse.json(updated);
  } catch (err: any) {
    if (err.code === '23505') {
      return NextResponse.json({ error: { code: 'DUPLICATE_LOCATION_NAME', message: 'A location with that name already exists' } }, { status: 409 });
    }
    console.error('PUT /api/locations/[id] error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}

export async function DELETE(req: NextRequest, { params }: { params: { id: string } }) {
  try {
    const existing = await getLocationById(params.id);
    if (!existing) {
      return NextResponse.json({ error: { code: 'LOCATION_NOT_FOUND', message: 'Storage location not found' } }, { status: 404 });
    }
    const result = await deleteLocation(params.id);
    return NextResponse.json({ deleted_id: params.id, affected_wines: result.affected_wines });
  } catch (err) {
    console.error('DELETE /api/locations/[id] error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/settings/route.ts`

```typescript
import { NextResponse } from 'next/server';
import { getSettings } from '@/lib/db/queries/settings';

export async function GET() {
  try {
    const settings = await getSettings();
    return NextResponse.json({
      settings: {
        rating_system: (settings.rating_system ?? '5star') as '5star' | '100pt',
      },
    });
  } catch (err) {
    console.error('GET /api/settings error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/settings/rating-system/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { upsertRatingSystem } from '@/lib/db/queries/settings';

const VALID_RATING_SYSTEMS = ['5star', '100pt'];

export async function PUT(req: NextRequest) {
  try {
    const body = await req.json();
    if (!VALID_RATING_SYSTEMS.includes(body.value)) {
      return NextResponse.json({
        errors: { value: "Rating system must be '5star' or '100pt'" }
      }, { status: 422 });
    }
    const updated = await upsertRatingSystem(body.value);
    return NextResponse.json(updated);
  } catch (err) {
    console.error('PUT /api/settings/rating-system error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

---

### `app/api/dashboard/route.ts`

```typescript
import { NextResponse } from 'next/server';
import { getDashboardData } from '@/lib/db/queries/dashboard';

export async function GET() {
  try {
    const data = await getDashboardData();
    return NextResponse.json(data);
  } catch (err) {
    console.error('GET /api/dashboard error:', err);
    return NextResponse.json({ error: { code: 'DB_ERROR', message: 'A database error occurred. Please try again.' } }, { status: 500 });
  }
}
```

  </action>
  <verify>
```bash
# Verify all route files exist
for f in \
  app/api/wines/route.ts \
  "app/api/wines/[id]/route.ts" \
  "app/api/wines/[id]/quantity/route.ts" \
  "app/api/wines/[id]/bottle-events/route.ts" \
  "app/api/wines/[id]/tasting-notes/route.ts" \
  app/api/locations/route.ts \
  "app/api/locations/[id]/route.ts" \
  app/api/settings/route.ts \
  app/api/settings/rating-system/route.ts \
  app/api/dashboard/route.ts; do
  test -f "$f" && echo "OK: $f" || echo "MISSING: $f"
done

# Verify no X-Frame-Options DENY in any route
grep -rn 'X-Frame-Options\|frame-ancestors' app/api/ && echo "WARNING: frame-blocking header found" || echo "No frame-blocking headers - OK"

# Verify withTransaction used for atomic operations
grep -n 'withTransaction\|createBottleEvent' "app/api/wines/[id]/bottle-events/route.ts" && echo "bottle-events uses transaction OK"
grep -n 'withTransaction\|deleteLocation' "app/api/locations/[id]/route.ts" && echo "locations delete uses transaction OK"

# Verify NextResponse used (not raw Response)
grep -rn 'NextResponse' app/api/ | wc -l | xargs -I{} sh -c 'test {} -gt 0 && echo "NextResponse usage: {} OK"'

# Verify dashboard route exists with GET export
grep -n 'export.*GET\|export async function GET' app/api/dashboard/route.ts && echo "dashboard GET OK"

# Verify settings PUT exists
grep -n 'export.*PUT\|export async function PUT' app/api/settings/rating-system/route.ts && echo "rating-system PUT OK"

# Verify quantity PATCH exists
grep -n 'export.*PATCH\|export async function PATCH' "app/api/wines/[id]/quantity/route.ts" && echo "quantity PATCH OK"
```
  </verify>
  <done>
All 10 route files exist under `app/api/`. Every route exports only the HTTP methods it serves. No X-Frame-Options or CSP frame-ancestors headers in any route. `POST /api/wines/[id]/bottle-events` delegates to `createBottleEvent()` which uses `withTransaction()`. `DELETE /api/locations/[id]` delegates to `deleteLocation()` which uses `withTransaction()`. Validation returns 422 with `{ errors: { field: "message" } }` shape. 409 returned for QUANTITY_ZERO and DUPLICATE_LOCATION_NAME. All DB writes go through parameterized query helpers.
  </done>
</task>

</tasks>

<verification>
After both tasks complete, run the following checks to confirm wave 2 deliverables:

```bash
# 1. DB infrastructure files
for f in lib/db/pool.ts lib/db/queries/wines.ts lib/db/queries/locations.ts lib/db/queries/events.ts lib/db/queries/notes.ts lib/db/queries/dashboard.ts lib/db/queries/settings.ts lib/utils/readiness.ts; do
  test -f "$f" && echo "✓ $f" || echo "✗ MISSING: $f"
done

# 2. All API route files
for f in \
  app/api/wines/route.ts \
  "app/api/wines/[id]/route.ts" \
  "app/api/wines/[id]/quantity/route.ts" \
  "app/api/wines/[id]/bottle-events/route.ts" \
  "app/api/wines/[id]/tasting-notes/route.ts" \
  app/api/locations/route.ts \
  "app/api/locations/[id]/route.ts" \
  app/api/settings/route.ts \
  app/api/settings/rating-system/route.ts \
  app/api/dashboard/route.ts; do
  test -f "$f" && echo "✓ $f" || echo "✗ MISSING: $f"
done

# 3. getReadinessBadge covers all 5 conditions
node -e "
  const ts = require('fs').readFileSync('lib/utils/readiness.ts','utf8');
  const checks = ['no_window','past_window','drink_now','approaching_peak','hold'];
  checks.forEach(c => {
    if (ts.includes(c)) console.log('✓ status:', c);
    else { console.error('✗ MISSING status:', c); process.exit(1); }
  });
"

# 4. withTransaction used for atomicity
grep -q 'withTransaction' lib/db/queries/events.ts && echo "✓ events uses withTransaction" || echo "✗ events missing withTransaction"
grep -q 'withTransaction' lib/db/queries/locations.ts && echo "✓ locations uses withTransaction" || echo "✗ locations missing withTransaction"

# 5. No frame-blocking headers anywhere
grep -rn 'X-Frame-Options\|frame-ancestors' app/api/ && echo "✗ WARNING: frame-blocking header found" || echo "✓ No frame-blocking headers"

# 6. No SQL string interpolation
grep -rn 'query(`.*\${' lib/db/queries/ && echo "✗ WARNING: SQL string interpolation found" || echo "✓ All SQL uses parameterized queries"

# 7. Integration contract: DB schema present from wave 1
grep -q 'CREATE TABLE IF NOT EXISTS wines' db/001_initial_schema.sql && echo "✓ Wave 1 schema present" || echo "✗ Wave 1 schema missing — run plan 01 first"
```
</verification>

<success_criteria>
Wave 2 is complete when:
- `lib/db/pool.ts` exports singleton `pool`, `query()` wrapper, and `withTransaction()` helper
- All 6 query helper files exist under `lib/db/queries/` with parameterized SQL matching TechArch §4 exactly
- `lib/utils/readiness.ts` exports `getReadinessBadge()` returning correct `ReadinessBadge` for all 5 conditions (no_window, hold, approaching_peak, drink_now, past_window) — Approaching Peak takes priority when currentYear === startYear - 1
- All 10 route files exist under `app/api/` exporting correct HTTP method handlers
- `POST /api/wines/[id]/bottle-events` uses `withTransaction()` for atomic decrement + event insert; returns 409 on QUANTITY_ZERO
- `DELETE /api/locations/[id]` uses `withTransaction()` for atomic null-out + delete
- No `X-Frame-Options` or `frame-ancestors` headers emitted by any route
- All validation errors return 422 with `{ errors: { field: "message" } }` shape
- `GET /api/dashboard` returns full `DashboardResponse` using parallel Promise.all queries from TechArch §4
- `tsconfig.json` exists for Next.js 14 TypeScript compilation
- Wave 3 (frontend) can proceed: all 7 routes have data-fetching API endpoints and the `getReadinessBadge()` utility ready to import
</success_criteria>

<output>
After completion, create `.planning/express/implement-simplewineapp-a-personal-singl/02-SUMMARY.md` with:
- Files created
- Key decisions (e.g. withTransaction usage, validation strategy, error envelope shape)
- Any deviations from TechArch (there should be none)
- Confirmation that all 10 API routes are live and no frame-blocking headers are present
</output>
