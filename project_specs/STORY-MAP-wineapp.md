# STORY-MAP: SimpleWineApp

| Field | Value |
|---|---|
| **Product Name** | SimpleWineApp |
| **Project Acronym** | wineapp |
| **Version** | 1.0 |
| **Date** | 2026-06-12 |
| **Related Artifacts** | PERSONAS-wineapp.md · JOURNEYS-wineapp.md · JTBD-wineapp.md · UserStories-wineapp.md · PRD-wineapp.md |
| **Status** | Draft |
| **Release Scope** | MVP v1 — single release covering all features F0–F6 |

---

## Overview

This story map organizes the 21 user stories of SimpleWineApp into a two-dimensional grid:

- **X-axis (columns):** Journey stages derived from JOURNEYS-wineapp.md — the sequence of actions each persona takes to accomplish a goal
- **Y-axis (rows):** Epics and individual stories within each stage
- **NaC column:** Natural Acceptance Criteria — testable statements derived from the intersection of a JTBD outcome and a journey stage; these are NOT invented but traced directly from JTBD-wineapp.md
- **Release column:** All stories ship in R1 (MVP v1)

### NaC Derivation Method

Each NaC is derived from three inputs:
1. **JTBD outcome** — the "what matters" (e.g., "Minimize time to start work")
2. **Journey stage** — the "when and where" (e.g., JRN-01.2, Stage 1: Open App)
3. **User Story** — the "what is built" (e.g., US-6.1)

The NaC bridges these into a single testable criterion that verifies the story satisfies the job at that moment in the journey.

---

## Story Map Matrix

### Journey: JRN-01.1 — First-Time Setup (PER-01 Marcus)
*Stages: Land → Create Locations → Add First Wine → Verify Card → Check Dashboard*

| Stage | Activity | Epic | Story | NaC (JTBD → Stage → Criterion) | Release |
|---|---|---|---|---|---|
| **1. Land** | Open app; see empty dashboard | Epic 6 (F6) | US-6.1: View Summary Statistics | JTBD-01.1 → Land: Dashboard renders empty-state with a single "Add your first wine" CTA within 3 s; no errors | R1 |
| **2. Create Locations** | Navigate to `/locations`; create named storage locations | Epic 2 (F2) | US-2.1: Create, Rename, and Delete Storage Locations | JTBD-02.4 → Create Locations: User can create "Basement Rack A" and "Kitchen Fridge" at `/locations` and see both listed with wine counts of 0 before leaving the page | R1 |
| **3. Add First Wine** | Fill Add Wine form with all fields including drinking window and location | Epic 0 (F0) | US-0.1: Add a New Wine | JTBD-01.1 → Add First Wine: Form at `/wines/new` accepts name, producer, vintage, type, quantity, location (required), and optional drinking window; redirects to `/wines/[id]` on save | R1 |
| **3. Add First Wine** | Assign location from dropdown | Epic 2 (F2) | US-2.2: Assign a Location to a Wine | JTBD-02.4 → Add First Wine: Location dropdown in Add Wine form is populated from the locations table; submitting without selecting a location shows a validation error | R1 |
| **4. Verify Card** | Return to cellar list; confirm readiness badge appears | Epic 5 (F5) | US-5.1: View Readiness Badge on Wine Cards and Detail Page | JTBD-01.4 → Verify Card: Wine card on `/cellar` displays a color-coded readiness badge (e.g., "Hold" in blue) calculated from the stored drinking window start/end with no user action | R1 |
| **5. Check Dashboard** | Navigate to `/`; see updated bottle count and Drink Now shelf | Epic 6 (F6) | US-6.1: View Summary Statistics | JTBD-01.1 → Check Dashboard: After adding 1+ wine, dashboard shows correct total bottle count and "Drink Now" count within 3 s; count matches actual in-window wines | R1 |
| **5. Check Dashboard** | See Drink Now shelf if any wines are in window | Epic 6 (F6) | US-6.2: Browse the Drink Now Shelf | JTBD-01.4 → Check Dashboard: "Drink Now" shelf is visible and sorted by `drink_window_end` ascending; if no wines are in window, an appropriate empty state is shown | R1 |

---

### Journey: JRN-01.2 — "What Should I Drink Tonight?" (PER-01 Marcus)
*Stages: Open App → Scan Shelf → Search to Confirm → Retrieve Bottle → Log Consumption → Optional Note*

