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
