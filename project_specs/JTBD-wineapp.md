# JTBD: SimpleWineApp

| Field | Value |
|---|---|
| **Product Name** | SimpleWineApp |
| **Project Acronym** | wineapp |
| **Version** | 1.0 |
| **Date** | 2026-06-12 |
| **Related Personas** | PERSONAS-wineapp.md |
| **Related PRD** | PRD-wineapp.md |
| **Status** | Draft |

---

## JTBD Summary

| JTBD-ID | Persona | Job Statement (short form) | Priority |
|---|---|---|---|
| JTBD-01.1 | PER-01 Marcus | Know what I have and where it lives — at a glance, on my phone | P0 |
| JTBD-01.2 | PER-01 Marcus | Record that I opened or gave away a bottle without breaking my flow | P0 |
| JTBD-01.3 | PER-01 Marcus | Find a specific bottle in under 10 seconds while standing at the rack | P1 |
| JTBD-01.4 | PER-01 Marcus | Know whether a bottle is ready to drink without doing any math | P1 |
| JTBD-02.1 | PER-02 Claire | Track precise drinking windows that stay correct automatically | P0 |
| JTBD-02.2 | PER-02 Claire | Keep a structured tasting journal co-located with each wine record | P1 |
| JTBD-02.3 | PER-02 Claire | Understand the shape of my collection across region, type, and vintage | P1 |
| JTBD-02.4 | PER-02 Claire | Manage multiple storage locations and know exactly where every bottle lives | P0 |
| JTBD-03.1 | PER-03 Jordan | Record when a bottle leaves as a gift, with occasion context preserved | P0 |
| JTBD-03.2 | PER-03 Jordan | Capture guest feedback and occasion notes alongside the wine record | P1 |
| JTBD-03.3 | PER-03 Jordan | Find a bottle by who gave it or who it's intended for | P1 |

---

## PER-01 — Marcus, The Casual Tracker

### JTBD-01.1: Instant Cellar Status Check

**Job Statement:**
When I open the app at the start of the day or before a dinner, I want to see my total bottle count and which wines are ready to drink right now, so I can plan what to open without digging through a spreadsheet.

**Current Alternatives:**
- Opens a Google Sheet on his phone and scrolls through rows to count bottles manually
- Tries to recall from memory what he bought last month
- Physically walks to the rack to see what's there

**Hiring Criteria:**
- Dashboard loads within 3 seconds on a 4G mobile connection
- Total bottle count and "Drink Now" shelf are visible without scrolling on a 375 px screen
- "Drink Now" bottles are sorted by urgency (soonest end-year first), not by add date
- No login, no configuration, no setup required

**Success Measure:** Marcus can state his current bottle count and identify at least one ready-to-drink wine within 15 seconds of opening the app, without tapping into any detail page.

**Related Features:** F6, F5
**Priority:** P0

---

### JTBD-01.2: Friction-Free Consumption Logging

**Job Statement:**
When I open a bottle at dinner, I want to decrement its quantity and mark it as consumed in three taps or fewer, so I can keep my inventory accurate without it feeling like a chore.

**Current Alternatives:**
- Opens the Google Sheet, finds the row, changes the number — often skips this because the phone keyboard makes it error-prone
- Leaves the spreadsheet stale and does a periodic manual count

**Hiring Criteria:**
- Decrement and "Consumed" event can be recorded from the wine card or detail page without navigating to an edit form
- Action completes in ≤ 3 taps from the collection list
- After logging, optionally prompts to add a quick tasting note (does not force it)
- Event is timestamped automatically; no date entry required

**Success Measure:** Marcus logs a consumption event, including event type, within 30 seconds of deciding to open a bottle — measured from the moment he opens the app.

**Related Features:** F1, F4
**Priority:** P0

---

### JTBD-01.3: One-Handed Cellar Search

**Job Statement:**
When I'm standing in front of the rack and can't find a bottle, I want to search by wine name or producer and see its storage location immediately, so I can stop hunting shelf by shelf and grab the right bottle fast.

**Current Alternatives:**
- Scrolls through the Google Sheet looking for the name, which is hard on a phone
- Physically searches every rack position until he finds it

**Hiring Criteria:**
- Search input is visible and focused without extra taps on the collection list page
- Results update as he types (debounced, client-side — no page reload)
- Storage location is displayed on the result card, not hidden inside a detail page
- Works on one hand at 375 px with tap targets ≥ 44 px

**Success Measure:** Marcus can locate any bottle in his 40–80 bottle collection, including its storage location, within 10 seconds of opening the search view.