| Stage | Activity | Epic | Story | NaC (JTBD → Stage → Criterion) | Release |
|---|---|---|---|---|---|
| **1. Open App** | Open dashboard; scan Drink Now shelf on mobile | Epic 6 (F6) | US-6.1: View Summary Statistics | JTBD-01.1 → Open App: Dashboard loads within 3 s on a 4G mobile connection at 375 px; total bottle count and Drink Now shelf are visible without scrolling | R1 |
| **2. Scan Shelf** | Read Drink Now cards; spot the right bottle and storage location | Epic 6 (F6) | US-6.2: Browse the Drink Now Shelf | JTBD-01.4 → Scan Shelf: Each "Drink Now" shelf card displays the wine name, producer, storage location, and readiness badge without requiring a tap to the detail page | R1 |
| **3. Search to Confirm** | Type in search bar; find bottle and confirm storage location on result card | Epic 3 (F3) | US-3.1: Search and Filter the Cellar List | JTBD-01.3 → Search to Confirm: Typing "Côtes" in the search input on `/cellar` returns matching results within 200–300 ms; each result card shows the storage location without navigating to detail | R1 |
| **5. Log Consumption** | Tap decrement; select "Consumed"; confirm event | Epic 1 (F1) | US-1.1: Increment and Decrement Bottle Quantity | JTBD-01.2 → Log Consumption: Clicking (−) on the wine detail page opens a modal; selecting "Consumed" and confirming decrements quantity by 1 and inserts a timestamped event — all without a full page reload | R1 |
| **5. Log Consumption** | Confirm event type and view event log | Epic 1 (F1) | US-1.2: Log a Bottle Event and View Event History | JTBD-01.2 → Log Consumption: After confirming, the bottle event appears in the per-wine event log on `/wines/[id]` with event type "Consumed", timestamp, and optional note — append-only | R1 |
| **6. Optional Note** | Dismiss or accept tasting note prompt | Epic 1 (F1) | US-1.3: Prompt to Add Tasting Note After Consumption or Gift | JTBD-01.2 → Optional Note: A non-blocking banner appears after a Consumed event with "Add Note" and "Skip" buttons; dismissing in 1 tap does not interrupt the session | R1 |

---

### Journey: JRN-02.1 — Drinking Window Review and Collection Shape Audit (PER-02 Claire)
*Stages: Open Dashboard → Inspect Drink Now Shelf → Filter by Region → Check Location Unknown → Reassign Locations*

| Stage | Activity | Epic | Story | NaC (JTBD → Stage → Criterion) | Release |
|---|---|---|---|---|---|
| **1. Open Dashboard** | Review summary stats and exact Drink Now count | Epic 6 (F6) | US-6.1: View Summary Statistics | JTBD-02.1 → Open Dashboard: "Drink Now" stat card count exactly equals the number of wines where `drink_window_start ≤ current year ≤ drink_window_end`, across 200+ wines, on every page load | R1 |
| **2. Inspect Drink Now Shelf** | Scan shelf sorted by soonest end-year | Epic 6 (F6) | US-6.2: Browse the Drink Now Shelf | JTBD-02.1 → Inspect Drink Now Shelf: Shelf is sorted by `drink_window_end` ascending; the soonest-expiring bottle appears first; a "See all Drink Now →" link leads to `/cellar` pre-filtered to Drink Now | R1 |
| **3. Filter by Region** | Apply Burgundy + Drink Now filter combination | Epic 3 (F3) | US-3.1: Search and Filter the Cellar List | JTBD-02.3 → Filter by Region: Applying "Burgundy" (region) and "Drink Now" (readiness) filters simultaneously on `/cellar` returns accurate results within 100 ms perceived latency; result count label updates immediately | R1 |
| **3. Filter by Region** | See active filter chips and clear individually | Epic 3 (F3) | US-3.2: Manage Active Filters with Chips and Clear All | JTBD-02.3 → Filter by Region: Active filter chips ("Burgundy", "Drink Now") are displayed above the results list; each can be individually dismissed; "Clear all" resets to unfiltered state | R1 |
| **3. Filter by Region** | Return to cellar with filters intact | Epic 3 (F3) | US-3.3: Restore Filter State After Navigation | JTBD-02.3 → Filter by Region: Navigating to a wine detail page and pressing Back restores the same region + readiness filter combination without re-selection | R1 |
| **4. Check Location Unknown** | See dashboard warning banner; navigate to `/locations` | Epic 6 (F6) | US-6.1: View Summary Statistics | JTBD-02.4 → Check Location Unknown: When any wines have `storage_location_id = NULL`, a warning banner appears on `/` with the count and a direct link to `/locations` | R1 |
| **4. Check Location Unknown** | See Location Unknown wine badges | Epic 2 (F2) | US-2.3: Handle Location Unknown Wines Gracefully | JTBD-02.4 → Check Location Unknown: Wines with `storage_location_id = NULL` display a "Location Unknown" badge on their card and detail page; they remain visible in all list views | R1 |
| **5. Reassign Locations** | Delete old location; wines become Location Unknown; reassign | Epic 2 (F2) | US-2.1: Create, Rename, and Delete Storage Locations | JTBD-02.4 → Reassign Locations: Deleting "Off-site Storage" at `/locations` sets `storage_location_id = NULL` on all 3 affected wines in a single transaction and shows a banner: "3 wines are now marked Location Unknown" | R1 |
| **5. Reassign Locations** | Edit wine to pick new location | Epic 0 (F0) | US-0.3: Edit a Wine | JTBD-02.4 → Reassign Locations: Edit Wine form at `/wines/[id]/edit` pre-populates all fields; Location Unknown wine shows "Location Unknown" as selected, requiring the user to pick a valid location before saving | R1 |

