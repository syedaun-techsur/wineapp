# PERSONAS: SimpleWineApp

| Field | Value |
|---|---|
| **Product Name** | SimpleWineApp |
| **Project Acronym** | wineapp |
| **Version** | 1.0 |
| **Date** | 2026-06-12 |
| **Related PRD** | PRD-wineapp.md |
| **Status** | Draft |

---

## Persona Summary

| ID | Name | Archetype | Primary Goal |
|---|---|---|---|
| PER-01 | Marcus | The Casual Tracker | Know what he has and where it is without thinking too hard about it |
| PER-02 | Claire | The Serious Cellar Curator | Manage drinking windows, tasting notes, and collection shape with precision |
| PER-03 | Jordan | The Social Gift-Giver | Track bottles acquired as gifts or destined for gifting, with occasion notes |

---

## PER-01: Marcus — The Casual Tracker

**Role & Context:**
Marcus is a recreational wine enthusiast who has accumulated 40–80 bottles across a basement rack and a kitchen fridge. He doesn't consider himself a "collector" — he just buys a case when he finds something he likes, occasionally opens a bottle for dinner, and periodically needs to remember where he put something. He currently tracks his wine in a shared Google Sheet he updates sporadically. The spreadsheet has drifted out of sync because updating a cell count after drinking a bottle requires deliberate effort he rarely bothers with. Marcus accesses the app almost entirely from his phone — standing in front of the rack or at a restaurant glancing at what he has at home.

**Goals:**
- Know at a glance how many bottles remain and where they are stored, without maintaining a spreadsheet (F0, F2, F6)
- Quickly find a specific bottle by name, producer, or grape while standing at the rack (F3)
- Record when a bottle is consumed or gifted with minimal friction — a tap or two, not a form (F1)
- Understand which bottles are ready to drink without manually calculating ages (F5, F6)

**Pain Points:**
- Spreadsheet quantity goes stale because recording consumption is too many steps
- Has no idea which rack position holds a given wine without physically searching
- Cannot check "do I have any Burgundy?" from his phone in under 10 seconds
- No signal for whether a wine is past its peak — he has opened bottles too early and too late

**Technical Expertise:** Comfortable — uses smartphone apps daily, comfortable with web forms, avoids anything that requires setup or configuration

**Top Tasks:**
1. Check the dashboard to see total bottles and what's ready to drink right now (daily / casual, critical)
2. Decrement quantity and log a bottle event (Consumed) after opening a bottle at dinner (weekly, critical)
3. Search for a specific wine by name or producer while standing in the cellar (weekly, high)
4. Add a new wine after returning from a wine shop or receiving a delivery (monthly, high)
5. Check which storage location holds a particular wine (as-needed, medium)

**Success Criteria:**
- Can add a new wine in under 2 minutes on first use with no instructions
- Can find any bottle in the collection in under 10 seconds via search
- Can record a consumption event (decrement + event type) in under 3 taps
- Dashboard loads and shows correct bottle count within 3 seconds on a mobile connection

---

## PER-02: Claire — The Serious Cellar Curator

**Role & Context:**
Claire is a dedicated wine collector with 200–400 bottles spanning multiple storage locations: a temperature-controlled basement rack, an off-site facility, and a small kitchen counter area for bottles ready to open soon. She has a clear philosophy about aging — she buys specific wines to hold for 8–15 years and wants to know precisely when each wine enters and exits its drinking window. She currently manages her cellar in a dense spreadsheet with formulas she built herself, but the formula-based drinking-window logic breaks silently and the tasting notes column is too cramped. Claire logs a structured tasting note for virtually every bottle she opens and references historical notes when deciding what to open next.

**Goals:**
- Track drinking windows with automatic, real-time readiness badges for the entire collection (F5, F6)
- Maintain a structured tasting journal — appearance, aroma, flavor, finish, rating — co-located with each wine record (F4)
- Understand the shape of her collection: by type, region, vintage decade, and readiness status (F6, F3)
- Manage multiple physical storage locations and know exactly where every bottle lives (F2, F0)
- Filter the collection to "Drink Now" wines when planning a dinner menu or hosting (F3, F5)

**Pain Points:**
- Drinking-window formulas in the spreadsheet require manual refresh and break on copy/paste
- Tasting notes are scattered: some in the spreadsheet, some in a notes app, some on paper labels
- No way to see collection-level stats (how many Burgundy bottles in window? how many held for 2030+?) without building new pivot tables
- Cannot quickly find all wines from a given region that are currently in window while at a restaurant choosing a pairing

**Technical Expertise:** Advanced — power user of spreadsheets and productivity software, comfortable with structured forms, expects precision and data density over simplicity

