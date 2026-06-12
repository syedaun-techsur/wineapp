# UX Mockup — SimpleWineApp (wineapp)

**Project:** SimpleWineApp  
**Generated:** 2026-06-12  
**Based on:** UserStories-wineapp.md, PRD-wineapp.md, FRD-wineapp.md, JOURNEYS-wineapp.md  
**Routes covered:** `/` · `/cellar` · `/wines/new` · `/wines/[id]` · `/wines/[id]/edit` · `/wines/[id]/tasting-notes/new` · `/locations`

---

## UX Approach

SimpleWineApp is a **mobile-first, single-user personal tool** — no login, no multi-tenant overhead. The UX philosophy is:

1. **Speed over depth.** The most frequent interactions (glance at shelf, log a consumed bottle, search by name) must complete in ≤ 3 taps from the landing page.
2. **Progressive disclosure.** Forms present required fields first; optional metadata (purchase info, notes) follows. Empty optional sections are collapsed by default on detail views.
3. **Persistent context.** Navigation away from a filtered list restores the filter state (sessionStorage). The wine name/vintage is always visible in form headers so the user knows what they're editing.
4. **Readiness as the primary signal.** Readiness badges appear on every wine card, always current, never requiring manual recalculation. This is the app's core value differentiator.
5. **Non-destructive safety rails.** Deleting a location doesn't destroy wine records; quantity can't go below 0; all bottle events and tasting notes are append-only. Confirmations are required for destructive actions.

---

## Design System Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--color-bg` | `#0A0A0A` | Page background (nav, chrome) |
| `--color-surface` | `#FAFAF7` | Card / form surface (Bone) |
| `--color-accent` | `#FBCA5C` | Gold accent — CTAs, active states (≤ 10% of any view) |
| `--color-text` | `#1A1A1A` | Body text on Bone |
| `--color-text-inv` | `#FAFAF7` | Text on dark bg |
| `--badge-drink-now` | `#22C55E` | Drink Now badge |
| `--badge-approaching` | `#F59E0B` | Approaching Peak badge |
| `--badge-hold` | `#3B82F6` | Hold badge |
| `--badge-past` | `#EF4444` | Past Window badge |
| `--badge-neutral` | `#9CA3AF` | No Window Set badge |
| `--badge-empty` | `#6B7280` | Cellar Empty badge |
| `--font-display` | Montserrat 900 | Page titles, stat numbers |
| `--font-body` | Open Sans | All body copy, form labels |
| `--font-label` | JetBrains Mono, uppercase | Section labels, chip text |
| `--radius-btn` | 2px | All button border-radius |

---

## Navigation Structure

All navigation links resolve only to implemented routes. No dead links.

```
┌─────────────────────────────────┐
│  NAV (persistent, top or side)  │
│  ● Dashboard        /           │
│  ● My Cellar        /cellar     │
│  ● Add Wine         /wines/new  │
│  ● Locations        /locations  │
└─────────────────────────────────┘
```

**Mobile nav:** Collapsible hamburger on 375 px. Bottom tab bar considered but hamburger chosen to maximize content area — wine cards need full width.

**Desktop nav (≥ 1024 px):** Persistent left sidebar, 220 px wide.

---

## Readiness Badge Reference

Used on every wine card, detail page, and dashboard shelf:

| Label | Color | Hex | Condition |
|-------|-------|-----|-----------|
| DRINK NOW | Green | `#22C55E` | start ≤ current year ≤ end |
| APPROACHING PEAK | Amber | `#F59E0B` | current year = start − 1 |
| HOLD | Blue | `#3B82F6` | current year < start (not start−1) |
| PAST WINDOW | Red | `#EF4444` | current year > end |
| NO WINDOW SET | Grey | `#9CA3AF` | no start/end |
| CELLAR EMPTY | Dark Grey | `#6B7280` | quantity = 0 |
| LOCATION UNKNOWN | Amber | `#F59E0B` | storage_location_id = NULL |

---

## Screen & Flow Index

| ID | Name | Route | User Stories |
|----|------|-------|-------------|
| Screen-00 | Dashboard | `/` | US-6.1, US-6.2, US-6.3, US-2.3 |
| Screen-01 | Cellar List | `/cellar` | US-3.1, US-3.2, US-3.3, US-5.1, US-5.2 |
| Screen-02 | Wine Detail | `/wines/[id]` | US-0.2, US-0.4, US-1.1, US-1.2, US-1.3, US-4.2, US-5.1 |
| Screen-03 | Add Wine | `/wines/new` | US-0.1, US-2.2, US-5.1 |
| Screen-04 | Edit Wine | `/wines/[id]/edit` | US-0.3, US-2.2, US-2.3, US-5.1 |
| Screen-05 | Tasting Note Form | `/wines/[id]/tasting-notes/new` | US-4.1, US-4.3 |
| Screen-06 | Storage Locations | `/locations` | US-2.1, US-2.2, US-2.3 |

| ID | Flow | Journeys |
|----|------|---------|
| Flow-00 | First-Time Setup | JRN-01.1 |
| Flow-01 | What Should I Drink Tonight | JRN-01.2 |
| Flow-02 | Collection Audit (Weekly Review) | JRN-02.1 |
| Flow-03 | Post-Opening Tasting Note | JRN-02.2 |
| Flow-04 | Gift Bottle Event | JRN-03.1 |
---

## Flow-00: First-Time Setup

**Trigger:** User opens the app for the first time — collection is empty  
**Journeys:** JRN-01.1  
**User Stories:** US-0.1, US-2.1, US-2.2, US-6.1  
**Personas:** Marcus (PER-01)

```
[/] Dashboard — Empty State
      │
      │  CTA: "Add Your First Wine →"
      │  OR  Nav: Locations
      │
      ├──▶ [/locations] Storage Locations
      │         │
      │         │  "Add Location" inline input
      │         │  User creates "Basement Rack A"
      │         │  User creates "Kitchen Fridge"
      │         │
      │         └──▶ Locations saved; nav to [/wines/new]
      │
      └──▶ [/wines/new] Add Wine Form
                │
                │  Required fields filled
                │  Location dropdown populated ✓
                │  Drinking window set (optional)
                │
                ├── Validation fails ──▶ Inline errors; stay on form
                │
                └── Submit success
                        │
                        ▼
                [/wines/[id]] Wine Detail
                        │
                        │  Readiness badge shown automatically
                        │
                        └──▶ [/cellar] or [/] to verify card & stats
```

**Steps:**

1. **Land on empty dashboard.** User sees onboarding empty state with a clear single CTA ("Add Your First Wine →") and a secondary hint about locations. No clutter — single action.

2. **Create locations first (optional pre-step).** If user navigates to `/locations` first, they create named locations. An inline "Need a location first?" link also appears on the `/wines/new` form pointing to `/locations`.

3. **Fill Add Wine form.** Required fields: name, producer, vintage, type, bottle size, quantity, storage location. Optional: grape, country/region, purchase info, drinking window, notes. Form includes smart defaults (750 ml bottle size pre-selected).

4. **Validation inline.** Required fields validate on blur and on submit. Error messages appear adjacent to offending fields — no toast, no page reload.

5. **Redirect to Wine Detail.** On success, user lands at `/wines/[id]` and sees their first wine with readiness badge auto-calculated.

6. **Return to dashboard.** Stats update: Total bottles = N, readiness badge visible on Drink Now shelf if in window.

**Key Risk:** If user hits Add Wine before creating any locations, the location dropdown is empty. **Mitigation:** Inline hint on the form: *"No locations yet. [Create one →]"* links to `/locations`.

**Exit Points:**
- `/wines/[id]` (success path)
- `/cellar` (browse existing wines)
- `/` (check dashboard stats)
---

## Flow-01: What Should I Drink Tonight?

**Trigger:** User opens app, wants to pick a bottle to open for dinner  
**Journeys:** JRN-01.2  
**User Stories:** US-1.1, US-1.2, US-1.3, US-3.1, US-5.1, US-6.2  
**Personas:** Marcus (PER-01)  
**Time target:** Under 90 seconds from app open to bottle in hand + event logged

```
[/] Dashboard
      │
      │  Drink Now shelf visible above the fold
      │  Storage location shown ON the shelf card (no tap needed)
      │
      ├──▶ User spots bottle on shelf; storage location read ──▶ [Physical: retrieve bottle]
      │
      └──▶ OR: User needs to confirm — taps into [/cellar]
                │
                │  Search input auto-focused
                │  Types "Côtes" — debounced 200ms
                │  Result card shows: name + location + badge
                │
                └──▶ Taps wine card ──▶ [/wines/[id]] Wine Detail
                                              │
                                              │  (−) Decrement button tapped
                                              │
                                              ▼
                                      [Modal: Log Bottle Event]
                                              │
                                              │  Select event type:
                                              │    ○ Consumed   ← user selects
                                              │    ○ Gifted
                                              │    ○ Opened/Decanting
                                              │  Optional note textarea
                                              │  [Confirm]  [Cancel]
                                              │
                                              ├── Cancel ──▶ Modal closes; no change
                                              │
                                              └── Confirm
                                                      │
                                                      │  Quantity decrements (no reload)
                                                      │  Event logged to history
                                                      │
                                                      ▼
                                              [Post-Event Banner] (Consumed/Gifted only)
                                              "Would you like to add a tasting note?"
                                              [Add Note]  [Skip]
                                                      │
                                                      ├── Skip ──▶ Banner dismissed; stay on detail
                                                      │
                                                      └── Add Note ──▶ [/wines/[id]/tasting-notes/new]
```

**Steps:**

1. **Open dashboard.** Drink Now shelf is visible without scrolling on 375 px. Cards show wine name, vintage, producer, and **storage location** — key detail Marcus needs before walking to the rack.

2. **Spot the bottle.** Shelf sorted by `drink_window_end` ascending — soonest-expiring first. Marcus sees the Côtes du Rhône, reads "Basement Rack A" on the card.

3. **Optional cellar search.** If Marcus can't find it on the shelf, he taps "My Cellar" → search auto-focuses → types the wine name → card shows location inline.

