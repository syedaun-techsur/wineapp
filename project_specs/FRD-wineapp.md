# FRD: SimpleWineApp (wineapp)

**Version:** 1.0  
**Project Acronym:** wineapp  
**Date:** 2026-06-12  
**Status:** Draft  
**Derived from:** PRD-wineapp.md v1.0  

---

## Scope

This Functional Requirements Document specifies the exact behavior, inputs, outputs, validation rules, API contracts, database schema, and error handling for all features of SimpleWineApp. It is the authoritative reference for implementation. The app is a single-user, mobile-first wine collection manager built on Next.js 14 (App Router), PostgreSQL 16, and deployed via Docker Compose. There is no authentication layer.

---

## How to Read This Document

- **FR-IDs** follow the pattern `F{feature_num}-FR-{seq}` (e.g., `F0-FR-01`). They are unique across the document.
- **Feature chunks** are numbered `F00`–`F06` matching PRD feature IDs F0–F6.
- **Cross-feature chunks** (`Y0`–`Y3`) hold consolidated schema, API, errors, and integrations.
- Per-feature API and schema sections summarize; full specs live in `Y1-api.md` and `Y0-schema.md`.
- HTTP status codes follow RFC 9110.
- All request/response bodies are JSON unless stated otherwise.
- SQL DDL uses PostgreSQL 16 syntax.

---

## Conventions

| Symbol | Meaning |
|--------|---------|
| `(R)` | Required field / parameter |
| `(O)` | Optional field / parameter |
| `→` | Leads to / triggers |
| `§` | Section reference |
| `[id]` | Dynamic route segment (Next.js) |

---

## Application Routes

| Route | Page | Features |
|-------|------|---------|
| `/` | Collection Dashboard | F6 |
| `/cellar` | Collection / Cellar List | F0, F3, F5 |
| `/wines/new` | Add Wine Form | F0, F2 |
| `/wines/[id]` | Wine Detail | F0, F1, F4, F5 |
| `/wines/[id]/edit` | Edit Wine Form | F0, F2, F5 |
| `/wines/[id]/tasting-notes/new` | Add Tasting Note Form | F4 |
| `/locations` | Storage Locations Management | F2 |

---

## Table of Contents

1. [F00: Wine Inventory CRUD](./F00-wine-inventory-crud.md)
2. [F01: Quantity & Bottle Status](./F01-quantity-bottle-status.md)
3. [F02: Storage Locations](./F02-storage-locations.md)
4. [F03: Search & Filter](./F03-search-filter.md)
5. [F04: Tasting Notes & Ratings](./F04-tasting-notes-ratings.md)
6. [F05: Drinking Window](./F05-drinking-window.md)
7. [F06: Collection Dashboard](./F06-collection-dashboard.md)
8. [Y0: Database Schema (DDL)](./Y0-schema.md)
9. [Y1: API Endpoint Catalog](./Y1-api.md)
10. [Y2: Cross-Feature Error Catalog](./Y2-errors.md)
11. [Y3: Integration Points](./Y3-integrations.md)

---

## Shared Terminology

| Term | Definition |
|------|-----------|
| **Wine Record** | A single database row in the `wines` table representing one wine SKU in the cellar |
| **Bottle Event** | An immutable log entry recording a bottle leaving the cellar (Consumed, Gifted, Opened/Decanting) |
| **Tasting Note** | A structured evaluation record linked to a wine, covering appearance, aroma, flavor, finish, and a rating |
| **Storage Location** | A named physical place where bottles are stored (e.g., "Basement Rack A") |
| **Drinking Window** | The user-supplied year range (start_year–end_year) during which a wine is considered at peak readiness |
| **Readiness Badge** | A computed UI label derived from the drinking window vs. the current year |
| **Cellar Empty** | State where a wine's quantity = 0; record is retained for history |
| **Location Unknown** | State where a wine's `storage_location_id` is NULL due to its location being deleted |
| **Rating Scale** | Either "5star" (1–5 stars) or "100pt" (1–100 points); configured once in `app_settings` |
| **Server Action** | A Next.js 14 App Router server-side async function invokable from a Client Component form |
| **Server Component** | A Next.js 14 React component that renders on the server with direct DB access |
| **API Route** | A Next.js App Router handler under `app/api/` responding to HTTP requests |

---

## Critical Technical Constraints (Enforced Throughout FRD)

1. **Config file:** `next.config.mjs` ONLY — never `next.config.ts` (Next 14 hard-errors)
2. **No authentication:** No login page, no session management, no auth middleware
3. **No frame-blocking headers:** `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors` MUST NOT be emitted
4. **Database:** PostgreSQL 16; `DATABASE_URL` host MUST be `db` (Docker Compose service name)
5. **Migrations:** SQL files in `db/` or `lib/migrations/`; auto-run via `npm run migrate` on container start
6. **Quantity guard:** Quantity never goes below 0; enforced both client-side (disabled button) and server-side
7. **Location deletion:** Non-destructive — sets `storage_location_id = NULL` on affected wines
8. **Vintage constraint:** 1900 ≤ vintage ≤ current year + 1

---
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
- `vintage_year`: required; integer; **application validation rule: 1900 ≤ value ≤ `new Date().getFullYear() + 1`** (the DB column carries a wider `<= 2200` CHECK constraint as a hard data-sanity cap, but the UI and server-side app validation MUST enforce the current-year+1 upper bound)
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
---

## F01: Quantity & Bottle Status

**Priority:** P0 — Critical; MVP blocker  
**Routes:** `/wines/[id]`  
**PRD Reference:** §5 F1

---

### Description

Quantity & Bottle Status tracks how many bottles of each wine remain in the cellar and maintains an immutable audit log each time a bottle leaves. Every removal must be tagged with an event type (Consumed, Gifted, or Opened/Decanting) and an optional note. When a wine's quantity reaches zero it enters a "Cellar Empty" state — the record is retained for history but the wine is excluded from active inventory counts. The event log feeds the dashboard's "Recently Consumed" section and preserves the tasting context needed to correlate drinking experiences with tasting notes.

---

### Terminology

- **Bottle Event:** An immutable log entry recording one or more bottles leaving the cellar.
- **Event Type:** The reason a bottle was removed: Consumed, Gifted, or Opened/Decanting.
- **Cellar Empty:** The state of a wine whose `quantity = 0`; shown with a badge but not deleted.
- **Quantity Guard:** Server-side check that rejects any operation that would cause `quantity < 0`.

---

### Sub-features

