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
| F6-FR-15 | "Recently Consumed" SHALL list the last 5 `bottle_events` where `event_type = 'consumed'`, ordered by `occurred_at` descending, including wine name. |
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
  recentlyConsumed: { wine_name: string; occurred_at: string }[];  // last 5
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
- `JOIN bottle_events ON wines.id = bottle_events.wine_id WHERE event_type = 'consumed'`
- Subquery on `tasting_notes` for latest rating per wine

See `Y0-schema.md` for full DDL.

---