4. **Log consumption.** From wine detail, tap (−). Modal opens — 3 choices for event type. Marcus selects "Consumed", optionally adds a note, taps Confirm. Quantity updates immediately (no page reload).

5. **Optional tasting note.** Non-blocking banner appears after Consumed or Gifted events. One tap to dismiss ("Skip"). Does not block the page.

**Decision Points:**
- If quantity = 0, the (−) button is disabled. No modal appears.
- Banner only appears for Consumed or Gifted — NOT for Opened/Decanting.

**Exit Points:**
- `/wines/[id]` (stayed on detail after Skip)
- `/wines/[id]/tasting-notes/new` (chose Add Note)
---

## Flow-02: Weekly Collection Audit

**Trigger:** User opens app on desktop to review collection health  
**Journeys:** JRN-02.1  
**User Stories:** US-2.3, US-3.1, US-3.2, US-5.2, US-6.1, US-6.2, US-6.3  
**Personas:** Claire (PER-02)  
**Time target:** Under 10 minutes

```
[/] Dashboard
      │
      │  Summary stats row: Total bottles | Unique titles |
      │                     Drink Now | Approaching Peak | Location Unknown
      │
      │  ⚠ Location Unknown banner (if any): "3 wines have no location. [Fix →]"
      │
      ├──▶ Inspect Drink Now shelf
      │         │
      │         │  Sorted by drink_window_end ASC
      │         │  "See all Drink Now →" links to /cellar?filter=drink-now
      │         │
      │         └──▶ [/cellar] pre-filtered: readiness = Drink Now
      │
      ├──▶ Tap Drink Now count stat card ──▶ [/cellar] pre-filtered: readiness = Drink Now
      │
      ├──▶ Navigate to [/cellar]
      │         │
      │         │  Apply filter: Region = Burgundy
      │         │  Apply filter: Readiness = Drink Now
      │         │  → chips shown: [Burgundy ×] [Drink Now ×]
      │         │  → result count: "Showing 6 of 247 wines"
      │         │
      │         └──▶ Drill into individual wine ──▶ [/wines/[id]]
      │                                                   │
      │                                                   └──▶ Back ──▶ [/cellar] (filter restored)
      │
      └──▶ Fix Location Unknown wines
                │
                │  Tap warning banner ──▶ [/locations]
                │  OR filter /cellar by "Location Unknown" readiness status
                │
                └──▶ [/wines/[id]/edit] for each flagged wine
                          │
                          │  Location dropdown shows "Location Unknown" selected
                          │  User picks valid location; saves
                          │
                          └──▶ [/wines/[id]] — location now set
                                    │
                                    └──▶ [/] — warning banner clears when count = 0
```

**Steps:**

1. **Dashboard health check.** Claire reads the 5 stat cards instantly. Drink Now count matches her mental model (trust signal). Location Unknown count triggers action if > 0.

2. **Drink Now shelf inspection.** Shelf sorted by `drink_window_end` ascending — the 2018 Barolo expiring this year is first. "See all Drink Now →" link takes her to the pre-filtered cellar list.

3. **Combined region + readiness filter.** On `/cellar`, Claire applies Region = Burgundy + Readiness = Drink Now using the filter panel. Both filters apply simultaneously (AND logic). Result count updates immediately.

4. **Filter persistence.** When she taps into a wine detail and returns, the combined filter is restored from sessionStorage — no re-selecting.

5. **Resolve Location Unknown wines.** Banner → `/locations` (or `/cellar` filtered to Location Unknown). Each wine's edit form shows "Location Unknown" as current selection, forcing her to pick a valid location before saving.

**Exit Points:**
- `/` (warning banner gone, audit complete)
- `/wines/[id]` (spot-checking individual bottles)
- `/locations` (managing location definitions)
---

## Flow-03: Post-Opening Tasting Note

**Trigger:** Claire opens a bottle, decants it, and wants to log a structured note  
**Journeys:** JRN-02.2  
**User Stories:** US-1.2, US-1.3, US-4.1, US-4.2, US-4.3  
**Personas:** Claire (PER-02)  
**Time target:** Under 90 seconds for a complete note

```
[/cellar] Search "Gevrey"
      │
      └──▶ [/wines/[id]] Wine Detail
                │
                │  (−) Decrement button tapped
                │
                ▼
        [Modal: Log Bottle Event]
                │
                │  ● Consumed
                │  ● Gifted
                │  ● Opened/Decanting  ← Claire selects this
                │
                │  Optional note: "Decanting for Tuesday dinner"
                │  [Confirm]  [Cancel]
                │
                └── Confirm
                        │
                        │  NOTE: No tasting note prompt for Opened/Decanting
                        │  (US-1.3: prompt only for Consumed/Gifted)
                        │
                        ▼
                [/wines/[id]] — quantity decremented
                        │
                        │  Claire manually taps "Add Tasting Note" CTA
                        │  (on wine detail, in tasting notes section)
                        │
                        └──▶ [/wines/[id]/tasting-notes/new]
                                    │
                                    │  Header: "2016 Gevrey-Chambertin"
                                    │
                                    │  Date tasted (required): [today auto-filled]
                                    │  Appearance: [text]
                                    │  Aroma: [text]
                                    │  Flavor: [text]
                                    │  Finish: [text]
                                    │  Rating: [91] / 100  ← 100pt scale shown
                                    │  Would buy again: ○ Yes  ○ No  ● Maybe
                                    │  Occasion: "Tuesday dinner"
                                    │  Guest feedback: (empty)
                                    │
                                    │  [Save Note]  [Cancel]
                                    │
                                    ├── Validation fails ──▶ Inline error (date required)
                                    │
                                    └── Save success
                                                │
                                                ▼
                                    [/wines/[id]] — note appears at top of list
                                                │
                                                │  Rating "91/100" shown on detail + card
                                                │  Toast: "Note saved" (brief)
```

**Steps:**

1. **Find the wine.** Search "Gevrey" in `/cellar`. One tap to detail page.

2. **Log Opened/Decanting.** Use (−) decrement modal; select "Opened/Decanting". No post-event tasting note prompt (per US-1.3 — prompt is Consumed/Gifted only).

3. **Manually trigger tasting note.** Claire taps "Add Tasting Note" in the tasting notes section on the wine detail page. This takes her to `/wines/[id]/tasting-notes/new`.

4. **Fill the form.** All four sensory fields visible without scrolling on tablet. Date auto-filled to today. Rating input labeled clearly ("91 / 100" or "★★★★☆") based on configured scale. Occasion and Guest Feedback fields accessible in same scroll group.

5. **Save and verify.** Redirect to `/wines/[id]`. Note appears at top of tasting history. Rating visible on wine card in cellar list.

**Scale display rule:** Rating input shows "out of 5" stars or "out of 100" numeric input depending on `app_settings.rating_system`. The scale label is always visible adjacent to the input field.

**Exit Points:**
- `/wines/[id]` (note saved — success)
- `/wines/[id]` (Cancel tapped — no note created)
---

## Flow-04: Gift Bottle Event

**Trigger:** Jordan gifted a bottle and wants to log it with occasion context + guest feedback  
**Journeys:** JRN-03.1  
**User Stories:** US-1.2, US-1.3, US-4.1, US-4.2, US-0.2  
**Personas:** Jordan (PER-03)  
**Time target:** Under 90 seconds from wine detail open to note saved

```
[/cellar] Search "Barolo"
      │
      │  Wine appears with "CELLAR EMPTY" badge (qty = 0)
      │  Record still fully accessible
      │
      └──▶ [/wines/[id]] Wine Detail
                │
                │  Quantity: 0  [+]  [−] (disabled)
                │  "CELLAR EMPTY" badge visible
                │  Event log shows yesterday's decrement
                │
                │  (−) was already used; Jordan needs to log event type
                │  NOTE: If previously decremented without event type selection
                │  (e.g., logged as generic), a new event cannot update existing entries.
                │  The existing append-only log is the source of truth.
                │
                │  Jordan taps "Add Tasting Note" (in notes section)
                │
                └──▶ [/wines/[id]/tasting-notes/new]
                            │
                            │  Header: "2019 Barolo — Cellar Empty"
                            │
                            │  Date tasted (required): [yesterday — Jordan sets manually]
                            │
                            │  Occasion: "Marco's birthday dinner"         ← above fold
                            │  Guest feedback: "Marco loved it — earthy,   ← above fold
                            │    structured, reminded him of Italy"
                            │
                            │  Appearance:  (optional — Jordan skips)
                            │  Aroma:       (optional — Jordan skips)
                            │  Flavor:      (optional — Jordan skips)
                            │  Finish:      (optional — Jordan skips)
                            │
                            │  Rating: (optional — Jordan skips)
                            │  Would buy again: ● Yes  ○ No  ○ Maybe
                            │
                            │  [Save Note]  [Cancel]
                            │
                            └── Save success (partial note — all sensory fields blank, that's fine)
                                        │
                                        ▼
                            [/wines/[id]] — note at top of history
                                        │
                                        │  Wine record intact at qty 0
                                        │  Full event log + tasting note visible
                                        │  "CELLAR EMPTY" badge — record preserved
```

**Steps:**

1. **Search for wine at qty 0.** The cellar list shows "CELLAR EMPTY" badge but does NOT hide or gray out the record — it remains fully searchable and tappable (US-1.2, JRN-03.1).

2. **Review event log on detail.** The existing decrement from yesterday is shown in the append-only event log. Jordan can't edit past events but can review them.

3. **Add tasting note.** Jordan taps "Add Tasting Note" — navigates to `/wines/[id]/tasting-notes/new`.

4. **Fill partial note.** Occasion and Guest Feedback are **above the fold** — Jordan doesn't need to scroll past four sensory dimension fields. All sensory fields are optional; the form accepts a note with only `date_tasted` + occasion + guest feedback filled.

5. **Save.** Redirect to `/wines/[id]`. The wine record persists at quantity 0 with full history intact — event log + tasting note — exactly contrary to "delete the row" spreadsheet behavior.