- **F01-A:** Increment quantity on wine detail page
- **F01-B:** Decrement quantity with event recording on wine detail page
- **F01-C:** Per-wine bottle event log (read)
- **F01-D:** "Cellar Empty" badge display
- **F01-E:** Post-consume/gift prompt to create tasting note (links to F4)

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F1-FR-01 | The wine detail page SHALL display increment (+) and decrement (−) quantity controls. |
| F1-FR-02 | The decrement (−) button SHALL be disabled when `quantity = 0`. |
| F1-FR-03 | Clicking increment SHALL increase `quantity` by 1 and record no bottle event. |
| F1-FR-04 | Clicking decrement SHALL open a modal prompting the user to select an event type (Consumed / Gifted / Opened/Decanting) and enter an optional note before confirming. |
| F1-FR-05 | On confirmation of a decrement, the system SHALL atomically: decrease `quantity` by 1 AND insert a row into `bottle_events`. |
| F1-FR-06 | The server SHALL reject any decrement request that would result in `quantity < 0`, even if the client button is disabled. |
| F1-FR-07 | When `quantity = 0`, the wine detail page SHALL display a "Cellar Empty" badge. |
| F1-FR-08 | The wine SHALL remain in the database and fully accessible when `quantity = 0`. |
| F1-FR-09 | Bottle event log entries SHALL be append-only; no edit or delete operations are permitted. |
| F1-FR-10 | After recording a Consumed or Gifted event, the system SHALL display a prompt: "Would you like to add a tasting note?" with "Add Note" and "Skip" buttons. |
| F1-FR-11 | "Add Note" SHALL navigate to `/wines/[id]/tasting-notes/new`; "Skip" SHALL dismiss the prompt. |
| F1-FR-12 | The per-wine bottle event log on `/wines/[id]` SHALL list all events in reverse-chronological order showing: event type, date, and note (if any). |
| F1-FR-13 | Wine cards in the collection list MAY show quantity inline; they SHALL show the "Cellar Empty" badge when quantity = 0. |

---

### Process

#### Increment Quantity (F01-A)
1. User clicks (+) on wine detail page.
2. Client calls `PATCH /api/wines/[id]/quantity` with `{ "action": "increment" }`.
3. Server: `UPDATE wines SET quantity = quantity + 1 WHERE id = $1 RETURNING quantity`.
4. Server returns `{ "quantity": <new_value> }`.
5. Client updates displayed quantity without full page reload.

#### Decrement Quantity with Event (F01-B)
1. User clicks (−) on wine detail page (button is enabled only when `quantity > 0`).
2. A modal dialog opens with:
   - Event type selector: Consumed / Gifted / Opened/Decanting (required)
   - Note textarea (optional, max 1000 characters)
   - "Confirm" and "Cancel" buttons
3. User selects event type and optionally adds a note; clicks "Confirm".
4. Client calls `POST /api/wines/[id]/bottle-events` with `{ "event_type": "…", "note": "…" }`.
5. Server (in a single transaction):
   a. Checks `quantity > 0`; if not, returns 409 QUANTITY_ZERO.
   b. `UPDATE wines SET quantity = quantity - 1 WHERE id = $1`.
   c. `INSERT INTO bottle_events (wine_id, event_type, note, occurred_at) VALUES (…)`.
   d. Commits transaction.
6. Server returns `{ "quantity": <new_value>, "event": { … } }`.
7. Client closes modal; updates quantity display and prepends event to log.
8. If event type is Consumed or Gifted → display tasting note prompt (F01-E).

#### Post-event Tasting Note Prompt (F01-E)
1. After Consumed or Gifted event is recorded, modal closes and a non-blocking banner appears:
   - "Would you like to add a tasting note?" — [Add Note] [Skip]
2. "Add Note" → navigate to `/wines/[id]/tasting-notes/new`.
3. "Skip" → dismiss banner; no further action.

---

### Inputs

**Increment:**
| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `action` | string | (R) | Must be `"increment"` |

**Decrement / Bottle Event:**
| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `event_type` | enum | (R) | One of: `consumed`, `gifted`, `opened` |
| `note` | string | (O) | Up to 1000 characters |
| `occurred_at` | ISO datetime | (O) | Defaults to server `NOW()` if omitted |

---

### Outputs

- **Increment success:** `HTTP 200` `{ "quantity": <integer> }`
- **Decrement/event success:** `HTTP 201` `{ "quantity": <integer>, "event": { "id": "uuid", "event_type": "…", "note": "…", "occurred_at": "…" } }`
- **Event log (GET):** `HTTP 200` `{ "events": [ { "id", "event_type", "note", "occurred_at" }, … ] }`

---

### Validation Rules

- `event_type`: required; must be one of `consumed`, `gifted`, `opened` (case-insensitive)
- `note`: optional; max 1000 characters; trim whitespace
- `occurred_at`: optional; if provided must be a valid ISO 8601 datetime string; cannot be in the future
- Quantity guard: server MUST verify `quantity > 0` before executing decrement; return `409` if already zero
- Increment has no upper bound (max 9999 as a reasonable UI soft cap but not enforced server-side beyond integer overflow)

---

### Error States

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| Wine not found | 404 | WINE_NOT_FOUND | "Wine not found" |
| Quantity already zero (decrement) | 409 | QUANTITY_ZERO | "Cannot decrement: quantity is already 0" |
| Invalid event type | 422 | INVALID_EVENT_TYPE | "Event type must be one of: consumed, gifted, opened" |
| Note too long | 422 | NOTE_TOO_LONG | "Note must be 1000 characters or fewer" |
| occurred_at in the future | 422 | INVALID_DATE | "Event date cannot be in the future" |
| Database / transaction error | 500 | DB_ERROR | "A database error occurred. Please try again." |

---

### API Surface (this feature)

See `Y1-api.md` §Bottle Events for full request/response schemas.

| Method | Path | Action |
|--------|------|--------|
| `PATCH` | `/api/wines/[id]/quantity` | Increment quantity |
| `POST` | `/api/wines/[id]/bottle-events` | Record a bottle removal event (decrements quantity) |
| `GET` | `/api/wines/[id]/bottle-events` | Fetch event log for a wine |

---

### Schema Surface (this feature)

Uses tables `wines` (quantity column) and `bottle_events` — see `Y0-schema.md` §wines and §bottle_events.  
Decrement and event insert MUST be wrapped in a single database transaction.

---
---

## F02: Storage Locations

**Priority:** P0 — Critical; MVP blocker  
**Routes:** `/locations`, `/wines/new`, `/wines/[id]/edit`  
**PRD Reference:** §5 F2

---

### Description

Storage Locations lets the user define named places where bottles are physically stored (e.g., "Basement Rack A", "Kitchen Fridge", "Off-site Storage") and assign every wine to exactly one location. Locations can be created, renamed, or deleted at any time. Deletion is non-destructive: affected wines have their `storage_location_id` set to `NULL` and are visually flagged as "Location Unknown" throughout the UI so the user can reassign them. A dashboard warning banner appears whenever any wines are in the Location Unknown state.

---

### Terminology

- **Named Location:** A user-defined string label stored in `storage_locations`.
- **Location Unknown:** The state of a wine whose `storage_location_id` is NULL.
- **Inline Rename:** Editing a location's name directly in the locations list without navigating away.

---

### Sub-features