**Top Tasks:**
1. Review the "Drink Now" shelf on the dashboard to plan this week's bottles (weekly, critical)
2. Add a tasting note immediately after opening a bottle — date, all four sensory dimensions, rating, occasion (weekly, critical)
3. Check drinking window status for wines in a specific region or vintage decade (weekly, high)
4. Add a new wine with full metadata including drinking window start/end year and storage location (as-needed, high)
5. Audit "Location Unknown" wines after reorganizing storage (quarterly, medium)

**Success Criteria:**
- Drinking window badges are correct for all 200+ wines on every page load, with no manual recalculation
- Can add a complete tasting note with all four sensory fields and a rating in under 90 seconds
- Collection list with 200+ wines filters and sorts in under 100 ms perceived latency
- "Drink Now" shelf on dashboard accurately reflects all in-window bottles sorted by soonest end-year
- Can filter to a specific region + readiness status in under 15 seconds

---

## PER-03: Jordan — The Social Gift-Giver

**Role & Context:**
Jordan hosts dinner parties regularly and maintains a wine collection that blurs the line between personal cellar and gift inventory. Some bottles are purchased specifically to give — a birthday wine for a friend, a celebratory bottle for a colleague. Others are received as gifts. Jordan wants to track the provenance and occasion context for these bottles — who gave it, when it was received, and what the occasion was when it was opened or given away. When Jordan gifts a bottle, he wants a quick record of the event: to whom, on what occasion, and whether he'd buy it again as a gift.

**Goals:**
- Record bottles by source and occasion context (gift received, gift intended) alongside the standard wine metadata (F0)
- Log a "Gifted" bottle event with occasion notes when a wine leaves the collection as a gift (F1, F4)
- Use tasting notes to capture guest feedback and occasion context, not just solo sensory evaluation (F4)
- Find quickly which bottles were received from a specific person or purchased for gifting (F3)

**Pain Points:**
- No consistent place to note "this was a gift from Sarah — reserve for a special occasion" alongside the wine record
- After gifting a bottle, the history disappears from the spreadsheet (cells deleted), losing occasion context
- Guest feedback and post-event notes never survive in the same place as the wine record

**Technical Expertise:** Moderate — comfortable with smartphone apps and consumer web, prefers minimal setup and intuitive defaults over configuration options

**Top Tasks:**
1. Log a "Gifted" event with an occasion note and optional tasting note when a bottle leaves as a gift (monthly, critical)
2. Add a new wine with purchase source and personal notes capturing gift context (monthly, high)
3. Browse recently consumed/gifted events on the dashboard to recall what was opened at recent gatherings (weekly, medium)
4. Add a tasting note with guest feedback and occasion fields after a dinner party (monthly, medium)
5. Search for wines by producer or personal notes to find a specific gifted bottle (as-needed, low)

**Success Criteria:**
- Can log a Gifted bottle event with occasion notes in under 60 seconds from the wine detail page
- "Recently Consumed" section on dashboard shows accurate event history with dates and event types
- Tasting notes include occasion and guest feedback fields, accessible on first open of the note form
- Per-wine event log is append-only and survives container restart (immutable gift/consumption history)

---

## Persona Relationships

| Interaction | PER-01 Marcus | PER-02 Claire | PER-03 Jordan |
|---|---|---|---|
| **PER-01 Marcus** | — | Same app, simpler usage pattern; Marcus uses a subset of Claire's workflow | Shares gift-event logging need; Marcus records gifts informally |
| **PER-02 Claire** | Deeper engagement with same features Marcus uses (F0, F2, F5) | — | Claire may record guest feedback in tasting notes, overlapping Jordan's use of F4 |
| **PER-03 Jordan** | Jordan's gifting workflow is a natural extension of Marcus's consumption tracking (F1) | Jordan's tasting notes less structured than Claire's, but uses same F4 form | — |

> **Note:** All three personas are the same single user of the app — the app has no multi-user features. These archetypes represent distinct usage patterns and priorities a single collector may embody, shift between, or blend.

---

## Feature-Persona Matrix

| Feature | Description | PER-01 Marcus | PER-02 Claire | PER-03 Jordan |
|---|---|---|---|---|
| **F0** | Wine Inventory CRUD | Primary | Primary | Primary |
| **F1** | Quantity & Bottle Status | Primary | Primary | Primary |
| **F2** | Storage Locations | Primary | Primary | Secondary |
| **F3** | Search & Filter | Primary | Primary | Secondary |
| **F4** | Tasting Notes & Ratings | Secondary | Primary | Primary |
| **F5** | Drinking Window | Primary | Primary | Secondary |
| **F6** | Collection Dashboard | Primary | Primary | Primary |

**Key:**
- **Primary** — Core to this persona's primary goals; feature is used frequently and directly addresses a pain point
- **Secondary** — Used occasionally or as a supporting feature; not the persona's main driver

---

*Referenced documents: `PRD-wineapp.md` · `.planning/PROJECT.md`*
*Downstream consumers: FRD-wineapp.md, UserStories-wineapp.md*