**Related Features:** F3, F2
**Priority:** P1

---

### JTBD-01.4: Automatic Drinking Readiness Signal

**Job Statement:**
When I'm choosing a bottle to open tonight, I want a clear visual signal telling me whether a wine is ready, still needs time, or is past its peak, so I can avoid opening bottles too early or too late.

**Current Alternatives:**
- Tries to remember the drinking window noted on the wine merchant's website
- Opens bottles based on gut feel, often too early for structured reds
- Has no signal for "past window" — has opened bottles that were over the hill

**Hiring Criteria:**
- Each wine displays a readiness badge (Drink Now / Hold / Approaching Peak / Past Window) without any manual action
- Badge recalculates automatically on every load — no refresh or formula update required
- Badges are color-coded for fast scanning (green = drink now, amber = approaching, blue = hold, red = past)
- "Drink Now" bottles surface on the dashboard shelf without any filtering

**Success Measure:** Marcus can confirm a bottle's readiness status within 3 seconds of viewing the wine card, with no arithmetic or app navigation required.

**Related Features:** F5, F6
**Priority:** P1

---

## PER-02 — Claire, The Serious Cellar Curator

### JTBD-02.1: Always-Current Drinking Window Tracking

**Job Statement:**
When I review my collection — daily, weekly, or before a dinner party — I want every wine's readiness status to be calculated automatically against today's date, so I can act on an accurate "Drink Now" list without running formulas or refreshing a pivot table.

**Current Alternatives:**
- Built custom DATEDIF formulas in a spreadsheet that silently break on copy/paste
- Has to manually open the sheet and press Ctrl+Alt+F9 to force recalculation
- Maintains a separate "in window" list that drifts out of sync with the main inventory

**Hiring Criteria:**
- Readiness badges are correct for all 200+ wines on every page load with no user action
- "Drink Now" shelf on the dashboard is sorted by end-year ascending (soonest-expiring first)
- Badge logic handles all five states: Drink Now, Hold, Approaching Peak, Past Window, No Window Set
- Filter by readiness status returns accurate results in under 100 ms perceived latency

**Success Measure:** Claire's "Drink Now" count on the dashboard exactly matches the number of wines where start year ≤ current year ≤ end year, verified on every page load across all 200+ records.

**Related Features:** F5, F6, F3
**Priority:** P0

---

### JTBD-02.2: Structured Tasting Journal Co-Located with Wine Records

**Job Statement:**
When I open a bottle, I want to record a structured tasting note covering appearance, aroma, flavor, and finish — with a rating, occasion, and would-buy-again flag — and find it attached to the wine record later, so I can build a personal reference library instead of hunting across apps and notebooks.

**Current Alternatives:**
- Types notes into a cramped "notes" column in the spreadsheet with no structure
- Keeps a separate notes app with dates and wine names but no link to inventory records
- Writes on sticky labels that get lost at reorganization time

**Hiring Criteria:**
- Tasting note form covers all four sensory dimensions as separate labeled fields
- Rating can be entered as either 5-star or 100-point (user-configurable, set once)
- Notes are stored per-wine, in reverse-chronological order, visible directly on the wine detail page
- Latest rating surfaces on the wine card in the collection list for quick scanning
- Note creation can be triggered directly from a Consumed/Gifted bottle event

**Success Measure:** Claire can add a complete tasting note with all four sensory fields, a rating, an occasion label, and a would-buy-again flag in under 90 seconds from the wine detail page.

**Related Features:** F4, F1
**Priority:** P1

---

### JTBD-02.3: Collection Shape Intelligence

**Job Statement:**
When I'm planning purchases or preparing for a dinner party, I want to see my collection broken down by type, region, and vintage decade — alongside readiness status — so I can understand gaps, over-representation, and what I have available for a specific occasion without building new pivot tables.

**Current Alternatives:**
- Builds new pivot tables each time she wants a different breakdown
- Exports the sheet to count rows by type manually
- Cannot answer "how many in-window Burgundy bottles do I have?" without a multi-column formula

**Hiring Criteria:**
- Dashboard surfaces breakdowns by wine type, region, and vintage decade with bottle counts
- Can filter the collection list to a specific region + readiness status combination in under 15 seconds
- Filter state persists for the browser session so returning to the list shows the same view
- Result count is visible ("Showing 12 of 47 wines") after any filter is applied

**Success Measure:** Claire can answer "how many Burgundy bottles are currently in their drinking window?" within 15 seconds of opening the app, using only the filter and dashboard features.

