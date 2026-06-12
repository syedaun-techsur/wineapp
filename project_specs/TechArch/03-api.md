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
