---

## Y1: API Endpoint Catalog

**Base path:** `/api/`  
**Format:** All requests and responses are `application/json`  
**Auth:** None (single-user app)  
**Framework:** Next.js 14 App Router API Routes (`app/api/.../route.ts`)

---

### Conventions

- All `[id]` path segments are UUIDs.
- Error responses always include `{ "error": { "code": "ERROR_CODE", "message": "Human-readable message" } }`.
- Successful write responses include the created or updated resource.
- `GET` list responses always wrap arrays in a named key (e.g., `{ "wines": […] }`).
- HTTP `303 See Other` is used for form-style Server Action redirects; JSON API routes use `200/201`.

---

## §Wines

### GET /api/wines

Returns all wine records with location name, latest rating, and enough data for the client-side filter (F3).

**Response 200:**
```json
{
  "wines": [
    {
      "id": "uuid",
      "name": "Château Margaux",
      "producer": "Château Margaux",
      "vintage_year": 2015,
      "wine_type": "Red",
      "grape_varieties": "Cabernet Sauvignon, Merlot",
      "country": "France",
      "region": "Bordeaux",
      "bottle_size_ml": 750,
      "quantity": 3,
      "storage_location_id": "uuid | null",
      "storage_location_name": "Basement Rack A | null",
      "purchase_date": "2021-06-01 | null",
      "purchase_source": "Wine Merchant | null",
      "purchase_price": "125.00 | null",
      "drink_window_start": 2025,
      "drink_window_end": 2040,
      "notes": "…",
      "latest_rating": 4,
      "created_at": "2026-01-15T10:00:00Z",
      "updated_at": "2026-01-15T10:00:00Z"
    }
  ]
}
```

---

### POST /api/wines

Creates a new wine record.

**Request Body:**
```json
{
  "name": "string (R)",
  "producer": "string (R)",
  "vintage_year": 2015,
  "wine_type": "Red | White | Rosé | Sparkling | Dessert | Fortified",
  "grape_varieties": "string (O)",
  "country": "string (O)",
  "region": "string (O)",
  "bottle_size_ml": 750,
  "quantity": 3,
  "storage_location_id": "uuid (R)",
  "purchase_date": "YYYY-MM-DD (O)",
  "purchase_source": "string (O)",
  "purchase_price": 125.00,
  "drink_window_start": 2025,
  "drink_window_end": 2040,
  "notes": "string (O)"
}
```

**Response 201:** Full wine object (same shape as GET item below).  
**Response 422:** `{ "errors": { "field_name": "error message", … } }`

---

### GET /api/wines/[id]

Returns a single wine with its tasting notes and bottle events.

**Response 200:**
```json
{
  "wine": { "…all wine fields…" },
  "tasting_notes": [ { "…note fields…" } ],
  "bottle_events": [ { "…event fields…" } ]
}
```

**Response 404:** `{ "error": { "code": "WINE_NOT_FOUND", "message": "Wine not found" } }`

---

### PUT /api/wines/[id]

Updates a wine record. Accepts the same body as POST.

**Response 200:** Updated wine object.  
**Response 404:** Wine not found.  
**Response 422:** Validation errors.

---

### DELETE /api/wines/[id]

Deletes a wine and cascades to bottle_events and tasting_notes.

**Response 200:** `{ "deleted_id": "uuid" }`  
**Response 404:** Wine not found.

---

## §Bottle Events

### POST /api/wines/[id]/bottle-events

Records a bottle removal event and decrements quantity atomically.

**Request Body:**
```json
{
  "event_type": "consumed | gifted | opened",
  "note": "string (O)",
  "occurred_at": "ISO 8601 datetime (O)"
}
```

**Response 201:**
```json
{
  "quantity": 2,
  "event": {
    "id": "uuid",
    "wine_id": "uuid",
    "event_type": "consumed",
    "note": "Great with lamb.",
    "occurred_at": "2026-06-12T19:30:00Z",
    "created_at": "2026-06-12T19:30:00Z"
  }
}
```

**Response 404:** Wine not found.  
**Response 409:** `{ "error": { "code": "QUANTITY_ZERO", "message": "Cannot decrement: quantity is already 0" } }`  
**Response 422:** Validation errors.

---

### PATCH /api/wines/[id]/quantity

Increments quantity by 1 (no event recorded).

**Request Body:**
```json
{ "action": "increment" }
```

