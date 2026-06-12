# User Stories: SimpleWineApp (wineapp)

**Version:** 1.0
**Date:** 2026-06-12
**Status:** Draft
**Derived from:** PRD-wineapp.md v1.0, FRD-wineapp.md v1.0, PERSONAS-wineapp.md v1.0

---

## Personas

| ID | Name | Archetype |
|---|---|---|
| PER-01 | Marcus | The Casual Tracker |
| PER-02 | Claire | The Serious Cellar Curator |
| PER-03 | Jordan | The Social Gift-Giver |

---

## Epic 0: Wine Inventory CRUD (F0)

*The foundational data layer — creating, viewing, editing, and deleting wine records with full structured metadata.*

### US-0.1: Add a New Wine
**As a** wine collector (Marcus, Claire, or Jordan), **I want to** fill in an "Add Wine" form at `/wines/new`, **so that** a new wine record with all relevant metadata is saved to my cellar.

**Acceptance Criteria:**
- [ ] Navigating to `/wines/new` renders a form with all fields: name, producer, vintage year, wine type, grape varieties, country, region, bottle size, quantity, storage location, purchase date/source/price, drinking window start/end, and personal notes
- [ ] Storage location field is a dropdown populated from all locations in the database
- [ ] Required fields (name, producer, vintage year, wine type, bottle size, quantity, storage location) show inline error messages when submitted empty — no page reload
- [ ] Vintage year outside the range 1900–(current year + 1) shows an inline validation error
- [ ] Bottle size is a dropdown restricted to: 375 ml, 750 ml, 1 L, 1.5 L, 3 L, 6 L — free text is not accepted
- [ ] Quantity must be a non-negative integer (≥ 0); decimals are rejected
- [ ] Drinking window: if both start and end are provided, start must be ≤ end; an error is shown otherwise
- [ ] On successful save, the user is redirected to `/wines/[new_id]`
- [ ] All writes use parameterized queries (no SQL injection vector)

**Priority:** P0 | **Feature Ref:** F0

---

### US-0.2: View Wine Detail
**As a** wine collector (Marcus, Claire, or Jordan), **I want to** view all details of a wine on its detail page at `/wines/[id]`, **so that** I can see everything about a bottle — including its readiness badge, event log, and tasting notes — in one place.

**Acceptance Criteria:**
- [ ] The page at `/wines/[id]` displays all wine fields: name, producer, vintage, type, grape, country/region, bottle size, quantity, storage location, purchase info, drinking window, and personal notes
- [ ] The readiness badge (F5) is displayed prominently
- [ ] All tasting notes (F4) are listed in reverse-chronological order by date tasted
- [ ] All bottle events (F1) are listed in reverse-chronological order
- [ ] Increment (+) and decrement (−) quantity controls are visible
- [ ] A "Delete Wine" button and an "Edit" link are accessible from this page
- [ ] If the wine has `storage_location_id = NULL`, a "Location Unknown" badge is displayed
- [ ] Requesting `/wines/[id]` for a non-existent ID returns a 404 page

**Priority:** P0 | **Feature Ref:** F0

---

### US-0.3: Edit a Wine
**As a** wine collector (Marcus or Claire), **I want to** edit any field of an existing wine record, **so that** I can correct metadata or update purchase details as my information changes.

**Acceptance Criteria:**
- [ ] Navigating to `/wines/[id]/edit` renders the edit form pre-populated with all existing field values
- [ ] Storage location dropdown is populated with all current locations; if the wine currently has `storage_location_id = NULL`, the dropdown shows "Location Unknown" as selected and requires the user to choose a valid location before saving
- [ ] All validation rules from US-0.1 apply identically (required fields, vintage range, bottle size enum, quantity ≥ 0, drink window start ≤ end)
- [ ] On successful save, the user is redirected to `/wines/[id]`
- [ ] Attempting to set quantity below 0 via the edit form is rejected with an error

**Priority:** P0 | **Feature Ref:** F0

---

### US-0.4: Delete a Wine
**As a** wine collector (Marcus, Claire, or Jordan), **I want to** delete a wine record I no longer need, **so that** my cellar list stays accurate and clutter-free.

