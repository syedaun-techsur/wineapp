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
