# JOURNEYS: SimpleWineApp

| Field | Value |
|---|---|
| **Product Name** | SimpleWineApp |
| **Project Acronym** | wineapp |
| **Version** | 1.0 |
| **Date** | 2026-06-12 |
| **Related Personas** | PERSONAS-wineapp.md |
| **Related JTBD** | JTBD-wineapp.md |
| **Related PRD** | PRD-wineapp.md |
| **Status** | Draft |

---

## Journey Index

| JRN-ID | Persona | Scenario | Key JTBD | Stages |
|---|---|---|---|---|
| JRN-01.1 | PER-01 Marcus | First-Time Setup — Add initial wines and assign storage locations | JTBD-01.1, JTBD-01.4 | 5 |
| JRN-01.2 | PER-01 Marcus | "What Should I Drink Tonight?" — Quick cellar lookup and consumption logging | JTBD-01.1, JTBD-01.2, JTBD-01.4 | 6 |
| JRN-02.1 | PER-02 Claire | Drinking Window Review — Weekly readiness check and collection shape audit | JTBD-02.1, JTBD-02.3, JTBD-02.4 | 5 |
| JRN-02.2 | PER-02 Claire | Post-Opening Tasting Note — Logging a structured tasting entry after opening a bottle | JTBD-02.2, JTBD-01.2 | 5 |
| JRN-03.1 | PER-03 Jordan | Gift Bottle Event — Recording a gifted bottle and capturing guest feedback | JTBD-03.1, JTBD-03.2 | 6 |

---

## PER-01: Marcus — The Casual Tracker

---

### JRN-01.1: First-Time Setup

**Persona:** PER-01 (Marcus)

**Scenario:** Marcus just installed the app after finally giving up on his out-of-sync Google Sheet. He has 50-odd bottles spread across a basement rack and a kitchen fridge. He opens the app for the first time on his phone and wants to define his storage locations and add the first few wines — all without reading any instructions. His goal is a dashboard that reflects at least his main stock before he closes his phone.

**Related Jobs:** JTBD-01.1 (instant cellar status check), JTBD-01.4 (automatic readiness signal)

---

#### Journey Stages

| Stage | Action | Touchpoint | Thinking | Feeling | Pain Point | Opportunity |
|---|---|---|---|---|---|---|
| **1. Land** | Opens app for the first time; sees the dashboard empty state | `/` — Dashboard (F6) | "Okay, looks clean. Where do I start?" | Curious, cautiously optimistic | Blank canvas with no obvious first step could feel intimidating | Clear onboarding prompt ("Add your first wine") with a single CTA button |
| **2. Create Locations** | Navigates to `/locations` from nav; creates "Basement Rack A" and "Kitchen Fridge" | `/locations` — Storage Locations (F2) | "I need to set these up before I can add wines, I guess." | Slightly impatient — wants to get to the wines | Not obvious locations must exist before adding wines; no guided flow | Inline hint on the Add Wine form: "Need to add a location first? →" shortcut |
| **3. Add First Wine** | Taps "Add Wine"; fills in name, producer, vintage, type, quantity, location; sets a drinking window | `/wines/new` — Add Wine Form (F0, F2, F5) | "Is vintage year required? I don't know if I'll remember all of these." | Focused but slightly uncertain | Long form on a phone screen feels heavy; unclear which fields are truly required | Progress indicator; required-only mode; smart defaults for bottle size (750 ml) |
| **4. Verify Card** | Returns to cellar list; sees wine card with readiness badge and location | `/cellar` — Collection List (F3, F5) | "Oh nice — it shows the badge automatically. I didn't have to do anything extra." | Pleasantly surprised | None at this stage if badge appears correctly | Delight moment: first-time readiness badge reinforces the value proposition |
| **5. Check Dashboard** | Navigates to `/`; sees updated bottle count and any "Drink Now" wines | `/` — Dashboard (F6, F5) | "Three bottles now. Still a lot to add, but at least I can see it working." | Satisfied, motivated to continue adding | "Drink Now" shelf may be empty on first setup if all wines are Hold status | Show "Keep going — add more wines to build your cellar" prompt with count progress |