**Acceptance Criteria:**
- [ ] A "Delete Wine" action is accessible from `/wines/[id]`
- [ ] Clicking Delete opens a confirmation dialog with the text: "Are you sure you want to delete this wine? All tasting notes and bottle events will also be deleted. This cannot be undone."
- [ ] Confirming deletion removes the wine record, all its bottle events, and all its tasting notes from the database (cascade)
- [ ] After deletion, the user is redirected to `/cellar`
- [ ] Cancelling the dialog closes it without any data change
- [ ] Attempting to delete a non-existent wine returns a 404 response

**Priority:** P0 | **Feature Ref:** F0

---

## Epic 1: Quantity & Bottle Status (F1)

*Tracking how many bottles remain and recording every removal with an immutable event log.*

### US-1.1: Increment and Decrement Bottle Quantity
**As a** wine collector (Marcus), **I want to** use + and − controls on the wine detail page to adjust quantity, **so that** my bottle count stays accurate as I add or remove bottles with minimal friction.

**Acceptance Criteria:**
- [ ] Increment (+) button is visible on the wine detail page; clicking it increases quantity by 1 without a full page reload
- [ ] Decrement (−) button is visible; it is disabled when quantity = 0
- [ ] Clicking (−) when quantity > 0 opens a modal prompting the user to select an event type (Consumed / Gifted / Opened/Decanting) and enter an optional note (max 1,000 characters)
- [ ] The modal has "Confirm" and "Cancel" buttons; Cancel closes it with no change
- [ ] On confirming a decrement, quantity decreases by 1 AND a bottle event row is inserted atomically in a single database transaction
- [ ] The server rejects any decrement request that would result in quantity < 0, even if the client button was enabled by race condition (returns HTTP 409)
- [ ] After a successful decrement, the displayed quantity updates without a full page reload

**Priority:** P0 | **Feature Ref:** F1

---

### US-1.2: Log a Bottle Event and View Event History
**As a** wine collector (Marcus or Jordan), **I want to** record why a bottle was removed (Consumed, Gifted, or Opened/Decanting) and view the complete event history, **so that** I have an immutable log of every bottle that left my cellar.

**Acceptance Criteria:**
- [ ] The decrement modal requires selection of one of three event types: Consumed, Gifted, Opened/Decanting
- [ ] An optional free-text note (max 1,000 characters) can be attached to the event
- [ ] Each event is stored with the event type, date/time (defaults to server NOW()), and optional note
- [ ] The bottle event log on `/wines/[id]` lists all events in reverse-chronological order showing: event type, date, and note (if any)
- [ ] Event log entries cannot be edited or deleted (append-only)
- [ ] When quantity reaches 0, a "Cellar Empty" badge is displayed on the wine detail page and wine card; the wine record is not deleted

**Priority:** P0 | **Feature Ref:** F1

---

### US-1.3: Prompt to Add Tasting Note After Consumption or Gift
**As a** wine collector (Claire or Jordan), **I want to** be prompted to add a tasting note immediately after logging a Consumed or Gifted event, **so that** I can capture my impressions while the experience is fresh.

**Acceptance Criteria:**
- [ ] After a Consumed or Gifted bottle event is confirmed, a non-blocking banner appears: "Would you like to add a tasting note?" with "Add Note" and "Skip" buttons
- [ ] Clicking "Add Note" navigates to `/wines/[id]/tasting-notes/new`
- [ ] Clicking "Skip" dismisses the banner with no further action
- [ ] The prompt does NOT appear after an Opened/Decanting event
- [ ] The prompt is non-blocking — the user can interact with the page behind it before deciding

**Priority:** P0 | **Feature Ref:** F1

---

## Epic 2: Storage Locations (F2)

*Defining named physical locations and ensuring every wine is always findable.*

### US-2.1: Create, Rename, and Delete Storage Locations
**As a** wine collector (Marcus or Claire), **I want to** manage my storage locations — creating new ones, renaming existing ones, and deleting ones I no longer use — **so that** my location list always reflects the physical places in my cellar.

