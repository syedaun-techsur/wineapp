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