**Key Moments:**
- **Risk of Abandonment:** Stage 3 (Add Wine) — if the form feels too long, Marcus may add only 2 fields and never set a drinking window, permanently degrading badge accuracy
- **Decision Point:** Stage 2 (Create Locations) — if the app doesn't guide him here before the wine form, he hits a required-field block with no explanation
- **Delight Opportunity:** Stage 4 (Verify Card) — seeing the automatic readiness badge without doing anything extra is the first "wow" moment

**Success Outcome:** Marcus creates at least 2 storage locations and adds 3+ wines with drinking windows — dashboard shows a non-zero bottle count and at least one readiness badge within 10 minutes of first open. (JTBD-01.1 success measure: can state current bottle count within 15 seconds of opening the app.)

#### Feature Touchpoints

| Stage | Features |
|---|---|
| Land | F6 (Dashboard) |
| Create Locations | F2 (Storage Locations) |
| Add First Wine | F0 (Wine CRUD), F2 (Locations), F5 (Drinking Window) |
| Verify Card | F3 (Search & Filter list), F5 (Drinking Window badge) |
| Check Dashboard | F6 (Dashboard), F5 (Drink Now shelf) |

---

### JRN-01.2: "What Should I Drink Tonight?"

**Persona:** PER-01 (Marcus)

**Scenario:** It's Friday evening. Marcus is in his kitchen deciding what to open for dinner with his partner. He picks up his phone, opens the app while standing near the wine rack, quickly scans what's ready to drink, picks a bottle, retrieves it from the basement, then logs the consumption before he forgets. The entire interaction should take under two minutes.

**Related Jobs:** JTBD-01.1 (instant cellar status check), JTBD-01.2 (friction-free consumption logging), JTBD-01.4 (automatic readiness signal)

---

#### Journey Stages

| Stage | Action | Touchpoint | Thinking | Feeling | Pain Point | Opportunity |
|---|---|---|---|---|---|---|
| **1. Open App** | Unlocks phone, opens app from home screen | `/` — Dashboard (F6) | "What's on the Drink Now shelf tonight?" | Relaxed, expectant | Dashboard load time on a 4G connection; delay breaks the casual vibe | Sub-3 s load guarantees the moment stays casual; cached stat counts |
| **2. Scan Shelf** | Reads the "Drink Now" shelf on the dashboard; spots a Côtes du Rhône | `/` — Dashboard, Drink Now shelf (F5, F6) | "Côtes du Rhône — that'll go well with the pasta. But where is it?" | Engaged, slightly unsure of rack position | Cards don't show storage location without tapping in | Storage location visible directly on the Drink Now card — no tap required |
| **3. Search to Confirm** | Taps into collection list; types "Côtes" in search bar | `/cellar` — Collection List, search input (F3) | "Let me confirm it's in Basement Rack A before I walk downstairs." | Methodical | Search input may not be auto-focused on page load; extra tap required | Auto-focus search input on `/cellar` load; location on result card |
| **4. Retrieve Bottle** | Reads location on search result card; goes to rack; finds bottle | Physical — basement rack | "Basement Rack A, got it." | Satisfied, purposeful | None — location visible on card is the solved experience | None needed; this is the intended success path |
| **5. Log Consumption** | From wine detail page, taps decrement control; selects "Consumed" event type | `/wines/[id]` — Wine Detail (F1) | "Three taps — done. That's actually easier than the spreadsheet." | Relieved, slightly proud | Must navigate to detail page to log; ideally accessible from collection list card too | Inline decrement + event-type picker on collection list card (no navigation needed) |
| **6. Optional Note** | App prompts for a quick tasting note; Marcus dismisses | `/wines/[id]` — Tasting Note prompt (F4) | "Not tonight — I'll just drink it." | Content | Prompt may feel intrusive if not easily dismissible | One-tap dismiss; "Maybe later" keeps the option open without blocking |

**Key Moments:**
- **Decision Point:** Stage 2 (Scan Shelf) — if storage location isn't on the card, Marcus must tap into a detail page, doubling the interaction cost and risking abandonment
- **Risk of Abandonment:** Stage 5 (Log Consumption) — if logging requires more than 3 taps, Marcus pockets his phone and the inventory goes stale (this is exactly his old spreadsheet problem)
- **Delight Opportunity:** Stage 5 — completing the event log in 3 taps and seeing the quantity decrement immediately is the core product promise delivered