**Acceptance Criteria:**
- [ ] Navigating to `/locations` lists all current locations with their name and the count of wines assigned to each
- [ ] An "Add Location" control allows entry of a new location name (1–100 characters, required, unique case-insensitively)
- [ ] Submitting a duplicate name (case-insensitive) shows an inline error: "A location with that name already exists"
- [ ] An inline rename control lets the user edit an existing location name directly in the list; the same uniqueness rule applies
- [ ] A "Delete" action next to each location triggers a confirmation dialog: "Delete '[location name]'? Wines assigned to this location will be marked as Location Unknown."
- [ ] Confirming deletion permanently removes the location and sets `storage_location_id = NULL` on all affected wines in a single transaction
- [ ] If `affected_wines > 0`, a banner displays: "N wines are now marked Location Unknown."
- [ ] An empty locations page shows an onboarding message prompting the user to create their first location

**Priority:** P0 | **Feature Ref:** F2

---

### US-2.2: Assign a Location to a Wine
**As a** wine collector (Marcus or Claire), **I want to** assign a storage location to each wine I add or edit, **so that** I always know exactly where a bottle is physically stored.

**Acceptance Criteria:**
- [ ] The "Add Wine" and "Edit Wine" forms include a required storage location dropdown
- [ ] The dropdown is populated from all rows in the `storage_locations` table at form render time
- [ ] Submitting the form without selecting a location shows a validation error
- [ ] The wine's assigned location name is displayed on wine cards in the cellar list and on the wine detail page

**Priority:** P0 | **Feature Ref:** F2

---

### US-2.3: Handle Location Unknown Wines Gracefully
**As a** wine collector (Claire), **I want to** be clearly warned when any of my wines have no assigned location — and be able to reassign them quickly — **so that** I never lose track of a bottle after reorganizing my storage.

**Acceptance Criteria:**
- [ ] Wines with `storage_location_id = NULL` display a "Location Unknown" badge on their wine card and detail page
- [ ] The dashboard (F6) displays a warning banner when any wines are in the Location Unknown state, with a direct link to `/locations`
- [ ] On the "Edit Wine" form for a Location Unknown wine, the location dropdown shows "Location Unknown" as the current selection and requires the user to pick a valid location before saving
- [ ] Location Unknown wines remain fully accessible in the cellar list and are never hidden or soft-deleted

**Priority:** P0 | **Feature Ref:** F2

---

## Epic 3: Search & Filter (F3)

*Narrowing the collection list instantly on the client side with persistent filter state.*

### US-3.1: Search and Filter the Cellar List
**As a** wine collector (Marcus or Claire), **I want to** type in a search box and select filters to narrow my wine list instantly, **so that** I can find a specific bottle or group of bottles in under 10 seconds without leaving the page.

**Acceptance Criteria:**
- [ ] The `/cellar` page loads all wine data once from the server; all subsequent filtering is client-side with no additional API calls
- [ ] A search input matches against name, producer, grape varieties, and notes fields (case-insensitive substring match)
- [ ] Search results update after a 200–300 ms debounce following the last keystroke
- [ ] Filter dimensions available: wine type, producer, country, region, vintage year (exact or decade), grape variety, storage location, readiness status (F5), and rating (F4)
- [ ] Multiple values within one dimension combine with OR logic; values across dimensions combine with AND logic
- [ ] A result count label updates reactively: "Showing N of M wines"
- [ ] When no wines match filters, an empty state shows: "No wines match your filters." with a "Clear all filters" button

**Priority:** P1 | **Feature Ref:** F3

---

### US-3.2: Manage Active Filters with Chips and Clear All
**As a** wine collector (Claire), **I want to** see my active filters as dismissible chips and clear them all at once, **so that** I always know what filters are applied and can reset the view instantly.

**Acceptance Criteria:**
- [ ] Each active filter value is shown as a chip badge above the results list
- [ ] Clicking the × on a chip removes that single filter value and the list updates immediately
- [ ] A "Clear all filters" button resets all filter dimensions and the search input to their default unfiltered state
- [ ] Sort options are available: Newest added, Oldest added, Vintage ascending, Vintage descending, Producer A–Z, Rating high–low, Drinking window readiness (Drink Now first)