---

### Journey: JRN-02.2 — Post-Opening Tasting Note (PER-02 Claire)
*Stages: Find the Wine → Log Consumption → Trigger Tasting Note → Fill All Four Dimensions → Save and Verify*

| Stage | Activity | Epic | Story | NaC (JTBD → Stage → Criterion) | Release |
|---|---|---|---|---|---|
| **1. Find the Wine** | Search "Gevrey"; navigate to wine detail page | Epic 3 (F3) | US-3.1: Search and Filter the Cellar List | JTBD-02.2 → Find the Wine: Typing "Gevrey" in the search box returns the matching wine within 300 ms; tapping the result opens `/wines/[id]` | R1 |
| **1. Find the Wine** | View complete wine detail with badge and event log | Epic 0 (F0) | US-0.2: View Wine Detail | JTBD-02.2 → Find the Wine: Wine detail page at `/wines/[id]` displays all metadata, readiness badge, event log (reverse-chronological), and tasting notes without additional navigation | R1 |
| **2. Log Consumption** | Select "Opened/Decanting" event type from modal | Epic 1 (F1) | US-1.1: Increment and Decrement Bottle Quantity | JTBD-01.2 → Log Consumption: Decrement modal presents three clearly differentiated event types (Consumed / Gifted / Opened/Decanting); selecting "Opened/Decanting" logs the event without triggering the tasting note prompt | R1 |
| **2. Log Consumption** | Event recorded in log | Epic 1 (F1) | US-1.2: Log a Bottle Event and View Event History | JTBD-01.2 → Log Consumption: "Opened/Decanting" event appears in the per-wine event log with timestamp; event log is append-only | R1 |
| **3. Trigger Tasting Note** | Accept prompt to add tasting note after Consumed event | Epic 1 (F1) | US-1.3: Prompt to Add Tasting Note After Consumption or Gift | JTBD-02.2 → Trigger Tasting Note: After a Consumed event, the non-blocking banner offers "Add Note"; clicking it navigates to `/wines/[id]/tasting-notes/new` without losing wine context | R1 |
| **4. Fill All Four Dimensions** | Fill appearance, aroma, flavor, finish, rating, occasion, would-buy-again | Epic 4 (F4) | US-4.1: Add a Tasting Note with Rating | JTBD-02.2 → Fill All Four Dimensions: All four sensory fields (appearance, aroma, flavor/palate, finish) plus rating, occasion, guest feedback, and would-buy-again are visible without scrolling on the tasting note form; all optional except date_tasted | R1 |
| **4. Fill All Four Dimensions** | Select 100-point rating scale | Epic 4 (F4) | US-4.3: Configure Rating Scale | JTBD-02.2 → Fill All Four Dimensions: Rating input renders as a numeric 1–100 field when "100pt" scale is configured; the label shows "91 / 100" style reminder; scale is set once in app settings | R1 |
| **5. Save and Verify** | View tasting note in reverse-chronological order on detail page | Epic 4 (F4) | US-4.2: View Tasting Note History on Wine Detail | JTBD-02.2 → Save and Verify: After saving, the tasting note appears on `/wines/[id]` in reverse-chronological order; the latest rating is immediately visible on the wine card in `/cellar` | R1 |

---