**Related Features:** F6, F3, F5
**Priority:** P1

---

### JTBD-02.4: Precise Multi-Location Inventory

**Job Statement:**
When I reorganize storage or add bottles from a new location, I want to assign every wine to a named physical location and find "Location Unknown" wines instantly, so I know exactly where each bottle lives and can fix gaps after any reorganization.

**Current Alternatives:**
- Maintains a separate tab in the spreadsheet for each storage location
- Updates location columns manually after each reorganization, leaving orphaned rows
- Has no automatic alert when a wine's location becomes invalid

**Hiring Criteria:**
- User-defined named locations can be created, renamed, and deleted from a dedicated management page
- Deleting a location flags affected wines as "Location Unknown" rather than deleting or hiding them
- Dashboard surfaces a warning count (and link) when any wines are "Location Unknown"
- Location is displayed on every wine card and detail page without requiring extra navigation

**Success Measure:** After reorganizing storage and renaming two locations, Claire can identify all affected "Location Unknown" wines and reassign them within 5 minutes, with no data loss.

**Related Features:** F2, F0, F6
**Priority:** P0

---

## PER-03 — Jordan, The Social Gift-Giver

### JTBD-03.1: Occasion-Aware Gift Event Logging

**Job Statement:**
When a bottle leaves my collection as a gift, I want to log a "Gifted" event with the recipient, the occasion, and any personal notes — in under 60 seconds — so I have a permanent record of what I gave, to whom, and why, even after the bottle is gone.

**Current Alternatives:**
- Deletes the row from the spreadsheet when the bottle leaves, permanently destroying the history
- Adds a note to the spreadsheet row that says "Given to Sarah — birthday" but it disappears with the row
- Relies on memory or texts to recall what was gifted at past events

**Hiring Criteria:**
- "Gifted" is a distinct bottle event type alongside "Consumed" and "Opened/Decanting"
- Event entry captures occasion notes as free text in the same action as the quantity decrement
- Logged event is timestamped, append-only, and survives container restart
- Wine record remains accessible in history even after quantity reaches zero ("Cellar Empty" state)

**Success Measure:** Jordan can log a Gifted event — including occasion notes — within 60 seconds of deciding to give a bottle, starting from the wine detail page.

**Related Features:** F1, F0
**Priority:** P0

---

### JTBD-03.2: Guest Feedback and Occasion Notes in the Tasting Journal

**Job Statement:**
When I host a dinner party and open a bottle for guests, I want to capture their reactions and the occasion context alongside the standard tasting note, so I can recall the social experience — not just the sensory profile — when deciding what to serve at future gatherings.

**Current Alternatives:**
- Types guest comments into the spreadsheet notes column, mixing them with sensory observations
- Uses a separate note in a messaging app that has no connection to the wine record
- Forgets the feedback entirely within a week

**Hiring Criteria:**
- Tasting note form includes dedicated "Guest Feedback" and "Occasion" fields — visible on first open, not buried
- Notes are attached to the wine record and visible on the wine detail page
- Multiple notes per wine are supported, so each dinner party gets its own entry
- "Would buy again" flag lets Jordan quickly identify wines worth gifting again

**Success Measure:** Jordan can add a tasting note with occasion and guest feedback fields within 90 seconds of completing a dinner party opening, without needing to navigate away from the wine detail page.

**Related Features:** F4, F1
**Priority:** P1

---

### JTBD-03.3: Gift Provenance Search

**Job Statement:**
When I want to re-gift a wine that was well-received, or find a bottle that was given to me by a specific person, I want to search my collection by personal notes or producer so I can surface the right bottle in under 10 seconds, without remembering the exact name.

**Current Alternatives:**
- Scrolls through the spreadsheet looking for notes containing the person's name
- Cannot search within a notes column on a phone
- Relies on memory or asks the gift-giver again, which is awkward

**Hiring Criteria:**
- Full-text search covers the personal notes field, not just wine name and producer
- Search returns results as the user types (client-side, no page reload)
- Results display the wine name, producer, location, and personal notes snippet for context
- Works on a phone with one hand at 375 px

**Success Measure:** Jordan can surface a bottle whose personal notes contain a person's name or occasion keyword within 10 seconds of opening the search view, across a collection of 40–80 bottles.

**Related Features:** F3, F0
**Priority:** P1

---

## Outcome-to-Feature Traceability