**Success Outcome:** Marcus identifies a ready-to-drink bottle, finds its location, and logs a Consumed event in under 90 seconds total from opening the app. (JTBD-01.2: logs consumption event within 30 seconds of deciding to open a bottle; JTBD-01.4: readiness badge confirmed in under 3 seconds.)

#### Feature Touchpoints

| Stage | Features |
|---|---|
| Open App | F6 (Dashboard) |
| Scan Shelf | F5 (Drinking Window), F6 (Drink Now shelf) |
| Search to Confirm | F3 (Search), F2 (Location on card) |
| Retrieve Bottle | — (physical action) |
| Log Consumption | F1 (Quantity & Bottle Status) |
| Optional Note | F4 (Tasting Notes — optional prompt) |

---

## PER-02: Claire — The Serious Cellar Curator

---

### JRN-02.1: Drinking Window Review and Collection Shape Audit

**Persona:** PER-02 (Claire)

**Scenario:** It's Sunday morning. Claire opens the app to plan which bottles to work through this week and check the overall health of her 250-bottle collection. She reviews the "Drink Now" shelf, filters by region to see her Burgundy drinking windows, then checks for any "Location Unknown" wines leftover from last month's reorganization. This weekly ritual takes 5–10 minutes and replaces 20 minutes of pivot-table wrangling in her spreadsheet.

**Related Jobs:** JTBD-02.1 (always-current drinking window tracking), JTBD-02.3 (collection shape intelligence), JTBD-02.4 (precise multi-location inventory)

---

#### Journey Stages

| Stage | Action | Touchpoint | Thinking | Feeling | Pain Point | Opportunity |
|---|---|---|---|---|---|---|
| **1. Open Dashboard** | Opens app on desktop browser; reviews summary stats and Drink Now count | `/` — Dashboard (F6, F5) | "Let's see: 14 in window this week. That's up from 12. Good." | Focused, analytical | Expects the count to be exact — any discrepancy vs. her mental model causes distrust | Drink Now count must match the filter result exactly; any mismatch destroys trust |
| **2. Inspect Drink Now Shelf** | Scans the shelf; sorted soonest end-year first; identifies two bottles expiring this year | `/` — Dashboard, Drink Now shelf (F5, F6) | "The 2018 Barolo ends this year — I need to move that up." | Slightly urgent, purposeful | Shelf shows only 5 cards — needs to see all in-window bottles, not just top 5 | "See all Drink Now wines →" link to pre-filtered cellar list |
| **3. Filter by Region** | Navigates to `/cellar`; applies "Burgundy" region filter + "Drink Now" readiness filter | `/cellar` — Collection List (F3, F5) | "How many in-window Burgundy bottles do I actually have right now?" | Analytical, precise | Two-filter combination may require multiple interactions if UI isn't well-designed | Combined filter chips; result count shown immediately ("Showing 6 of 247 wines") |
| **4. Check Location Unknown** | Returns to dashboard; sees "Location Unknown" warning banner; clicks link to `/locations` | `/` → `/locations` — Dashboard warning (F6, F2) | "Still 3 wines from when I renamed Off-site Storage. Let me fix that." | Mildly frustrated — this is a known debt | Warning exists but reassigning takes multiple clicks per wine | Bulk reassign from the Location Unknown view; inline location picker on wine card |
| **5. Reassign Locations** | From `/locations` or cellar list, reassigns the 3 flagged wines to correct locations | `/locations` or `/cellar` — Storage Locations (F2) | "Done. Zero location unknowns now. Collection is clean." | Satisfied, relieved | Reassignment flow requires opening each wine edit form individually | "Fix unknown locations" guided flow — show flagged wines with inline location picker |

**Key Moments:**
- **Decision Point:** Stage 3 (Filter by Region) — if the combined filter is slow or inaccurate, Claire loses trust in the app's data quality and falls back to her spreadsheet
- **Risk of Abandonment:** Stage 4 (Location Unknown) — if fixing unknown locations is painful, Claire will leave the debt unresolved and the dashboard warning becomes background noise
- **Delight Opportunity:** Stage 2 (Drink Now shelf sorted by expiry) — correct urgency ordering rewards Claire's precision mindset; she can immediately act on the soonest-expiring bottle