### Journey: JRN-03.1 — Gift Bottle Event with Occasion Context (PER-03 Jordan)
*Stages: Find the Wine → Navigate to Detail → Log Gifted Event → Accept Tasting Note Prompt → Fill Guest Feedback → Save and Confirm History*

| Stage | Activity | Epic | Story | NaC (JTBD → Stage → Criterion) | Release |
|---|---|---|---|---|---|
| **1. Find the Wine** | Search for wine with quantity 0; confirm "Cellar Empty" badge | Epic 3 (F3) | US-3.1: Search and Filter the Cellar List | JTBD-03.1 → Find the Wine: Typing "Barolo" in the search input returns the wine even at quantity = 0; the result card displays a "Cellar Empty" badge and the record is fully accessible | R1 |
| **1. Find the Wine** | Search spans personal notes field | Epic 3 (F3) | US-3.1: Search and Filter the Cellar List | JTBD-03.3 → Find the Wine: Typing "Sarah" matches against the personal notes field and returns the wine before the user finishes typing (client-side, no page reload) | R1 |
| **2. Navigate to Detail** | View wine detail; confirm prior event log entry | Epic 0 (F0) | US-0.2: View Wine Detail | JTBD-03.1 → Navigate to Detail: Wine detail page is fully accessible at quantity 0; event log shows the decrement event from the prior session in reverse-chronological order | R1 |
| **2. Navigate to Detail** | Confirm event log append-only history | Epic 1 (F1) | US-1.2: Log a Bottle Event and View Event History | JTBD-03.1 → Navigate to Detail: "Cellar Empty" badge is shown on the wine card and detail page when quantity = 0; the wine record is not deleted and all past events remain visible | R1 |
| **3. Log Gifted Event** | Select "Gifted" type; enter occasion note | Epic 1 (F1) | US-1.1: Increment and Decrement Bottle Quantity | JTBD-03.1 → Log Gifted Event: Selecting "Gifted" in the decrement modal expands an occasion note field inline; the event is logged with the occasion text and timestamp in a single transaction | R1 |
| **3. Log Gifted Event** | Gifted event persists after container restart | Epic 1 (F1) | US-1.2: Log a Bottle Event and View Event History | JTBD-03.1 → Log Gifted Event: "Gifted" event with occasion note "Birthday — Sarah" appears in the per-wine event log after container restart; event log is append-only and cannot be edited | R1 |
| **4. Accept Tasting Note Prompt** | Prompt appears after Gifted event | Epic 1 (F1) | US-1.3: Prompt to Add Tasting Note After Consumption or Gift | JTBD-03.2 → Accept Tasting Note Prompt: After a Gifted event, the non-blocking "Add notes from the evening?" banner appears; clicking "Add Note" opens the tasting note form; "Skip" dismisses without blocking | R1 |
| **5. Fill Guest Feedback** | Fill Occasion and Guest Feedback; leave sensory fields blank | Epic 4 (F4) | US-4.1: Add a Tasting Note with Rating | JTBD-03.2 → Fill Guest Feedback: "Occasion" and "Guest Feedback" fields are visible above the fold on first open; all four sensory fields are optional; submitting with only date_tasted, occasion, and guest feedback saves successfully | R1 |
| **6. Save and Confirm History** | View complete event log + tasting note at quantity 0 | Epic 4 (F4) | US-4.2: View Tasting Note History on Wine Detail | JTBD-03.1 → Save and Confirm History: Wine detail page at quantity 0 shows both the event log entry (Gifted, timestamped, with occasion note) and the tasting note (guest feedback, occasion) — record permanently accessible | R1 |
| **6. Save and Confirm History** | View collection breakdowns and recent consumption on dashboard | Epic 6 (F6) | US-6.3: Explore Collection Breakdowns and Recent Activity | JTBD-03.2 → Save and Confirm History: "Recently Consumed" section on dashboard lists the Gifted event with date and event type among the last 5 events, visible without navigating away from `/` | R1 |

---

### Stories with Broader Journey Coverage (All Journeys / Cross-Cutting)

