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