- **F02-A:** Create a new storage location
- **F02-B:** Rename an existing location (inline)
- **F02-C:** Delete a location (non-destructive)
- **F02-D:** Location dropdown on wine add/edit forms
- **F02-E:** "Location Unknown" flag display on wine cards and detail pages

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F2-FR-01 | The system SHALL provide a Storage Locations management page at `/locations`. |
| F2-FR-02 | The locations page SHALL list all locations with their name and the count of wines assigned to each. |
| F2-FR-03 | The system SHALL allow creation of a new location with a unique, non-empty name (1–100 characters). |
| F2-FR-04 | The system SHALL allow inline renaming of any existing location. |
| F2-FR-05 | Location names MUST be unique (case-insensitive comparison); duplicate names SHALL be rejected with an inline error. |
| F2-FR-06 | The system SHALL allow deletion of any location regardless of whether wines are assigned to it. |
| F2-FR-07 | On location deletion, the system SHALL set `storage_location_id = NULL` on all wines that referenced that location (in a single transaction). |
| F2-FR-08 | Deleted locations SHALL be permanently removed from the `storage_locations` table. |
| F2-FR-09 | Wines with `storage_location_id = NULL` SHALL display a "Location Unknown" badge on wine cards and the wine detail page. |
| F2-FR-10 | The dashboard (F6) SHALL display a warning banner when any wines have `storage_location_id = NULL`, with a link to `/locations`. |
| F2-FR-11 | The wine add (`/wines/new`) and edit (`/wines/[id]/edit`) forms SHALL include a required dropdown populated with all current storage locations. |
| F2-FR-12 | If a wine being edited currently has `storage_location_id = NULL`, the dropdown SHALL show "Location Unknown" as the selected option and require the user to select a valid location before saving. |
| F2-FR-13 | An empty locations list state on `/locations` SHALL display an onboarding message prompting the user to create their first location. |

---

### Process

#### Create Location (F02-A)
1. User navigates to `/locations`.
2. User clicks "Add Location" and enters a name in an inline input or form.
3. Client validates: non-empty, ≤ 100 characters.
4. Client calls `POST /api/locations` with `{ "name": "…" }`.
5. Server validates uniqueness (case-insensitive) against existing locations.
6. If duplicate → return `409` with `DUPLICATE_LOCATION_NAME`.
7. If valid → `INSERT INTO storage_locations (name) VALUES ($1) RETURNING *`.
8. Server returns `201` with the new location object.
9. Client appends the new location to the list.

