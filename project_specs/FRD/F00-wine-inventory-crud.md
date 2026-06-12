---

## F00: Wine Inventory CRUD

**Priority:** P0 — Critical; MVP blocker  
**Routes:** `/wines/new`, `/wines/[id]`, `/wines/[id]/edit`, `/cellar`  
**PRD Reference:** §5 F0

---

### Description

Wine Inventory CRUD is the foundational feature of SimpleWineApp. It provides the complete lifecycle for managing individual wine records: create, read, update, and delete. Each record captures the full structured metadata a collector needs to describe, locate, and evaluate a bottle. All write operations are performed via Next.js Server Actions or API routes; reads use Server Components with direct database queries. Required fields are validated both client-side (inline error messages) and server-side before any database write is committed.

---

### Terminology

- **Wine Record:** A row in the `wines` table uniquely identified by a UUID `id`.
- **Producer:** The winery or négociant that made the wine.
- **Vintage:** The harvest year of the grapes used in the wine.
- **Bottle Size:** A standard container volume (375 ml through 6 L).
- **Inline Error:** A validation message displayed adjacent to the offending field, not in a toast.

---

### Sub-features

- **F00-A:** Add Wine — form at `/wines/new`
- **F00-B:** View Wine Detail — read-only page at `/wines/[id]`
- **F00-C:** Edit Wine — form at `/wines/[id]/edit`
- **F00-D:** Delete Wine — confirmation dialog triggered from `/wines/[id]`
- **F00-E:** Collection List — paginated/scrollable list at `/cellar`

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F0-FR-01 | The system SHALL provide an "Add Wine" form at `/wines/new` with all fields listed in §Inputs. |
| F0-FR-02 | The system SHALL validate all required fields before submitting to the server; invalid submissions SHALL display inline error messages without a page reload. |
| F0-FR-03 | On successful creation, the system SHALL redirect the user to `/wines/[new_id]`. |
| F0-FR-04 | The system SHALL provide an "Edit Wine" form at `/wines/[id]/edit` pre-populated with existing values. |
| F0-FR-05 | On successful edit, the system SHALL redirect the user to `/wines/[id]`. |
| F0-FR-06 | The system SHALL provide a "Delete Wine" action accessible from `/wines/[id]` behind a confirmation dialog ("Are you sure? This cannot be undone."). |
| F0-FR-07 | On confirmation, the wine record, all its bottle events, and all its tasting notes SHALL be deleted (cascade). |
| F0-FR-08 | The collection list at `/cellar` SHALL display all wines as cards with: name, producer, vintage, type, quantity, readiness badge (F5), and latest rating (F4). |
| F0-FR-09 | The vintage year MUST be an integer in the range [1900, current year + 1] inclusive. |
| F0-FR-10 | Bottle size MUST be one of the enumerated values; free-text entry is not permitted. |
| F0-FR-11 | Storage location is required on create and edit; the dropdown MUST be populated from the `storage_locations` table. |
| F0-FR-12 | Quantity MUST be a non-negative integer (≥ 0). |
| F0-FR-13 | The system SHALL never allow quantity to go below 0 via the edit form. |
| F0-FR-14 | All database writes MUST use parameterized queries to prevent SQL injection. |
| F0-FR-15 | The wine detail page `/wines/[id]` SHALL display all wine fields plus all tasting notes (F4) and all bottle events (F1) in reverse-chronological order. |

---

### Process

#### Add Wine (F00-A)
1. User navigates to `/wines/new`.
2. Server Component renders the form with a populated location dropdown (queried from `storage_locations`).
3. User fills in fields; client-side validation runs on blur and on submit.
4. On submit, a Server Action or `POST /api/wines` is invoked with the form payload.
5. Server validates all fields (required, types, ranges).
6. If validation fails → return field-level errors; form stays on page with inline messages.
7. If validation passes → `INSERT` into `wines` table.
8. On success → redirect `303` to `/wines/[new_id]`.

#### Edit Wine (F00-C)
1. User navigates to `/wines/[id]/edit`.
2. Server Component fetches the existing wine record and renders the form pre-populated.
3. User modifies fields; same client-side validation as add.
4. On submit, `PUT /api/wines/[id]` (or Server Action) is invoked.
5. Server validates; on success → `UPDATE wines WHERE id = $1`.
6. Redirect `303` to `/wines/[id]`.

#### Delete Wine (F00-D)
1. User clicks "Delete Wine" button on `/wines/[id]`.
2. A confirmation dialog renders: "Are you sure you want to delete this wine? All tasting notes and bottle events will also be deleted. This cannot be undone."
3. User confirms → `DELETE /api/wines/[id]`.
4. Server deletes wine (cascade to `bottle_events` and `tasting_notes`).
5. Redirect `303` to `/cellar`.
6. If user cancels → dialog closes; no action taken.

