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