**Critical UX rule:** The "CELLAR EMPTY" badge must be reassuring, not alarming. Color: muted grey (`#6B7280`), not red. Copy: "CELLAR EMPTY" not "DELETED" or "GONE".

**Exit Points:**
- `/wines/[id]` (note saved — full history visible)
- `/wines/[id]` (Cancel — no note, record still intact)
---

## Screen-00: Dashboard `/`

**Purpose:** At-a-glance cellar command center. The default landing page. Loads server-side stats on every request.  
**User Stories:** US-6.1, US-6.2, US-6.3, US-2.3, US-5.1  
**Features:** F5, F6, F2

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  SIMPLE WINE APP              [+ Add Wine]│  ← Nav header; gold accent on Add Wine
├─────────────────────────────────────────────┤
│ ⚠ 3 wines have no storage location.         │  ← Location Unknown warning banner
│   [Fix now →] links to /locations           │    Amber bg; only shown when count > 0
├─────────────────────────────────────────────┤
│                                             │
│  MY CELLAR                                  │  ← JetBrains Mono, uppercase, label
│                                             │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  42  │ │  18  │ │  7   │ │  4   │       │  ← Stat cards row (horizontal scroll)
│  │TOTAL │ │UNIQUE│ │DRINK │ │APPR. │       │
│  │BTTLS │ │WINES │ │NOW   │ │PEAK  │       │
│  └──────┘ └──────┘ └──────┘ └──────┘       │
│  Each card links to /cellar with filter     │
│                                             │
├─────────────────────────────────────────────┤
│  DRINK NOW                    [See all →]   │  ← Section label + link to /cellar?readiness=drink-now
│                                             │
│  ← [Card] [Card] [Card] [Card] →            │  ← Horizontal scroll shelf
│                                             │
│  ┌─────────────────────┐                   │
│  │ ●●● DRINK NOW       │  ← badge          │
│  │ Côtes du Rhône      │  ← name           │
│  │ Chateau Beaumont    │  ← producer       │
│  │ 2020 · Red · 750ml  │  ← vintage+type   │
│  │ 📍 Basement Rack A  │  ← location (key!)│
│  │ Window: 2023–2027   │                   │
│  └─────────────────────┘                   │
│                                             │
├─────────────────────────────────────────────┤
│  BY TYPE             │  BY REGION           │
│  ─────────────────── │  ──────────────────  │
│  Red        28 ───── │  Burgundy    14 ──── │
│  White      10 ───   │  Bordeaux     8 ──── │
│  Rosé        2 ─     │  Rhône        6 ──── │
│  Sparkling   2 ─     │  Tuscany      4 ──   │
│                      │  [more...]           │
├─────────────────────────────────────────────┤
│  BY DECADE                                  │
│  ─────────────────────────────────────────  │
│  2020s  ██████████████  18                  │
│  2010s  ████████████    15                  │
│  2000s  ████            5                   │
│  1990s  ██              2                   │
│  Each bar links to /cellar?decade=XXXX0s    │
├─────────────────────────────────────────────┤
│  RECENTLY ADDED              RECENTLY CONSUMED│
│  ─────────────              ──────────────── │
│  Barolo 2019    2d ago       Gevrey 2016 · Consumed · 1d ago │
│  Chablis 2022   5d ago       Barolo 2019 · Gifted  · 2d ago  │
│  Rioja 2018     1w ago       …                               │
│  Each row links to /wines/[id]                               │
├─────────────────────────────────────────────┤
│  HIGHEST RATED                              │
│  ─────────────────────────────────────────  │
│  Gevrey-Chambertin 2016   ★★★★★  / 94pt    │
│  Barolo Riserva 2015      ★★★★☆  / 89pt    │
│  Each row links to /wines/[id]              │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Summary stat cards (total, drink now) | Top of content, above fold |
| Primary | Location Unknown warning banner | Pinned below nav, above stats |
| Secondary | Drink Now shelf | Below stats, horizontally scrollable |
| Secondary | By Type / By Region breakdowns | Below shelf, two-column |
| Tertiary | By Decade histogram | Below breakdowns |
| Tertiary | Recently Added / Consumed / Highest Rated | Bottom of page |

---

### States

| State | Appearance | User Feedback |
|-------|------------|---------------|
| **Default** | All sections populated with real data | — |
| **Loading** | Skeleton cards for stats + shelf | Bone-colored shimmer |
| **Empty collection** | Onboarding prompt replaces all sections | "Your cellar is empty. [Add your first wine →]" |
| **Location Unknown > 0** | Amber warning banner below nav | Banner with count + link to /locations |
| **Location Unknown = 0** | Banner hidden | — |
| **Drink Now shelf empty** | Shelf section shows: "No wines in drinking window yet." | Helper text with link to /cellar |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Stat card — Total Bottles | Linked card | → `/cellar` (no filter) |
| Stat card — Unique Wines | Linked card | → `/cellar` (no filter) |
| Stat card — Drink Now | Linked card | → `/cellar?readiness=drink-now` |
| Stat card — Approaching Peak | Linked card | → `/cellar?readiness=approaching` |
| Location Unknown banner [Fix now →] | Link | → `/locations` |
| Drink Now shelf card | Tappable card | → `/wines/[id]` |
| "See all →" (Drink Now) | Text link | → `/cellar?readiness=drink-now` |
| By Type row | Linked row | → `/cellar?type=[type]` |
| By Region row | Linked row | → `/cellar?region=[region]` |
| By Decade bar | Linked bar | → `/cellar?decade=[decade]` |
| Recently Added row | Linked row | → `/wines/[id]` |
| Recently Consumed row | Linked row | → `/wines/[id]` |
| Highest Rated row | Linked row | → `/wines/[id]` |
| [+ Add Wine] button (nav) | Primary CTA | → `/wines/new` |
| ☰ hamburger | Nav toggle | Expands side nav |

---

### Drink Now Shelf Card Detail

The Drink Now shelf card is the most information-dense card in the app. Storage location must be visible without tapping (JRN-01.2 critical requirement):

```
┌─────────────────────────────────┐
│ ● DRINK NOW          2023–2027  │  ← badge left, window right
│                                 │
│ Côtes du Rhône                  │  ← wine name (Montserrat 900)
│ Chateau Beaumont                │  ← producer (Open Sans)
│ 2020 · Red · 2 bottles         │  ← vintage, type, qty
│                                 │
│ 📍 Basement Rack A              │  ← LOCATION — first-class element
└─────────────────────────────────┘
```

Card width: ~240 px on mobile (1.5 cards visible = affordance to scroll). Tap target: entire card.
---

## Screen-01: Cellar List `/cellar`

**Purpose:** Browse, search, and filter the full wine collection. All filtering is client-side. Filter state persists in sessionStorage.  
**User Stories:** US-3.1, US-3.2, US-3.3, US-5.1, US-5.2, US-0.2  
**Features:** F3, F5, F0

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  MY CELLAR                    [+ Add Wine]│
├─────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────┐ │
│ │ 🔍 Search wines...                      │ │  ← Auto-focused on load; debounced 200ms
│ └─────────────────────────────────────────┘ │
│                                             │
│ [Type ▾] [Region ▾] [Readiness ▾] [More ▾] │  ← Filter pill buttons; open dropdown panels
│                                             │
│ ─── Active filters: ─────────────────────  │
│ [Burgundy ×]  [Drink Now ×]  [Clear all]   │  ← Dismissible chips; "Clear all" resets all
│                                             │
│ Showing 6 of 247 wines  [Sort: Drink Now ▾]│  ← Result count + sort control
├─────────────────────────────────────────────┤
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ ● DRINK NOW                             │ │  ← Readiness badge (color-coded pill)
│ │                                         │ │
│ │ Gevrey-Chambertin                       │ │  ← Wine name (Montserrat 900)
│ │ Domaine Rossignol-Trapet               │ │  ← Producer (Open Sans)
│ │ 2016 · Red · 750ml · 2 bottles        │ │  ← Vintage, type, size, qty
│ │                                         │ │
│ │ 📍 Wine Fridge      ★★★★★ 94pt        │ │  ← Location + latest rating
│ │                                         │ │
│ │ Window: 2022–2028                       │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ ⬤ CELLAR EMPTY                          │ │  ← Qty=0 badge (grey); record still shown
│ │                                         │ │
│ │ Barolo Riserva                          │ │
│ │ Vietti                                  │ │
│ │ 2019 · Red · 750ml · 0 bottles         │ │
│ │                                         │ │
│ │ 📍 Location Unknown  ★★★★☆ 89pt       │ │  ← Location Unknown shown on card
│ └─────────────────────────────────────────┘ │
│                                             │
│  … more wine cards …                        │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Filter Panel (expanded, overlay on mobile)

```
┌─────────────────────────────────────────────┐
│ FILTER: READINESS                        [×]│
├─────────────────────────────────────────────┤
│  ☐ Drink Now                                │
│  ☐ Approaching Peak                         │
│  ☐ Hold                                     │
│  ☐ Past Window                              │
│  ☐ No Window Set                            │
│  ☐ Cellar Empty (qty = 0)                   │
├─────────────────────────────────────────────┤
│ [Apply]                        [Clear]       │
└─────────────────────────────────────────────┘
```

Additional filter panels exist for: Type, Producer, Country, Region, Vintage/Decade, Grape, Storage Location, Rating min.

---

### Sort Options Dropdown

```
┌─────────────────────────────────────────────┐
│ SORT BY                                  [×]│
├─────────────────────────────────────────────┤
│  ● Drinking window (Drink Now first)        │  ← Default
│  ○ Newest added                             │
│  ○ Oldest added                             │
│  ○ Vintage: newest first                    │
│  ○ Vintage: oldest first                    │
│  ○ Producer: A–Z                            │
│  ○ Rating: highest first                    │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Search input | Pinned top, always visible |
| Primary | Readiness badge | Top of each card, color-coded |
| Primary | Wine name + producer | Card header |
| Secondary | Storage location | Bottom of card, with 📍 icon |
| Secondary | Latest rating | Bottom of card, beside location |
| Secondary | Active filter chips | Below search, above count |
| Tertiary | Vintage, type, bottle size, qty | Card middle row |
| Tertiary | Drinking window years | Card bottom |

---

### Wine Card States

| State | Card Appearance |
|-------|----------------|
| **Normal** | White surface, readiness badge, full info |
| **Cellar Empty** | Normal but qty shows "0 bottles"; CELLAR EMPTY badge replaces readiness badge |
| **Location Unknown** | Shows "📍 Location Unknown" in amber text instead of location name |
| **Hover / focus** | Subtle elevation shadow; border accent gold `#FBCA5C` |
| **Tap / active** | Brief scale-down (0.98) before navigation |