**Success Outcome:** Claire identifies her in-window Burgundy count, reviews the soonest-expiring bottles, and resolves all "Location Unknown" wines within 10 minutes. (JTBD-02.1: Drink Now count exact for 200+ wines; JTBD-02.3: region + readiness filter in under 15 seconds; JTBD-02.4: Location Unknown wines reassigned within 5 minutes.)

#### Feature Touchpoints

| Stage | Features |
|---|---|
| Open Dashboard | F6 (Dashboard), F5 (Drink Now count) |
| Inspect Drink Now Shelf | F5 (Drinking Window), F6 (shelf) |
| Filter by Region | F3 (Search & Filter), F5 (readiness filter) |
| Check Location Unknown | F6 (dashboard warning), F2 (locations link) |
| Reassign Locations | F2 (Storage Locations), F0 (wine edit) |

---

### JRN-02.2: Post-Opening Tasting Note

**Persona:** PER-02 (Claire)

**Scenario:** Claire has just opened a 2016 Gevrey-Chambertin for a Tuesday dinner. She decants it, pours a glass, and within 10 minutes begins taking structured notes on her tablet while the wine opens up. She wants to log all four sensory dimensions, give it a rating, flag whether she'd buy it again, and note the occasion — all without leaving the wine detail page. Later she'll reference this note when deciding whether to open the second bottle of this wine she has in her cellar.

**Related Jobs:** JTBD-02.2 (structured tasting journal), JTBD-01.2 (consumption logging — she also decrements quantity)

---

#### Journey Stages

| Stage | Action | Touchpoint | Thinking | Feeling | Pain Point | Opportunity |
|---|---|---|---|---|---|---|
| **1. Find the Wine** | Searches for "Gevrey" in the cellar list; taps into wine detail page | `/cellar` → `/wines/[id]` — Collection List, Wine Detail (F3, F0) | "Let me pull up the record while it's still fresh." | Engaged, focused | Must navigate through search and tap to detail — two steps before the note form | Recent activity or "Last Opened" quick-access shortcut on dashboard |
| **2. Log Consumption** | On the wine detail page, taps decrement; selects "Opened/Decanting" event type | `/wines/[id]` — Wine Detail (F1) | "Opened/Decanting — not Consumed yet, I may drink this over two days." | Precise, deliberate | Three event types (Consumed / Gifted / Opened/Decanting) must be clearly differentiated | Distinct visual treatment for each event type; help text explaining "Opened/Decanting" |
| **3. Trigger Tasting Note** | After logging the event, accepts the prompt to add a tasting note | `/wines/[id]` → `/wines/[id]/tasting-notes/new` — Tasting Note Form (F4) | "Yes — this is exactly when I want to start the note." | Motivated | Prompt must be easy to accept without navigating away; modal vs. page navigation trade-off | Tasting note form launches as a sheet or modal from the event prompt — no page reload |
| **4. Fill All Four Dimensions** | Fills in Appearance, Aroma, Flavor, Finish fields; sets rating; checks "Would Buy Again"; adds occasion note | `/wines/[id]/tasting-notes/new` — Tasting Note Form (F4) | "Deep ruby, violet edge. Nose: dark cherry, graphite, a hint of violet. Is this 5-star or 100-pt scale? I set it to 100-pt." | Absorbed, enjoying the process | If the rating scale isn't clearly labeled, she may enter the wrong format; field ordering matters | Labeled rating input with scale reminder ("91 / 100"); all four fields visible without scrolling |
| **5. Save and Verify** | Submits the form; verifies the note appears on the wine detail page in reverse-chronological order | `/wines/[id]` — Wine Detail (F4, F0) | "There it is. Rating shows on the card too — perfect." | Satisfied, thorough | No confirmation that save succeeded other than the note appearing; slow DB round-trip feels like a hang | Optimistic UI update with a subtle "Saved" toast; latest rating updates on the wine card immediately |

**Key Moments:**
- **Decision Point:** Stage 2 (Event type selection) — "Opened/Decanting" vs. "Consumed" is a meaningful distinction for Claire; incorrect classification corrupts her event log
- **Risk of Abandonment:** Stage 4 (Fill all fields) — if the form requires scrolling to reach Occasion and Guest Feedback, Claire may skip them, degrading her notes' completeness over time
- **Delight Opportunity:** Stage 5 — seeing the latest rating immediately surfaced on the wine card without navigating confirms the system works the way her mental model expects