| JTBD-ID | Related Feature(s) | Expected Outcome |
|---|---|---|
| JTBD-01.1 | F6, F5 | Dashboard surfaces total bottles + "Drink Now" shelf on every load within 3 s on mobile |
| JTBD-01.2 | F1, F4 | Consumption event + optional tasting note recorded in ≤ 3 taps from collection list |
| JTBD-01.3 | F3, F2 | Storage location visible on search result card; match found within 10 s for any bottle |
| JTBD-01.4 | F5, F6 | Color-coded readiness badge on every wine card; "Drink Now" shelf on dashboard — no manual action |
| JTBD-02.1 | F5, F6, F3 | Readiness badges auto-recalculated on page load; "Drink Now" count exact for 200+ wine collections |
| JTBD-02.2 | F4, F1 | 4-field structured tasting note with rating, occasion, and would-buy-again stored per wine; latest rating on card |
| JTBD-02.3 | F6, F3, F5 | Dashboard breakdowns by type/region/decade; combined region + readiness filter in < 15 s |
| JTBD-02.4 | F2, F0, F6 | Named locations manageable at `/locations`; "Location Unknown" warning on dashboard; non-destructive delete |
| JTBD-03.1 | F1, F0 | "Gifted" event type with occasion notes; append-only log persists after quantity = 0 |
| JTBD-03.2 | F4, F1 | Occasion + guest feedback fields in tasting note form; multiple notes per wine supported |
| JTBD-03.3 | F3, F0 | Full-text search spans personal notes field; client-side, results appear as user types |

---

## NaC Preview

Candidate Natural Acceptance Criteria for downstream STORY-MAP and verification.

| JTBD-ID | Outcome | Candidate Natural Acceptance Criterion |
|---|---|---|
| JTBD-01.1 | Dashboard loads with stats + Drink Now shelf | Given the app has ≥ 1 wine in collection, when the user navigates to `/`, then total bottle count and at least one "Drink Now" card are visible within 3 seconds without any additional interaction |
| JTBD-01.2 | Consumption recorded in ≤ 3 taps | Given a wine with quantity ≥ 1, when the user taps the decrement control and selects "Consumed", then the quantity decrements by 1 and a timestamped event appears in the per-wine event log — all without opening an edit form |
| JTBD-01.3 | Storage location on search result card | Given a wine named "Barolo Riserva" stored at "Basement Rack A", when the user types "Barolo" in the search input, then a result card appears showing the wine name and "Basement Rack A" without navigating to the detail page |
| JTBD-01.4 | Readiness badge recalculates automatically | Given a wine with drinking window start=2023, end=2028, when any page containing that wine card loads, then the badge reads "Drink Now" in green without any user action or manual recalculation |
| JTBD-02.1 | "Drink Now" count matches wines in window | Given 200+ wines with varied drinking windows, when the dashboard loads, then the "Drink Now" count exactly equals the number of wines where start year ≤ current year ≤ end year, with no manual recalculation required |
| JTBD-02.2 | Tasting note with all 4 fields saved in < 90 s | Given a wine detail page, when the user opens the add tasting note form and fills in appearance, aroma, flavor, finish, rating, occasion, and would-buy-again, then all fields save successfully and appear on the detail page in reverse-chronological order |
| JTBD-02.3 | Combined region + readiness filter in < 15 s | Given a collection with wines from multiple regions, when the user applies a "Burgundy" region filter and a "Drink Now" readiness filter simultaneously, then the result count and filtered list update within 100 ms perceived latency |
| JTBD-02.4 | "Location Unknown" warning after location delete | Given a location named "Off-site Storage" assigned to 3 wines, when the user deletes that location at `/locations`, then all 3 wines receive a "Location Unknown" badge and a warning banner appears on the dashboard linking to `/locations` |
| JTBD-03.1 | "Gifted" event with occasion note persists | Given a wine with quantity ≥ 1, when the user logs a "Gifted" event with the note "Birthday — Sarah", then the event appears in the per-wine event log with a timestamp and the occasion note, and the record remains visible after container restart |
| JTBD-03.2 | Occasion + guest feedback fields accessible on form open | Given a wine detail page, when the user opens the add tasting note form, then "Occasion" and "Guest Feedback" fields are visible without scrolling or expanding any additional section |
| JTBD-03.3 | Full-text search matches personal notes field | Given a wine with personal notes containing "gift from Sarah", when the user types "Sarah" in the collection search input, then that wine appears in the results before the user finishes typing |

---

*Referenced documents: `PERSONAS-wineapp.md` · `PRD-wineapp.md` · `.planning/PROJECT.md`*
*Downstream consumers: FRD-wineapp.md · UserStories-wineapp.md · STORY-MAP-wineapp.md*