---

### States (Page Level)

| State | Appearance | User Feedback |
|-------|------------|---------------|
| **Default** | All wines shown, no active filters | "Showing N of N wines" |
| **Filtered** | Chip badges visible, count reduced | "Showing X of N wines" |
| **Empty results** | No cards visible | "No wines match your filters." + [Clear all filters] |
| **Loading** | Skeleton cards (3–5 shown) | Shimmer animation |
| **Data fetch error** | Error banner above list | "Could not load your collection. Please refresh." |
| **Collection empty** | No wines exist at all | "Your cellar is empty. [Add your first wine →]" |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Search input | Text input | Debounced 200ms; matches name, producer, grape, notes |
| Filter buttons (Type, Region, etc.) | Pill buttons | Open filter panel overlay |
| Filter chip [×] | Dismiss button | Removes that single filter; list updates |
| [Clear all] | Text button | Resets all filters + search |
| Sort dropdown | Select | Changes sort order; persisted to sessionStorage |
| Wine card | Tappable | → `/wines/[id]` |
| [+ Add Wine] | Primary CTA | → `/wines/new` |
---

## Screen-02: Wine Detail `/wines/[id]`

**Purpose:** Full wine record view — all metadata, quantity controls, bottle event log, and tasting notes in one place.  
**User Stories:** US-0.2, US-0.4, US-1.1, US-1.2, US-1.3, US-4.2, US-5.1  
**Features:** F0, F1, F4, F5

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  WINE DETAIL             [Edit] [⋯ More] │  ← Back nav; Edit link → /wines/[id]/edit
├─────────────────────────────────────────────┤
│                                             │
│  ● DRINK NOW                                │  ← Readiness badge — prominent, full-width pill
│                                             │
│  Gevrey-Chambertin Premier Cru              │  ← Wine name (Montserrat 900, large)
│  Domaine Rossignol-Trapet                   │  ← Producer (Open Sans)
│  2016 · Red · Pinot Noir                   │  ← Vintage · Type · Grape
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │  QUANTITY                               ││  ← Quantity control section
│  │                                         ││
│  │   [−]    2 bottles    [+]              ││  ← Decrement (disabled at 0), count, Increment
│  │                                         ││    Tap targets ≥ 44×44px
│  └─────────────────────────────────────────┘│
│                                             │
├─────────────────────────────────────────────┤
│  DETAILS                                    │  ← Collapsible section (open by default)
│  ─────────────────────────────────────────  │
│  Location     📍 Wine Fridge                │
│  Bottle size  750 ml                        │
│  Country      France                        │
│  Region       Burgundy                      │
│  Drink window 2022 – 2028                   │
├─────────────────────────────────────────────┤
│  PURCHASE INFO                              │  ← Collapsible (collapsed if all empty)
│  ─────────────────────────────────────────  │
│  Date         2023-04-15                    │
│  Source       Wine.com                      │
│  Price        $89.00                        │
├─────────────────────────────────────────────┤
│  PERSONAL NOTES                             │  ← Collapsible (hidden if empty)
│  ─────────────────────────────────────────  │
│  "Excellent structure, needs time to open." │
├─────────────────────────────────────────────┤
│  TASTING NOTES                    [+ Add]   │  ← Section header + CTA → /wines/[id]/tasting-notes/new
│  ─────────────────────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2026-04-12               ★★★★★  94pt   ││  ← date + rating
│  │ Would buy again: Yes                    ││
│  │ Occasion: Tuesday dinner                ││
│  │ Aroma: Dark cherry, graphite, violet    ││  ← filled sensory fields only
│  │ Flavor: Rich, structured, long finish   ││
│  │ Guest feedback: —                       ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2025-11-20               ★★★★☆  88pt   ││
│  │ Would buy again: Maybe                  ││
│  │ Occasion: —                             ││
│  │ Aroma: Tight on opening                 ││
│  └─────────────────────────────────────────┘│
│                                             │
│  [Empty state if no notes:]                 │
│  No tasting notes yet. [Add Tasting Note →] │
│                                             │
├─────────────────────────────────────────────┤
│  BOTTLE HISTORY                             │  ← Append-only event log
│  ─────────────────────────────────────────  │
│  2026-04-12  Opened/Decanting               │
│              "Decanting for Tuesday dinner" │
│                                             │
│  2025-11-20  Consumed                       │
│              —                              │
│                                             │
├─────────────────────────────────────────────┤
│  ─────────────────────────────────────────  │
│  [Delete Wine]                              │  ← Destructive; triggers confirmation dialog
│                                             │
└─────────────────────────────────────────────┘
```

---

### Quantity Control States

| State | [−] Button | [+] Button | Badge |
|-------|-----------|-----------|-------|
| qty > 0 | Enabled (dark) | Enabled | Readiness badge |
| qty = 0 | Disabled (grey, not tappable) | Enabled | CELLAR EMPTY badge |
| qty = 0 + Location Unknown | Disabled | Enabled | Both badges stacked |

---

### Decrement Modal (Log Bottle Event)

```
┌─────────────────────────────────────────────┐
│ LOG BOTTLE EVENT                         [×]│
├─────────────────────────────────────────────┤
│  Select event type:                         │
│                                             │
│  ● Consumed                                 │
│    Opened and finished the bottle           │
│                                             │
│  ○ Gifted                                   │
│    Given to someone as a gift               │
│                                             │
│  ○ Opened/Decanting                         │
│    Opened but not fully consumed yet        │
│    (No tasting note prompt will appear)     │
│                                             │
│  Note (optional, max 1000 chars):           │
│  ┌─────────────────────────────────────────┐│
│  │                                         ││
│  └─────────────────────────────────────────┘│
│  0 / 1000                                   │
│                                             │
│  [Cancel]              [Confirm Event]      │
└─────────────────────────────────────────────┘
```

---

### Post-Event Banner (Consumed / Gifted only)

```
┌─────────────────────────────────────────────┐
│ 💬 Would you like to add a tasting note?    │
│    [Add Note →]              [Skip]          │
└─────────────────────────────────────────────┘
```

Banner is non-blocking — user can scroll and interact with page behind it. "Skip" dismisses. "Add Note" navigates to `/wines/[id]/tasting-notes/new`.

---

### Delete Confirmation Dialog

```
┌─────────────────────────────────────────────┐
│ DELETE WINE?                                │
├─────────────────────────────────────────────┤
│ Are you sure you want to delete             │
│ "Gevrey-Chambertin Premier Cru"?            │
│                                             │
│ All tasting notes and bottle events will    │
│ also be deleted. This cannot be undone.     │
│                                             │
│ [Cancel]                   [Delete Wine]    │  ← Delete is red/destructive style
└─────────────────────────────────────────────┘
```

After confirming: redirect to `/cellar`.

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Readiness badge | Below nav header, above wine name |
| Primary | Wine name + producer + vintage | Top content section |
| Primary | Quantity controls (−/count/+) | Prominent box, always visible |
| Secondary | Storage location, drink window | Details section (open) |
| Secondary | Tasting notes list | Mid-page, with [+ Add] CTA |
| Tertiary | Purchase info, personal notes | Collapsible sections |
| Tertiary | Bottle event history | Bottom of page |
| Destructive | Delete Wine | Very bottom, styled as danger |

---

### States (Wine Detail Page)

| State | Appearance |
|-------|-----------|
| **Default** | Full info, quantity > 0, badge shown |
| **Cellar Empty** | CELLAR EMPTY badge replaces readiness; (−) disabled |
| **Location Unknown** | "📍 Location Unknown" in amber in Details section; amber badge near name |
| **No tasting notes** | Empty state with [Add Tasting Note →] CTA |
| **404 (wine not found)** | Standard 404 page: "Wine not found." + [← Back to Cellar] |
| **Loading** | Skeleton layout for all sections |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| ← Back | Nav link | Browser back / → `/cellar` |
| [Edit] | Text link | → `/wines/[id]/edit` |
| [⋯ More] / kebab | Menu | Opens: Edit, Delete |
| [+] Increment | Button (44×44) | PATCH quantity +1; no modal; qty updates |
| [−] Decrement | Button (44×44; disabled at 0) | Opens Log Bottle Event modal |
| [+ Add] (Tasting Notes) | Button | → `/wines/[id]/tasting-notes/new` |
| [Delete Wine] | Danger button | Opens Delete confirmation dialog |
| Post-event banner [Add Note] | Button | → `/wines/[id]/tasting-notes/new` |
| Post-event banner [Skip] | Button | Dismisses banner |
---

## Screen-03: Add Wine `/wines/new`

**Purpose:** Multi-section form to create a new wine record with full structured metadata.  
**User Stories:** US-0.1, US-2.2, US-5.1  
**Features:** F0, F2, F5

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  ADD WINE                                 │
├─────────────────────────────────────────────┤
│                                             │
│  ── REQUIRED FIELDS ──────────────────────  │  ← Section label (JetBrains Mono)
│                                             │
│  Wine Name *                                │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Gevrey-Chambertin Premier Cru      ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Producer / Winery *                        │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Domaine Rossignol-Trapet           ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Vintage Year *                             │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. 2016  (1900–2027)                  ││
│  └─────────────────────────────────────────┘│
│  ! Vintage must be between 1900 and 2027    │  ← Inline error (shown on validation fail)
│                                             │
│  Wine Type *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Select type...                        ▾ ││  ← Dropdown: Red/White/Rosé/Sparkling/Dessert/Fortified
│  └─────────────────────────────────────────┘│
│                                             │
│  Bottle Size *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 750 ml                                ▾ ││  ← Dropdown; 750ml pre-selected (smart default)
│  └─────────────────────────────────────────┘│
│                                             │
│  Quantity *                                 │
│  ┌──────────┐                               │
│  │    1     │  (integer ≥ 0)                │
│  └──────────┘                               │
│                                             │
│  Storage Location *                         │
│  ┌─────────────────────────────────────────┐│
│  │ Select location...                    ▾ ││  ← Populated from DB
│  └─────────────────────────────────────────┘│
│  No locations yet? [Create one →]           │  ← Inline link to /locations (first-use hint)
│                                             │
│  ── DRINKING WINDOW ───────────────────────  │
│                                             │
│  Start Year           End Year              │
│  ┌──────────────┐     ┌──────────────┐      │
│  │ 2022         │     │ 2028         │      │
│  └──────────────┘     └──────────────┘      │
│  (Optional — enables readiness badge)       │
│  ! Start year must be ≤ end year            │  ← Inline error when start > end
│                                             │
│  ── WINE DETAILS ──────────────────────────  │  ← Optional section
│                                             │
│  Grape Varieties                            │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Pinot Noir                         ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Country                Region              │
│  ┌──────────────────┐  ┌──────────────────┐ │
│  │ France           │  │ Burgundy          │ │
│  └──────────────────┘  └──────────────────┘ │
│                                             │
│  ── PURCHASE INFO ─────────────────────────  │  ← Optional section
│                                             │
│  Purchase Date                              │
│  ┌─────────────────────────────────────────┐│
│  │ YYYY-MM-DD                              ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Source / Merchant                          │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Wine.com                           ││
│  └─────────────────────────────────────────┘│
│                                             │
│  Price Paid ($)                             │
│  ┌──────────────┐                           │
│  │ 0.00         │                           │
│  └──────────────┘                           │
│                                             │
│  ── PERSONAL NOTES ────────────────────────  │  ← Optional section
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │                                         ││
│  │                                         ││
│  └─────────────────────────────────────────┘│
│  0 / 5000 characters                        │
│                                             │
├─────────────────────────────────────────────┤
│                [Cancel]  [Save Wine]         │  ← Save = gold accent; Cancel = secondary
└─────────────────────────────────────────────┘
```