**Success Outcome:** Claire logs a complete tasting note with all four sensory fields, a 100-point rating, occasion label, and would-buy-again flag in under 90 seconds from the wine detail page. (JTBD-02.2 success measure.)

#### Feature Touchpoints

| Stage | Features |
|---|---|
| Find the Wine | F3 (Search), F0 (Wine Detail) |
| Log Consumption | F1 (Quantity & Bottle Status) |
| Trigger Tasting Note | F4 (Tasting Note form, triggered from F1 event) |
| Fill All Four Dimensions | F4 (Tasting Note form — all fields) |
| Save and Verify | F4 (note on detail page), F0 (wine card rating update) |

---

## PER-03: Jordan — The Social Gift-Giver

---

### JRN-03.1: Recording a Gifted Bottle Event with Occasion Context and Guest Feedback

**Persona:** PER-03 (Jordan)

**Scenario:** Jordan brought a bottle of 2019 Barolo to a colleague's birthday dinner last night. He already decremented the quantity when he left the house — but this morning he wants to properly log the gift event (recipient, occasion) and attach a tasting note capturing the guest reactions and the evening's atmosphere. The bottle is now gone, but the record must survive with full occasion context so Jordan can recommend the same wine as a gift in the future. He's doing this from his phone while having coffee.

**Related Jobs:** JTBD-03.1 (occasion-aware gift event logging), JTBD-03.2 (guest feedback and occasion notes in tasting journal)

---

#### Journey Stages

| Stage | Action | Touchpoint | Thinking | Feeling | Pain Point | Opportunity |
|---|---|---|---|---|---|---|
| **1. Find the Wine** | Opens app; searches "Barolo" in cellar list; finds the wine at quantity 0 ("Cellar Empty") | `/cellar` — Collection List, search (F3, F0) | "It should still be in here even with quantity zero, right? I hope I didn't lose the record." | Slightly anxious — uncertain if the record survives quantity 0 | If the "Cellar Empty" state hides or grays out the wine, Jordan may think the record is gone | "Cellar Empty" badge clearly visible with record fully accessible; note that it's in history |
| **2. Navigate to Detail** | Taps wine card; lands on wine detail page; confirms the event log shows the decrement from yesterday | `/wines/[id]` — Wine Detail (F0, F1) | "Good — there's the event from yesterday. But I didn't add the 'Gifted' note yet." | Relieved, purposeful | If yesterday's event was auto-logged as "Consumed" rather than "Gifted", the occasion context is wrong | Event type selection during decrement must be unambiguous; no silent default to "Consumed" |
| **3. Log Gifted Event** | Taps the event entry or decrement control; selects "Gifted" type; types occasion note: "Birthday dinner — Marco, would buy again as gift" | `/wines/[id]` — Wine Detail (F1) | "Let me make sure I pick 'Gifted' and add the name. This is the part I used to lose." | Focused, deliberate | Occasion note field may not be visible in the initial event logging UI — must be discoverable | Occasion text field expands inline when "Gifted" is selected; character count shown |
| **4. Accept Tasting Note Prompt** | After logging the event, accepts the prompt to add a tasting note | `/wines/[id]` → `/wines/[id]/tasting-notes/new` — Tasting Note Form (F4) | "Yes — I want to capture what Marco said about it." | Eager, socially engaged | Prompt may feel too formal/sensory for a social context; "add tasting note" wording may deter Jordan | Reframe prompt: "Add notes from the evening?" — lowers the barrier for social use |
| **5. Fill Guest Feedback and Occasion** | In the tasting note form, fills Occasion ("Marco's birthday"), Guest Feedback ("Marco loved it — earthy, structured, said it reminded him of his Italian trip"), skips Appearance/Aroma | `/wines/[id]/tasting-notes/new` — Tasting Note Form (F4) | "I don't need to fill in 'appearance' — I just want to save what Marco said. Is it okay to leave some fields blank?" | Uncertain — unsure if leaving fields blank will block submission | Required field validation may prevent saving a partial note; sensory fields should be optional | All four sensory fields optional; Guest Feedback and Occasion always visible above the fold |
| **6. Save and Confirm History** | Saves the note; returns to wine detail; sees event log entry + tasting note; wine remains accessible | `/wines/[id]` — Wine Detail (F4, F1, F0) | "Perfect. Even with quantity zero, the whole story is here." | Satisfied, socially fulfilled | None — this is the intended success state | "Share" or "Export" future feature hint without blocking; reinforce permanence of the record |