**Priority:** P1 | **Feature Ref:** F3

---

### US-3.3: Restore Filter State After Navigation
**As a** wine collector (Claire), **I want** my active filters and sort order to be restored when I navigate away from `/cellar` and return, **so that** I don't lose my refined view every time I check a wine's detail page.

**Acceptance Criteria:**
- [ ] The complete filter and sort state (active filters, search query, sort order) is persisted to `sessionStorage` on every change
- [ ] When returning to `/cellar` within the same browser session, the saved state is applied before the first render
- [ ] If `sessionStorage` is unavailable or its data is malformed, the page silently resets to the unfiltered default state with no error shown to the user
- [ ] Filter state is cleared when the browser tab is closed (sessionStorage behavior)

**Priority:** P1 | **Feature Ref:** F3

---

## Epic 4: Tasting Notes & Ratings (F4)

*A structured per-wine tasting journal co-located with every wine record.*

### US-4.1: Add a Tasting Note with Rating
**As a** wine collector (Claire or Jordan), **I want to** record a structured tasting note — with date, sensory observations, rating, occasion, and guest feedback — for any wine I open, **so that** I build a personal tasting history I can reference when choosing future bottles.

**Acceptance Criteria:**
- [ ] Navigating to `/wines/[id]/tasting-notes/new` renders a tasting note form showing the wine name and vintage in the header for context
- [ ] `date_tasted` is a required field; submitting without it shows an inline error
- [ ] `date_tasted` cannot be in the future (more than 1 day ahead)
- [ ] Optional fields: appearance, aroma, flavor/palate, finish (each up to 1,000 characters), rating, would-buy-again (Yes/No/Maybe), occasion (up to 255 characters), guest feedback (up to 2,000 characters)
- [ ] The rating input matches the app-level rating scale (5-star selector for `5star`; numeric input 1–100 for `100pt`)
- [ ] On successful save, the user is redirected to `/wines/[id]`
- [ ] Tasting notes cannot be edited or deleted after submission (append-only)

**Priority:** P1 | **Feature Ref:** F4

---

### US-4.2: View Tasting Note History on Wine Detail
**As a** wine collector (Claire), **I want to** see all tasting notes for a wine listed in reverse-chronological order on the wine detail page, **so that** I can review how the wine has evolved across different tastings over time.

**Acceptance Criteria:**
- [ ] All tasting notes for a wine are displayed on `/wines/[id]` in reverse-chronological order by `date_tasted`
- [ ] Each note shows: date tasted, all filled-in sensory fields, rating, would-buy-again, occasion, and guest feedback
- [ ] If a wine has no tasting notes, the section shows an empty state with an "Add Tasting Note" link
- [ ] The latest rating (from the most recent note by date) is shown on the wine's card in the cellar list
- [ ] If a wine has no tasting notes, no rating is displayed on its card

**Priority:** P1 | **Feature Ref:** F4

---

### US-4.3: Configure Rating Scale
**As a** wine collector (Claire), **I want to** choose between a 5-star and a 100-point rating scale for my entire collection, **so that** ratings are recorded and displayed in the system I personally use.

**Acceptance Criteria:**
- [ ] A setting to switch between "5-star" and "100-point" rating scales is accessible in the app (within the settings section or `/locations` page)
- [ ] Selecting a scale updates `app_settings` immediately; the new scale is used for all new tasting note forms
- [ ] Changing the scale does NOT retroactively convert previously stored ratings
- [ ] The rating input on the Add Tasting Note form renders as a 1–5 star selector when set to `5star`, and a numeric 1–100 input when set to `100pt`
- [ ] Wine cards display the latest rating in the format consistent with the currently configured scale

**Priority:** P1 | **Feature Ref:** F4

---

## Epic 5: Drinking Window (F5)

*Automatic readiness badges that tell you what to drink next, recalculated on every page load.*