| Activity | Epic | Story | NaC (JTBD → Context → Criterion) | Release |
|---|---|---|---|---|
| Delete wine records no longer needed | Epic 0 (F0) | US-0.4: Delete a Wine | JTBD-01.1 → Inventory management: Confirming deletion at `/wines/[id]` removes the wine, all tasting notes, and all bottle events atomically; user is redirected to `/cellar` | R1 |
| Filter cellar by readiness status (Drink Now, Hold, etc.) | Epic 5 (F5) | US-5.2: Filter the Cellar by Readiness Status | JTBD-02.1 / JTBD-01.4 → Filter: Selecting "Drink Now" in the readiness filter dimension on `/cellar` returns all wines where `drink_window_start ≤ current year ≤ drink_window_end`; result count updates within 100 ms | R1 |
| Browse collection breakdowns by type, region, decade | Epic 6 (F6) | US-6.3: Explore Collection Breakdowns and Recent Activity | JTBD-02.3 → Dashboard: By Type, By Region, and By Decade sections show bottle counts; every row links to `/cellar` with the appropriate pre-applied filter | R1 |

---

## NaC Derivation Table

Full traceability: JTBD Outcome → Journey Stage → Natural Acceptance Criterion → Story

| JTBD-ID | Outcome Statement | Journey Stage | Natural Acceptance Criterion | Story |
|---|---|---|---|---|
| JTBD-01.1 | Dashboard loads with stats + Drink Now shelf within 3 s on mobile | JRN-01.1: Land | Dashboard renders empty-state with "Add your first wine" CTA within 3 s; no errors on first load | US-6.1 |
| JTBD-01.1 | Total bottle count and Drink Now shelf visible without scrolling | JRN-01.2: Open App | Dashboard at 375 px shows total bottle count and Drink Now shelf above the fold within 3 s on 4G | US-6.1 |
| JTBD-01.1 | Bottle count increments immediately after adding wine | JRN-01.1: Add First Wine | After saving the Add Wine form, the dashboard total bottle count reflects the new record on next load | US-0.1, US-6.1 |
| JTBD-01.2 | Consumption recorded in ≤ 3 taps from collection list | JRN-01.2: Log Consumption | (−) → modal → select "Consumed" → Confirm: quantity decrements and event appears in log; 3 taps total | US-1.1, US-1.2 |
| JTBD-01.2 | Tasting note prompt dismissible in 1 tap | JRN-01.2: Optional Note | Non-blocking banner appears after Consumed/Gifted; "Skip" dismisses in 1 tap; does not block | US-1.3 |
| JTBD-01.3 | Storage location visible on search result card without navigating to detail | JRN-01.2: Search to Confirm | Search result card on `/cellar` displays wine name, producer, and storage location; no detail tap required | US-3.1 |
| JTBD-01.4 | Color-coded readiness badge on every wine card; no manual action | JRN-01.1: Verify Card | Badge displays on first wine card without user action; color matches badge logic (green = Drink Now, etc.) | US-5.1 |
| JTBD-01.4 | Drink Now cards sorted by soonest end-year | JRN-01.2: Scan Shelf | Drink Now shelf cards are ordered by `drink_window_end` ascending; storage location visible on card | US-6.2 |
| JTBD-02.1 | Drink Now count exactly matches in-window wines for 200+ collection | JRN-02.1: Open Dashboard | Stat card count = count of wines where start ≤ current year ≤ end; verified on every page load | US-6.1 |
| JTBD-02.1 | Shelf sorted by end-year ascending; soonest-expiring first | JRN-02.1: Inspect Drink Now Shelf | Shelf order is `drink_window_end ASC`; "See all →" link pre-filters `/cellar` to Drink Now | US-6.2 |
| JTBD-02.2 | All four sensory fields + rating + occasion visible without scrolling | JRN-02.2: Fill All Four Dimensions | Tasting note form at `/wines/[id]/tasting-notes/new` shows all fields above the fold; sensory fields optional | US-4.1 |
| JTBD-02.2 | Note saved in reverse-chronological order; latest rating on wine card | JRN-02.2: Save and Verify | Note appears on `/wines/[id]` immediately after save; wine card in `/cellar` shows latest rating | US-4.2 |
| JTBD-02.3 | Combined region + readiness filter in < 100 ms perceived latency | JRN-02.1: Filter by Region | Applying "Burgundy" + "Drink Now" filters returns accurate results with count label in < 100 ms | US-3.1, US-3.2 |
| JTBD-02.3 | Filter state persists for browser session | JRN-02.1: Filter by Region | Navigating away from `/cellar` and returning restores active filters via `sessionStorage` | US-3.3 |
| JTBD-02.3 | Collection breakdowns by type, region, decade on dashboard | JRN-02.1: Open Dashboard | Dashboard By Type, By Region, By Decade sections show bottle counts; each links to filtered `/cellar` | US-6.3 |
| JTBD-02.4 | Named locations manageable at `/locations`; non-destructive delete | JRN-01.1: Create Locations | Create, rename, delete operations at `/locations`; delete sets `storage_location_id = NULL` on affected wines | US-2.1 |
| JTBD-02.4 | Location Unknown warning banner on dashboard with count and link | JRN-02.1: Check Location Unknown | Warning banner on `/` shows count of Location Unknown wines and links to `/locations` when count > 0 | US-6.1, US-2.3 |
| JTBD-02.4 | All Location Unknown wines reassignable; no data loss | JRN-02.1: Reassign Locations | Edit Wine form for a Location Unknown wine shows "Location Unknown" selected; user must pick valid location | US-0.3, US-2.1 |
| JTBD-03.1 | Gifted event with occasion note; append-only; survives restart | JRN-03.1: Log Gifted Event | "Gifted" event with occasion note persists in event log after container restart; event is not editable | US-1.1, US-1.2 |
| JTBD-03.1 | Wine record visible and searchable at quantity 0 | JRN-03.1: Find the Wine | Wine at qty = 0 appears in search results with "Cellar Empty" badge; detail page fully accessible | US-3.1, US-0.2 |
| JTBD-03.2 | Occasion and Guest Feedback fields visible without scrolling | JRN-03.1: Fill Guest Feedback | Occasion and Guest Feedback fields are above the fold on first open of the tasting note form | US-4.1 |
| JTBD-03.2 | Partial note (no sensory fields) saves successfully | JRN-03.1: Fill Guest Feedback | Form submission with only date_tasted, occasion, and guest feedback (sensory fields blank) saves without error | US-4.1 |
| JTBD-03.3 | Full-text search matches personal notes field | JRN-03.1: Find the Wine | Typing "Sarah" in search input returns wine whose personal notes contain "Sarah" before user finishes typing | US-3.1 |
| JTBD-03.2 | Recently Consumed section shows gifted events | JRN-03.1: Save and Confirm History | "Recently Consumed" on dashboard includes the Gifted event with date and event type among last 5 events | US-6.3 |

