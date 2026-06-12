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