### US-5.1: View Readiness Badge on Wine Cards and Detail Page
**As a** wine collector (Marcus or Claire), **I want to** see a color-coded readiness badge on every wine, **so that** I can instantly tell whether a bottle should be opened now, held, or if I've missed its peak — without any manual calculation.

**Acceptance Criteria:**
- [ ] Every wine card in `/cellar` displays a readiness badge
- [ ] The wine detail page (`/wines/[id]`) displays the readiness badge prominently
- [ ] Badge logic (evaluated against current year on every page load):
  - No start/end year set → "No Window Set" (grey)
  - Current year < start year (and not start − 1) → "Hold" (blue)
  - Current year = start year − 1 → "Approaching Peak" (amber)
  - start year ≤ current year ≤ end year → "Drink Now" (green)
  - Current year > end year → "Past Window" (muted red)
- [ ] "Approaching Peak" takes priority over "Hold" when current year = start − 1
- [ ] Badges are recalculated from stored year values and the current date on every render — no manual refresh required
- [ ] Drinking window start and end year inputs are available on the Add Wine and Edit Wine forms (optional fields, integers in 1900–2200)

**Priority:** P1 | **Feature Ref:** F5

---

### US-5.2: Filter the Cellar by Readiness Status
**As a** wine collector (Claire), **I want to** filter my cellar list by readiness status (e.g., show only "Drink Now" wines), **so that** I can quickly find bottles that are at their peak when planning a dinner menu.

**Acceptance Criteria:**
- [ ] Readiness status (Drink Now, Hold, Approaching Peak, Past Window, No Window Set) is available as a filter dimension in the F3 filter panel
- [ ] The readiness filter uses the same badge logic as F5, computed client-side against the current date
- [ ] Multiple readiness statuses can be selected simultaneously (OR logic within the dimension)
- [ ] Selecting a readiness filter chip applies immediately and shows the correct filtered result count
- [ ] Clearing the readiness filter chip returns the full unfiltered list

**Priority:** P1 | **Feature Ref:** F5

---

## Epic 6: Collection Dashboard (F6)

*The default landing page — a real-time command center for the entire cellar.*

### US-6.1: View Summary Statistics on the Dashboard
**As a** wine collector (Marcus, Claire, or Jordan), **I want to** see key collection stats at the top of the dashboard when I open the app, **so that** I get an instant health check of my cellar without navigating anywhere.

**Acceptance Criteria:**
- [ ] The route `/` is the default landing page
- [ ] Five summary stat cards are displayed: Total bottles in cellar, Unique wine titles, Drink Now count, Approaching Peak count, and Wines with "Location Unknown" flag (if any)
- [ ] All stats are calculated server-side on each page load
- [ ] Each stat card links to `/cellar` with the appropriate pre-applied filter
- [ ] A "Location Unknown" warning banner appears when any wines have no assigned location, with a link to `/locations`
- [ ] When the collection has 0 wines, an empty state is shown with an onboarding prompt to add the first wine
- [ ] The dashboard loads within 3 seconds on a 4G mobile connection

**Priority:** P0 | **Feature Ref:** F6

---

### US-6.2: Browse the Drink Now Shelf
**As a** wine collector (Claire), **I want to** see a horizontal scrolling shelf of my "Drink Now" wines on the dashboard, **so that** I can immediately identify which bottles are at their peak and choose one to open tonight.

**Acceptance Criteria:**
- [ ] The "Drink Now" shelf displays wine cards for all wines where `drink_window_start ≤ current year ≤ drink_window_end`
- [ ] Shelf is sorted by `drink_window_end` ascending (soonest-expiring bottles appear first)
- [ ] Each card on the shelf links to the wine's detail page at `/wines/[id]`
- [ ] The shelf is horizontally scrollable on mobile (375 px viewport)
- [ ] If no wines are in the Drink Now state, the shelf shows an appropriate empty state
- [ ] Clicking the Drink Now count stat card links to `/cellar` pre-filtered to Drink Now status

**Priority:** P0 | **Feature Ref:** F6

---