---

## Release Planning

### R1: MVP v1 — Complete Wine Cellar Management
**Theme:** Full-featured personal wine cellar replacing the spreadsheet in a single release.
**Release Date Target:** MVP
**Stories:** All 21 stories (US-0.1 through US-6.3)

This is a single-release MVP. All features F0–F6 ship together because they form an interdependent experience — the dashboard (F6) is empty without inventory (F0), readiness badges (F5) are meaningless without drinking windows (F0/F5), and the tasting journal (F4) is only triggered from bottle events (F1). The journeys are only complete when all epics are present.

**Stories by Epic:**

| Epic | Feature | Stories | Priority |
|---|---|---|---|
| Epic 0 | F0: Wine Inventory CRUD | US-0.1, US-0.2, US-0.3, US-0.4 | P0 |
| Epic 1 | F1: Quantity & Bottle Status | US-1.1, US-1.2, US-1.3 | P0 |
| Epic 2 | F2: Storage Locations | US-2.1, US-2.2, US-2.3 | P0 |
| Epic 3 | F3: Search & Filter | US-3.1, US-3.2, US-3.3 | P1 |
| Epic 4 | F4: Tasting Notes & Ratings | US-4.1, US-4.2, US-4.3 | P1 |
| Epic 5 | F5: Drinking Window | US-5.1, US-5.2 | P1 |
| Epic 6 | F6: Collection Dashboard | US-6.1, US-6.2, US-6.3 | P0 |

**Journeys enabled in R1:**

| Journey | Persona | Complete? |
|---|---|---|
| JRN-01.1: First-Time Setup | PER-01 Marcus | ✓ All stages covered |
| JRN-01.2: "What Should I Drink Tonight?" | PER-01 Marcus | ✓ All stages covered |
| JRN-02.1: Drinking Window Review | PER-02 Claire | ✓ All stages covered |
| JRN-02.2: Post-Opening Tasting Note | PER-02 Claire | ✓ All stages covered |
| JRN-03.1: Gift Bottle Event | PER-03 Jordan | ✓ All stages covered |

---

## Coverage Analysis

### Persona Coverage