---

### Field Groupings & Sections

| Section | Fields | Required? |
|---------|--------|-----------|
| REQUIRED FIELDS | Name, Producer, Vintage Year, Wine Type, Bottle Size, Quantity, Storage Location | All required |
| DRINKING WINDOW | Start Year, End Year | Optional; if provided, start ≤ end |
| WINE DETAILS | Grape Varieties, Country, Region | Optional |
| PURCHASE INFO | Purchase Date, Source, Price | All optional |
| PERSONAL NOTES | Free text | Optional |

---

### Validation Rules (displayed inline, no page reload)

| Field | Validation | Error Message |
|-------|-----------|---------------|
| Name | Required; 1–255 chars | "Wine name is required" |
| Producer | Required; 1–255 chars | "Producer is required" |
| Vintage Year | Required; integer 1900–current+1 | "Vintage must be between 1900 and [year]" |
| Wine Type | Required; one of enum | "Please select a wine type" |
| Bottle Size | Required; one of enum | "Please select a bottle size" |
| Quantity | Required; integer ≥ 0 | "Quantity must be 0 or more" |
| Storage Location | Required; valid location ID | "Please select a storage location" |
| Drink Window Start | Optional; if set: 1900–2200, ≤ end | "Start must be before or equal to end year" |
| Drink Window End | Optional; if set: 1900–2200, ≥ start | "End must be after or equal to start year" |

---

### States

| State | Appearance |
|-------|-----------|
| **Default (empty form)** | All fields empty; 750ml pre-selected; placeholder text visible |
| **Validation error** | Red border on offending field; inline error text below field; form stays in place |
| **Submitting** | [Save Wine] button shows spinner; disabled during request |
| **Success** | Redirect to `/wines/[new_id]` |
| **No locations exist** | Location dropdown empty + inline hint link to `/locations` |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| All text inputs | Input | Validate on blur + on submit |
| Wine Type | Dropdown | 6 options; no free text |
| Bottle Size | Dropdown | 6 standard sizes; 750ml default |
| Storage Location | Dropdown | Populated from DB; empty state shows hint |
| [Create one →] | Inline link | → `/locations` (opens in same tab) |
| Vintage Year | Number input | Min 1900, max current+1 |
| Drink Window Start/End | Number inputs | Validate pair relationship |
| [Cancel] | Secondary button | → `/cellar` (or back) |
| [Save Wine] | Primary CTA (gold) | Submit form; inline errors or redirect |
---

## Screen-04: Edit Wine `/wines/[id]/edit`

**Purpose:** Pre-populated version of the Add Wine form. Same validation rules. Handles "Location Unknown" edge case.  
**User Stories:** US-0.3, US-2.2, US-2.3, US-5.1  
**Features:** F0, F2, F5

---

### Layout (375 px mobile)

The Edit Wine form is **identical in structure** to Screen-03 (Add Wine) with three differences:

1. All fields are **pre-populated** with existing values from the wine record
2. The page header reads "EDIT WINE" with the wine name shown as a subtitle
3. The Location dropdown has a special state for **Location Unknown** wines

```
┌─────────────────────────────────────────────┐
│ ←  EDIT WINE                                │
│    Gevrey-Chambertin Premier Cru            │  ← Wine name shown as context subtitle
├─────────────────────────────────────────────┤
│                                             │
│  ── REQUIRED FIELDS ──────────────────────  │
│                                             │
│  Wine Name *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Gevrey-Chambertin Premier Cru           ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Producer / Winery *                        │
│  ┌─────────────────────────────────────────┐│
│  │ Domaine Rossignol-Trapet                ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Vintage Year *                             │
│  ┌─────────────────────────────────────────┐│
│  │ 2016                                    ││  ← Pre-populated
│  └─────────────────────────────────────────┘│
│                                             │
│  Wine Type *                                │
│  ┌─────────────────────────────────────────┐│
│  │ Red                                   ▾ ││  ← Pre-selected
│  └─────────────────────────────────────────┘│
│                                             │
│  Bottle Size *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 750 ml                                ▾ ││  ← Pre-selected
│  └─────────────────────────────────────────┘│
│                                             │
│  Quantity *                                 │
│  ┌──────────┐                               │
│  │    2     │                               │
│  └──────────┘                               │
│  ! Quantity cannot be less than 0           │  ← Error if user sets < 0
│                                             │
│  Storage Location *                         │
│  ┌─────────────────────────────────────────┐│
│  │ ⚠ Location Unknown                    ▾ ││  ← SPECIAL STATE: Location Unknown selected
│  └─────────────────────────────────────────┘│
│  ⚠ This wine has no location.               │  ← Warning text (amber)
│    Please select a valid location.          │  ← Blocks save until resolved
│                                             │
│  … (rest of form identical to Add Wine) … │
│                                             │
├─────────────────────────────────────────────┤
│  [Cancel]                  [Save Changes]   │
└─────────────────────────────────────────────┘
```

---

### Location Unknown State (F02, US-2.3)

When `storage_location_id = NULL`, the location dropdown shows a special first option:

```
Storage Location *
┌─────────────────────────────────────────────┐
│ ⚠ Location Unknown                        ▾ │
└─────────────────────────────────────────────┘

Available locations:
  ─ ⚠ Location Unknown  ← currently selected (disabled option — cannot re-save as Unknown)
  ─ Basement Rack A
  ─ Kitchen Fridge
  ─ Wine Fridge
```

- "Location Unknown" appears as a **read-only indicator** in the dropdown, not a selectable value for saving
- Form cannot submit until user selects a real location
- Error message: "Please select a valid storage location" shown inline
- User must pick from the list of real locations before [Save Changes] is enabled

---

### Differences from Add Wine Form

| Aspect | Add Wine | Edit Wine |
|--------|---------|-----------|
| Header | "ADD WINE" | "EDIT WINE" + wine name subtitle |
| Fields | Empty | Pre-populated with existing values |
| Location dropdown | Empty or default | Pre-selected to current; Location Unknown state if NULL |
| Submit CTA | "Save Wine" | "Save Changes" |
| Cancel destination | `/cellar` | `/wines/[id]` |
| Success redirect | `/wines/[new_id]` | `/wines/[id]` |
| Quantity validation | ≥ 0 | ≥ 0 (cannot go below 0 even via edit form) |

---

### Validation Rules

All validation rules from Screen-03 (Add Wine) apply identically. Additional rule:

| Field | Edit-specific Validation |
|-------|--------------------------|
| Quantity | Cannot set to < 0 even in edit form; shows error "Quantity cannot be less than 0" |
| Storage Location | If current value is NULL ("Location Unknown"), user must select a real location before saving |

---

### States

| State | Appearance |
|-------|-----------|
| **Default** | All fields pre-populated; form ready to edit |
| **Location Unknown** | Location dropdown shows "⚠ Location Unknown"; warning text visible; save blocked |
| **Validation error** | Inline error on offending fields; same as Add Wine |
| **Submitting** | Save Changes button disabled + spinner |
| **Success** | Redirect to `/wines/[id]` |
| **404 (wine not found)** | "Wine not found." error page |

---

### Interactive Elements

All elements same as Add Wine (Screen-03) with these additions:

| Element | Type | Behavior |
|---------|------|----------|
| Wine name subtitle | Read-only text | Contextual identification of which wine is being edited |
| Location dropdown (Unknown) | Dropdown | "Location Unknown" shown as current; user must select valid option |
| [Cancel] | Secondary button | → `/wines/[id]` (not /cellar) |
| [Save Changes] | Primary CTA (gold) | Submit; inline errors or redirect to `/wines/[id]` |
---

## Screen-05: Tasting Note Form `/wines/[id]/tasting-notes/new`