### US-6.3: Explore Collection Breakdowns and Recent Activity
**As a** wine collector (Jordan or Claire), **I want to** see breakdowns of my collection by type, region, and decade, and browse recent additions and consumption events on the dashboard, **so that** I can understand my collection shape and quickly recall what was opened at recent gatherings.

**Acceptance Criteria:**
- [ ] Dashboard displays: "By Type" breakdown (bottle counts per wine type), "By Region" breakdown (top regions by bottle count), "By Decade" vintage histogram
- [ ] Dashboard displays: "Recently Added" — last 5 wines added to the collection
- [ ] Dashboard displays: "Recently Consumed" — last 5 bottle-removal events (Consumed **or** Gifted) with date and event type; both event types are included so gifted bottles appear in recent activity (consistent with Jordan's gifting workflow)
- [ ] Dashboard displays: "Highest Rated" — top 5 wines by latest tasting note rating
- [ ] Every breakdown row and activity item links to `/cellar` with the appropriate pre-applied filter
- [ ] All section data is calculated server-side on each page load

**Priority:** P0 | **Feature Ref:** F6

---

## Story Index

| Story ID | Title | Priority | Feature Ref | Primary Persona(s) |
|---|---|---|---|---|
| US-0.1 | Add a New Wine | P0 | F0 | Marcus, Claire, Jordan |
| US-0.2 | View Wine Detail | P0 | F0 | Marcus, Claire, Jordan |
| US-0.3 | Edit a Wine | P0 | F0 | Marcus, Claire |
| US-0.4 | Delete a Wine | P0 | F0 | Marcus, Claire, Jordan |
| US-1.1 | Increment and Decrement Bottle Quantity | P0 | F1 | Marcus |
| US-1.2 | Log a Bottle Event and View Event History | P0 | F1 | Marcus, Jordan |
| US-1.3 | Prompt to Add Tasting Note After Consumption or Gift | P0 | F1 | Claire, Jordan |
| US-2.1 | Create, Rename, and Delete Storage Locations | P0 | F2 | Marcus, Claire |
| US-2.2 | Assign a Location to a Wine | P0 | F2 | Marcus, Claire |
| US-2.3 | Handle Location Unknown Wines Gracefully | P0 | F2 | Claire |
| US-3.1 | Search and Filter the Cellar List | P1 | F3 | Marcus, Claire |
| US-3.2 | Manage Active Filters with Chips and Clear All | P1 | F3 | Claire |
| US-3.3 | Restore Filter State After Navigation | P1 | F3 | Claire |
| US-4.1 | Add a Tasting Note with Rating | P1 | F4 | Claire, Jordan |
| US-4.2 | View Tasting Note History on Wine Detail | P1 | F4 | Claire |
| US-4.3 | Configure Rating Scale | P1 | F4 | Claire |
| US-5.1 | View Readiness Badge on Wine Cards and Detail Page | P1 | F5 | Marcus, Claire |
| US-5.2 | Filter the Cellar by Readiness Status | P1 | F5 | Claire |
| US-6.1 | View Summary Statistics on the Dashboard | P0 | F6 | Marcus, Claire, Jordan |
| US-6.2 | Browse the Drink Now Shelf | P0 | F6 | Claire |
| US-6.3 | Explore Collection Breakdowns and Recent Activity | P0 | F6 | Jordan, Claire |

---

## Priority Definitions

| Priority | Label | Description |
|---|---|---|
| **P0** | Critical — MVP Blocker | App is non-functional or missing core value without this story. Must ship before any user testing. Features: F0, F1, F2, F6. |
| **P1** | High — Must Ship in MVP | Significantly improves usability; without it the app is functional but incomplete for key user workflows. Features: F3, F4, F5. |
| **P2** | Medium — Near-term | Valuable enhancement; deferred to a post-MVP milestone. No stories at this priority in current scope. |
| **P3** | Low — Backlog | Nice to have; no committed timeline. No stories at this priority in current scope. |

---

*Referenced documents: PRD-wineapp.md · FRD-wineapp.md · PERSONAS-wineapp.md · .planning/PROJECT.md*
*Downstream consumers: TechArch-wineapp.md, implementation phase agents*