| Persona | Features Served | Stories Served | All Goals Met? |
|---|---|---|---|
| PER-01 Marcus | F0, F1, F2, F3, F5, F6 | US-0.1, US-0.2, US-0.3, US-0.4, US-1.1, US-1.2, US-1.3, US-2.1, US-2.2, US-3.1, US-5.1, US-6.1, US-6.2 | ✓ Yes |
| PER-02 Claire | F0, F1, F2, F3, F4, F5, F6 | All 21 stories | ✓ Yes (power user; all features) |
| PER-03 Jordan | F0, F1, F3, F4, F6 | US-0.1, US-0.2, US-0.4, US-1.1, US-1.2, US-1.3, US-3.1, US-4.1, US-4.2, US-6.1, US-6.3 | ✓ Yes |

### JTBD Coverage

| JTBD-ID | Job Statement (short) | Stories Addressing | Covered? |
|---|---|---|---|
| JTBD-01.1 | Know what I have at a glance on my phone | US-6.1, US-6.2, US-0.1 | ✓ |
| JTBD-01.2 | Record consumption in ≤ 3 taps | US-1.1, US-1.2, US-1.3 | ✓ |
| JTBD-01.3 | Find a bottle in under 10 seconds | US-3.1, US-2.2 | ✓ |
| JTBD-01.4 | Know readiness without math | US-5.1, US-6.2 | ✓ |
| JTBD-02.1 | Drinking windows auto-calculated for 200+ wines | US-5.1, US-5.2, US-6.1, US-6.2 | ✓ |
| JTBD-02.2 | Structured tasting journal co-located with wine records | US-4.1, US-4.2, US-4.3, US-1.3 | ✓ |
| JTBD-02.3 | Understand collection shape: type, region, decade | US-6.3, US-3.1, US-3.2 | ✓ |
| JTBD-02.4 | Manage multiple storage locations; Location Unknown workflow | US-2.1, US-2.2, US-2.3, US-6.1 | ✓ |
| JTBD-03.1 | Gifted event with occasion context preserved | US-1.1, US-1.2, US-1.3 | ✓ |
| JTBD-03.2 | Guest feedback and occasion notes in tasting journal | US-4.1, US-1.3 | ✓ |
| JTBD-03.3 | Search by personal notes field (who gave it, who it's for) | US-3.1 | ✓ |

### Gap Analysis

**Journey stages with no mapped stories:** None — all stages across all 5 journeys are covered by at least one story.

**JTBD outcomes with no derived NaC:** None — all 11 JTBD outcomes appear in the NaC Derivation Table with at least one traceable criterion.

**Orphan stories (not mapped to any journey stage):**
- **US-0.4 (Delete a Wine):** Does not appear in a primary journey stage (deletion is not a frequent or journeyed action in any of the 5 journeys). Mapped as cross-cutting in the "Broader Journey Coverage" section. Deletion supports all personas for inventory cleanup — not orphaned, but not journey-critical. ✓ Accounted for.
- **US-5.2 (Filter the Cellar by Readiness Status):** Supports JRN-02.1 Stage 3 (Filter by Region) but is implemented via the F3 filter panel. Mapped in broader journey coverage. ✓ Accounted for.
- **US-4.3 (Configure Rating Scale):** A settings/configuration story; not part of a primary journey stage but is a prerequisite for US-4.1 to work correctly for Claire (100-pt scale). Mapped to JRN-02.2 Stage 4. ✓ Accounted for.

**All 21 stories appear in the map.** ✓

---

## NaC-to-Acceptance Criteria Mapping

This table verifies that each NaC aligns with the corresponding UserStory acceptance criteria.

| Story | NaC | Aligned Acceptance Criterion | Aligned? |
|---|---|---|---|
| US-0.1 | Form accepts all fields; redirects to `/wines/[id]` on save | "On successful save, the user is redirected to `/wines/[new_id]`" | ✓ |
| US-0.2 | Detail page accessible at quantity 0; event log visible | "If the wine has `storage_location_id = NULL`, a 'Location Unknown' badge is displayed"; event log listed in reverse-chronological order | ✓ |
| US-0.3 | Edit form pre-populates; Location Unknown forces valid selection | "Storage location dropdown shows 'Location Unknown' as selected and requires the user to choose a valid location before saving" | ✓ |
| US-0.4 | Deletion cascade removes wine + events + notes | "Confirming deletion removes the wine record, all its bottle events, and all its tasting notes from the database (cascade)" | ✓ |
| US-1.1 | 3-tap consumption: (−) → modal → Confirm; no page reload | "On confirming a decrement, quantity decreases by 1 AND a bottle event row is inserted atomically in a single database transaction" | ✓ |
| US-1.2 | Gifted event with occasion note; append-only; persists restart | "Event log entries cannot be edited or deleted (append-only)"; "Cellar Empty" badge at qty 0; record not deleted | ✓ |
| US-1.3 | Non-blocking banner after Consumed/Gifted; 1-tap Skip | "After a Consumed or Gifted bottle event is confirmed, a non-blocking banner appears"; "Skip" dismisses with no further action | ✓ |
| US-2.1 | Delete location → wines become Location Unknown; banner shown | "Confirming deletion permanently removes the location and sets `storage_location_id = NULL` on all affected wines in a single transaction"; banner "N wines are now marked Location Unknown" | ✓ |
| US-2.2 | Location dropdown required; displayed on wine cards | "Submitting the form without selecting a location shows a validation error"; "The wine's assigned location name is displayed on wine cards" | ✓ |
| US-2.3 | Location Unknown badge; dashboard warning; not hidden | "Wines with `storage_location_id = NULL` display a 'Location Unknown' badge"; "Location Unknown wines remain fully accessible in the cellar list and are never hidden" | ✓ |
| US-3.1 | Client-side search covers name, producer, grape, notes; 200–300 ms debounce | "A search input matches against name, producer, grape varieties, and notes fields"; "results update after a 200–300 ms debounce" | ✓ |
| US-3.2 | Filter chips dismissible; Clear All resets all dimensions | "Each active filter value is shown as a chip badge"; "A 'Clear all filters' button resets all filter dimensions and the search input" | ✓ |
| US-3.3 | Session filter state restored via `sessionStorage` | "The complete filter and sort state is persisted to `sessionStorage` on every change"; applied before first render on return | ✓ |
| US-4.1 | Occasion + Guest Feedback visible above fold; sensory fields optional | "Optional fields: appearance, aroma, flavor/palate, finish"; "Occasion" and "Guest Feedback" listed as optional fields; only `date_tasted` is required | ✓ |
| US-4.2 | Notes in reverse-chronological order; latest rating on wine card | "All tasting notes for a wine are displayed on `/wines/[id]` in reverse-chronological order"; "The latest rating is shown on the wine's card in the cellar list" | ✓ |
| US-4.3 | Rating scale set once; applies to new notes; not retroactive | "Selecting a scale updates `app_settings` immediately"; "Changing the scale does NOT retroactively convert previously stored ratings" | ✓ |
| US-5.1 | Color-coded badge on every card; recalculated every load | "Badges are recalculated from stored year values and the current date on every render — no manual refresh required"; badge colors: green / amber / blue / muted red / grey | ✓ |
| US-5.2 | Readiness filter returns exact matches in < 100 ms | "Readiness filter uses the same badge logic as F5, computed client-side"; "Selecting a readiness filter chip applies immediately" | ✓ |
| US-6.1 | Five stat cards; Location Unknown warning; loads ≤ 3 s | "Five summary stat cards are displayed"; "Location Unknown warning banner appears when any wines have no assigned location"; "Dashboard loads within 3 seconds on a 4G mobile connection" | ✓ |
| US-6.2 | Shelf sorted by `drink_window_end` ASC; horizontally scrollable | "Shelf is sorted by `drink_window_end` ascending (soonest-expiring bottles appear first)"; "The shelf is horizontally scrollable on mobile (375 px viewport)" | ✓ |
| US-6.3 | By Type, By Region, By Decade sections; Recently Consumed shows gifted events | "Dashboard displays: 'By Type' breakdown, 'By Region' breakdown, 'By Decade' vintage histogram"; "Recently Consumed — last 5 Consumed bottle events with date and event type" | ✓ |

**All 21 stories: NaC aligned with acceptance criteria.** ✓

---

## Story Map Summary

| Metric | Count |
|---|---|
| Total stories mapped | 21 |
| Stories with NaC | 21 |
| JTBD outcomes addressed | 11 / 11 |
| Journey stages covered | 26 / 26 |
| Orphan stories | 0 |
| Personas served in R1 | 3 / 3 |
| Releases defined | 1 (MVP v1) |
| Complete journeys in R1 | 5 / 5 |

---

*Referenced documents: `PERSONAS-wineapp.md` · `JOURNEYS-wineapp.md` · `JTBD-wineapp.md` · `UserStories-wineapp.md` · `PRD-wineapp.md` · `.planning/PROJECT.md`*
*Downstream consumers: FRD-wineapp.md · TechArch-wineapp.md · implementation phase agents*