#### Rename Location (F02-B)
1. User clicks the edit/rename icon next to a location name on `/locations`.
2. Location name becomes an editable inline text input pre-filled with current name.
3. User edits and confirms (Enter key or "Save" button).
4. Client calls `PUT /api/locations/[id]` with `{ "name": "…" }`.
5. Server validates uniqueness (excluding the current location's own name).
6. On success → `UPDATE storage_locations SET name = $1 WHERE id = $2`.
7. Server returns `200` with updated location; client updates the name in the list.

#### Delete Location (F02-C)
1. User clicks "Delete" next to a location on `/locations`.
2. Confirmation dialog: "Delete '[location name]'? Wines assigned to this location will be marked as Location Unknown."
3. User confirms → `DELETE /api/locations/[id]`.
4. Server (in a single transaction):
   a. `UPDATE wines SET storage_location_id = NULL WHERE storage_location_id = $1`.
   b. `DELETE FROM storage_locations WHERE id = $1`.
5. Server returns `200` with count of affected wines: `{ "affected_wines": <n> }`.
6. Client removes location from list; if `affected_wines > 0`, shows a banner: "N wines are now marked Location Unknown."

---

### Inputs

**Create / Rename:**
| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `name` | string | (R) | 1–100 characters; must be unique (case-insensitive) |

**Delete:**
| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `id` | UUID (path param) | (R) | Must exist in `storage_locations` |

---

### Outputs

- **Create success:** `HTTP 201` `{ "id": "uuid", "name": "…", "wine_count": 0, "created_at": "…" }`
- **Rename success:** `HTTP 200` `{ "id": "uuid", "name": "…", "updated_at": "…" }`
- **Delete success:** `HTTP 200` `{ "deleted_id": "uuid", "affected_wines": <n> }`
- **List:** `HTTP 200` `{ "locations": [ { "id", "name", "wine_count", "created_at" }, … ] }`

---

### Validation Rules

- `name`: required; trim whitespace; reject empty after trim; max 100 characters
- `name` uniqueness: case-insensitive; server normalizes to `LOWER(TRIM(name))` for comparison
- Location ID (path param): must be a valid UUID; must exist in `storage_locations`
- A location MAY have zero wines assigned; it can still be deleted
- No minimum wine-count requirement to delete a location

---

### Error States

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| Name is empty | 422 | VALIDATION_ERROR | "Location name is required" |
| Name too long | 422 | NAME_TOO_LONG | "Location name must be 100 characters or fewer" |
| Duplicate name | 409 | DUPLICATE_LOCATION_NAME | "A location with that name already exists" |
| Location not found | 404 | LOCATION_NOT_FOUND | "Storage location not found" |
| Database error | 500 | DB_ERROR | "A database error occurred. Please try again." |

---

### API Surface (this feature)

See `Y1-api.md` §Locations for full request/response schemas.

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/locations` | List all storage locations with wine counts |
| `POST` | `/api/locations` | Create a new storage location |
| `PUT` | `/api/locations/[id]` | Rename a storage location |
| `DELETE` | `/api/locations/[id]` | Delete a location; null-out affected wines |

---

### Schema Surface (this feature)

Uses tables `storage_locations` and `wines` (foreign key `storage_location_id`) — see `Y0-schema.md` §storage_locations.  
Delete operation MUST run `UPDATE wines` and `DELETE FROM storage_locations` in a single transaction.

---
---

## F03: Search & Filter

**Priority:** P1 — High; must ship in MVP  
**Routes:** `/cellar`  
**PRD Reference:** §5 F3

---

### Description

Search & Filter lets the user narrow the wine collection list entirely on the client side without any server round-trips. As the user types in the search box or toggles filter controls, results update immediately. Active filters are shown as dismissible chip badges. The complete filter and sort state is persisted to `sessionStorage` so navigating away and returning to `/cellar` restores the exact same filtered view within the same browser session.

---

### Terminology

- **Filter Chip:** A small badge above the results list showing an active filter value with an × dismiss button.
- **Debounce:** A 200–300 ms delay before executing search after the user stops typing.
- **sessionStorage:** Browser `sessionStorage` API; data is cleared when the browser tab is closed.
- **Result Count:** The label "Showing N of M wines" displayed above the results list.

---

### Sub-features

- **F03-A:** Full-text search input with debounce
- **F03-B:** Multi-dimension filter panel
- **F03-C:** Active filter chip display with individual dismiss
- **F03-D:** "Clear all filters" action
- **F03-E:** Sort controls
- **F03-F:** Filter + sort state persistence via `sessionStorage`
- **F03-G:** Result count display

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F3-FR-01 | The collection list at `/cellar` SHALL load ALL wine data from the server once on page load; all subsequent filtering and sorting SHALL occur client-side with no additional API calls. |
| F3-FR-02 | The search input SHALL match against: `name`, `producer`, `grape_varieties`, and `notes` fields (case-insensitive substring match). |
| F3-FR-03 | Search results SHALL update after a debounce of 200–300 ms following the last keystroke. |
| F3-FR-04 | Filter dimensions SHALL include: wine type, producer, country, region, vintage year, grape variety, storage location, readiness status (F5), and rating (F4). |
| F3-FR-05 | Multiple values within a single filter dimension SHALL be combined with OR logic (e.g., type = Red OR White). |
| F3-FR-06 | Different filter dimensions SHALL be combined with AND logic (e.g., type = Red AND country = France). |
| F3-FR-07 | Active filters SHALL be displayed as dismissible chip badges above the results. |
| F3-FR-08 | A "Clear all filters" button SHALL reset all filters and the search input to their default (unfiltered) state. |
| F3-FR-09 | Sort options SHALL include: Newest added, Oldest added, Vintage ascending, Vintage descending, Producer A–Z, Rating high–low, Drinking window readiness (Drink Now first). |
| F3-FR-10 | The result count label SHALL update reactively: "Showing N of M wines". |
| F3-FR-11 | The filter state (active filters, search query, sort order) SHALL be serialized to `sessionStorage` on every change and read on `/cellar` mount. |
| F3-FR-12 | An empty-results state SHALL display: "No wines match your filters." with a "Clear all filters" button. |
| F3-FR-13 | Readiness filter SHALL use the same badge logic as F5 (calculated client-side against current date). |
| F3-FR-14 | The vintage year filter SHALL support both exact year and decade selection (e.g., "1990s" = 1990–1999). |

---

### Process

#### Initial Load
1. Server Component at `/cellar` fetches all wines (with location name, latest rating, and readiness status pre-computed server-side or computable client-side).
2. Wine data is serialized into the rendered page as a JSON data island or passed as a Server Component prop to the Client Component list.
3. On mount, the Client Component reads `sessionStorage` for any saved filter/sort state and applies it immediately before first render.

#### Filter / Search (Client-side)
1. User interacts with search input or filter controls.
2. State update triggers re-render; filter logic runs synchronously:
   a. Apply search query (substring match on name, producer, grape_varieties, notes).
   b. Apply each active filter dimension with OR within dimension, AND across dimensions.
   c. Apply sort order.
3. Update displayed wine list and result count.
4. Persist updated state to `sessionStorage`.

#### Filter Chip Dismiss
1. User clicks × on a filter chip.
2. That filter value is removed from state.
3. List updates reactively; `sessionStorage` updated.

---

### Inputs (Client State)

| State Key | Type | Default |
|-----------|------|---------|
| `searchQuery` | string | `""` |
| `filterTypes` | string[] | `[]` |
| `filterProducers` | string[] | `[]` |
| `filterCountries` | string[] | `[]` |
| `filterRegions` | string[] | `[]` |
| `filterVintages` | (number \| string)[] | `[]` |
| `filterGrapes` | string[] | `[]` |
| `filterLocations` | string[] | `[]` |
| `filterReadiness` | string[] | `[]` |
| `filterRatingMin` | number \| null | `null` |
| `sortBy` | enum | `"newest_added"` |

---

### Outputs

- **Filtered wine list:** Client-rendered subset of wines matching active filters, in sort order
- **Result count:** "Showing N of M wines"
- **Active filter chips:** One chip per active filter value
- **Empty state:** "No wines match your filters." message when N = 0

---

### Validation Rules

- No server-side validation required (all filtering is client-side)
- `sessionStorage` state: parsed defensively; if malformed JSON, reset to defaults
- Wine data from initial server fetch is read-only on the client; no mutations from this feature
- Vintage decade filter "1990s" expands to range [1990, 1999] client-side
- Rating filter: if rating scale is "5star", filter values are 1–5; if "100pt", values are 1–100

---

### Error States

| Scenario | Behavior |
|----------|---------|
| No wines match filters | Display empty-results state; show "Clear all filters" button |
| `sessionStorage` read fails | Silently reset to unfiltered default state; no error shown to user |
| Wine data fetch fails on page load | Display error banner: "Could not load your collection. Please refresh." |

---

### API Surface (this feature)

No additional API endpoints required beyond `GET /api/wines` (used for initial load). All filtering is client-side.

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/wines` | Load full wine list (called once on page load) |

---

### Schema Surface (this feature)

No schema changes. This feature reads from the `wines`, `storage_locations`, and `tasting_notes` tables via the existing `/api/wines` endpoint. Readiness status is computed client-side using `drink_window_start` and `drink_window_end` fields from the wine record.

---
---

## F04: Tasting Notes & Ratings

**Priority:** P1 — High; must ship in MVP  
**Routes:** `/wines/[id]`, `/wines/[id]/tasting-notes/new`  
**PRD Reference:** §5 F4

---

### Description

Tasting Notes & Ratings provides a structured per-wine tasting journal. Each note is a dated evaluation record covering the classic four dimensions of wine evaluation (appearance, aroma, flavor/palate, finish) plus a rating, a would-buy-again flag, occasion context, and guest feedback. The rating scale — 5-star or 100-point — is configured once at the app level in `app_settings` and applied consistently everywhere. The most recent note's rating is surfaced on wine cards in the collection list for quick scanning and is available as a filter dimension in F3.

---

### Terminology

- **Tasting Note:** A structured evaluation record linked to a wine, identified by a UUID.
- **Rating Scale:** Either `"5star"` (values 1–5 stars) or `"100pt"` (values 1–100 points); set in `app_settings`.
- **Latest Rating:** The rating from the most recently dated tasting note for a given wine.
- **Would Buy Again:** A tri-state flag: `yes`, `no`, or `maybe`.

---

### Sub-features

- **F04-A:** Add tasting note form at `/wines/[id]/tasting-notes/new`
- **F04-B:** Tasting notes list on wine detail page (reverse-chronological)
- **F04-C:** Latest rating display on wine cards
- **F04-D:** App-level rating scale configuration in `app_settings`
- **F04-E:** Rating used as filter dimension in F3

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F4-FR-01 | The system SHALL provide an "Add Tasting Note" form at `/wines/[id]/tasting-notes/new`. |
| F4-FR-02 | The `date_tasted` field is required; all other note fields are optional. |
| F4-FR-03 | The system SHALL support multiple tasting notes per wine with no upper limit. |
| F4-FR-04 | Tasting notes SHALL be displayed on `/wines/[id]` in reverse-chronological order by `date_tasted`. |
| F4-FR-05 | The rating field SHALL use the scale configured in `app_settings.rating_system`. |
| F4-FR-06 | For `5star` scale: rating input SHALL be a 1–5 star selector; stored as integer 1–5. |
| F4-FR-07 | For `100pt` scale: rating input SHALL be a numeric input 1–100; stored as integer 1–100. |
| F4-FR-08 | The system SHALL read the rating scale from `app_settings` on every form render (Server Component). |
| F4-FR-09 | The "latest rating" displayed on wine cards SHALL be the rating from the note with the most recent `date_tasted` for that wine. |
| F4-FR-10 | If a wine has no tasting notes, no rating SHALL be displayed on its card. |
| F4-FR-11 | The system SHALL allow changing the rating scale in `app_settings` via a settings UI (within the `/locations` page or a dedicated settings section). |
| F4-FR-12 | Changing the rating scale SHALL NOT retroactively convert stored ratings; it only affects the display and input of new notes going forward. |
| F4-FR-13 | On successful note creation, the system SHALL redirect to `/wines/[id]` (the parent wine's detail page). |
| F4-FR-14 | Tasting notes SHALL NOT be editable or deletable once submitted (append-only, consistent with bottle events). |
| F4-FR-15 | A tasting note form MAY be triggered from a Consumed/Gifted bottle event prompt (F1-FR-10); the flow is the same as navigating directly to `/wines/[id]/tasting-notes/new`. |

---

### Process

#### Add Tasting Note (F04-A)
1. User navigates to `/wines/[id]/tasting-notes/new` (directly or via bottle-event prompt).
2. Server Component renders the form with:
   - Wine name and vintage in the page header for context.
   - Rating input configured per `app_settings.rating_system`.
3. User fills in `date_tasted` (required) and any optional fields.
4. On submit, `POST /api/wines/[id]/tasting-notes` is called with the form payload.
5. Server validates `date_tasted` and rating range (if provided).
6. If validation fails → return `422` with field errors; form stays on page.
7. If valid → `INSERT INTO tasting_notes (…) VALUES (…)`.
8. Server returns `201` with the new note object.
9. Redirect `303` to `/wines/[id]`.

#### Rating Scale Configuration (F04-D)
1. User accesses settings (location TBD in implementation; conceptually a settings section).
2. Current scale is read from `app_settings` (`SELECT value FROM app_settings WHERE key = 'rating_system'`).
3. User selects "5-star" or "100-point".
4. Client calls `PUT /api/settings/rating-system` with `{ "value": "5star" | "100pt" }`.
5. Server `UPSERT` into `app_settings`.
6. Server returns `200`; client updates UI.

---

### Inputs

| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `date_tasted` | date | (R) | ISO 8601 date (YYYY-MM-DD); must not be in the future |
| `appearance` | string | (O) | Free text; up to 1000 characters |
| `aroma` | string | (O) | Free text; up to 1000 characters |
| `flavor` | string | (O) | Free text; up to 1000 characters |
| `finish` | string | (O) | Free text; up to 1000 characters |
| `rating` | integer | (O) | If scale = 5star: 1–5; if scale = 100pt: 1–100 |
| `would_buy_again` | enum | (O) | One of: `yes`, `no`, `maybe` |
| `occasion` | string | (O) | Free text; up to 255 characters |
| `guest_feedback` | string | (O) | Free text; up to 2000 characters |

**Rating Scale Setting:**
| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `value` | enum | (R) | One of: `5star`, `100pt` |

---

### Outputs

- **Create note success:** `HTTP 201` `{ "id": "uuid", "wine_id": "uuid", "date_tasted": "…", "rating": <n|null>, … }`
- **Notes list (GET):** `HTTP 200` `{ "notes": [ { "id", "date_tasted", "rating", "appearance", "aroma", "flavor", "finish", "would_buy_again", "occasion", "guest_feedback", "created_at" }, … ] }`
- **Rating scale update:** `HTTP 200` `{ "key": "rating_system", "value": "5star" | "100pt" }`

---

### Validation Rules

- `date_tasted`: required; valid ISO 8601 date; must not be more than 1 day in the future (allow same-day)
- `rating`: optional; if provided and scale = `5star`, must be integer in [1, 5]; if scale = `100pt`, must be integer in [1, 100]
- `would_buy_again`: if provided, must be one of `yes`, `no`, `maybe` (case-insensitive)
- All text fields: trim whitespace; reject if exceeds character limit
- `wine_id` (path param): must be a valid UUID that exists in `wines`
- Rating scale change: value must be `5star` or `100pt`; no other values accepted

---

### Error States

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| `date_tasted` missing | 422 | VALIDATION_ERROR | "Date tasted is required" |
| `date_tasted` in the future | 422 | INVALID_DATE | "Tasting date cannot be in the future" |
| Rating out of range (5star) | 422 | RATING_OUT_OF_RANGE | "Rating must be between 1 and 5" |
| Rating out of range (100pt) | 422 | RATING_OUT_OF_RANGE | "Rating must be between 1 and 100" |
| Invalid `would_buy_again` value | 422 | INVALID_WOULD_BUY | "Would buy again must be yes, no, or maybe" |
| Wine not found | 404 | WINE_NOT_FOUND | "Wine not found" |
| Invalid rating scale value | 422 | INVALID_RATING_SCALE | "Rating system must be '5star' or '100pt'" |
| Database error | 500 | DB_ERROR | "A database error occurred. Please try again." |

---

### API Surface (this feature)

See `Y1-api.md` §Tasting Notes and §Settings for full request/response schemas.

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/wines/[id]/tasting-notes` | List all notes for a wine |
| `POST` | `/api/wines/[id]/tasting-notes` | Create a new tasting note |
| `GET` | `/api/settings` | Fetch all app settings |
| `PUT` | `/api/settings/rating-system` | Update rating scale preference |

---

### Schema Surface (this feature)

Uses tables `tasting_notes` and `app_settings` — see `Y0-schema.md` §tasting_notes and §app_settings.  
`app_settings` uses a key-value structure with a unique `key` column.  
Initial migration MUST seed `app_settings` with `('rating_system', '5star')`.

---
---

## F05: Drinking Window

**Priority:** P1 — High; must ship in MVP  
**Routes:** `/wines/[id]`, `/wines/new`, `/wines/[id]/edit`, `/cellar`, `/`  
**PRD Reference:** §5 F5

---

### Description

Drinking Window converts the start and end year fields on a wine record into an actionable readiness badge recalculated on every page load against the current year. The badge is color-coded for fast scanning and appears on wine cards in the collection list, the wine detail page, and the dashboard's "Drink Now" shelf. It serves as the primary signal for which bottles to open next and is available as a filter dimension in F3.

---

### Terminology

- **Drinking Window:** The user-supplied range `[drink_window_start, drink_window_end]` (inclusive).
- **Readiness Badge:** A computed label and color derived by comparing the drinking window to `CURRENT_YEAR`.
- **CURRENT_YEAR:** `new Date().getFullYear()` evaluated at render time (server-side for Server Components, client-side for Client Components — both yield the same calendar year).

---

### Sub-features

- **F05-A:** Drinking window inputs on wine add/edit forms
- **F05-B:** Readiness badge computation and display on wine cards
- **F05-C:** Readiness badge on wine detail page
- **F05-D:** "Drink Now" shelf population on dashboard (F6)
- **F05-E:** Readiness as a filter dimension in F3

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F5-FR-01 | The wine add and edit forms SHALL include two optional integer inputs: `drink_window_start` and `drink_window_end`. |
| F5-FR-02 | If `drink_window_start` is set, it must be ≤ `drink_window_end`; either both or neither should ideally be set (but a start-only or end-only entry is accepted with a warning). |
| F5-FR-03 | The readiness badge SHALL be computed on every page render according to the badge logic table below. |
| F5-FR-04 | The readiness badge SHALL be displayed on every wine card in the collection list (`/cellar`). |
| F5-FR-05 | The readiness badge SHALL be displayed prominently on the wine detail page (`/wines/[id]`). |
| F5-FR-06 | The "Drink Now" shelf on the dashboard SHALL contain only wines where `drink_window_start ≤ CURRENT_YEAR ≤ drink_window_end`. |
| F5-FR-07 | The "Drink Now" shelf SHALL be sorted by `drink_window_end` ascending (wines expiring soonest shown first). |
| F5-FR-08 | The "Approaching Peak" badge SHALL display when `CURRENT_YEAR = drink_window_start − 1` (i.e., peak is next year). |
| F5-FR-09 | When neither `drink_window_start` nor `drink_window_end` is set, the badge SHALL read "No Window Set" in neutral grey. |
| F5-FR-10 | No manual refresh or cache invalidation is needed; readiness is recomputed from the stored year values and the current date on every render. |
| F5-FR-11 | Readiness status SHALL be available as a filter value in F3 (`filterReadiness` state key). |

---

### Badge Logic

| Condition | Badge Label | Color Token | Hex |
|-----------|------------|-------------|-----|
| Neither start nor end set | No Window Set | `--badge-neutral` | `#9CA3AF` (grey) |
| `CURRENT_YEAR < drink_window_start` AND NOT (start−1) | Hold | `--badge-hold` | `#3B82F6` (blue) |
| `CURRENT_YEAR = drink_window_start − 1` | Approaching Peak | `--badge-approaching` | `#F59E0B` (amber) |
| `drink_window_start ≤ CURRENT_YEAR ≤ drink_window_end` | Drink Now | `--badge-drink-now` | `#22C55E` (green) |
| `CURRENT_YEAR > drink_window_end` | Past Window | `--badge-past` | `#EF4444` (muted red) |

> Note: "Approaching Peak" takes priority over "Hold" when `CURRENT_YEAR = start − 1`.

---

### Process

#### Badge Computation (pure function)
```
function getReadinessBadge(startYear, endYear, currentYear):
  if startYear is null AND endYear is null:
    return { label: "No Window Set", color: "--badge-neutral" }
  if currentYear > endYear:
    return { label: "Past Window", color: "--badge-past" }
  if startYear <= currentYear <= endYear:
    return { label: "Drink Now", color: "--badge-drink-now" }
  if currentYear == startYear - 1:
    return { label: "Approaching Peak", color: "--badge-approaching" }
  return { label: "Hold", color: "--badge-hold" }
```

This function is called for every wine during Server Component rendering and is also available client-side for the F3 readiness filter.

---

### Inputs (on Wine Add/Edit Form)

| Field | Type | Required | Constraints |
|-------|------|----------|------------|
| `drink_window_start` | integer | (O) | 1900 ≤ value ≤ 2200 |
| `drink_window_end` | integer | (O) | 1900 ≤ value ≤ 2200; if both set, start ≤ end |

---

### Outputs

- **Badge component:** `{ label: string, colorToken: string }` — rendered as a colored `<span>` badge
- **Dashboard Drink Now shelf:** Array of wine objects with `drink_window_end` ascending

---

### Validation Rules

- `drink_window_start`: if provided, integer in [1900, 2200]
- `drink_window_end`: if provided, integer in [1900, 2200]
- If both provided: `start ≤ end` (server returns 422 otherwise)
- Only `start` provided without `end` (or vice versa): accepted but the UI SHOULD show a helper message "Consider adding the other window year for a complete range"
- Badge computation is stateless; no database queries beyond the stored year values

---

### Error States

| Scenario | HTTP Status | Error Code | Message |
|----------|-------------|------------|---------|
| start > end | 422 | INVALID_DRINK_WINDOW | "Drinking window start must be before or equal to end" |
| start or end out of range | 422 | DRINK_WINDOW_OUT_OF_RANGE | "Drinking window years must be between 1900 and 2200" |

---

### API Surface (this feature)

No dedicated API endpoints. Drinking window fields are part of the `wines` table and managed via `POST /api/wines` and `PUT /api/wines/[id]`. Dashboard stats include a `drink_now_count` — see `Y1-api.md` §Dashboard.

---

### Schema Surface (this feature)

Uses columns `drink_window_start` and `drink_window_end` on the `wines` table — see `Y0-schema.md` §wines.  
Both columns are `INTEGER NULL`.  
No separate table is required for this feature.

---
---

## F06: Collection Dashboard

**Priority:** P0 — Critical; default landing page; MVP blocker  
**Routes:** `/`  
**PRD Reference:** §5 F6

---

### Description

The Collection Dashboard is the default landing page at `/`. It provides an at-a-glance command center for the entire cellar with summary statistics, a "Drink Now" shelf of immediately actionable bottles, collection shape breakdowns by type/region/decade, and recent activity feeds. All stat counts and shelf contents are calculated server-side on each load from the PostgreSQL database. Every card and breakdown links to `/cellar` with pre-applied filters so the user can drill into any subset in one tap.

---

### Terminology

- **Summary Stats:** Five key-metric cards at the top of the dashboard.
- **Drink Now Shelf:** A horizontal-scroll row of wine cards where `drink_window_start ≤ CURRENT_YEAR ≤ drink_window_end`.
- **Breakdown:** A list or mini-chart grouping the collection by a dimension (type, region, decade).
- **Empty State:** What is displayed when the collection has 0 wines.

---

### Sub-features

- **F06-A:** Summary statistics cards
- **F06-B:** "Drink Now" horizontal shelf
- **F06-C:** Collection breakdown by type
- **F06-D:** Collection breakdown by region
- **F06-E:** Collection breakdown by vintage decade
- **F06-F:** Recently Added wines list
- **F06-G:** Recently Consumed bottle events list
- **F06-H:** Highest Rated wines list
- **F06-I:** Location Unknown warning banner
- **F06-J:** Empty state / onboarding prompt

---

### Functional Requirements

| FR-ID | Requirement |
|-------|------------|
| F6-FR-01 | The dashboard SHALL be the route `/` and SHALL be the default landing page. |
| F6-FR-02 | All data on the dashboard SHALL be fetched server-side; the page SHALL render as a Next.js Server Component with no client-side data loading on initial render. |
| F6-FR-03 | Summary stats SHALL include: Total Bottles, Unique Wine Titles, Drink Now Count, Approaching Peak Count, and Location Unknown Count. |
| F6-FR-04 | "Total Bottles" = `SUM(quantity)` across all wines. |
| F6-FR-05 | "Unique Wine Titles" = `COUNT(*)` from `wines`. |
| F6-FR-06 | "Drink Now Count" = count of wines where `drink_window_start ≤ CURRENT_YEAR ≤ drink_window_end`. |
| F6-FR-07 | "Approaching Peak Count" = count of wines where `drink_window_start − 1 = CURRENT_YEAR`. |
| F6-FR-08 | "Location Unknown Count" = count of wines where `storage_location_id IS NULL`; displayed only when count > 0. |
| F6-FR-09 | The "Drink Now" shelf SHALL display wine cards for all wines in the Drink Now window, sorted by `drink_window_end` ascending. |
| F6-FR-10 | Wine cards in the Drink Now shelf SHALL show: name, producer, vintage, readiness badge, and latest rating. |
| F6-FR-11 | The "By Type" breakdown SHALL list each wine type with its total bottle count; types with 0 bottles SHALL be omitted. |
| F6-FR-12 | The "By Region" breakdown SHALL list the top N regions (N = 10 or all if fewer) by bottle count, descending. |
| F6-FR-13 | The "By Decade" breakdown SHALL group wines by vintage decade (1990s, 2000s, etc.) with bottle counts. |
| F6-FR-14 | "Recently Added" SHALL list the last 5 wines ordered by `created_at` descending. |
| F6-FR-15 | "Recently Consumed" SHALL list the last 5 `bottle_events` where `event_type IN ('consumed', 'gifted')`, ordered by `occurred_at` descending, including wine name and event type. This section surfaces all bottle-removal social events (opening for yourself or gifting to someone), consistent with Jordan's gifting journey (JTBD-03.1). |
| F6-FR-16 | "Highest Rated" SHALL list the top 5 wines ordered by their most recent tasting note rating descending (ties broken by `date_tasted` descending). |
| F6-FR-17 | Every stat card, shelf card, and breakdown row SHALL be a link to `/cellar` with the appropriate pre-applied filter encoded in the URL query string or sessionStorage key. |
| F6-FR-18 | When `storage_location_id IS NULL` count > 0, a warning banner SHALL appear: "N wine(s) have no storage location assigned." with a "Manage Locations" link to `/locations`. |
| F6-FR-19 | When the collection has 0 wines (`COUNT(*) = 0`), the dashboard SHALL display an empty state with: a welcome message and a prominent "Add Your First Wine" button linking to `/wines/new`. |
| F6-FR-20 | The Drink Now shelf SHALL display an empty state message "No wines are in their drinking window right now" when count = 0 (and collection is not empty). |

---

### Process

1. Next.js Server Component at `/` renders on each request.
2. A single database query (or a small set of parallel queries) computes all dashboard data:
   - Summary stats via aggregation queries
   - Drink Now wines
   - Recently Added wines
   - Recently Consumed events (JOIN bottle_events + wines)
   - Highest Rated wines (subquery or window function on tasting_notes)
   - Breakdowns (GROUP BY queries)
3. All results are passed as props to sub-components for rendering.
4. No client-side JavaScript is required for data loading; interactive elements (links, shelf scroll) are CSS/minimal JS.

---

### Dashboard Data Query Contract

The server-side data-fetch function MUST return the following shape to the render layer:

```typescript
type DashboardData = {
  stats: {
    totalBottles: number;        // SUM(quantity)
    uniqueWines: number;         // COUNT(*)
    drinkNowCount: number;
    approachingPeakCount: number;
    locationUnknownCount: number;
  };
  drinkNowShelf: WineCard[];     // sorted by drink_window_end ASC
  byType: { type: string; count: number }[];
  byRegion: { region: string; count: number }[];  // top 10 by count DESC
  byDecade: { decade: string; count: number }[];  // e.g. "1990s"
  recentlyAdded: WineCard[];     // last 5 by created_at DESC
  recentlyConsumed: { wine_name: string; event_type: string; occurred_at: string }[];  // last 5 consumed+gifted events
  highestRated: WineCard[];      // top 5 by latest rating DESC
};
```

---

### Inputs

No user inputs on the dashboard. It is read-only. All filtering links pass query parameters to `/cellar`.

---

### Outputs

- **Rendered HTML page** with all sections populated from server-side data
- **Pre-filter links** to `/cellar?type=Red`, `/cellar?readiness=drink_now`, etc.

---

### Validation Rules

- Dashboard is read-only; no validation required
- If any aggregate query returns NULL (e.g., no wines), default to 0
- Readiness classification uses the same badge logic as F5 (computed server-side with `CURRENT_DATE`)

---

### Error States

| Scenario | Behavior |
|----------|---------|
| 0 wines in collection | Display empty state with "Add Your First Wine" CTA |
| 0 wines in Drink Now window | Show "No wines in drinking window" empty message in shelf section |
| Database query error | Display error banner: "Dashboard data could not be loaded. Please refresh." with HTTP 500 |
| Some sections have no data | Section displays an appropriate empty state (e.g., "No recently consumed wines") |

---

### API Surface (this feature)

Dashboard data is fetched server-side within the Server Component; no client-facing API endpoint is required for the initial render. However, a convenience endpoint is defined for potential future use or testing:

| Method | Path | Action |
|--------|------|--------|
| `GET` | `/api/dashboard` | Returns aggregated dashboard stats as JSON |

See `Y1-api.md` §Dashboard for full response schema.

---

### Schema Surface (this feature)

Reads from: `wines`, `storage_locations`, `bottle_events`, `tasting_notes` — no writes.  
Key queries:
- `SUM(quantity)`, `COUNT(*)` on `wines`
- Filter by `drink_window_start ≤ EXTRACT(YEAR FROM NOW()) ≤ drink_window_end`
- `GROUP BY wine_type`, `GROUP BY country`, `GROUP BY FLOOR(vintage_year / 10) * 10`
- `JOIN bottle_events ON wines.id = bottle_events.wine_id WHERE event_type IN ('consumed', 'gifted')`
- Subquery on `tasting_notes` for latest rating per wine

See `Y0-schema.md` for full DDL.

---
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
                             -- DB hard cap: 1900–2200. Application/UI validation enforces 1900–(current year + 1).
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
---

## Y2: Cross-Feature Error Catalog

This catalog lists all error codes used across the application, their HTTP status codes, and guidance on retry behavior. All error responses share this envelope:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description"
  }
}
```

For validation errors with multiple fields, the response is:

```json
{
  "errors": {
    "field_name": "error message",
    "another_field": "error message"
  }
}
```

---

### Error Code Reference

| Code | HTTP Status | Feature(s) | Message | Retry? |
|------|-------------|------------|---------|--------|
| `VALIDATION_ERROR` | 422 | F0, F1, F2, F4 | "[Field] is required" (varies by field) | Fix input, resubmit |
| `WINE_NOT_FOUND` | 404 | F0, F1, F4 | "Wine not found" | No — resource does not exist |
| `LOCATION_NOT_FOUND` | 404 | F2 | "Storage location not found" | No — resource does not exist |
| `VINTAGE_OUT_OF_RANGE` | 422 | F0 | "Vintage must be between 1900 and [current+1]" | Fix input |
| `INVALID_BOTTLE_SIZE` | 422 | F0 | "Bottle size must be one of the standard sizes" | Fix input |
| `QUANTITY_NEGATIVE` | 422 | F0 | "Quantity cannot be less than 0" | Fix input |
| `INVALID_LOCATION` | 422 | F0 | "Storage location does not exist" | Fix input |
| `INVALID_DRINK_WINDOW` | 422 | F0, F5 | "Drinking window start must be before or equal to end" | Fix input |
| `DRINK_WINDOW_OUT_OF_RANGE` | 422 | F5 | "Drinking window years must be between 1900 and 2200" | Fix input |
| `QUANTITY_ZERO` | 409 | F1 | "Cannot decrement: quantity is already 0" | No — state conflict |
| `INVALID_EVENT_TYPE` | 422 | F1 | "Event type must be one of: consumed, gifted, opened" | Fix input |
| `NOTE_TOO_LONG` | 422 | F1 | "Note must be 1000 characters or fewer" | Fix input |
| `INVALID_DATE` | 422 | F1, F4 | "Event/tasting date cannot be in the future" | Fix input |
| `DUPLICATE_LOCATION_NAME` | 409 | F2 | "A location with that name already exists" | Fix input (use unique name) |
| `NAME_TOO_LONG` | 422 | F2 | "Location name must be 100 characters or fewer" | Fix input |
| `RATING_OUT_OF_RANGE` | 422 | F4 | "Rating must be between 1 and [5 or 100]" | Fix input |
| `INVALID_WOULD_BUY` | 422 | F4 | "Would buy again must be yes, no, or maybe" | Fix input |
| `INVALID_RATING_SCALE` | 422 | F4 | "Rating system must be '5star' or '100pt'" | Fix input |
| `DB_ERROR` | 500 | All | "A database error occurred. Please try again." | Yes — transient |
| `INTERNAL_ERROR` | 500 | All | "An unexpected error occurred." | Yes — transient |

---

### HTTP Status Code Usage

| Status | Meaning | When Used |
|--------|---------|-----------|
| 200 | OK | Successful GET, PUT, PATCH, DELETE |
| 201 | Created | Successful POST that creates a resource |
| 303 | See Other | Server Action / form submission redirect |
| 404 | Not Found | Requested resource (wine, location) does not exist |
| 409 | Conflict | State conflict: quantity zero, duplicate name |
| 422 | Unprocessable Entity | Input validation failure |
| 500 | Internal Server Error | Unexpected server or database error |

---

### Client Error Handling Guidelines

- **422 errors:** Display inline field-level messages next to the offending input; do not show a toast.
- **404 errors:** Show a "not found" page or redirect to `/cellar` with a banner message.
- **409 errors:** Show an inline message or modal explaining the conflict (e.g., "quantity is already 0").
- **500 errors:** Show a generic error banner: "Something went wrong. Please try again." with a retry button.
- **Network errors (no response):** Show: "Could not reach the server. Check your connection and try again."

---

### Transaction Boundaries

The following operations MUST be atomic (single database transaction):

| Operation | Tables Modified |
|-----------|----------------|
| Decrement + bottle event | `wines` (quantity), `bottle_events` |
| Delete location | `wines` (storage_location_id → NULL), `storage_locations` |
| Delete wine (cascade) | `wines`, `bottle_events`, `tasting_notes` (via FK cascade) |

If any step in a transaction fails, the entire operation MUST be rolled back and a `DB_ERROR` response returned.

---
---

## Y3: Integration Points

This section documents all external system dependencies, infrastructure integration contracts, and the boundaries between the application and its runtime environment.

---

### 1. PostgreSQL 16 (via Docker Compose)

| Attribute | Value |
|-----------|-------|
| Service name | `db` |
| Image | `postgres:16` |
| Port | 5432 (internal Docker network only) |
| DATABASE_URL host | `db` (MUST NOT be `localhost`) |
| Named volume | `postgres_data` (persists across container restarts) |
| Healthcheck | `pg_isready -U $POSTGRES_USER` |

**Connection string format:**
```
DATABASE_URL=postgres://<user>:<password>@db:5432/<dbname>
```

**Application dependency:**  
The `app` service MUST declare `depends_on: db: condition: service_healthy` in `docker-compose.yml` so the app container does not start before PostgreSQL is accepting connections.

**Connection pool:**  
The application SHOULD use a connection pool (e.g., `pg` Node.js client with pool, or `postgres.js`) with a max pool size of 10 for the containerized single-user workload.

---

### 2. Database Migrations

| Attribute | Value |
|-----------|-------|
| Migration file location | `db/` directory (e.g., `db/001_initial_schema.sql`) |
| Execution command | `npm run migrate` |
| When executed | Container entrypoint: `npm run migrate && npm start` |
| Idempotency | Migrations MUST use `CREATE TABLE IF NOT EXISTS` and `ON CONFLICT DO NOTHING` for seed data |
| Ordering | Files executed in lexicographic (alphabetical) order by filename |

**Migration script contract (`package.json`):**
```json
{
  "scripts": {
    "migrate": "node scripts/migrate.js"
  }
}
```

The migrate script MUST:
1. Connect to `DATABASE_URL`.
2. Read all `.sql` files from `db/` in lexicographic order.
3. Execute each file in a transaction.
4. Exit with code 0 on success, non-zero on failure (so the container start fails visibly).

---

### 3. Next.js 14 App Router

| Attribute | Value |
|-----------|-------|
| Config file | `next.config.mjs` ONLY — NEVER `next.config.ts` |
| Rendering | Server Components for data-read pages; Client Components for interactive UI |
| API routes | `app/api/.../route.ts` handlers |
| Server Actions | Used for form submissions (`'use server'` directive) |
| Port | 3000 (exposed from Docker container) |

**Frame-blocking headers MUST NOT be emitted:**  
`next.config.mjs` MUST NOT include `X-Frame-Options: DENY` or any `Content-Security-Policy` directive containing `frame-ancestors`.  
If a `headers()` function is defined in `next.config.mjs`, explicitly omit these headers.

**Example safe headers config in `next.config.mjs`:**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          // DO NOT add X-Frame-Options
          // DO NOT add Content-Security-Policy with frame-ancestors
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        ],
      },
    ];
  },
};

export default nextConfig;
```