**Key Moments:**
- **Decision Point:** Stage 3 (Gifted vs. Consumed event type) — logging the wrong type means the occasion note has no permanent "Gifted" anchor; this is exactly what Jordan's spreadsheet couldn't do
- **Risk of Abandonment:** Stage 5 (Fill guest feedback) — if required sensory fields block a partial note, Jordan gives up and the guest feedback is lost forever
- **Delight Opportunity:** Stage 6 (Confirm history) — seeing the wine record fully intact with event log + tasting note at quantity 0 directly contradicts the old "delete the row" behavior; this is the moment Jordan trusts the app over the spreadsheet

**Success Outcome:** Jordan logs a "Gifted" bottle event with occasion notes AND a partial tasting note capturing guest feedback within 90 seconds of opening the wine detail page — and the record is permanently visible at quantity 0. (JTBD-03.1: gifted event within 60 seconds; JTBD-03.2: guest feedback and occasion fields accessible without scrolling.)

#### Feature Touchpoints

| Stage | Features |
|---|---|
| Find the Wine | F3 (Search), F0 (wine record at qty 0) |
| Navigate to Detail | F0 (Wine Detail), F1 (event log) |
| Log Gifted Event | F1 (Quantity & Bottle Status — Gifted event type) |
| Accept Tasting Note Prompt | F4 (triggered from F1 event) |
| Fill Guest Feedback | F4 (Occasion + Guest Feedback fields) |
| Save and Confirm | F4, F1, F0 (persistent history at qty 0) |

---

## Cross-Journey Patterns

### Common Pain Points Across All Journeys

1. **Navigation cost to the wine detail page** (JRN-01.2, JRN-02.2, JRN-03.1)
   All three personas must navigate to `/wines/[id]` before they can log a consumption/gift event or add a tasting note. The most frequent action (decrement + log event) requires at minimum two taps from the collection list. An inline quick-action on the wine card would eliminate one navigation step for the highest-frequency interaction.

2. **Storage location visibility on cards** (JRN-01.2, JRN-02.1)
   Marcus and Claire both need to see the storage location without tapping into the detail page. Location should be a first-class element on every wine card in the collection list and on Drink Now shelf cards — not buried in the detail view.

3. **Tasting note form field accessibility** (JRN-02.2, JRN-03.1)
   Claire needs all four sensory dimensions; Jordan needs only Occasion and Guest Feedback. Both are blocked if key fields require scrolling to reach. The form must keep Occasion and Guest Feedback above the fold (or at least in the first visible group) so Jordan isn't forced through a sensory-evaluation mental model before reaching the social fields.

4. **Record survival at quantity 0** (JRN-03.1 primary; JRN-01.2 secondary)
   Jordan's gifting workflow and Marcus's casual consumption both depend on the wine record remaining fully accessible after quantity reaches zero. The "Cellar Empty" badge must be reassuring (not alarming), and the wine must appear in searches and the event log without any extra filtering.

5. **First-use setup sequencing** (JRN-01.1 primary)
   Storage locations must exist before a wine can be added (required field). But new users don't know this until they hit the form. Every persona benefits from a guided "add your first location" prompt on the dashboard empty state or a shortcut inline on the Add Wine form.

### Shared Opportunities Across Journeys

- **Inline quick-action on wine cards:** A long-press or swipe-to-reveal "Log event" action on collection list cards would serve Marcus (3-tap goal), Claire (efficiency), and Jordan (gift logging) simultaneously — addressing the most common source of drop-off.
- **Drink Now shelf card enrichment:** Adding storage location and a one-tap "Log as Consumed" button to Drink Now shelf cards on the dashboard would collapse JRN-01.2 Stages 2–5 into a single view.
- **Tasting note entry points:** Three distinct journeys all enter the tasting note form via the same F1 event prompt. The prompt copy and form field ordering should serve all three use cases (sensory-first for Claire, occasion-first for Jordan, skippable for Marcus).