---

### Inputs

| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `name` | string | (R) | 1–255 characters |
| `producer` | string | (R) | 1–255 characters |
| `vintage_year` | integer | (R) | 1900 ≤ value ≤ current year + 1 |
| `wine_type` | enum | (R) | One of: Red, White, Rosé, Sparkling, Dessert, Fortified |
| `grape_varieties` | string | (O) | Free text, up to 500 characters |
| `country` | string | (O) | Up to 100 characters |
| `region` | string | (O) | Up to 100 characters |
| `bottle_size_ml` | enum | (R) | One of: 375, 750, 1000, 1500, 3000, 6000 |
| `quantity` | integer | (R) | 0 ≤ value ≤ 9999 |
| `storage_location_id` | UUID | (R) | Must reference a valid row in `storage_locations` |
| `purchase_date` | date | (O) | ISO 8601 date string (YYYY-MM-DD) |
| `purchase_source` | string | (O) | Up to 255 characters |
| `purchase_price` | numeric | (O) | ≥ 0; up to 2 decimal places |
| `drink_window_start` | integer | (O) | 1900 ≤ value ≤ 2200; if set, must be ≤ `drink_window_end` |
| `drink_window_end` | integer | (O) | 1900 ≤ value ≤ 2200; if set, must be ≥ `drink_window_start` |
| `notes` | string | (O) | Free text, up to 5000 characters |

---

### Outputs

- **Success (Create):** HTTP 303 redirect to `/wines/[new_id]`
- **Success (Update):** HTTP 303 redirect to `/wines/[id]`
- **Success (Delete):** HTTP 303 redirect to `/cellar`
- **Validation failure:** HTTP 422 with JSON body `{ "errors": { "field": "message", … } }`
- **Wine Detail page:** Rendered HTML with all fields, readiness badge, tasting notes list, bottle event log
- **Collection list:** Rendered HTML with wine cards, total count

---

### Validation Rules

- `name`: required; trim whitespace; reject empty string after trim
- `producer`: required; trim whitespace; reject empty string after trim
- `vintage_year`: required; integer; 1900 ≤ value ≤ `new Date().getFullYear() + 1`
- `wine_type`: required; must be one of the six enum values (case-insensitive server-side)
- `bottle_size_ml`: required; must be one of [375, 750, 1000, 1500, 3000, 6000]
- `quantity`: required; must be an integer ≥ 0; reject decimals
- `storage_location_id`: required; must be a valid UUID that exists in `storage_locations`
- `drink_window_start` & `drink_window_end`: optional, but if either is provided, both must be valid integers in [1900, 2200]; start must be ≤ end
- `purchase_price`: if provided, must be a non-negative number with at most 2 decimal digits
- `purchase_date`: if provided, must be a valid ISO 8601 date; cannot be a future date more than 1 year ahead

---

### Error States

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| Required field missing | 422 | VALIDATION_ERROR | "[Field] is required" |
| Vintage out of range | 422 | VINTAGE_OUT_OF_RANGE | "Vintage must be between 1900 and [current+1]" |
| Invalid bottle size | 422 | INVALID_BOTTLE_SIZE | "Bottle size must be one of the standard sizes" |
| Quantity negative | 422 | QUANTITY_NEGATIVE | "Quantity cannot be less than 0" |
| Invalid location ID | 422 | INVALID_LOCATION | "Storage location does not exist" |
| Drink window invalid (start > end) | 422 | INVALID_DRINK_WINDOW | "Drinking window start must be before or equal to end" |
| Wine not found (GET/PUT/DELETE) | 404 | WINE_NOT_FOUND | "Wine not found" |
| Database error | 500 | DB_ERROR | "A database error occurred. Please try again." |

---

### API Surface (this feature)

See `Y1-api.md` §Wines for full request/response schemas.

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/wines` | List all wines (for client-side use) |
| `POST` | `/api/wines` | Create a new wine |
| `GET` | `/api/wines/[id]` | Fetch a single wine record |
| `PUT` | `/api/wines/[id]` | Update a wine record |
| `DELETE` | `/api/wines/[id]` | Delete a wine record (cascade) |

---

### Schema Surface (this feature)

Uses table `wines` — see `Y0-schema.md` §wines.  
Foreign key to `storage_locations.id` (nullable; NULL = Location Unknown).  
Cascade delete to `bottle_events` and `tasting_notes`.

---