---

### 4. Docker Compose Stack

**Service: `db`**
```yaml
db:
  image: postgres:16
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
```

**Service: `app`**
```yaml
app:
  build: .
  ports:
    - "3000:3000"
  depends_on:
    db:
      condition: service_healthy
  environment:
    DATABASE_URL: postgres://wineapp:wineapp@db:5432/wineapp
    NODE_ENV: production
```

**Named volume:**
```yaml
volumes:
  postgres_data:
```

---

### 5. Environment Variables

| Variable | Required | Default (dev) | Description |
|----------|----------|---------------|-------------|
| `DATABASE_URL` | Yes | `postgres://wineapp:wineapp@db:5432/wineapp` | PostgreSQL connection string; host MUST be `db` in Docker |
| `NODE_ENV` | No | `development` | Next.js environment mode |

No other environment variables are required for the MVP. No API keys, no auth secrets, no third-party service credentials.

---

### 6. Fonts

The application uses Google Fonts (or self-hosted equivalents) loaded via Next.js `next/font`:

| Font | Weight(s) | Usage |
|------|-----------|-------|
| Montserrat | 900 | Display headings, wine names |
| Open Sans | 400, 600 | Body text, form labels |
| JetBrains Mono | 400 | Uppercase labels, badges, metadata |

If self-hosted, font files SHOULD be placed in `public/fonts/` and referenced via CSS `@font-face`. No external CDN calls required.

---

### 7. No External Services

The MVP has no external service integrations beyond:
- PostgreSQL (self-hosted in Docker)
- Google Fonts (optional; can be self-hosted)

There are no integrations with:
- Authentication providers (Auth0, Cognito, etc.)
- Wine databases or APIs (Wine Searcher, Vivino, etc.)
- Email services
- Analytics platforms
- Object storage (S3, etc.)

All data is local to the Docker Compose stack.

---