**Purpose:** Structured per-wine tasting note form. Partial fills accepted. Occasion and Guest Feedback are above the fold so social users (Jordan) don't have to wade through sensory fields first.  
**User Stories:** US-4.1, US-4.3, US-1.3  
**Features:** F4, F1

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ←  ADD TASTING NOTE                         │
│    Gevrey-Chambertin Premier Cru · 2016     │  ← Wine name + vintage (context always visible)
├─────────────────────────────────────────────┤
│                                             │
│  ── WHEN & CONTEXT ────────────────────────  │  ← Above the fold section
│                                             │
│  Date Tasted *                              │
│  ┌─────────────────────────────────────────┐│
│  │ 2026-06-12  (today)                     ││  ← Pre-filled to today; date picker
│  └─────────────────────────────────────────┘│
│  ! Date tasted is required                  │  ← Inline error if submitted without
│  ! Tasting date cannot be in the future     │  ← Inline error if future date
│                                             │
│  Occasion                                   │  ← ABOVE THE FOLD — for Jordan (PER-03)
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Marco's birthday dinner            ││
│  └─────────────────────────────────────────┘│
│  0 / 255 characters                         │
│                                             │
│  Guest Feedback                             │  ← ABOVE THE FOLD — for Jordan (PER-03)
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Marco loved it — earthy, structured││
│  │ reminded him of his Italian trip        ││
│  └─────────────────────────────────────────┘│
│  0 / 2000 characters                        │
│                                             │
│  Would Buy Again                            │
│  ○ Yes   ○ No   ○ Maybe                     │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── RATING ────────────────────────────────  │
│                                             │
│  Rating  (optional)                         │
│                                             │
│  [5-star scale:]                            │
│  ○ ★ ☆ ☆ ☆ ☆  ○ ★★ ☆ ☆ ☆  ○ ★★★ ☆ ☆      │  ← 5-star selector (when scale = 5star)
│  ○ ★★★★ ☆    ● ★★★★★                       │
│                                             │
│  [100-point scale:]                         │
│  ┌──────────────┐                           │
│  │ 91           │ / 100                     │  ← Numeric input with "/100" label (when scale = 100pt)
│  └──────────────┘                           │
│  Rating scale: 100-point  [Change →]        │  ← Shows current scale; links to settings on /locations
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── SENSORY NOTES ─────────────────────────  │  ← All optional; below fold on mobile
│                                             │
│  Appearance  (optional)                     │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Deep ruby, violet edge             ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Aroma / Nose  (optional)                   │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Dark cherry, graphite, violet      ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Flavor / Palate  (optional)                │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Rich, structured, silky tannins   ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
│  Finish  (optional)                         │
│  ┌─────────────────────────────────────────┐│
│  │ e.g. Long, mineral, persistent          ││
│  └─────────────────────────────────────────┘│
│  0 / 1000 characters                        │
│                                             │
├─────────────────────────────────────────────┤
│  [Cancel]                    [Save Note]     │  ← Save = gold; Cancel = secondary
└─────────────────────────────────────────────┘
```

---

### Field Order Rationale

The form places **When & Context** (Date, Occasion, Guest Feedback) **above the fold** because:

1. **Jordan (PER-03):** Social gift-giver needs Occasion + Guest Feedback without scrolling through four sensory evaluation fields. All sensory fields are optional.
2. **Claire (PER-02):** Prefers to set the date first, then proceed to sensory fields — this order also supports her workflow.
3. **Marcus (PER-01):** Can fill only the date (minimum required) and save; the form accepts partial fills with only `date_tasted`.

The **Rating** section is placed before sensory fields because it's a quick interaction (star tap or number) and reinforces the value of filling sensory notes.

---

### Rating Scale Rendering

| Setting | Input Rendered |
|---------|---------------|
| `5star` | 5 radio buttons styled as star icons; values 1–5 |
| `100pt` | Number input; min=1, max=100; label "/ 100" |

The current rating scale is always labeled near the input. A [Change →] link navigates to `/locations` where the rating scale setting is accessible (per F4-FR-11).

---

### Validation Rules

| Field | Validation | Error |
|-------|-----------|-------|
| Date Tasted | Required; not more than 1 day in future | "Date tasted is required" / "Tasting date cannot be in the future" |
| Rating (5star) | Optional; if provided: integer 1–5 | "Rating must be between 1 and 5" |
| Rating (100pt) | Optional; if provided: integer 1–100 | "Rating must be between 1 and 100" |
| Would Buy Again | Optional; one of yes/no/maybe | — (radio, no free text) |
| All text fields | Optional; max chars enforced | "Must be [N] characters or fewer" |

---

### States

| State | Appearance |
|-------|-----------|
| **Default (from nav)** | Date pre-filled to today; all other fields empty |
| **Triggered from F1 event (Consumed/Gifted)** | Same as default; date pre-filled; wine name context visible |
| **Validation error** | Inline error on date field; form stays; no page reload |
| **Submitting** | [Save Note] button disabled + spinner |
| **Success** | Redirect to `/wines/[id]`; note appears at top of history |
| **Notes are append-only** | No edit/delete controls appear on saved notes anywhere |
| **Scale = 5star** | Star selector shown; numeric input hidden |
| **Scale = 100pt** | Numeric input shown; star selector hidden |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| Date Tasted | Date input | Required; max = today; pre-filled to today |
| Occasion | Text input | Optional; max 255 chars; character count shown |
| Guest Feedback | Textarea | Optional; max 2000 chars; character count shown |
| Would Buy Again | Radio group | 3 options: Yes / No / Maybe |
| Rating (5star) | Star radio group | Click to rate 1–5 |
| Rating (100pt) | Number input | 1–100; keyboard-friendly |
| [Change →] (scale) | Inline link | → `/locations` (rating scale settings) |
| Appearance/Aroma/Flavor/Finish | Textareas | Optional; each max 1000 chars |
| [Cancel] | Secondary button | → `/wines/[id]` (no note created) |
| [Save Note] | Primary CTA (gold) | Submit; validation or redirect |
---

## Screen-06: Storage Locations `/locations`

**Purpose:** Create, rename, and delete named storage locations. Also hosts the rating scale setting.  
**User Stories:** US-2.1, US-2.2, US-2.3, US-4.3  
**Features:** F2, F4

---

### Layout (375 px mobile)

```
┌─────────────────────────────────────────────┐
│ ☰  STORAGE LOCATIONS                        │
├─────────────────────────────────────────────┤
│                                             │
│  ── ADD LOCATION ──────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────┐[+]│
│  │ New location name...                │   │  ← Inline input; [+] or Enter to create
│  └─────────────────────────────────────┘   │
│  ! A location with that name already exists │  ← Inline error (duplicate)
│  ! Location name is required                │  ← Inline error (empty)
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── MY LOCATIONS ──────────────────────────  │
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Basement Rack A              14 wines   ││  ← Location name + wine count
│  │                          [✎] [Delete]   ││  ← Rename icon + Delete button
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Kitchen Fridge                3 wines   ││
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Wine Fridge                   8 wines   ││
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
│  ┌─────────────────────────────────────────┐│
│  │ Off-site Storage               0 wines  ││  ← 0 wines — can still be deleted
│  │                          [✎] [Delete]   ││
│  └─────────────────────────────────────────┘│
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ── SETTINGS ──────────────────────────────  │
│                                             │
│  Rating Scale                               │
│  ● 5-star (1–5 ★)                           │
│  ○ 100-point (1–100)                        │
│                                             │
│  Changes take effect immediately for new    │
│  tasting notes. Existing ratings are not    │
│  converted.                                 │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Inline Rename State

When user taps the [✎] rename icon, the location row switches to edit mode:

```
┌─────────────────────────────────────────────┐
│ ┌─────────────────────────────┐  14 wines   │
│ │ Basement Rack A             │             │  ← Editable input; pre-filled
│ └─────────────────────────────┘             │
│                         [✓ Save] [✗ Cancel] │
└─────────────────────────────────────────────┘
```

- Press Enter or [✓ Save] to confirm rename
- [✗ Cancel] reverts to read-only display
- Duplicate name check fires on save; inline error appears if duplicate

---

### Delete Confirmation Dialog

```
┌─────────────────────────────────────────────┐
│ DELETE LOCATION?                            │
├─────────────────────────────────────────────┤
│ Delete "Basement Rack A"?                   │
│                                             │
│ Wines assigned to this location will be     │
│ marked as Location Unknown.                 │
│                                             │
│ [Cancel]              [Delete Location]     │  ← Delete styled as danger
└─────────────────────────────────────────────┘
```

After deletion:
- Location removed from list
- If `affected_wines > 0`: banner appears: **"14 wines are now marked Location Unknown."**
- Dashboard warning banner will appear on next load of `/`

---

### Post-Deletion Banner

```
┌─────────────────────────────────────────────┐
│ ⚠ 14 wines are now marked Location Unknown. │
│   [View in cellar →] links to /cellar       │
│                              [×] dismiss    │
└─────────────────────────────────────────────┘
```

---

### Empty State (No Locations)

When the user has no storage locations yet:

```
┌─────────────────────────────────────────────┐
│                                             │
│            🏚                               │
│                                             │
│    No storage locations yet.                │
│                                             │
│    Create your first location to start      │
│    organizing your cellar.                  │
│                                             │
│    ┌─────────────────────────────────┐[+]  │
│    │ Name your first location...     │     │
│    └─────────────────────────────────┘     │
│                                             │
└─────────────────────────────────────────────┘
```

---

### Information Hierarchy

| Priority | Content | Placement |
|----------|---------|-----------|
| Primary | Add Location input | Top of content — immediate action |
| Primary | Location list with wine counts | Main body |
| Secondary | Rename / Delete controls | Inline with each location row |
| Tertiary | Rating Scale setting | Bottom section |

---

### States

| State | Appearance |
|-------|-----------|
| **Default** | Location list with wine counts; Add input at top |
| **No locations** | Onboarding empty state (see above) |
| **Rename in progress** | Row switches to editable input; Save/Cancel buttons |
| **Duplicate name error** | Inline error below input: "A location with that name already exists" |
| **Delete confirming** | Confirmation dialog (modal overlay) |
| **Post-delete (wines affected)** | Yellow banner: "N wines are now marked Location Unknown." |
| **Post-delete (no wines)** | Location removed; no banner |