---

## Journey-to-JTBD Traceability

| JRN-ID | Stage | JTBD-ID | Expected Outcome |
|---|---|---|---|
| JRN-01.1 | 1. Land | JTBD-01.1 | Dashboard loads with empty-state prompt; no errors |
| JRN-01.1 | 2. Create Locations | JTBD-02.4 | Named locations created at `/locations`; available in wine add form |
| JRN-01.1 | 3. Add First Wine | JTBD-01.1 | Wine record created with drinking window; bottle count increments on dashboard |
| JRN-01.1 | 4. Verify Card | JTBD-01.4 | Readiness badge displayed automatically on wine card without user action |
| JRN-01.1 | 5. Check Dashboard | JTBD-01.1 | Dashboard shows correct bottle count and readiness shelf within 3 s |
| JRN-01.2 | 1. Open App | JTBD-01.1 | Dashboard loads within 3 s on 4G; Drink Now shelf visible without scroll |
| JRN-01.2 | 2. Scan Shelf | JTBD-01.4 | Readiness badges visible on Drink Now cards; sorted by soonest end-year |
| JRN-01.2 | 3. Search to Confirm | JTBD-01.3 | Storage location visible on search result card; match found within 10 s |
| JRN-01.2 | 5. Log Consumption | JTBD-01.2 | Consumed event logged in ≤ 3 taps; quantity decremented; event timestamped |
| JRN-01.2 | 6. Optional Note | JTBD-01.2 | Tasting note prompt dismissible in 1 tap; does not block event logging |
| JRN-02.1 | 1. Open Dashboard | JTBD-02.1 | Drink Now count exact for all 200+ wines; no manual recalculation |
| JRN-02.1 | 2. Inspect Drink Now Shelf | JTBD-02.1 | Shelf sorted by end-year ascending; soonest-expiring bottles first |
| JRN-02.1 | 3. Filter by Region | JTBD-02.3 | Region + readiness combined filter returns accurate results in < 100 ms |
| JRN-02.1 | 4. Check Location Unknown | JTBD-02.4 | Dashboard warning banner with link to `/locations`; count of unknown wines shown |
| JRN-02.1 | 5. Reassign Locations | JTBD-02.4 | All "Location Unknown" wines reassignable; no data loss; warning clears when count = 0 |
| JRN-02.2 | 1. Find the Wine | JTBD-02.2 | Search returns wine within 10 s; wine detail page accessible from result |
| JRN-02.2 | 2. Log Consumption | JTBD-01.2 | Opened/Decanting event type distinct and logged in ≤ 3 taps |
| JRN-02.2 | 3. Trigger Tasting Note | JTBD-02.2 | Tasting note form triggered from event prompt without leaving wine detail context |
| JRN-02.2 | 4. Fill All Four Dimensions | JTBD-02.2 | All four sensory fields + rating + occasion + would-buy-again visible without scrolling |
| JRN-02.2 | 5. Save and Verify | JTBD-02.2 | Note saved in reverse-chronological order on detail page; latest rating on wine card |
| JRN-03.1 | 1. Find the Wine | JTBD-03.1 | Wine with quantity 0 ("Cellar Empty") still visible and searchable |
| JRN-03.1 | 2. Navigate to Detail | JTBD-03.1 | Per-wine event log accessible on detail page; append-only history visible |
| JRN-03.1 | 3. Log Gifted Event | JTBD-03.1 | "Gifted" event type with occasion note logged; event timestamped; survives restart |
| JRN-03.1 | 4. Accept Tasting Note Prompt | JTBD-03.2 | Tasting note form prompted after Gifted event; accepts partial fills |
| JRN-03.1 | 5. Fill Guest Feedback | JTBD-03.2 | Occasion and Guest Feedback fields visible without scrolling; all sensory fields optional |
| JRN-03.1 | 6. Save and Confirm | JTBD-03.1 | Full event log + tasting note visible at quantity 0; record permanently accessible |

---

*Referenced documents: `PERSONAS-wineapp.md` · `JTBD-wineapp.md` · `PRD-wineapp.md` · `.planning/PROJECT.md`*
*Downstream consumers: FRD-wineapp.md · UserStories-wineapp.md · STORY-MAP-wineapp.md*