**Response 200:** `{ "quantity": 4 }`  
**Response 404:** Wine not found.

---

### GET /api/wines/[id]/bottle-events

Returns all bottle events for a wine in reverse-chronological order.

**Response 200:**
```json
{
  "events": [
    {
      "id": "uuid",
      "wine_id": "uuid",
      "event_type": "consumed",
      "note": "Opened for dinner.",
      "occurred_at": "2026-06-12T19:30:00Z",
      "created_at": "2026-06-12T19:30:00Z"
    }
  ]
}
```

---

## §Tasting Notes

### POST /api/wines/[id]/tasting-notes

Creates a new tasting note for a wine.

**Request Body:**
```json
{
  "date_tasted": "YYYY-MM-DD (R)",
  "appearance": "string (O)",
  "aroma": "string (O)",
  "flavor": "string (O)",
  "finish": "string (O)",
  "rating": 4,
  "would_buy_again": "yes | no | maybe (O)",
  "occasion": "string (O)",
  "guest_feedback": "string (O)"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "wine_id": "uuid",
  "date_tasted": "2026-06-12",
  "appearance": "Deep ruby.",
  "aroma": "Dark cherry, cedar.",
  "flavor": "Full-bodied, velvety tannins.",
  "finish": "Long, spiced finish.",
  "rating": 4,
  "would_buy_again": "yes",
  "occasion": "Anniversary dinner",
  "guest_feedback": "Everyone loved it.",
  "created_at": "2026-06-12T20:00:00Z"
}
```

**Response 404:** Wine not found.  
**Response 422:** Validation errors.

---

### GET /api/wines/[id]/tasting-notes

Returns all tasting notes for a wine in reverse-chronological order by `date_tasted`.

**Response 200:**
```json
{ "notes": [ { "…note fields…" } ] }
```

---

## §Locations

### GET /api/locations

Returns all storage locations with wine counts.

**Response 200:**
```json
{
  "locations": [
    {
      "id": "uuid",
      "name": "Basement Rack A",
      "wine_count": 12,
      "created_at": "2026-01-01T00:00:00Z",
      "updated_at": "2026-01-01T00:00:00Z"
    }
  ]
}
```

---

### POST /api/locations

Creates a new storage location.

**Request Body:**
```json
{ "name": "string (R)" }
```

**Response 201:**
```json
{ "id": "uuid", "name": "Kitchen Fridge", "wine_count": 0, "created_at": "…" }
```

**Response 409:** Duplicate name.  
**Response 422:** Validation errors.

---

### PUT /api/locations/[id]

Renames a storage location.

**Request Body:**
```json
{ "name": "string (R)" }
```

**Response 200:** `{ "id": "uuid", "name": "New Name", "updated_at": "…" }`  
**Response 404:** Location not found.  
**Response 409:** Duplicate name.

---

### DELETE /api/locations/[id]

Deletes a location and nullifies `storage_location_id` on affected wines.

**Response 200:** `{ "deleted_id": "uuid", "affected_wines": 3 }`  
**Response 404:** Location not found.

---

## §Settings

### GET /api/settings

Returns all app settings.

**Response 200:**
```json
{
  "settings": {
    "rating_system": "5star"
  }
}
```

---

### PUT /api/settings/rating-system

Updates the rating scale preference.

**Request Body:**
```json
{ "value": "5star | 100pt" }
```

**Response 200:** `{ "key": "rating_system", "value": "5star" }`  
**Response 422:** Invalid value.

---

## §Dashboard

### GET /api/dashboard

Returns aggregated dashboard statistics. Primarily used for testing; the dashboard page uses server-side data fetching directly.

**Response 200:**
```json
{
  "stats": {
    "totalBottles": 147,
    "uniqueWines": 62,
    "drinkNowCount": 14,
    "approachingPeakCount": 8,
    "locationUnknownCount": 0
  },
  "drinkNowShelf": [ { "…wine card fields…" } ],
  "byType": [ { "type": "Red", "count": 89 } ],
  "byRegion": [ { "region": "Bordeaux", "count": 34 } ],
  "byDecade": [ { "decade": "2010s", "count": 55 } ],
  "recentlyAdded": [ { "…wine card fields…" } ],
  "recentlyConsumed": [
    { "wine_name": "Château Pétrus 2010", "occurred_at": "2026-06-10T20:00:00Z" }
  ],
  "highestRated": [ { "…wine card fields with latest_rating…" } ]
}
```

---