---

### Interactive Elements

| Element | Type | Behavior |
|---------|------|----------|
| New location name input | Text input | Enter to create; [+] button to submit |
| [+] Create button | Submit | POST /api/locations; inline error or add to list |
| [✎] Rename icon | Button (44×44) | Switches row to edit mode |
| [✓ Save] (rename) | Button | PUT /api/locations/[id]; inline error or update |
| [✗ Cancel] (rename) | Button | Reverts row to read-only |
| [Delete] | Danger button (44×44) | Opens delete confirmation dialog |
| [Delete Location] (dialog) | Confirm button | DELETE /api/locations/[id]; updates list + banner |
| [Cancel] (dialog) | Secondary button | Closes dialog; no change |
| Rating Scale radio (5-star) | Radio | PUT /api/settings/rating-system; immediate effect |
| Rating Scale radio (100-point) | Radio | PUT /api/settings/rating-system; immediate effect |
| [View in cellar →] (post-delete banner) | Link | → `/cellar` |
| [×] (post-delete banner) | Dismiss | Hides banner |
---

## Interaction Patterns

### Pattern: Inline Validation

**When to use:** All form fields with validation constraints  
**Behavior:**
- Validate on blur (when field loses focus) — not on every keystroke
- Validate again on form submit
- Error message appears **below the field**, in red, as a short sentence
- Error clears when user corrects the value (on next blur or as they type after first submit attempt)
- No toast notifications for form validation errors — they must be co-located with the field

**Error message style:**
```
┌─────────────────────────────────────────────┐
│ Vintage Year *                              │
│ ┌─────────────────────────────────────────┐│
│ │ 1850                                    ││  ← Red border
│ └─────────────────────────────────────────┘│
│ ! Vintage must be between 1900 and 2027    │  ← Red text, small, below field
└─────────────────────────────────────────────┘
```

**Examples:** Add Wine form (all required fields), Edit Wine form, Tasting Note form (date_tasted), Add Location input

---

### Pattern: Confirmation Dialog

**When to use:** Any destructive or irreversible action  
**Behavior:**
- Modal overlay; blocks interaction with page behind it
- Header names the action ("DELETE WINE?" / "DELETE LOCATION?")
- Body explains consequences (cascade delete, Location Unknown flagging)
- Two buttons: [Cancel] (secondary, left) and [Confirm Action] (danger/primary, right)
- Clicking outside dialog or pressing Escape = Cancel
- Clicking Cancel closes dialog; no change
- Clicking Confirm executes action; shows loading state on button; redirects or updates list

**Used for:**
1. Delete Wine (→ cascade to events + notes → redirect to `/cellar`)
2. Delete Location (→ NULL wine locations → banner if affected > 0)

---

### Pattern: Dismissible Banner

**When to use:** System-level warnings and post-action feedback that are non-blocking  
**Behavior:**
- Full-width bar below nav header
- Has a [×] dismiss button on the right
- Amber background for warnings; green for success
- Persists until dismissed or until the condition resolves (e.g., Location Unknown count returns to 0 on next load)
- Never blocks form submission or navigation

**Types:**
1. **Location Unknown warning** (Amber) — on dashboard and cellar list when any wines have NULL location
2. **Post-deletion feedback** (Amber) — "N wines are now marked Location Unknown" on `/locations`
3. **Post-event feedback** — "Would you like to add a tasting note?" (see Post-Event Prompt pattern)

---

### Pattern: Post-Event Tasting Note Prompt

**When to use:** Immediately after a Consumed or Gifted bottle event is confirmed  
**NOT shown for:** Opened/Decanting events  
**Behavior:**
- Non-blocking inline banner appears below the quantity controls on wine detail page
- The user can scroll past it, interact with the page, or dismiss it without any consequence
- Two actions: [Add Note] → navigates to `/wines/[id]/tasting-notes/new`; [Skip] → dismisses banner
- Banner disappears on navigate-away regardless of choice

```
┌─────────────────────────────────────────────┐
│ 💬 Would you like to add a tasting note?    │
│    [Add Note →]              [Skip]          │
└─────────────────────────────────────────────┘
```

---

### Pattern: Quantity Controls (Increment / Decrement)

**When to use:** Wine detail page quantity management  
**Behavior:**
- [+] and [−] are large tap targets (≥ 44 × 44 px)
- [−] is visually disabled (grey, no pointer, aria-disabled) when quantity = 0
- [+] has no upper limit displayed but server soft-cap at 9999
- Tapping [+]: immediate PATCH request; quantity updates without page reload
- Tapping [−] when qty > 0: opens Decrement Modal (never directly decrements)
- After Decrement Modal confirms: quantity display updates without reload

**Quantity display:**
```
[−]    2 bottles    [+]
```
- Number is the `quantity` integer
- "bottle" / "bottles" singular/plural

---

### Pattern: Horizontal Scroll Shelf

**When to use:** Drink Now shelf on dashboard  
**Behavior:**
- Cards laid out in a horizontal row, overflow-x: scroll
- Touch/swipe to scroll on mobile; scrollbar on desktop
- Card width: ~240 px on 375 px viewport → ~1.5 cards visible (scroll affordance is visible)
- "See all →" link at section header for overflow discovery
- No pagination — all Drink Now wines are in the shelf; sorted by `drink_window_end` ASC

---

### Pattern: Filter Chip Row

**When to use:** Active filters display on `/cellar`  
**Behavior:**
- Each active filter value shows as a pill badge: `[Value ×]`
- Tapping [×] removes that single filter; list updates immediately
- [Clear all] button resets all filters + search input
- If no filters are active, the chip row is hidden (not shown as an empty row)
- Chip row scrolls horizontally if many chips active

```
[Burgundy ×]  [Drink Now ×]  [Red ×]  [Clear all]
```

---

### Pattern: Skeleton Loading States

**When to use:** Initial page load while server data is fetching  
**Behavior:**
- Bone-colored (`#FAFAF7`) blocks with animated shimmer replace content areas
- Stat cards: 4 skeleton rectangles in a row
- Wine cards: 3 skeleton card shapes stacked
- Shelf: 2 skeleton card shapes side by side
- No spinner overlay on entire page — skeletons communicate structure while loading
- Transition from skeleton → content is instant (no fade); server components hydrate fast

---

### Pattern: Toast Notification

**When to use:** Brief success confirmation after non-redirecting saves  
**Behavior:**
- Appears bottom-center of viewport (≥ 44 px tall, ≥ 200 px wide)
- Auto-dismisses after 3 seconds
- "Saved" or "[Action] successful" — never for errors (errors are inline)
- Does not block interaction

**Used for:**
- Rating scale change saved on `/locations`
- Quantity increment success
- Location rename saved

---

### Pattern: Empty States

Each section or page with potentially empty content has a designed empty state:

| Context | Empty State Copy | CTA |
|---------|-----------------|-----|
| Dashboard — no wines | "Your cellar is empty. Add your first wine to get started." | [Add Your First Wine →] → `/wines/new` |
| Dashboard — Drink Now shelf empty | "No wines in drinking window yet." | [Browse Cellar] → `/cellar` |
| Cellar — no wines match filters | "No wines match your filters." | [Clear all filters] |
| Cellar — collection empty | "Your cellar is empty." | [Add Your First Wine →] → `/wines/new` |
| Wine Detail — no tasting notes | "No tasting notes yet." | [Add Tasting Note →] → `/wines/[id]/tasting-notes/new` |
| Locations — no locations | "No storage locations yet. Create your first location." | Inline input |
---

## Responsive Considerations

### Breakpoints

| Breakpoint | Width | Name | Layout |
|-----------|-------|------|--------|
| Mobile | 375 px – 767 px | xs/sm | Single column; hamburger nav; bottom-sheet filter panels |
| Tablet | 768 px – 1023 px | md | Single column with wider content; sidebar filter on cellar |
| Desktop | ≥ 1024 px | lg+ | Persistent left sidebar nav; two-column sections on dashboard |

---

### Mobile (375 px — Primary Target)

**Navigation:**
- Hamburger icon top-left; tapping opens a slide-in drawer with full nav links
- Drawer: full-height, 280 px wide; darkened overlay on content behind
- Nav links: Dashboard, My Cellar, Add Wine, Locations
- Drawer closes on link tap or on overlay tap

**Dashboard:**
- Stat cards: horizontal scroll row (4 cards, ~140 px each; 2.5 visible)
- Drink Now shelf: horizontal scroll (card width 240 px, 1.5 visible)
- By Type / By Region: stacked vertically (not side-by-side)
- By Decade: full-width bar chart
- Recently Added / Consumed / Highest Rated: stacked vertical lists

**Cellar List:**
- Full-width single-column card stack
- Filter buttons: horizontal scroll row of pill buttons below search
- Filter panel: full-screen bottom sheet overlay (slides up); [Apply] and [Clear] at bottom of sheet
- Sort: dropdown below filter pills

**Wine Detail:**
- Single column; all sections stacked
- Quantity controls: centered; [−] and [+] are 60×60 px on mobile (larger than 44 px minimum)
- Tasting notes and bottle history: full-width cards, stacked

**Forms (Add Wine, Edit Wine, Tasting Note):**
- Single column; label above input (not inline)
- Section separators (JetBrains Mono label + rule line)
- Sticky [Save / Cancel] button row at bottom on mobile (fixed to viewport bottom when form is long)

**Storage Locations:**
- Single column list
- Add input + button stacked (button full-width below input on very narrow viewports)
- Rename inline input replaces the row text; Save/Cancel buttons in the row

---

### Tablet (768 px – 1023 px)

**Navigation:**
- Hamburger still used at this breakpoint; drawer same as mobile

**Dashboard:**
- Stat cards: all 4–5 visible in a row (wider viewport)
- By Type + By Region: side-by-side two columns (same as desktop)
- Recently Added + Recently Consumed: side-by-side two columns

**Cellar List:**
- Filter panel becomes a persistent sidebar (240 px) on the left; main list on the right
- Wine cards: still single-column but wider; can show more metadata per row inside card

**Forms:**
- Country + Region inputs: side-by-side (two columns) on tablet+
- Purchase Date + Source + Price: can be 2-column on tablet+

---

### Desktop (≥ 1024 px)

**Navigation:**
- Persistent left sidebar (220 px wide)
- Logo / app name at top of sidebar
- Nav links with icons: Dashboard, My Cellar, Add Wine, Locations
- [+ Add Wine] button at bottom of sidebar

**Dashboard:**
- Main content area: remaining width after 220 px sidebar
- Stat cards: all in one row, equal-width
- Drink Now shelf: wider cards, more cards visible before scrolling
- By Type + By Region: true two-column grid
- Recently Added + Recently Consumed: side-by-side
- Highest Rated: full-width table

**Cellar List:**
- Persistent left filter panel (240 px); wine cards fill remaining width
- Wine cards: can switch to grid layout (2 columns) at ≥ 1200 px

**Wine Detail:**
- Two-column layout: left column = wine metadata + quantity; right column = tasting notes + bottle history
- Modals and dialogs: centered with max-width 480 px; darkened overlay

**Forms:**
- Max-width 640 px; centered in content area
- Two-column field layout for short fields (Country + Region, Drink Window Start + End)
- Sticky save bar not needed on desktop (form visible in full)

---

### Touch Target Sizes

Per WCAG 2.1 and PRD NFR-2: **all interactive elements ≥ 44 × 44 px**.

| Element | Mobile size | Desktop size |
|---------|-----------|-------------|
| Quantity [+] / [−] | 60 × 60 px | 44 × 44 px |
| Filter chip [×] | 44 × 44 px (tap area) | 24 × 24 px (pointer) |
| [✎] Rename icon | 44 × 44 px | 32 × 32 px |
| [Delete] button | 44 × 44 px minimum | 44 × 44 px |
| Nav links | 48 px height | 40 px height |
| Wine card | Full width (tap target is card) | Full width or column |
| Drink Now shelf card | 200 × 140 px minimum | 240 × 160 px |
| Star rating buttons | 44 × 44 px each | 36 × 36 px each |

---

### No Horizontal Scroll Rule

Per PRD NFR-1: **No horizontal scrolling on any page at 375 px viewport width.**

Exceptions (intentional overflow):
- Stat cards row: horizontal scroll (overflow-x: auto; no scrollbar visible)
- Drink Now shelf: horizontal scroll (overflow-x: auto; no scrollbar visible on mobile)
- Active filter chip row: horizontal scroll if many chips

All other content wraps vertically. No fixed-width elements wider than 375 px.
---

## Accessibility Notes

**Standard:** WCAG 2.1 AA  
**Reference:** PRD NFR-2 — all interactive elements keyboard-navigable; tap targets ≥ 44 × 44 px

---

### Color Contrast

All text and UI elements must meet WCAG AA contrast ratios (4.5:1 for normal text, 3:1 for large text / UI components).

| Foreground | Background | Ratio | Usage | Passes AA? |
|-----------|-----------|-------|-------|-----------|
| `#1A1A1A` | `#FAFAF7` (Bone) | 18.8:1 | Body text on surface | ✓ AAA |
| `#FAFAF7` | `#0A0A0A` (Black) | 18.8:1 | Text on dark nav | ✓ AAA |
| `#0A0A0A` | `#FBCA5C` (Gold) | 9.4:1 | CTA button text on gold | ✓ AAA |
| `#FFFFFF` | `#22C55E` (Drink Now green) | 2.7:1 | White text on green badge | ⚠ Fails — use `#1A3A1A` on badge |
| `#FFFFFF` | `#3B82F6` (Hold blue) | 3.0:1 | White text on blue badge | ⚠ Borderline — use `#0A1A3A` dark text |
| `#FFFFFF` | `#EF4444` (Past Window red) | 3.6:1 | White text on red badge | ✓ AA for large text |
| `#1A1A1A` | `#F59E0B` (Approaching amber) | 4.2:1 | Dark text on amber | ✓ AA (large text) |
| `#1A1A1A` | `#9CA3AF` (No Window grey) | 4.0:1 | Dark text on grey | ✓ AA (large text) |

**Recommendation for badges:** Use dark text (`#1A1A1A`) on all colored badge backgrounds except deep dark colors. Badge text in JetBrains Mono uppercase at ≥ 11px qualifies as "large text" (bold + ≥ 14px) for 3:1 threshold.

**Error text:** Red errors must use `#B91C1C` (dark red) on white/bone background — not the badge red `#EF4444` which doesn't pass on light backgrounds.

---

### Keyboard Navigation

All interactive elements must be reachable and operable via keyboard:

| Element | Keyboard Behavior |
|---------|------------------|
| Nav links | Tab to focus; Enter to navigate |
| Hamburger menu | Tab to focus; Enter/Space to open; Escape to close |
| Wine cards (list) | Tab to focus card; Enter to navigate to detail |
| [+] / [−] quantity buttons | Tab to focus; Enter/Space to activate; [−] disabled state: not tabbable when qty=0 |
| Modal (decrement, delete, confirmation) | Focus trapped inside modal on open; Escape to close (= Cancel); Tab cycles within modal |
| Filter panel (mobile overlay) | Focus trapped; Escape to close |
| Dropdown selects | Native `<select>` for all dropdowns (Wine Type, Bottle Size, Location, Sort) |
| Star rating | Radio buttons; arrow keys to move between stars |
| Filter chips [×] | Tab to each chip's dismiss button; Enter/Space to dismiss |
| [Clear all filters] | Tab to focus; Enter to activate |
| Rename inline input | Tab to [✎] to focus; Enter to activate edit mode; Tab within row; Enter to save; Escape to cancel |
| Date input | Native `<input type="date">` for browser-native calendar |

---

### ARIA Labels & Roles

| Element | ARIA Attribute |
|---------|---------------|
| Hamburger button | `aria-label="Open navigation menu"` / `aria-expanded` |
| [−] Decrement (disabled) | `aria-disabled="true"` `aria-label="Decrease quantity (disabled — no bottles remaining)"` |
| [+] Increment | `aria-label="Increase quantity"` |
| Filter chips [×] | `aria-label="Remove [filter value] filter"` |
| [Clear all filters] | `aria-label="Clear all active filters"` |
| Readiness badge | `role="status"` `aria-label="Readiness: Drink Now"` (screen reader gets the label, not just color) |
| Delete confirmation dialog | `role="dialog"` `aria-modal="true"` `aria-labelledby="dialog-title"` |
| Decrement modal | `role="dialog"` `aria-modal="true"` `aria-labelledby="modal-title"` |
| Post-event banner | `role="status"` `aria-live="polite"` |
| Location Unknown badge | `aria-label="Location Unknown — please assign a storage location"` |
| Cellar Empty badge | `aria-label="Cellar empty — no bottles remaining"` |
| Tasting note section (append-only) | Notes: no edit/delete buttons present; no ARIA needed beyond section label |
| Form error messages | `aria-describedby` on input linking to error `<p>` with `role="alert"` |
| Toast notifications | `role="status"` `aria-live="polite"` |
| Loading skeleton areas | `aria-busy="true"` `aria-label="Loading..."` |

---

### Screen Reader Considerations

1. **Readiness badges:** Color alone is not sufficient. Each badge must have a text label ("DRINK NOW", "HOLD", etc.) that is readable by screen readers. The color is supplementary. The `aria-label` on the badge container communicates the full readiness status.

2. **Wine cards in cellar list:** Each card should be a `<article>` or `<li>` with an implicit or explicit label combining wine name + vintage for screen reader announcement. Avoid announcing quantity and all metadata as a flat string — use visually hidden grouping labels.

3. **Quantity update (no page reload):** When quantity changes after increment/decrement, an `aria-live="polite"` region must announce the new quantity: "Quantity updated: 3 bottles."

4. **Modal focus management:** When a modal opens, focus moves to the first interactive element within the modal (the event type radio group or the Cancel button). When modal closes (Cancel or after Confirm), focus returns to the element that triggered it (the [−] button).

5. **Form field associations:** Every `<input>` and `<textarea>` must have an associated `<label>` via `for`/`id` pairing. No placeholder-only labeling.

6. **Horizontal scroll shelves (Drink Now):** Must be keyboard-accessible. The shelf container should have `tabindex="0"` with arrow-key scroll support, or each card must be individually tabbable.

7. **Filter state changes:** When filters update the wine list, the result count region must announce the change: `aria-live="polite"` on the "Showing N of M wines" element.

---

### Focus Indicators

- All focusable elements must have a visible focus ring
- Focus ring: `2px solid #FBCA5C` (Gold accent) on dark backgrounds; `2px solid #0A0A0A` on light backgrounds
- No `outline: none` unless replaced with a custom indicator that meets 3:1 contrast ratio
- Focus ring must be visible against both the background color and the element's own color

---

### Motion & Animation

- `prefers-reduced-motion`: When set, disable shimmer/skeleton animations; disable card hover scale transitions; keep only instant state changes
- No auto-advancing carousels or time-limited UI (the post-event banner does not auto-dismiss — it requires user interaction)
- Toast notifications auto-dismiss after 3 seconds but are non-critical; screen readers read them via `aria-live="polite"`

---

### Form Accessibility Checklist

Per screen:

- [ ] All inputs have associated `<label>` elements (not placeholder-only)
- [ ] Required fields marked with `*` AND `aria-required="true"`
- [ ] Error messages linked via `aria-describedby`; error region uses `role="alert"`
- [ ] Character count (e.g., "0 / 1000") is readable: `aria-live="polite"` on count element
- [ ] Dropdown `<select>` elements use native browser control (keyboard accessible by default)
- [ ] Radio groups wrapped in `<fieldset>` + `<legend>` (Would Buy Again, Rating scale, Event type)
- [ ] Date input: native `<input type="date">` with explicit `<label>`
- [ ] Submit button text is descriptive ("Save Wine", "Save Changes", "Save Note") — not just "Submit"
